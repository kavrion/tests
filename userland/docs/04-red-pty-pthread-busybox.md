# userland — red, PTY, pthread y busybox

[← Índice](../README.md) · [Anterior: shell y fixtures](03-shell-y-fixtures.md) · [Siguiente: stack, kernel y verificación →](05-stack-kernel-verificacion.md)

Los fuentes de los fixtures (`*.rs`, `linux/pthread.c`) viven en `linux/`; el build
Linux explícito se ejecuta con `KAVRION_ABI=linux bash repos/tests/userland/build.sh`
(o `KAVRION_BUILD_LINUX_FIXTURES=1`), porque `build.sh` por defecto sale rc=2.

## Fixtures de red, PTY, pthread y busybox

### `pty`: terminal virtual y `bash -i`

`pty` es el fixture del Bloque 6. No hay binario oculto: la shell hace `fork`
y el hijo ejecuta `execve(59, "/bin/pty", ["pty", NULL])`; el programa es
`linux/pty.rs` y enlaza con `user.ld` como el resto. Secuencia:

1. `openat(257, AT_FDCWD, "/dev/ptmx", O_RDWR)`; si falla imprime
   `pty: fail open-master <errno>` (por ejemplo, `2`/ENOENT si falta el nodo).
2. `ioctl(16, master, TIOCSPTLCK, &mut 0i32)` para desbloquear el esclavo
   (`0x4004_5431`) y `ioctl(16, master, TIOCGPTN, &mut 0u32)` para obtener el
   índice `N` (`0x8004_5430`).
3. Construye `/dev/pts/<N>` en un buffer fijo de 64 bytes y la abre con
   `openat` y `O_RDWR`; si falla imprime `pty: fail open-slave <errno>`.
4. `fork` (57). El hijo hace `setsid` (112), `ioctl(slave, TIOCSCTTY, 0)`
   (`0x540e`), `dup2` (33) del esclavo sobre 0, 1 y 2, cierra maestro y
   esclavo y ejecuta `/usr/bin/bash` con `["bash", "-i", NULL]` y entorno
   `["TERM=dumb", "PS1=pty$ ", NULL]`. Cada fallo imprime
   `pty: fail <step> <errno>` y sale con 1; el `execve` fallido usa el paso
   `exec`.
5. El padre cierra el esclavo, escribe `echo pty-ok\n` al maestro con `write`
   (1), refleja en stdout todo lo que lee del maestro y usa `poll` (7) con un
   timeout acotado por intentos para esperar el eco de la línea y la salida
   `pty-ok`. Exige **dos** apariciones del marcador (eco y salida); si no
   llegan, imprime `pty: fail timeout` y sale con 1.
6. Con los marcadores presentes escribe `exit\n`, espera al hijo con
   `wait4(61, pid, &status, WNOHANG)` + `sched_yield` (24) y comprueba que el
   estado sea 0; si no lo cosecha tras el límite, lo mata con `kill` (62,
   `SIGKILL`) y reintenta. En éxito imprime `pty: ok\n` y sale con 0; si el
   hijo murió por señal o el código no es 0 imprime `pty: fail status
   <raw>` y sale con 1.

Marcadores contractuales: `pty-ok` (el eco de la línea y la salida de bash;
el fixture refleja el transcript en la consola), `pty: ok` y
`pty: status=0` (lo imprime el builtin de la shell tras cosechar). El smoke
`../../qemu/pty-smoke.py` exige los tres y el prompt `kernel> ` siguiente; además
falla con un mensaje claro si falta `bin/pty` o la closure de bash en el cpio,
o si el guest reporta `pty: fail open-master 2` (`/dev/ptmx` ausente),
`open-slave` (`/dev/pts/N` inaccesible) o `ptnum`/`unlock` (ioctls sin
implementar). Este fixture necesita el Bloque 6 integrado; contra un kernel
sin PTY falla con los marcadores `pty: fail`. Limitación: este fixture solo valida el eco y `exit`; el job control
de `bash -i` se prueba en `ptyjob`.

### `mknod`: FIFO y nodos regulares

