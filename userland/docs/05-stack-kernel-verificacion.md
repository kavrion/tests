# userland — stack, kernel y verificación

[← Índice](../README.md) · [Anterior: red, PTY, pthread y busybox](04-red-pty-pthread-busybox.md)

Los fuentes de los fixtures (`linux/shell.rs`, `linux/echo.rs`, `linux/hello.rs`, `linux/pthread.c`,
etc.) viven en `linux/`; las salidas de `build/` se generan con
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`), ya que el script por defecto sale con rc=2.

## Stack inicial y `linux/echo.rs`

Cuando el kernel arranca un ELF (el `init` del initramfs o un `execve`), la
pila de usuario sigue el contrato SysV x86_64 que consume `linux/echo.rs`:

```text
rsp + 0        argc (u64)
rsp + 8        argv[0] ... argv[argc-1] (punteros u64)
...            NULL
...            envp[0] ... envp[n-1] (punteros u64)
...            NULL
...            pares auxv (u64, u64), al menos AT_NULL (0), 0
```

- `rsp` apunta a `argc`; el resto de campos son contiguos y alineados a 8.
- `argv[i]` apunta a una cadena NUL terminada dentro de la misma pila.
- `rsp` está alineado a 16 bytes al entrar en `_start`.
- `linux/echo.rs` no usa `envp` ni `auxv`, pero el kernel debe reservar espacio para
  ambos (aunque solo sea el par `AT_NULL, 0`) porque forman parte del formato.

`linux/echo.rs`:

- `_start` es naked (`#[unsafe(naked)]` + `naked_asm!`): cero en `rbp`,
  `argc` desde `[rsp]` a `rdi`, `argv = rsp + 8` a `rsi`, `and rsp, -16` y
  `call echo_main`; tras la llamada, `ud2`.
- `echo_main` imprime `argv[1..]` separados por un espacio y termina con
  `\n`; con `argc <= 1` imprime solo `\n`. Cada argumento se mide con un
  `strlen` acotado a 4096 bytes y se escribe con `write(1, buf, len)`
  (`rax = 1`). Si `write` falla (valor negativo o escritura corta), sale con
  `exit(1)`; si todo va bien, `exit(0)` (`rax = 60`).
- No usa allocador, `std` ni crates externos. El panic handler sale con 1.

Ejemplo de ejecución directa:

```text
/bin/echo hello from exec
hello from exec
```

## Qué ejecuta `linux/hello.rs`

1. `write(1, "hello from userland\n", 20)`.
2. Lee los primeros 4 bytes de `.bss`; si no son cero, escribe
   `userland: .bss not zero\n` por stderr (fd 2) y sale con 1.
3. Lee `.data` y comprueba que vale `0xC001D00D`; lo invierte, lo vuelve a
   escribir y lo relee; si algo falla, stderr + salida 1.
4. `exit(0)`.

El panic handler escribe `userland panic\n` por stderr y sale con 1 (nunca
debería alcanzarse en el camino feliz).

Salida esperada en el caso correcto:

```text
hello from userland
```

y código de salida `0`.

## Cómo lo consume el kernel