`mknod` es el fixture de F3.1-c para `mknod`/`mknodat` y FIFOs con nombre. La
shell hace `fork` + `execve(59, "/bin/mknod", ["mknod", NULL])` mediante el
builtin `mknod` y `run_fixture_builtin`; el programa:

1. Abre `/tmp` con `openat(AT_FDCWD, O_RDONLY|O_DIRECTORY)`; si falla, sale con
   1.
2. Limpia restos de una ejecución anterior con `unlinkat` (incluido
   `AT_REMOVEDIR` para el directorio) y crea `/tmp/mknod` con `mkdirat`.
3. Crea una FIFO con `mknodat(dir, "mknod/fifo", S_IFIFO|0600, 0)` y comprueba
   con `newfstatat` que los bits de tipo de `st_mode` son `S_IFIFO`.
4. Abre el lector con `O_RDONLY|O_NONBLOCK` y el escritor con
   `O_WRONLY|O_NONBLOCK`; escribe un byte (`F`), lo lee del lector y comprueba
   que coincide.
5. Cierra el escritor (último escritor) y hace otra lectura: debe devolver 0
   (EOF) sin bloquear; después cierra el lector.
6. Crea un fichero regular con `mknodat(S_IFREG|0640)` y otro con `mknod`
   absoluto (`/tmp/mknod/abs`, `S_IFREG|0600`), y comprueba `S_IFREG` con
   `newfstatat`.
7. Borra las entradas con `unlinkat` (incluido `AT_REMOVEDIR` para el
   directorio), cierra el descriptor de `/tmp`, imprime `mknod: ok` y sale con
   0. Cualquier resultado inesperado imprime `mknod: fail` y sale con 1.

Marcadores contractuales: `mknod: ok` y `mknod: status=0` (lo imprime el
builtin de la shell). El smoke `../../qemu/mknod-smoke.py` los exige junto con el
prompt `kernel> ` siguiente y no necesita busybox ni `cache/rootfs` porque
`build.sh` empaqueta siempre `bin/mknod`. Limitación: no cubre `O_RDWR` sobre
FIFO, nodos de carácter/bloque/socket, `dev_t`, apertura bloqueante ni permisos
efectivos.

### `net`: UDP ping/pong en QEMU user-mode

`net` es el fixture de F3.2 para UDP. La shell hace `fork` +
`execve(59, "/bin/net", ["net", NULL])` mediante el builtin `net` y
`run_fixture_builtin`; el programa:

1. Crea un socket `socket(41, AF_INET, SOCK_DGRAM, 0)`.
2. Hace `bind(49, fd, 0.0.0.0:0, 16)` para reservar un puerto efímero y
   comprueba con `getsockname(51, fd, &local, &len)` que la familia es
   `AF_INET` y el puerto no es cero.
3. Envía `ping` con
   `sendto(44, fd, "ping", 4, 0, 10.0.2.2:45678, 16)`.
4. Bloquea en `recvfrom(45, fd, buf, 32, 0, &source, &source_len)` hasta recibir
   `pong` y exige que el origen sea `10.0.2.2:45678`.
5. Cierra el socket, imprime `net: ok` y sale con 0; cualquier fallo imprime
   `net: fail` y sale con 1.