1. Localizar el initramfs `build/initramfs.cpio` (formato `newc`) y parsearlo.
   Contiene `init` (copia de `shell.elf`), el directorio `bin`, `bin/echo`
   (copia de `echo.elf`), `bin/spin` (copia de `spin.elf`), `bin/fpu` (copia
   de `fpu.elf`), `bin/sig` (copia de `sig.elf`), `bin/polltest` (copia de
   `polltest.elf`), `bin/highmem` (copia de `highmem.elf`), `bin/filemap`
   (copia de `filemap.elf`), `bin/fsat` (copia de `fsat.elf`),
   `bin/xattrflock` (copia de `xattrflock.elf`), `bin/job` (copia de
   `job.elf`), `bin/pty` (copia de `pty.elf`) y `bin/ptyjob` (copia de
   `ptyjob.elf`), más `bin/busybox`
   y los symlinks
   `bin/<applet> -> busybox` cuando el fixture opcional está presente; cuando
   existe `cache/rootfs`, añade `usr/bin/hello-dyn`, los `ld-linux` de `lib64/`
   y `lib/`, `usr/lib/libc.so.6`, la closure de bash/coreutils (`usr/bin/bash`,
   `ls`, `cat`, `grep`, `sort`, `wc`, `head`, `env`, `id`, `uname`, `echo`,
   `true`, `false`, `sleep`) y las bibliotecas `libreadline.so.8`,
   `libncursesw.so.6`, `libcap.so.2` y `libpcre2-8.so.0`, y, si están,
   `usr/lib/ld-linux-x86-64.so.2` y `usr/lib/libm.so.6` para el `CpioFs` de
   `/usr`, `/lib` y `/lib64`. Hay que respetar los subdirectorios y los
   `S_IFLNK` al extraer.
   El stub UEFI lee el archivo completo en un heap bump estático de 16 MiB
   antes de transferir el control al kernel.
2. Leer el ELF de `init` y validar `e_ident`, `ET_EXEC` y `EM_X86_64`.
3. Para cada `PT_LOAD`: mapear en `p_vaddr` con los permisos de `p_flags`,
   copiar `p_filesz` bytes desde `p_offset`, y zerar
   `p_memsz - p_filesz` (la cola `.bss`). En `hello.elf` el segmento RW está en
   `0x402000` con `p_filesz = 8` y `p_memsz = 0x1040`; `.bss` empieza en
   `0x403000`. En `fpu.elf` el segmento RW está en `0x402000` con
   `p_filesz = 0x20` y `p_memsz = 0x1080`; el buffer `OUT` ocupa 128 bytes en
   `.bss`, que empieza en `0x403000`. En `sig.elf` el segmento RW está en
   `0x402000` con `p_filesz = 8` y `p_memsz = 0x1008`; `HANDLED` ocupa 8 bytes
   en `.bss` en `0x403000`.
4. Preparar una pila de usuario escribible y alineada a 16 bytes con el stack
   inicial SysV (ver arriba): `argc`, `argv[]`, NULL, `envp[]`, NULL y `auxv`
   con al menos `AT_NULL, 0`. Es obligatoria para `linux/shell.rs` (`call`/`ret` y
   variables locales), para que `linux/echo.rs` lea sus argumentos y para que
   `spin.rs`, `fpu.rs`, `sig.rs`, `polltest.rs`, `highmem.rs`, `filemap.rs`,
   `fsat.rs`, `xattrflock.rs`, `mknod.rs`, `sandbox.rs`, `job.rs` y `ptyjob.rs` alineen y
   usen su propia
   pila.
5. Entrar en ring 3 en `e_entry` (`0x400000`).
6. Para `shell.elf` (init), habilitar la entrada `syscall`/`iretq` con ABI
   Linux x86_64 y despachar por `rax`: `0` read, `1` write, `3` close,
   `9` mmap, `10` mprotect, `11` munmap, `24` sched_yield, `39` getpid,
   `57` fork, `59` execve, `60` exit, `61` wait4, `217` getdents64 y
   `257` openat, con retorno en `rax` (`-errno` si falla). `fork` debe copiar el espacio de direcciones (o usar COW) y hacer
   que el hijo retorne al mismo RIP con `rax = 0`; `wait4` debe aceptar el
   puntero de status y devolver `0` con `WNOHANG` mientras el hijo siga vivo.
   Para job control, `wait4` debe reportar `WUNTRACED`/`WCONTINUED`,
   `kill` debe aceptar pid negativo (grupo) y `setpgid` (109) debe crear el
   grupo.
   Montar además un `tmpfs` en `/` con `/hello.txt` (contenido
   `hello from tmpfs\n`), `/motd` y los directorios `/dev`, `/etc` y `/tmp`.
   `/bin/polltest` usa `7` poll, `232` epoll_wait, `233` epoll_ctl, `291`
   epoll_create1 y `293` pipe2; el kernel debe bloquearlo en `Pending::Poll` y
   `Pending::Epoll` hasta que el hijo escriba en el pipe.
   `/bin/sig` usa además `13` rt_sigaction, `15` rt_sigreturn y `62` kill: el
   kernel debe entregar `SIGUSR1` al volver de `kill` ejecutando el handler y
   reanudar por el restorer (`rt_sigreturn`), y debe respetar `SIG_IGN` para
   `SIGTERM` sin terminar el proceso.
   `/bin/highmem` usa además `9` mmap, `10` mprotect y `11` munmap sobre la
   región alta `[0x0000_0010_0000_0000, +4 GiB)`: `mmap` anónimo debe
   colocar la reserva en esa ventana, `PROT_READ|PROT_WRITE|PROT_EXEC` sobre
   anónimo privado debe funcionar y `mprotect` RW->RWX->RX->RW debe cambiar
   permisos y PTEs de verdad, un page
   fault de ring 3 en una página no accesible debe terminar el proceso con
   `SIGSEGV` (no colgar el kernel) y `write` sobre una dirección alta sin
   mapear debe devolver `EFAULT` sin tocar memoria del kernel.
   `/bin/filemap` usa `257` openat, `3` close, `9` mmap con `fd`/`offset`,
   `10` mprotect, `11` munmap, `17` pread64, `26` msync y `1` write: el `mmap`
   file-backed de `/hello.txt` (tmpfs) debe exponer el page cache y `offset`
   no alineado debe devolver `EINVAL`; sobre tmpfs `MAP_SHARED|PROT_WRITE`
   debe devolver una dirección válida, compartir la página con un segundo
   mapping, escribir de vuelta con `msync` (flags válidos) y permitir
   `mprotect` RO->RW conservando la compartición; sobre el `CpioFs`
   `MAP_SHARED|PROT_WRITE` y `mprotect` a RW siguen devolviendo `EINVAL`, y
   `/usr/bin/hello-dyn` debe resolverse en el `CpioFs` montado en `/usr` con
   `PROT_READ|PROT_EXEC` (si aún no está montado, `openat` devuelve `ENOENT`
   y el fixture imprime `filemap: cpio skip`). Con `CpioFs`,
   `PageCacheRefs:` de `/proc/meminfo` debe subir con el pin, compartirse en
   `fork` y bajar con `munmap`.
   `/bin/job` usa `setpgid` (109), `kill` (62) con
   `SIGSTOP`/`SIGCONT`/`SIGKILL` y `wait4` con `WUNTRACED`/`WCONTINUED`;
   `/bin/ptyjob` añade `TIOCSWINSZ` y el job control de `bash -i` sobre el PTY.
   `/bin/pty` usa además `16` ioctl, `112` setsid, `33` dup2, `7` poll y `62`
   kill: `/dev/ptmx` debe devolver un maestro, `TIOCSPTLCK`/`TIOCGPTN`/
   `TIOCSCTTY` deben funcionar sobre él y el esclavo `/dev/pts/<N>` debe
    abrirse; el eco de línea y la salida de `bash -i` deben llegar al maestro
    para que `poll` despierte.
    `/bin/fsat` usa `257` openat, `258` mkdirat, `260` fchownat, `262`
    newfstatat, `263` unlinkat, `264` renameat, `265` linkat, `266` symlinkat,
    `267` readlinkat, `268` fchmodat y `280` utimensat con un `dirfd` real;
    un fd cerrado debe dar `EBADF`, un archivo como `dirfd` debe dar `ENOTDIR`
    y una ruta absoluta debe ignorar el `dirfd`. `/bin/xattrflock` usa `22`
    pipe, `32` dup, `57` fork, `61` wait4, `73` flock, `188`/`191`/`194`/`197`
    set/get/list/removexattr, sus variantes por fd `190`/`193`/`196`/`199`,
    `257` openat, `258` mkdirat y `263` unlinkat; `flock` debe compartir el
    lock por open-file-description (dup), devolver `EAGAIN` con `LOCK_NB` y
    despertar al hijo bloqueado en `LOCK_EX` cuando el padre libera el suyo.
    `/bin/mknod` usa `133` mknod, `259` mknodat, `257` openat, `258` mkdirat,
    `262` newfstatat y `263` unlinkat; debe crear FIFO y regulares, exponer los
    bits `S_IFIFO`/`S_IFREG` en `st_mode`, aceptar `O_NONBLOCK` en la FIFO y
    devolver EOF (0) al leer tras cerrar el último escritor.
    `/bin/net` usa `41` socket (`AF_INET`/`SOCK_DGRAM`), `49` bind, `51`
    getsockname, `44` sendto y `45` recvfrom; `recvfrom` duerme hasta que llega
    el datagrama y devuelve el origen. `/bin/tcp` usa `41` socket
    (`AF_INET`/`SOCK_STREAM`), `42` connect, `1` write, `0` read y `3` close;
    `connect` puede devolver `EAGAIN` y el fixture reintenta con `24`
    sched_yield; `read` bloquea y `write` envía como mucho un MSS. La pila debe
    estar publicada sobre virtio-net legacy con la configuración estática de
    QEMU user-mode (`10.0.2.15/24`, puerta de enlace `10.0.2.2`).