Marcadores contractuales: `net: ok` y `net: status=0` (este último lo imprime
el builtin de la shell). El smoke `../../qemu/net-smoke.py` los exige junto con el
prompt `kernel> ` siguiente, levanta el servidor UDP del host en
`0.0.0.0:45678` y comprueba que recibió el datagrama. No necesita busybox ni
`cache/rootfs`: `build.sh` empaqueta siempre `bin/net`. Limitaciones: la red
user-mode es local (`10.0.2.15/24`, puerta de enlace `10.0.2.2`) y el smoke es
hermético (sin Internet ni DNS externo); el fixture usa `sendto` bloqueante y
no reintenta `EAGAIN`; si el ARP no está resuelto, falla. El kernel sí soporta
`O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` e
ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range`; quedan fuera IPv6,
offloads/VLAN/jumbo/varias colas, NICs más allá de virtio/e1000e/r8169 y
cobertura incompleta de errores ICMP.

### `tcp`: TCP cliente ping/pong en QEMU user-mode

`tcp` es el fixture de F3.2 para TCP cliente. La shell hace `fork` +
`execve(59, "/bin/tcp", ["tcp", NULL])` mediante el builtin `tcp` y
`run_fixture_builtin`; el programa:

1. Crea un socket `socket(41, AF_INET, SOCK_STREAM, 0)`.
2. Hace `connect(42, fd, 10.0.2.2:45679, 16)` en un bucle acotado: si devuelve
   `EAGAIN` (11), cede la CPU con `sched_yield(24)` y reintenta; cualquier otro
   error falla.
3. Escribe `ping` con `write(1, fd, ...)`; como el kernel envía como mucho un
   MSS, un `EAGAIN` de escritura también cede la CPU y reintenta.
4. Lee `pong` con `read(0, fd, ...)` bloqueante hasta completar cuatro bytes.
5. Cierra el socket, imprime `tcp: ok` y sale con 0; cualquier fallo imprime
   `tcp: fail` y sale con 1.

Marcadores contractuales: `tcp: ok` y `tcp: status=0`. El smoke
`../../qemu/tcp-smoke.py` los exige junto con el prompt siguiente, levanta el
servidor TCP del host en `0.0.0.0:45679` y comprueba que recibió el `ping`. No
necesita busybox ni `cache/rootfs`: `build.sh` empaqueta siempre `bin/tcp`.
Limitaciones: el smoke cubre un intercambio cliente simple; el kernel implementa
TCP fiable con retransmisión SYN/datos/FIN, backoff RTO, timers en `poll`,
reensamblado OOO, ventana del peer con scaling, congestión mínima, keepalive y
TIME_WAIT 60 s (sin SACK, SYN cookies ni PMTU), además de
`O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` y
`listen`/`accept`/`accept4` con `Pending::NetAccept`; los smokes son herméticos
sin Internet ni DNS externo.

### `tcp-server`: TCP servidor pasivo en QEMU user-mode

`tcp-server` es el fixture del servidor TCP pasivo. La shell hace `fork` +
`execve(59, "/bin/tcp-server", ["tcp-server", NULL])` mediante el builtin
`tcp-server` y `run_fixture_builtin`; el programa:

1. Crea un socket `socket(41, AF_INET, SOCK_STREAM, 0)`.
2. Hace `bind(49, fd, 0.0.0.0:45679, 16)` y `listen(50, fd, 8, 0)`.
3. Bloquea en `accept(43, fd, NULL, NULL)`; el kernel registra
   `Pending::NetAccept` hasta que el host completa el handshake.
4. Lee la petición con `read(0, client, ...)` hasta encontrar `\n` y exige que
   empiece por `hello`.
5. Responde `tcp-server: hello\n` con `write(1, client, ...)` (un `EAGAIN`
   cede la CPU y reintenta) y cierra ambos sockets.
6. Imprime `tcp-server: ok` y sale con 0; cualquier fallo imprime
   `tcp-server: fail` y sale con 1.

Marcadores contractuales: `tcp-server: ok` y `tcp-server: status=0`. El smoke
`../../qemu/tcp-server-smoke.py` los exige junto con el prompt siguiente y arranca
QEMU con `-netdev user,id=net0,hostfwd=tcp::45679-:45679`; el cliente del host
conecta a `127.0.0.1:45679`, envía `hello\n` y exige la respuesta
`tcp-server: hello\n`. No necesita busybox ni `cache/rootfs`: `build.sh`
empaqueta siempre `bin/tcp-server`. Limitaciones: el smoke ejercita un único
cliente y handshake/echo simple; el kernel implementa retransmisión/RTO,
temporizadores, ventana con scaling, keepalive, TIME_WAIT, `O_NONBLOCK`/
`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` y
`listen`/`accept`/`accept4` con `Pending::NetAccept` (sin SACK/SYN cookies/
PMTU); el backlog lo recorta `TCP_MAX_BACKLOG`.

### `job`: stop/continue y estados de `wait4`

`job` es el fixture de F2.1 para la semántica de parada y reanudación. La shell
hace `fork` + `execve(59, "/bin/job", ["job", NULL])`; el programa:

1. Crea un hijo que gira en ring 3 con `sched_yield` y lo pone en su propio
   grupo con `setpgid(109, pid, pid)`.
2. Envía `SIGSTOP` (19) al grupo con `kill(62, -pid, SIGSTOP)` y espera con
   `wait4(61, pid, &status, WNOHANG|WUNTRACED)`: el estado debe ser `0x7f` y la
   señal detenida 19.
3. Envía `SIGCONT` (18) al grupo y espera con
   `wait4(..., WNOHANG|WCONTINUED)` el estado `0xffff`.
4. Lo vuelve a parar igual que en el paso 2 y lo mata con `SIGKILL` (9) al
   grupo; el estado final debe tener señal 9.

Marcadores contractuales: `job: ok` y `job: status=0` (este último lo imprime
el builtin de la shell). El smoke `../../qemu/job-smoke.py` los exige junto con el
prompt `kernel> ` siguiente y no necesita busybox. No usa PTY.

### `ptyjob`: job control de `bash -i`

`ptyjob` es el fixture de F2.1 para el job control real sobre un PTY. Repite la
apertura de `/dev/ptmx`, `TIOCSPTLCK`, `TIOCGPTN`, `/dev/pts/<N>`,
`setsid`/`TIOCSCTTY`/`dup2` de `pty`, pero lanza `bash -i` con
`PS1=job$ ` y desde el maestro valida:

1. Prompt `job$ ` y eco de un `echo` con comillas simples para no confundir el
   comando con su salida.
2. `trap 'echo ...' WINCH` y `TIOCSWINSZ` (40x120): debe aparecer la salida del
   trap.
3. `bash -c 'while :; do :; done'` en primer plano, byte `0x1a` (Ctrl-Z),
   `Stopped`; `jobs | grep Stopped`, `bg`, `jobs | grep Running`, `fg` y un
   segundo Ctrl-Z.
4. `bg`, `kill -9 %1; wait %1` y `exit`.

Marcadores contractuales: `ptyjob: ok` y `ptyjob: status=0`. El smoke
`../../qemu/ptyjob-smoke.py` los exige y hace preflight de `bin/ptyjob` y la
closure de bash. No envía Ctrl-C: ese camino lo cubre `signal-smoke.py`.
Limitación: el fixture vive en el mismo `PTY` y usa `TERM=dumb`, así que no
prueba colores ni readline completo.

### `pthread`: hilos glibc del Bloque 7

`pthread` es el fixture del Bloque 7 (hilos reales y futex compartido). Es el
único fixture en C: `linux/pthread.c` se compila con `gcc`/`cc -O2 -pthread` contra la
glibc del host (2.44, la misma que `cache/rootfs`) y queda enlazado
dinámicamente, con interpreter `/lib64/ld-linux-x86-64.so.2` y
`NEEDED libc.so.6` (glibc 2.34+ ya incluye pthread en libc; no se necesita
`libpthread.so.0`). `build.sh` lo empaqueta como `usr/bin/pthread` solo cuando
existen compilador y `cache/rootfs`; la shell lo lanza con `fork` +
`execve(59, "/usr/bin/pthread", ["pthread", NULL])`. Secuencia del fixture:

1. Crea dos hilos con `pthread_create`; cada uno ejecuta 10000 veces
   `pthread_mutex_lock`, incremento del contador y `pthread_mutex_unlock`.
2. Hace `pthread_join` de ambos y comprueba que el contador vale 20000; si no,
   imprime `pthread: fail counter` y sale con 1. En éxito imprime
   `pthread: join ok`.
3. Crea un tercer hilo que toma `cond_mutex` y espera con `pthread_cond_wait`
   mientras `cond_ready` sea 0. El principal toma el mismo mutex, pone
   `cond_ready = 1`, hace `pthread_cond_signal`, suelta el mutex y hace
   `pthread_join`; el hilo comprueba el predicado, marca `cond_done` y termina.
   Si el join o el predicado fallan, imprime `pthread: fail cond`; en éxito
   imprime `pthread: cond ok`.
4. Imprime `pthread: ok` y sale con 0. Cualquier fallo de creación, lock,
   unlock, signal o join imprime `pthread: fail <step>` y sale con 1.

Marcadores contractuales: `pthread: join ok`, `pthread: cond ok`,
`pthread: ok` y `pthread: status=0` (este último lo imprime el builtin de la
shell). El smoke `../../qemu/pthread-smoke.py` los exige junto con el prompt
`kernel> ` siguiente; además inspecciona el cpio y falla claro si faltan
`usr/bin/pthread`, `lib64/ld-linux-x86-64.so.2` o `usr/lib/libc.so.6`, o si el
guest reporta `pthread: fail <step>`. Para pasar, el kernel necesita
`CLONE_THREAD`/`CLONE_VM`, un futex compartido por address space,
`exit_group`, `set_tid_address`/`CLONE_CHILD_CLEARTID` y stacks de hilo en la
región alta. Si `build.sh` no encontró `gcc`/`cc` o
`cache/rootfs`, imprime `pthread: fixture omitido (sin gcc)` (o
`sin cache/rootfs`), no hay `usr/bin/pthread` en el cpio y la matriz omite el
paso con un aviso.

### `bb`: fixture busybox opcional

`build.sh` no descarga nada: si el usuario deja un busybox estático oficial en
`build/busybox` (ELF64 `ET_EXEC`, *statically linked*; por ejemplo
busybox 1.35.0, ~1.13 MB), lo copia a `build/initramfs-root/bin/busybox` con
modo 0755, crea los symlinks relativos de applets (`bin/ls -> busybox`,
`bin/cat -> busybox`, ..., `ln -sfn busybox bin/<applet>`) y verifica que el
cpio contiene `bin/busybox` y que `bsdcpio -itv` muestra cada applet como
`bin/<applet> -> busybox`. La lista `APPLETS` tiene 36 applets, incluidos los
de metadatos `chmod`, `chown`, `readlink`, `stat` y `touch`. Si el fichero no
existe, avisa y genera el initramfs sin busybox ni symlinks; no es un error.
El binario **no entra en git**: `build/` está ignorado.

El builtin `bb [args]` reutiliza el ciclo de `run`:

1. Toma el resto de la línea (lo que sigue a `bb`) y lo parte por espacios o
   tabs; no hay comillas. Acepta como máximo **8 argumentos**. Cada argumento
   se copia a un buffer local NUL-terminado de **64 bytes**; si ocupa 64 bytes
   o más, imprime `bb: argument too long\n` y no ejecuta nada. Un noveno
   argumento imprime `bb: too many arguments\n` y tampoco ejecuta. Sin
   argumentos, `argv` queda como `["busybox", NULL]`.
2. Construye `argv` en un array local `[u64; 10]`: `"busybox"`, los argumentos
   copiados y el NULL final. Después hace `fork` (57) y, en el hijo, `execve`
   (59) con la ruta `/bin/busybox` y `envp = NULL`.
3. El padre consulta `wait4(pid, &status, WNOHANG, 0)` y cede la CPU con
   `sched_yield` (24) mientras el hijo siga vivo; al cosecharlo imprime
   `bb: status=<code>\n` con `code = (status >> 8) & 0xff`.
4. Si `execve` falla (por ejemplo, el initramfs no incluye busybox), el hijo
   sigue ejecutando la shell e imprime `bb: exec error <errno>\n` antes de
   salir con 1.

Ejemplos con el fixture presente (la versión y la salida exactas dependen del
binario; el orden de `ls` puede variar):

```text
kernel> bb
BusyBox v1.35.0 (2022-01-17 19:57:02 CET) multi-call binary.
...
bb: status=0
kernel> bb echo hello
hello
bb: status=0
kernel> bb cat /hello.txt
hello from tmpfs
bb: status=0
kernel> bb ls /
hello.txt  motd  dev  etc  tmp
bb: status=0
```

Con el kernel actual `bb` sin argumentos imprime el banner `BusyBox v1.35.0` y
sale con estado 0; `bb echo hello`, `bb cat /hello.txt`, `bb ls /` y `bsh`
también salen con 0. Los applets y ash dependen de más syscalls: si alguna no
está implementada, el kernel escribe `kernel: enosys <nr>\n` una vez por número
en la consola serie y el programa puede fallar o no progresar. La secuencia
exacta de ENOSYS se lee del log de cada ejecución y no es contractual; el smoke
ash interactivo puede provocar `readlink` (89) al resolver el `PATH`, que ash
tolera. El stub UEFI lee el initramfs completo en un heap bump estático de
**16 MiB**, suficiente para el cpio con busybox (~1.2 MB) frente a los ~47 KB
del fixture base; el log ENOSYS es permanente y no altera el retorno `-ENOSYS`.

Los symlinks `bin/<applet> -> busybox` se resuelven en `execve`: una ruta
absoluta como `/bin/ls /` ejecuta el applet y busybox imprime
`dev etc hello.txt motd tmp`. El smoke ash interactivo comprueba además el
camino corto `ls /` dentro de `bb sh`, los pipes y las redirecciones; si una
ruta o syscall falta, el fallo se ve en el log serie y en el smoke, no se
oculta.

Los applets de metadatos `chmod`, `chown`, `readlink`, `stat` y `touch` son
los que usa `../../qemu/fsmeta-smoke.py` para F3.1-a; el smoke también ejecuta
`rm`, `mkdir`, `dd`, `ln` y `mv` con `bb <applet>` (no necesita `bb sh`).
`../../qemu/9p-smoke.py` usa `bb` (banner) y `bb stat -c %F` en la fase de lectura
y `bb sh` con los applets `echo`, `mkdir`, `ln`, `mv`, `chmod`, `touch`, `rm`,
`cat`, `ls`, `readlink` y `mknod` en la fase RW; el share se inspecciona en el
host al cerrar QEMU. `../../qemu/partition-smoke.py` usa `bb stat`, `mkdir`,
`mount`, `cat` y `umount` para los checks de `/dev/vda1` cuando busybox está en
el initramfs.
El kernel mantiene su propia lista de entradas ejecutables en `/bin` (fuera de
este repo), que incluye estos applets, para que `ash` las vea con `stat`; al
añadir un applet hay que sincronizar `APPLETS` en `build.sh` y esa lista del
kernel. F3.1-a cubre symlink, hard link, rename, chmod, chown, utimensat y
mkdir/rmdir sobre tmpfs;
F3.1-b añade `*at` con `dirfd` real (`fsat`), xattrs y `flock`
(`xattrflock`) y el copy-up de metadatos sobre overlay (`overlay`); F3.1-c
añade `mknod`/`mknodat` y FIFOs (`mknod`) y amplía el overlay con hard link,
rename de ficheros y xattrs. Todos ellos usan fixtures propios y no pasan por
busybox. Siguen fuera `O_RDWR` sobre FIFO, nodos de carácter/bloque/socket,
rename de directorios sobre overlay, un `dirfd` con la ruta ya borrada o
renombrada y `fcntl` locks.

`interactive-smoke.py` de `../../qemu/` ejecuta con `BUSYBOX=1`, después de `run`
y antes de `exit`, la secuencia `bb`, `bb echo hello`, `bb cat /hello.txt`,
`bb ls /` y `bsh`. Exige el banner `BusyBox v1.35.0`, `hello` y `bb: status=0`
para `echo`, y `hello from tmpfs` y `bb: status=0` para `cat`. Los marcadores de
`bb ls /` (`hello.txt` y `bb: status=0`) son diagnósticos: si faltan se reporta
el log serie pero no se aborta por ese motivo. Para `bsh` exige `hi` y
`bsh: status=0`; si ash necesita syscalls ausentes el fallo no se oculta, se
acumula y se reporta con el final del log serie. El smoke espera el prompt tras
cada comando, así que ejecuta todos los applets aunque uno anterior falle y
acumula los marcadores obligatorios para fallar al final. Si un applet cuelga y
no aparece `bb: status`/`bsh: status`, el test lo reporta al no llegar el
prompt. Por defecto la secuencia está desactivada.

### `bsh`: ash no interactiva

El parser de la shell no soporta comillas, así que `bsh` no acepta argumentos:
la línea de comandos de ash es fija. Repite el ciclo de `run`:

1. En el frame de `bsh` viven las cadenas estáticas NUL-terminadas
   `/bin/busybox\0`, `busybox\0`, `sh\0`, `-c\0` y `echo hi\0`, y un array
   local `[u64; 5]` con sus punteros y el NULL final. No hay allocador ni
   buffers temporales.
2. `fork` (57). En el hijo, `execve(59, "/bin/busybox", argv, NULL)` con
   `argv = ["busybox", "sh", "-c", "echo hi", NULL]`.
3. El padre consulta `wait4(pid, &status, WNOHANG, 0)` y cede la CPU con
   `sched_yield` (24) mientras el hijo siga vivo; al cosecharlo imprime
   `bsh: status=<code>\n` con `code = (status >> 8) & 0xff`.
4. Si `execve` falla, el hijo sigue ejecutando la shell e imprime
   `bsh: exec error <errno>\n` antes de salir con 1. Los fallos de `fork` o
   `wait4` se reportan como `bsh: fork error <errno>` y
   `bsh: wait error <errno>`.

Salida esperada con busybox presente y ash funcional (el orden de las líneas
del hijo y del padre puede variar):

```text
kernel> bsh
hi
bsh: status=0
kernel>
```

Los marcadores contractuales son `hi` (lo escribe ash al ejecutar `echo hi`) y
`bsh: status=0`. Ash es más exigente que los applets sueltos: si necesita
syscalls que el kernel todavía no implementa, el kernel escribe
`kernel: enosys <nr>\n` una vez por número en la consola serie y ash puede
imprimir un error y salir con un código distinto de 0, en cuyo caso sigue
apareciendo `bsh: status=<code>`; si se cuelga, no aparece ni el status ni el
prompt. En ambos casos el smoke lo reporta y conserva el log serie
(`SERIAL_LOG=<ruta>`) en lugar de ocultarlo.

### `bb sh`: ash interactivo

`bb sh` arranca la ash de busybox sobre la consola serie. El test de aceptación
es `../../qemu/ash-smoke.py`; con el kernel actual:

- El prompt `# ` aparece y los builtins funcionan (`echo hi`).
- `pwd` imprime `/`; `cd` y los builtins de ash no necesitan `execve`.
- `ls /`, `cat /hello.txt` y `ls -l /hello.txt` funcionan a través de los
  symlinks del initramfs; `ls -l` exige modo `-rw-r--r--` y tamaño 17.