7. Implementar `execve` (`59`): leer la ruta NUL de `rdi` y el argv de `rsi`
   (envp en `rdx`, puede ser NULL), resolver los symlinks del initramfs
   (máximo 8 saltos, targets absolutos o relativos al directorio del link, con
   `..` acotado en `/`), cargar el ELF indicado (aquí `/bin/echo`,
   `/bin/spin`, `/bin/fpu`, `/bin/sig`, `/bin/polltest`, `/bin/highmem`,
    `/bin/filemap`, `/bin/fsat`, `/bin/xattrflock`, `/bin/mknod`, `/bin/net`,
    `/bin/tcp`, `/bin/job`, `/bin/pty`, `/bin/ptyjob` o `/bin/busybox`),
   construir
   un stack inicial nuevo con `argc`/`argv`/`envp` y `auxv`, y saltar a su
   `e_entry` (`0x400000`). Si la carga falla, devolver `-errno` sin modificar
   el proceso actual; si tiene éxito, no retorna. Para `envp = NULL`, el stack
   nuevo puede llevar solo el NULL de `envp` y `AT_NULL, 0`.
8. Para `hello.elf`, instalar una gate para el vector `0x80` y despachar
   `eax`:
   - `1`: copiar `edx` bytes desde `ecx` (memoria de usuario) al destino
     (consola o fd 1), devolver el número de bytes en `eax`.
   - `60`: terminar el proceso con estado `ebx`.
9. Resultado: `hello from userland` en stdout y salida 0 con `hello.elf`; la
   shell queda interactiva como `init`; `run` reemplaza al hijo por
   `/bin/echo`, que imprime `hello from exec`, y el padre reporta
   `run: status=0`. `spin` hace `fork` + `execve` de `/bin/spin`, cuyo bucle
   sin syscalls imprime `spin done` y sale con 0; el padre reporta
   `spin: parent alive` y `spin: status=0`. `fpu` hace `fork` + `execve` de
   `/bin/fpu`, que conserva XMM0..XMM7 a través de 1000 `sched_yield` y del
   spin preemptable, imprime `fpu ok` y sale con 0; el padre reporta
   `fpu: status=0`. Si el kernel no guarda el estado SSE por tarea, el hijo
   imprime `fpu mismatch` y sale con 1. `sig` hace `fork` + `execve` de
   `/bin/sig`, que instala el handler de `SIGUSR1`, valida la entrega y el
   `rt_sigreturn`, comprueba que `SIGTERM` con `SIG_IGN` no lo mata, imprime
   `sig handler ok` y `sig ignore ok`, y sale con 0; el padre reporta
   `sig: status=0`. Si la acción, la entrega o el retorno fallan, el hijo
   imprime `sig: fail` y sale con 1. `poll` y `highmem` hacen lo mismo con
   `/bin/polltest` y `/bin/highmem`: el primero se bloquea en `poll`/`epoll`
   hasta que un hijo escribe en el pipe; el segundo valida la región alta,
   imprime `highmem: ok` y sale con 0 (sus hijos internos que tocan páginas
   read-only o desmunmapadas mueren con `SIGSEGV` dentro del propio fixture,
   no en la shell). `filemap` hace lo mismo con `/bin/filemap`: valida el
   `mmap` file-backed de tmpfs (incluidos `MAP_SHARED|PROT_WRITE`, `msync` y
   `mprotect` RO->RW) y del `CpioFs`, imprime `filemap: shared rw ok`,
   `filemap: cpio ok` (o `filemap: cpio skip` si `/usr/bin/hello-dyn` aún no
   existe) y `filemap: ok`, y sale con 0; el padre reporta
   `filemap: status=0`. `pty` hace lo mismo con
   `/bin/pty`: abre el PTY, ejecuta `bash -i` sobre el esclavo, valida el eco y
   la salida `pty-ok`, imprime `pty: ok` y sale con 0; el padre reporta
   `pty: status=0`. Si falta `/dev/ptmx`, `/dev/pts/<N>` o un ioctl, el fixture
   imprime `pty: fail <step> <errno>`. `fsat` hace lo mismo con `/bin/fsat`:
   valida las syscalls `*at` con un `dirfd` real y las salidas `EBADF`/
   `ENOTDIR`, e imprime `fsat: ok`; el padre reporta `fsat: status=0`.
   `xattrflock` hace lo mismo con `/bin/xattrflock`: valida xattrs y `flock`,
   incluido el bloqueo real con `fork`+`pipe`, e imprime `xattrflock: ok`; el
   padre reporta `xattrflock: status=0`. `mknod` hace lo mismo con `/bin/mknod`:
   crea y comprueba FIFO y regulares, hace I/O no bloqueante, verifica el EOF y
   limpia, e imprime `mknod: ok`; el padre reporta `mknod: status=0`. `net` y
   `tcp` hacen lo mismo con `/bin/net` y `/bin/tcp`: UDP y TCP cliente contra
   `10.0.2.2` sobre virtio-net legacy, con `net: status=0` y `tcp: status=0` en
   el padre.
   `bb [args]` hace lo mismo con
   `/bin/busybox` y propaga los
   argumentos; con el fixture presente, `bb` sin argumentos imprime el banner
   `BusyBox v1.35.0` y sale con 0. `bsh` ejecuta la misma ruta con el argv fijo
   `["busybox", "sh", "-c", "echo hi", NULL]`, que imprime `hi` y sale con 0 si
   ash dispone de las syscalls que necesita. Los applets y ash pueden necesitar
   syscalls todavía no implementadas: el log `kernel: enosys <nr>` (una vez por
   número) indica cuáles faltan y el applet puede fallar o no progresar.

El shell no consume `argc`/`argv`, pero el kernel debe construir el mismo stack
inicial estándar para `init` y para `execve`; `linux/echo.rs` sí lee `argc`/`argv`.
Los fixtures Rust no usan TLS, constructores ni enlazador dinámico; `linux/pthread.c`
sí usa la glibc dinámica, TLS y el arranque de pthread del Bloque 7.
`linux/hello.rs`
solo necesita un cargador ELF que respete los flags de los segmentos, una pila
válida y la gate de `int 0x80`; `linux/shell.rs` necesita además la entrada `syscall`,
stdin (fd 0) para leer líneas y `execve`; `linux/echo.rs` necesita la entrada
`syscall`, el stack inicial y `write`/`exit`; `spin.rs` solo necesita una pila
válida y `write`/`exit`, sin `argc`/`argv`. `fpu.rs` necesita además SSE2
disponible en ring 3 (`CR4.OSFXSR`) y que el kernel guarde/restaure el estado
XMM por tarea. `filemap.rs` necesita `openat`, `close`, `mmap` file-backed con
`fd`/`offset`, `mprotect`, `munmap`, `pread64`, `msync` y `write`, y que el
initramfs se pueda montar como `CpioFs` en `/usr` para el tramo `cpio`. `fsat.rs` necesita las syscalls `*at`
con resolución relativa a un `dirfd` real, incluidos `EBADF` y `ENOTDIR`;
`xattrflock.rs` necesita xattrs (`setxattr`/`getxattr`/`listxattr`/
`removexattr` y variantes por fd), `flock` con propietario por
open-file-description y el despertar de un `LOCK_EX` bloqueante.