- Los pipes (`echo pipe | cat`, `dd | cat`, `ls | head`) y las redirecciones
  (`> /tmp/redir`, `> /dev/null`) usan `pipe`/`pipe2`, `fork` y `dup2`.
- `mount -t proc proc /proc`, `ls /proc`, `cat /proc/version` (marcador
  `Kavrion version 0.1.0-kavrion (Kavrion) #1 Kavrion 0.1.0`) y `umount /proc`
  ejercitan el procfs estático.
- `exit` cierra ash y vuelve a `kernel> `, donde el padre imprime
  `bb: status=0`.

El smoke falla si ash imprime `can't access tty; job control turned off`: con
termios reales, `TIOCGPGRP`/`TIOCSPGRP` y grupos de proceso, ash pasa a ser el
grupo de primer plano y activa job control. Limitaciones: la entrega de
`SIGCHLD` es mínima y este smoke no ejerce `SIGTSTP`/`SIGCONT`; `job-smoke.py`
y `ptyjob-smoke.py` cubren la suspensión. procfs usa el backend del kernel y,
sin él, el fallback estático. El smoke `signal-smoke.py` amplía la cobertura
con `Ctrl-C` (byte 0x03) sobre ash.

### Sistema de archivos de prueba

El kernel monta un `tmpfs` en `/` con:

- `/hello.txt`, cuyo contenido es `hello from tmpfs\n`.
- `/motd`.
- Los directorios `/dev`, `/etc` y `/tmp`.

Ejemplo:

```text
kernel> ls /
hello.txt
motd
dev
etc
tmp
kernel> cat /hello.txt
hello from tmpfs
```