## Verificación manual

```bash
file build/hello.elf build/shell.elf build/echo.elf build/spin.elf build/fpu.elf build/sig.elf build/polltest.elf build/highmem.elf build/filemap.elf build/fsat.elf build/xattrflock.elf build/mknod.elf build/net.elf build/tcp.elf build/tcp-server.elf build/pty.elf build/pthread.elf
readelf -h build/hello.elf
readelf -h build/echo.elf
readelf -h build/spin.elf
readelf -h build/fpu.elf
readelf -h build/sig.elf
readelf -h build/polltest.elf
readelf -h build/highmem.elf
readelf -h build/filemap.elf
readelf -h build/fsat.elf
readelf -h build/xattrflock.elf
readelf -h build/mknod.elf
readelf -h build/net.elf
readelf -h build/tcp.elf
readelf -h build/pty.elf
readelf -l build/hello.elf
readelf -l build/echo.elf
readelf -l build/spin.elf
readelf -l build/fpu.elf
readelf -l build/sig.elf
readelf -l build/polltest.elf
readelf -l build/highmem.elf
readelf -l build/filemap.elf
readelf -l build/fsat.elf
readelf -l build/xattrflock.elf
readelf -l build/mknod.elf
readelf -l build/net.elf
readelf -l build/tcp.elf
readelf -l build/pty.elf
readelf -h build/pthread.elf
readelf -l build/pthread.elf     # interpreter /lib64/ld-linux-x86-64.so.2
readelf -d build/pthread.elf     # NEEDED libc.so.6
objdump -d build/spin.elf
objdump -d build/fpu.elf
objdump -d build/sig.elf
objdump -d build/net.elf
objdump -d build/tcp.elf
bsdcpio -it < build/initramfs.cpio     # init, bin, bin/echo, bin/spin, bin/fpu, bin/sig, bin/polltest, bin/highmem, bin/filemap, bin/fsat, bin/xattrflock, bin/mknod, bin/net, bin/tcp, bin/tcp-server, bin/pty, bin/busybox, usr/bin/{pthread,hello-dyn,bash,ls,...} y usr/lib/*.so* de cache/rootfs
bsdcpio -itv < build/initramfs.cpio    # y bin/ls -> busybox, bin/sh -> busybox, ...
```

Comprobaciones útiles:

- `readelf -h` → `Entry point address: 0x400000` en `hello.elf`,
  `shell.elf`, `echo.elf`, `spin.elf`, `fpu.elf`, `sig.elf`,
  `polltest.elf`, `highmem.elf`, `filemap.elf`, `fsat.elf`,
  `xattrflock.elf`, `mknod.elf`, `net.elf`, `tcp.elf`, `tcp-server.elf` y `pty.elf`.
- `readelf -l build/hello.elf` → dos `LOAD`: R E en `0x400000`, RW en
  `0x402000` con `MemSiz > FileSiz`.
- `readelf -SW build/hello.elf` → `.bss` es `NOBITS`.
- `readelf -l build/echo.elf` → `LOAD` R E en `0x400000` y `LOAD` RW
  (solo `.data`; `linux/echo.rs` no tiene `.bss`).
- `readelf -l build/spin.elf` → un único `LOAD` R E en `0x400000`; no hay
  segmento RW.
- `readelf -l build/fpu.elf` → `LOAD` R E en `0x400000` y `LOAD` RW en
  `0x402000` con `MemSiz > FileSiz`; `readelf -SW build/fpu.elf` muestra
  `.bss` `NOBITS` de 128 bytes en `0x403000` (buffer `OUT`).
- `readelf -l build/sig.elf` → `LOAD` R E en `0x400000` y `LOAD` RW en
  `0x402000` con `MemSiz > FileSiz`; `readelf -SW build/sig.elf` muestra
  `.bss` `NOBITS` de 8 bytes en `0x403000` (`HANDLED`).
- `readelf -r` → sin relocations.
- `objdump -d build/spin.elf` → un solo `syscall` en todo el binario, dentro
  del wrapper compartido por `write`/`exit`; el bucle de `spin_main` no
  contiene `syscall` ni llamadas al kernel (solo `black_box`, comparación,
  incremento y salto).
- `objdump -d build/fpu.elf` → ocho `movdqu` de carga desde `.rodata` a
  XMM0..XMM7, el bucle de 1000 `sched_yield` (`mov $0x18,%eax`, `syscall`,
  `dec %r8`, `jne`) y el spin `dec %r9` / `jne` sin ninguna `syscall` dentro,
  ocho `movdqu` de descarga a `OUT` (`0x403000`), `call` a `verify_main` y
  `ud2`. Solo hay dos instrucciones `syscall` en todo el binario: la del bucle
  de yields y la del wrapper compartido por `write`/`exit`. No aparece AVX
  (`vmovdqu`, `ymm`).
- `objdump -d build/echo.elf` → `_start` naked (`xor %ebp,%ebp`,
  `mov (%rsp),%rdi`, `lea 0x8(%rsp),%rsi`, `and $...f0,%rsp`, `call`,
  `ud2`) y la instrucción `syscall` en el wrapper de `write`/`exit`.
- `objdump -d build/hello.elf` → `int $0x80` en los wrappers (`eax = 1` y
  `eax = 0x3c`).
- `objdump -d build/shell.elf` → instrucción `syscall` en el wrapper
  (`rax = 0`, `1`, `3`, `24`, `39`, `57`, `59`, `60`, `61`, `217` y `257` en
  los puntos de llamada). La llamada a `execve` carga `0x3b` (59) en `edi`
  antes de entrar al wrapper. En la llamada a `wait4` se ve el cuarto
  argumento cargado en `r10`.
- `objdump -d build/sig.elf` → `_start` naked en `0x400000` (`xor %ebp,%ebp`,
  `and $...f0,%rsp`, `call`, `ud2`); el stub `restorer` en `0x400010` es
  exactamente `mov $0xf,%eax` (15), `syscall`, `ud2`. Los puntos de llamada
  cargan `0xd`/`0xa` (`rt_sigaction` de `SIGUSR1`), `0x3e`/`0xf` (`kill` de
  `SIGTERM`) y `0x27` (`getpid`) antes de los wrappers; el wrapper de cuatro
  argumentos mueve el cuarto a `r10` (`sigsetsize = 8`). El handler guarda el
  argumento (10) en `HANDLED` (`0x403000`), el cuerpo compara con `0xa` y el
  handler devuelve con `ret`.
- `objdump -d build/filemap.elf` → `_start` naked en `0x400000` y wrappers
  `syscall`; los puntos de llamada cargan `0x9` (mmap), `0xb` (munmap), `0x3`
  (close) y `0x101` (openat) en `eax`/`rax`; el `mmap` de seis argumentos pasa
  `fd` y `offset` en `r8`/`r9`.
- `objdump -d build/pty.elf` → `_start` naked en `0x400000` y wrappers
  `syscall`; los puntos de llamada cargan `0x10` (ioctl), `0x70` (setsid),
  `0x21` (dup2), `0x7` (poll), `0x3e` (kill) y `0x101` (openat).
- `objdump -d build/fsat.elf` → wrappers `syscall`; los puntos de llamada
  cargan `0x101` (openat), `0x102` (mkdirat), `0x104` (fchownat), `0x106`
  (newfstatat), `0x107` (unlinkat), `0x108` (renameat), `0x109` (linkat),
  `0x10a` (symlinkat), `0x10b` (readlinkat), `0x10c` (fchmodat) y `0x118`
  (utimensat). `objdump -d build/xattrflock.elf` muestra `0x49` (flock),
  `0xbc`/`0xbf`/`0xc2`/`0xc5` (set/get/list/removexattr por ruta) y
  `0xbe`/`0xc1`/`0xc4`/`0xc7` (variantes por fd), además de `0x101`.
  `objdump -d build/mknod.elf` muestra `0x85` (mknod), `0x103` (mknodat),
  `0x101` (openat), `0x102` (mkdirat), `0x106` (newfstatat) y `0x107`
  (unlinkat). `objdump -d build/net.elf` muestra `0x29` (socket), `0x31`
  (bind), `0x33` (getsockname), `0x2c` (sendto) y `0x2d` (recvfrom);
  `objdump -d build/tcp.elf` muestra `0x29` (socket), `0x2a` (connect), `0x18`
  (sched_yield), `0x1` (write) y `0x0` (read).
- `readelf -h build/pthread.elf` → `Type: DYN` (PIE) o `EXEC`, x86-64;
  `readelf -l` muestra `Requesting program interpreter:
  /lib64/ld-linux-x86-64.so.2` y `readelf -d` muestra `NEEDED libc.so.6`.
- `bsdcpio -it < build/initramfs.cpio` → además de los fixtures estáticos,
  `bin/filemap`, `bin/fsat`, `bin/xattrflock`, `bin/mknod`, `bin/net`, `bin/tcp`, `bin/tcp-server`
  y `bin/pty`; cuando
  existe
  `cache/rootfs`, `usr/bin/hello-dyn`,
  `usr/lib/libc.so.6`, `lib64/ld-linux-x86-64.so.2` y
  `lib/ld-linux-x86-64.so.2` (más `usr/lib/libm.so.6` y
  `usr/lib/ld-linux-x86-64.so.2` si están), la closure de bash/coreutils
  (`usr/bin/bash`, `ls`, `cat`, `grep`, ...) y sus bibliotecas
  (`libreadline.so.8`, `libncursesw.so.6`, `libcap.so.2`,
  `libpcre2-8.so.0`).

## Limpieza

```bash
rm -rf build
```

## Aviso

Fixture de pruebas L0. No es un producto, no tiene ABI estable, no está
endurecido y no pretende ser una base para aplicaciones. Su único objetivo es
ejercitar carga de ELF, segmentos RW/R-X, `.bss`, pila de usuario, el stack
inicial SysV, `execve`, la conservación del estado SSE por tarea, las señales
POSIX básicas (`rt_sigaction`/`rt_sigreturn`/`kill`, handler y `SIG_IGN`), la
región alta de usuario (`mmap`/`mprotect`/`munmap`, W+X anónimo privado, `EFAULT` y `SIGSEGV`),
el `mmap` file-backed de tmpfs y del `CpioFs` del initramfs, las syscalls `*at`
con `dirfd` real, xattrs y `flock`, `mknod`/`mknodat` con FIFOs y nodos
regulares, UDP y TCP cliente sobre virtio-net, el PTY maestro/esclavo con
`bash -i` (`/dev/ptmx`, `TIOCSPTLCK`/`TIOCGPTN`/`TIOCSCTTY`, `/dev/pts/<N>`),
pthreads glibc (`pthread_create`/`join`, mutex y condición) y las entradas
`syscall`
(init/echo/spin/fpu/sig/polltest/highmem/filemap/fsat/xattrflock/mknod/net/tcp/tcp-server/pty/pthread)
e `int 0x80` (hello) del kernel.
