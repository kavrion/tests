# userland — contenido, build y ELF

[← Índice](../README.md) · [Siguiente: ABI de syscalls →](02-abi-syscalls.md)

Programas de usuario x86_64, estáticos y sin libc, pensados como **prueba de
humo** del cargador ELF y de las entradas de syscalls del kernel. Los fuentes
de los fixtures Linux viven en `linux/` (`*.rs`, `pthread.c`, `gpg-smoke.sh`,
`tls-smoke.sh` y `xpm-*.sh`); en la raíz de `userland/` quedan `user.ld`,
`user-compositor.ld`, `build.sh`, esta documentación y enlaces simbólicos de
los scripts a `linux/`. `linux/hello.rs`
escribe `hello from userland\n` por stdout, valida que `.data`/`.bss` se
cargaron bien y usa `int 0x80` (ABI i386) como fixture de compatibilidad.
`shell.rs` es el `init` interactivo del initramfs y usa la instrucción nativa
`syscall` con ABI Linux x86_64. `echo.rs` es el programa `/bin/echo`: lee
`argc`/`argv` del stack inicial estándar SysV y sirve para probar `execve`
desde el builtin `run` de la shell. `spin.rs` es `/bin/spin`: un bucle puro de
usuario sin syscalls que sirve para validar la preempción por timer desde el
builtin `spin`. `fpu.rs` es `/bin/fpu`: carga ocho patrones SSE2 en
XMM0..XMM7 con `movdqu`, los mantiene vivos durante 1000 `sched_yield` y un
spin largo sin syscalls, y comprueba que el kernel los guardó y restauró por
tarea (FXSAVE/FXRSTOR) antes de escribir `fpu ok`. `sig.rs` es `/bin/sig`:
instala un handler de `SIGUSR1` con `rt_sigaction`, comprueba la entrega y el
`rt_sigreturn` del restorer, y verifica que `SIGTERM` con `SIG_IGN` no mata al
proceso. `polltest.rs` es `/bin/polltest`: crea un pipe, se bloquea en
`poll(read_fd, POLLIN, -1)` hasta que un hijo escribe `poll ok\n`, verifica el
payload y repite el intercambio con `epoll_create1`/`epoll_ctl(ADD)`/
`epoll_wait(-1)` y `epoll ok\n`. `highmem.rs` es `/bin/highmem`: valida la
región alta de usuario (base `0x0000_0010_0000_0000`, 4 GiB) con `mmap`
anónimo, `mprotect`/`munmap`, W+X anónimo privado con transiciones
`mprotect`, `EFAULT` en `write` y
`SIGSEGV` en hijos que tocan páginas read-only o desmunmapadas, y escribe
`highmem: ok\n`. `filemap.rs` es `/bin/filemap`: mapea `/hello.txt` (tmpfs) en
solo lectura, prueba `EINVAL` con `offset` no alineado, valida
`MAP_SHARED|PROT_WRITE` sobre el tmpfs `shared_writable` (segundo mapping,
writeback con `msync` y `mprotect` RO->RW), exige `EINVAL` para
`MAP_SHARED|PROT_WRITE` y `mprotect` RO->RW sobre el `CpioFs`, mapea
`/usr/bin/hello-dyn` desde el `CpioFs` del initramfs para comprobar el magic
ELF (`filemap: cpio ok`, o `filemap: cpio skip` si aún no está montado) y,
cuando hay `CpioFs`, valida los pins compartidos de page cache con
`PageCacheRefs:` de `/proc/meminfo` (`filemap: share ok`). `drm.rs` es
`/bin/drm` (F4.1): abre
`/dev/dri/card0`, ejecuta VERSION/GET_CAP/GETRESOURCES/GETCONNECTOR, crea un
dumb buffer 256x128 `XRGB8888`, lo mapea `MAP_SHARED` con `PROT_READ|PROT_WRITE`,
lo rellena con un patrón, añade `ADDFB2`, hace `SETCRTC`/`PAGE_FLIP` síncrono,
deshabilita el CRTC, hace `RMFB`, `munmap` y `DESTROY_DUMB`, y escribe
`drm: version ok`, `drm: dumb ok`, `drm: map ok`, `drm: flip ok` y `drm: ok`.
`input.rs` es `/bin/input` (F4.2b): abre `/dev/input/event0`, valida
`EVIOCGVERSION`, `EVIOCGID`, `EVIOCGNAME(256)`, `EVIOCGBIT(0,4)` y
`EVIOCGBIT(EV_KEY,96)`, se bloquea en `poll(POLLIN)` y espera un
`EV_KEY`/`KEY_A`/press inyectado por el monitor de QEMU; escribe
`input: name=...`, `input: bits ok`, `input: key ok` e `input: ok`.
`linux/compositor.rs` es `/bin/compositor` (F4.3): enlaza el rlib real de
`kernel-gfx` para `x86_64-unknown-none`, compone una escena determinista
(terminal, editor y monitor) en una superficie de 640x400, la copia a un dumb
buffer `XRGB8888` con `pitch / 4`, la presenta con
`ADDFB2`/`SETCRTC`/`PAGE_FLIP` y relee píxeles del mapping para comprobar
bordes, títulos y texto. Marcadores: `compositor: drm ok`, `render ok`,
`flip ok` y `ok`; un fallo imprime `compositor: fail step=<n>`. El fixture
define su propia uAPI DRM Linux local (constantes y structs `DRM_IOCTL_*`/
`drm_*` del contrato uAPI) sin importar el antiguo `kernel_gfx::drm::*`, y
compila en el build Linux explícito.
`fsat.rs` es `/bin/fsat`: abre `/tmp` con
`openat(AT_FDCWD, O_RDONLY|O_DIRECTORY)` y usa ese descriptor en
`newfstatat`, `mkdirat`, `symlinkat`, `readlinkat`, `linkat`, `renameat`,
`fchmodat`, `fchownat`, `utimensat` y `unlinkat`; comprueba `EBADF`, `ENOTDIR`
y que una ruta absoluta funciona con un `dirfd` inválido. `xattrflock.rs` es
`/bin/xattrflock`: ejercita xattrs por fd y por ruta (`XATTR_CREATE`/
`XATTR_REPLACE`, `ENODATA`) y `flock` (`SH`/`EX`/`NB`/`UN`), incluido el
bloqueo real entre padre e hijo a través de un pipe. `mknod.rs` es
`/bin/mknod`: crea con `mknodat` una FIFO y ficheros regulares (y otro regular
con `mknod` absoluto), comprueba los tipos con `newfstatat`, hace I/O no
bloqueante sobre la FIFO, verifica el EOF al cerrar el último escritor y
limpia con `unlinkat`. `net.rs` es `/bin/net`: crea un socket UDP, hace `bind`
a un puerto efímero, envía `ping` con `sendto` a `10.0.2.2:45678` y espera
`pong` con `recvfrom` bloqueante. `tcp.rs` es `/bin/tcp`: crea un socket TCP,
conecta a `10.0.2.2:45679` con reintento `EAGAIN`, escribe `ping` y lee `pong`
con `read` bloqueante. `tcp-server.rs` es `/bin/tcp-server`: escucha en
`0.0.0.0:45679` con `bind`/`listen`, bloquea en `accept`, lee una línea de
petición, responde `tcp-server: hello` y cierra. `job.rs` es `/bin/job`:
para y reanuda un hijo con
`SIGSTOP`/`SIGCONT` y comprueba `WUNTRACED`, `WCONTINUED` y la muerte por
`SIGKILL` al grupo. `pty.rs` es `/bin/pty`: abre
`/dev/ptmx`, desbloquea el esclavo con `TIOCSPTLCK`, obtiene `N` con
`TIOCGPTN`, abre `/dev/pts/<N>`, y en el hijo hace `setsid`/`TIOCSCTTY`/
`dup2` y ejecuta `bash -i` con `TERM=dumb`; el padre escribe
`echo pty-ok`, lee el maestro con `poll` y cosecha al hijo. `ptyjob.rs` es
`/bin/ptyjob`: reutiliza el PTY, lanza `bash -i` con `PS1=job$ ` y valida
`SIGWINCH` con `trap` y `TIOCSWINSZ`, Ctrl-Z, `jobs`, `bg`, `fg`,
`kill -9 %1` y `exit`; es el fixture de job control de F2.1. El builtin `dyn`
ejecuta
`/usr/bin/hello-dyn` (`ET_DYN` con `PT_INTERP` a `/lib64/ld-linux-x86-64.so.2`)
para el test del Bloque 3; no hay binario `/bin/dyn`, el builtin vive en la
shell. El builtin `bash` ejecuta `/usr/bin/bash -c "echo bash-ok; echo pipe-ok
| cat; ls /usr | head -n 1"` para el test del Bloque 4 (bash y coreutils
dinámicos, con pipe y `fork`/`exec`/`wait` internos de bash), con argv fijo
porque el parser no admite comillas. `pthread.c` es el fixture C del Bloque 7:
con glibc y `-pthread`, crea dos hilos que incrementan un contador con mutex
10000 veces cada uno, hace `join` y comprueba 20000, y valida una variable de
condición con `signal`/`wait`; imprime `pthread: join ok`, `pthread: cond ok` y
`pthread: ok`, o `pthread: fail <step>`. Es el único fixture con libc y
compilador C; `build.sh` lo compila y empaqueta como `usr/bin/pthread` solo si
existen `gcc`/`cc` y `cache/rootfs`. El initramfs se empaqueta como
`newc` con `init` (copia de `shell.elf`), `bin/echo` (copia de `echo.elf`),
`bin/spin` (copia de `spin.elf`), `bin/fpu` (copia de `fpu.elf`), `bin/sig`
(copia de `sig.elf`), `bin/polltest` (copia de `polltest.elf`),
`bin/highmem` (copia de `highmem.elf`), `bin/filemap` (copia de
`filemap.elf`), `bin/fsat` (copia de `fsat.elf`), `bin/xattrflock` (copia de
`xattrflock.elf`), `bin/mknod` (copia de `mknod.elf`), `bin/net` (copia de
`net.elf`), `bin/tcp` (copia de `tcp.elf`), `bin/tcp-server` (copia de
`tcp-server.elf`), `bin/job` (copia de
`job.elf`), `bin/pty` (copia de `pty.elf`) y `bin/ptyjob` (copia de
`ptyjob.elf`), e incluye el directorio
`bin`; cuando hay `gcc`/`cc` y `cache/rootfs`, añade `usr/bin/pthread` (copia
de `build/pthread.elf`). Si existe
`cache/rootfs` en el workspace, se añade además la closure dinámica mínima
(`usr/bin/hello-dyn`, `lib64/ld-linux-x86-64.so.2`,
`lib/ld-linux-x86-64.so.2`, `usr/lib/libc.so.6` y, si están,
`usr/lib/ld-linux-x86-64.so.2` y `usr/lib/libm.so.6`) y la closure de
bash/coreutils del Bloque 4 (`usr/bin/bash`, `ls`, `cat`, `grep`, `sort`,
`wc`, `head`, `env`, `id`, `uname`, `echo`, `pwd`, `true`, `false`, `sleep` y
`usr/lib/libreadline.so.8`, `libncursesw.so.6`, `libcap.so.2`,
`libpcre2-8.so.0`, solo los que existan). Si existe
`build/busybox`, un
busybox estático oficial, se añade además `bin/busybox`, los builtins `bb`
(argumentos libres) y `bsh` (ash no interactiva con argv fijo) de la shell
permiten ejecutarlo, y se crean symlinks relativos de applets
(`bin/ls -> busybox`, `bin/cat -> busybox`, ...) para que ash interactivo
encuentre los comandos en el `PATH` (fixture opcional, fuera de git). Entre
ellos están los de metadatos `chmod`, `chown`, `readlink`, `stat` y `touch`,
que usa `../../qemu/fsmeta-smoke.py` (F3.1-a) a través de `bb`. El kernel
resuelve esos symlinks dentro del initramfs durante `execve`. El kernel monta
además un `tmpfs` en `/` con `/hello.txt` (contenido `hello from tmpfs\n`),
`/motd` y los directorios `/dev`, `/etc` y `/tmp`, para que la shell pueda
recorrerlos con `ls` y leerlos con `cat`. Si existe `cache/xpm/xpm-local`,
`build.sh` copia el binario `xpm`, sus bibliotecas y el paquete `.xp` a
`usr/opt/xpm`, junto con el script versionado `xpm-local.sh`; sin esa cache el
cpio sigue siendo válido y la matriz omite los smokes `xpm` y `xpm-net`.
`xpm-net.sh` también se versiona, pero no forma parte del cpio generado:
`qemu/xpm-net-smoke.py` lo inyecta en una copia temporal del initramfs para
probar la sincronización, búsqueda e instalación HTTP de `xpm` (F3.2-a/b).
`xpm-aur.sh` sigue el mismo patrón: `qemu/xpm-aur-smoke.py` lo inyecta junto
con el binario externo `cache/xpm/xpm-aur/bin/xpm-aur` y sus bibliotecas para
comprobar `--version`/`--help` del PIE dinámico; no lo empaqueta `build.sh`.
`gpg-smoke.sh` y `tls-smoke.sh` siguen el mismo patrón: `qemu/gpg-smoke.py` y
`qemu/tls-smoke.py` los inyectan en una ESP temporal junto con el binario
`gpg`/cliente TLS, sus bibliotecas y los fixtures (anillo GPG o CA y
certificados), sin tocar el initramfs versionado ni `build.sh`.

> **Esto es un fixture de pruebas, no un producto.** Los fixtures Rust no usan
> `std`, libc, TLS, constructores ni enlazador dinámico; `compositor.rs` es la
> excepción deliberada en asignación (bump allocator `no_std` de 16 MiB) y
> `pthread.c` la excepción deliberada en C + glibc dinámica para el Bloque 7.
> No hay ABI estable. Puede cambiar o desaparecer cuando el kernel avance de
> nivel.

## Contenido

Los nombres de la tabla son relativos a `linux/` para los fixtures y scripts
fuente; `user.ld`, `user-compositor.ld`, `build.sh`, `build/` y la
documentación están en la raíz de `userland/`. Los scripts de la raíz son
enlaces simbólicos a los de `linux/`.

| Archivo | Descripción |
|---|---|
| `hello.rs` | Fixture de compatibilidad: `#![no_std]`, `#![no_main]`, `_start`, panic handler, wrappers `int 0x80`. |
| `shell.rs` | Shell interactiva instalada como `init`: wrappers `syscall` (ABI Linux x86_64), builtins de consola, de archivos (`ls`, `cat`), de procesos (`fork`, `run`, `spin`, `fpu`, `sig`, `poll`, `highmem`, `filemap`, `fsat`, `xattrflock`, `mknod`, `sandbox`, `net`, `tcp`, `tcp-server`, `drm`, `compositor`, `input`, `job`, `dyn`, `bash`, `pty`, `ptyjob`, `pthread`) y de busybox (`bb [args]`, `bsh`). Los builtins `fsat`, `xattrflock`, `mknod`, `sandbox`, `net`, `tcp`, `tcp-server`, `drm`, `compositor` e `input` usan el helper `run_fixture_builtin`. |
| `echo.rs` | Programa `/bin/echo`: `_start` naked, stack inicial SysV, `strlen` acotado y `write`/`exit` por `syscall`. |
| `spin.rs` | Programa `/bin/spin`: `_start` naked, bucle de usuario con `core::hint::black_box` sin syscalls y `write`/`exit` al terminar. |
| `fpu.rs` | Programa `/bin/fpu`: `_start` naked con `movdqu` SSE2, 1000 `sched_yield`, spin sin syscalls, verificación de XMM0..XMM7 y `write`/`exit`. |
| `sig.rs` | Programa `/bin/sig`: `rt_sigaction` de `SIGUSR1` con handler + restorer naked (`rt_sigreturn`), comprobación de la entrega y `SIGTERM` ignorado con `SIG_IGN`. |
| `polltest.rs` | Programa `/bin/polltest`: `poll` y `epoll_wait` bloqueantes sobre pipes, hijo con spin de ~100M iteraciones, verificación de `pollfd.revents` y `epoll_event.data`, y marcadores `poll ok`/`epoll ok`. |
| `highmem.rs` | Programa `/bin/highmem`: `mmap` anónimo en la región alta (base de 64 GiB, 4 GiB), patrón por página, W+X anónimo privado y `mprotect` RW->RWX->RX->RW, `munmap`, hijos que mueren con `SIGSEGV` y `EFAULT` en `write`, con marcador `highmem: ok`. |
| `filemap.rs` | Programa `/bin/filemap`: `mmap` file-backed de `/hello.txt` (tmpfs, con `MAP_SHARED\|PROT_WRITE`, `msync` y `mprotect` RO->RW) y `/usr/bin/hello-dyn` (`CpioFs`), `EINVAL` para `offset` no alineado y `MAP_SHARED\|PROT_WRITE`/`mprotect` sobre inodos sin `shared_writable`, magic ELF, pins compartidos con `/proc/meminfo` y marcadores `filemap: shared rw ok`/`cpio ok`/`share ok`/`cpio skip`/`ok`/`fail`. |
| `fsat.rs` | Programa `/bin/fsat`: `openat` con `O_DIRECTORY` sobre `/tmp`, `newfstatat`, `mkdirat`, `symlinkat`, `readlinkat`, `linkat`, `renameat`, `fchmodat`, `fchownat`, `utimensat` y `unlinkat` relativos al `dirfd`; `EBADF`, `ENOTDIR` y ruta absoluta con fd inválido; marcadores `fsat: ok`/`fail`. |
| `xattrflock.rs` | Programa `/bin/xattrflock`: `fsetxattr`/`fgetxattr`/`flistxattr`/`fremovexattr` y variantes por ruta, `XATTR_CREATE`/`XATTR_REPLACE`, `ENODATA`; `flock` `SH`/`EX`/`NB`/`UN`, `dup` comparte OFD y bloqueo real con `fork`+`pipe`; marcadores `xattrflock: ok`/`fail`. |
| `mknod.rs` | Programa `/bin/mknod`: `mknodat` de FIFO (`S_IFIFO`) y regular (`S_IFREG`), `mknod` absoluto, tipos con `newfstatat`, I/O no bloqueante sobre la FIFO, EOF al cerrar el último escritor y limpieza con `unlinkat`/`AT_REMOVEDIR`; marcadores `mknod: ok`/`fail`. |
| `sandbox.rs` | Programa `/bin/sandbox`: namespace de montaje (`unshare`, tmpfs, `open_tree`/`move_mount`/`mount_setattr`), DAC/sticky/`CAP_SYS_ADMIN`, seccomp BPF (`ERRNO`/`KILL_PROCESS`, herencia), file capabilities/`no_new_privs`, nodo `S_IFSOCK` de AF_UNIX, opciones tmpfs y futex con timeout; marcadores `sandbox: <check> ok`, `sandbox: ok`/`fail`. |
| `net.rs` | Programa `/bin/net`: UDP (`AF_INET`/`SOCK_DGRAM`), `bind(0.0.0.0:0)`, `getsockname`, `sendto` a `10.0.2.2:45678` y `recvfrom` bloqueante con `ping`/`pong`; marcadores `net: ok`/`fail`. |
| `tcp.rs` | Programa `/bin/tcp`: TCP cliente (`AF_INET`/`SOCK_STREAM`), `connect` a `10.0.2.2:45679` con reintento `EAGAIN`, `write` de `ping` y `read` bloqueante de `pong`; marcadores `tcp: ok`/`fail`. |
| `tcp-server.rs` | Programa `/bin/tcp-server`: TCP servidor (`AF_INET`/`SOCK_STREAM`), `bind(0.0.0.0:45679)`, `listen(8)`, `accept` bloqueante, lectura de `hello\n`, respuesta `tcp-server: hello\n` y cierre; marcadores `tcp-server: ok`/`fail`. |
| `drm.rs` | Programa `/bin/drm` (F4.1): VERSION, GET_CAP `DUMB_BUFFER`, GETRESOURCES, GETCONNECTOR, `CREATE_DUMB` 256x128, `MAP_DUMB`, `mmap(MAP_SHARED, PROT_READ\|PROT_WRITE)` y patrón, `ADDFB2`, `SETCRTC` 256x128, `PAGE_FLIP` síncrono, teardown (`SETCRTC` disable, `RMFB`, `munmap`, `DESTROY_DUMB`); marcadores `drm: version ok`/`dumb ok`/`map ok`/`flip ok`/`ok`. |
| `input.rs` | Programa `/bin/input` (F4.2b): abre `/dev/input/event0`, valida `EVIOCGVERSION`, `EVIOCGID`, `EVIOCGNAME(256)`, `EVIOCGBIT(0,4)` (`EV_SYN`/`EV_KEY`) y `EVIOCGBIT(EV_KEY,96)` (`KEY_A`), se bloquea en `poll(POLLIN)` y escanea registros `input_event` de 24 bytes hasta ver `EV_KEY`/`KEY_A`/press; marcadores `input: name=...`/`bits ok`/`key ok`/`ok`/`fail step=<n>`. |
| `compositor.rs` | Programa `/bin/compositor` (F4.3): enlaza el rlib de `kernel-gfx` para `x86_64-unknown-none`, crea un dumb 640x400 `XRGB8888`, compone terminal/editor/monitor, copia con `pitch / 4`, presenta con `ADDFB2`/`SETCRTC`/`PAGE_FLIP` y verifica píxeles releídos del mapping; marcadores `compositor: drm ok`/`render ok`/`flip ok`/`ok`/`fail step=<n>`. |
| `user-compositor.ld` | Script de enlace del compositor: layout bajo habitual más la sección NOBITS `.arena` de 16 MiB en la ventana alta, asignada a un `PT_NULL` para que el cargador no la mapee; el fixture la materializa con `mmap(MAP_FIXED)`. |
| `job.rs` | Programa `/bin/job`: `setpgid`, `SIGSTOP`/`WUNTRACED`, `SIGCONT`/`WCONTINUED`, segundo stop y `SIGKILL` al grupo; marcadores `job: ok`/`fail`. |
| `pty.rs` | Programa `/bin/pty`: `/dev/ptmx`, `TIOCSPTLCK`/`TIOCGPTN`/`TIOCSCTTY`, `/dev/pts/<N>`, `setsid`/`dup2` y `bash -i`; marcadores `pty: ok`/`pty: fail`. |
| `ptyjob.rs` | Programa `/bin/ptyjob`: PTY + `bash -i` con `PS1=job$ `, `SIGWINCH`/`trap`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill -9 %1` y `exit`; marcadores `ptyjob: ok`/`fail`. |
| `pthread.c` | Programa C `/usr/bin/pthread` (glibc dinámica): dos hilos con contador y mutex (10000 incrementos cada uno), `pthread_join`, condición con `signal`/`wait`; marcadores `pthread: join ok`/`cond ok`/`ok`/`fail`. |
| `xpm-local.sh` | Script guest versionado (F3.4): escribe la configuración de `xpm`, ejecuta `xpm --version`, instala el `.xp` en `/tmp/xpmsmoke/root`, comprueba el symlink `xaudit-link -> xaudit-hello` y el payload e imprime `XPM-SMOKE-DONE`. `build.sh` lo copia a `usr/opt/xpm` cuando existe `cache/xpm/xpm-local`. |
| `xpm-net.sh` | Script guest versionado (F3.2-a/b): configura `/tmp/xpmnet` con el repositorio `xaudit` en `http://10.0.2.2:45680`, `sig_level`/`database_sig_level = "never"` y `scriptlet_mode = "skip"`, ejecuta `xpm -Sy`, `xpm -Ss xaudit-hello` e instalación de `xaudit-hello`, y emite `XPM-NET-SYNC=<code>`, `XPM-NET-SEARCH=<code>`, `XPM-NET-INSTALL=<code>`, `XPM-NET-BIN=<code>`, `XPM-NET-LINK=<code>`, `XPM-NET-PAYLOAD=<code>`, `XPM-NET-DB=<code>` y `XPM-NET-SMOKE-DONE`; verifica binario, symlink, payload y base de datos local. `qemu/xpm-net-smoke.py` lo inyecta en una copia temporal del initramfs; `build.sh` no lo empaqueta. |
| `xpm-aur.sh` | Script guest versionado (F3.3, tier-0 de `xpm-aur`): fija `LD_LIBRARY_PATH=/usr/opt/xpm/lib`, ejecuta `/usr/opt/xpm/bin/xpm-aur --version` (debe imprimir `xpm-aur 0.1.4`) y `--help`, e imprime `XPM-AUR-VERSION=<code>`, `XPM-AUR-HELP=<code>` y `XPM-AUR-SMOKE-DONE`. `qemu/xpm-aur-smoke.py` lo inyecta junto con el binario externo y sus bibliotecas en una ESP temporal; `build.sh` no lo empaqueta ni lo ejecuta. El flujo AUR real se validó en el E2E del instalador online y la integración del helper se prueba en `xpm-aur` (sin smoke QEMU AUR dedicado). |
| `gpg-smoke.sh` | Script guest versionado (F3, firmas GPG): copia `pubring.gpg` a `/tmp/f3gpg` (chmod 700), ejecuta `gpg --batch --no-tty --no-default-keyring --homedir ... --verify` sobre el payload bueno y sobre la copia manipulada, e imprime `GPG-GOOD=0` (código 0 y `Good signature`), `GPG-BAD=0` (rechazo con código distinto de 0) y `GPG-SMOKE-DONE`. `qemu/gpg-smoke.py` lo inyecta en una ESP temporal; `build.sh` no lo empaqueta. |
| `tls-smoke.sh` | Script guest versionado (F3, TLS verificado): fija `LD_LIBRARY_PATH=/usr/opt/f3/lib`, ejecuta `/usr/opt/f3/bin/tls-fetch 10.0.2.2 45681 <ca>` para obtener el payload servido y repite con la CA incorrecta; exige `TLS-SMOKE=OK` con el payload, rechazo de la CA mala y emite `TLS-SMOKE-GOOD=0`, `TLS-SMOKE-BAD-CA=0` y `TLS-SMOKE-DONE`. `qemu/tls-smoke.py` lo inyecta en una ESP temporal; `build.sh` no lo empaqueta. |
| `user.ld` | Script del linker: base `0x400000`, `ENTRY(_start)`, segmentos R-X y RW. |
| `build.sh` | Gateado al ABI Linux: sin `KAVRION_ABI=linux` ni `KAVRION_BUILD_LINUX_FIXTURES=1` sale con rc=2 e instrucciones, sin compilar ni empaquetar. Con el gate activo compila `kernel-gfx` como rlib no_std (`cargo build -p kernel-gfx --target x86_64-unknown-none --release --offline`) y los fixtures Rust de `linux/` (incluidos `fsat`, `xattrflock`, `mknod`, `net`, `tcp`, `tcp-server`, `drm`, `input` y `compositor`), compila `linux/pthread.c` con `gcc`/`cc -O2 -pthread` si hay compilador y `cache/rootfs`, empaqueta la closure de `cache/rootfs` (hello-dyn y bash/coreutils), crea los symlinks de `APPLETS` si existe `build/busybox`, copia el bundle `cache/xpm/xpm-local` y `linux/xpm-local.sh` a `usr/opt/xpm` si existe (no copia `xpm-net.sh` ni `xpm-aur.sh`, que inyectan sus smokes), crea el cpio y verifica el resultado (incluidos `bin/fsat`, `bin/xattrflock`, `bin/mknod`, `bin/net`, `bin/tcp`, `bin/tcp-server`, `bin/drm`, `bin/input`, `bin/compositor` cuando hay rlib, el intérprete de `pthread.elf` y el bundle xpm cuando se copió). Si falta cargo o el rlib, avisa y omite solo el compositor. |
| `build/hello.elf` | Salida generada: ELF64 estático del fixture. |
| `build/shell.elf` | Salida generada: ELF64 estático de la shell. |
| `build/echo.elf` | Salida generada: ELF64 estático de `/bin/echo`. |
| `build/spin.elf` | Salida generada: ELF64 estático de `/bin/spin`. |
| `build/fpu.elf` | Salida generada: ELF64 estático de `/bin/fpu`. |
| `build/sig.elf` | Salida generada: ELF64 estático de `/bin/sig`. |
| `build/polltest.elf` | Salida generada: ELF64 estático de `/bin/polltest`. |
| `build/highmem.elf` | Salida generada: ELF64 estático de `/bin/highmem`. |
| `build/filemap.elf` | Salida generada: ELF64 estático de `/bin/filemap`. |
| `build/fsat.elf` | Salida generada: ELF64 estático de `/bin/fsat`. |
| `build/xattrflock.elf` | Salida generada: ELF64 estático de `/bin/xattrflock`. |
| `build/mknod.elf` | Salida generada: ELF64 estático de `/bin/mknod`. |
| `build/net.elf` | Salida generada: ELF64 estático de `/bin/net`. |
| `build/tcp.elf` | Salida generada: ELF64 estático de `/bin/tcp`. |
| `build/tcp-server.elf` | Salida generada: ELF64 estático de `/bin/tcp-server`. |
| `build/drm.elf` | Salida generada: ELF64 estático de `/bin/drm` (fixture DRM F4.1). |
| `build/input.elf` | Salida generada: ELF64 estático de `/bin/input` (fixture virtio-input F4.2b). |
| `build/compositor.elf` | Salida generada (si hay rlib de `kernel-gfx`): ELF64 estático de `/bin/compositor` (F4.3), ~61 KiB, con un `PT_NULL` NOBITS para el arena. |
| `build/job.elf` | Salida generada: ELF64 estático de `/bin/job`. |
| `build/pty.elf` | Salida generada: ELF64 estático de `/bin/pty`. |
| `build/ptyjob.elf` | Salida generada: ELF64 estático de `/bin/ptyjob`. |
| `build/pthread.elf` | Salida generada (si hay `gcc`/`cc` y `cache/rootfs`): ELF64 dinámico glibc de `/usr/bin/pthread`, interpreter `/lib64/ld-linux-x86-64.so.2`, `NEEDED libc.so.6`. |
| `build/initramfs.cpio` | Salida generada: archivo `newc` con `init` (copia de `shell.elf`), el directorio `bin`, `bin/echo` (copia de `echo.elf`), `bin/spin` (copia de `spin.elf`), `bin/fpu` (copia de `fpu.elf`), `bin/sig` (copia de `sig.elf`), `bin/polltest` (copia de `polltest.elf`), `bin/highmem` (copia de `highmem.elf`), `bin/filemap` (copia de `filemap.elf`), `bin/fsat` (copia de `fsat.elf`), `bin/xattrflock` (copia de `xattrflock.elf`), `bin/mknod` (copia de `mknod.elf`), `bin/net` (copia de `net.elf`), `bin/tcp` (copia de `tcp.elf`), `bin/tcp-server` (copia de `tcp-server.elf`), `bin/drm` (copia de `drm.elf`), `bin/input` (copia de `input.elf`), `bin/compositor` (copia de `compositor.elf`) cuando hay rlib, `bin/job` (copia de `job.elf`), `bin/pty` (copia de `pty.elf`), `bin/ptyjob` (copia de `ptyjob.elf`), `usr/bin/pthread` (copia de `pthread.elf`) cuando se compiló, la closure dinámica de `cache/rootfs` (hello-dyn y bash/coreutils) cuando existe, el bundle `cache/xpm/xpm-local` en `usr/opt/xpm` más `usr/opt/xpm/xpm-local.sh` cuando existe y, si existe, `bin/busybox` más los symlinks de applets `bin/<applet> -> busybox`. |
| `build/busybox` | Fixture opcional, **no generado ni versionado** (`build/` está ignorado): busybox estático oficial que `build.sh` empaqueta como `/bin/busybox` y como destino de los symlinks de applets. |

## Requisitos

- Rust con el target `x86_64-unknown-none`. El repo fija `1.100.0` en
  `rust-toolchain.toml`; con ese toolchain el target ya está instalado.
  Si faltara: `rustup target add x86_64-unknown-none`.
- `cargo` (offline) para compilar el rlib de `kernel-gfx` que enlaza
  `compositor.rs`. Si no está o el rlib no se genera, `build.sh` omite el
  fixture con un aviso y el cpio sigue siendo válido; la matriz omite
  `COMPOSITOR` si el cpio no lleva `bin/compositor`.
- `bsdcpio` (libarchive) o `cpio` (GNU) para el initramfs.
- `gcc` o `cc` y `cache/rootfs` (workspace) para el fixture `pthread.c`; sin
  ellos el build sigue en verde, avisa `pthread: fixture omitido (sin gcc)` (o
  `sin cache/rootfs`) y no empaqueta `usr/bin/pthread`.
- `cache/xpm/xpm-local` (workspace, opcional) para los smokes `xpm` y
  `xpm-net`: aporta `bin/xpm`, `lib/` y `share/*.xp`; `xpm-local.sh` y
  `xpm-net.sh` se versionan en este directorio. Si falta, el build sigue en
  verde y la matriz omite `xpm` y `xpm-net`. `xpm-net` también necesita el
  fixture busybox (`bb sh`) y el puerto 45680 libre.
- `cache/xpm/xpm-aur/bin/xpm-aur` (workspace, opcional) para
  `qemu/xpm-aur-smoke.py`: binario PIE dinámico `xpm-aur 0.1.4` no versionado;
  sus bibliotecas salen de `cache/xpm/xpm-local/lib` o `cache/xpm/bundle/lib`.
  El smoke inyecta el binario, las bibliotecas que falten y `xpm-aur.sh` en
  una ESP temporal. Si falta el binario, las bibliotecas o busybox, se omite
  con código 0; el flujo AUR real se validó en el E2E del instalador online
  (sin smoke QEMU AUR dedicado) y las compilaciones quedan fuera de este smoke;
  la integración del helper se prueba en el repo externo `xpm-aur`.
- `gpg` del host, `ldd` y `cache/rootfs/usr/bin/gpg` (workspace) para
  `qemu/gpg-smoke.py`: el smoke genera una clave desechable, inyecta el binario
  y su closure en una ESP temporal y ejecuta `gpg-smoke.sh`. Si falta el
  binario, la cache, `ldd` o busybox, el smoke se omite con código 0.
- `openssl` y `ldd` del host y un cliente HTTP/TLS hermético para
  `qemu/tls-smoke.py`:
  `openssl`, `gnutls-cli` o `python3` de `cache/rootfs`, o `gcc`/`cc` con
  headers y `libssl` del host para compilar el cliente C. Sin cliente el smoke
  se omite con el motivo; el puerto 45681 debe estar libre.
- Opcionales para verificación: `file`, `readelf`, `objdump`.

Los fixtures Rust no usan crates externos; `pthread.c` es la única excepción
con C y glibc, deliberada para el Bloque 7.

## Build

```bash
cd <workspace>
KAVRION_ABI=linux bash repos/tests/userland/build.sh
# o, equivalente:
KAVRION_BUILD_LINUX_FIXTURES=1 bash repos/tests/userland/build.sh
```

`build.sh` está gateado: sin `KAVRION_ABI=linux` ni
`KAVRION_BUILD_LINUX_FIXTURES=1` termina con rc=2 y muestra las instrucciones
anteriores sin compilar ni empaquetar; el camino nativo no compila fixtures
Linux. Con el gate activo (también desde `cd <workspace>/repos/tests/userland`
como `KAVRION_ABI=linux bash build.sh`) el script:

1. Hace `source ../../../scripts/env.sh` si existe; si no,
   antepone `$HOME/.cargo/bin` al `PATH`. Usa `$HOME/.cargo/bin/rustc` si está
   disponible y, en último término, el `rustc` del `PATH`.
2. Compila con:

   ```bash
   for program in hello shell echo spin fpu sig polltest highmem filemap job pty ptyjob fsat xattrflock mknod net tcp tcp-server drm input; do
       rustc --edition 2024 --target x86_64-unknown-none \
           -C panic=abort -C relocation-model=static \
           -C strip=symbols \
           -C link-arg=-nostdlib -C link-arg=-Tuser.ld \
           -C link-arg=--build-id=none \
           -o build/$program.elf linux/$program.rs
   done
   ```

   (si encuentra `rust-lld` en el sysroot lo usa como linker; si no, deja el
   driver por defecto de `rustc`). Después compila `kernel-gfx` como rlib con
   `cargo build -p kernel-gfx --target x86_64-unknown-none --release --offline`
   y enlaza `linux/compositor.rs` con `--extern kernel_gfx=<rlib>`,
   `-L dependency=<target>/release/deps`, `-C code-model=large` y
   `-C link-arg=-Tuser-compositor.ld`. Si cargo o el rlib faltan, imprime
   `compositor: fixture omitido (kernel-gfx rlib no disponible)` y continúa.
3. Si existen `gcc`/`cc` y `cache/rootfs`, compila el fixture C con
   `gcc -O2 -pthread -o build/pthread.elf linux/pthread.c` (enlazado dinámico
   normal, sin `-static`), lo copia a `build/initramfs-root/usr/bin/pthread` y
   falla si el ELF no es `ET_DYN`/`ET_EXEC`, si su interpreter no es
   `/lib64/ld-linux-x86-64.so.2` o si no tiene `NEEDED libc.so.6`. Sin
   compilador o sin cache imprime el aviso y continúa.
4. Crea un staging con `init` (copia de `shell.elf`), `bin/`, `bin/echo`
   (copia de `echo.elf`), `bin/spin` (copia de `spin.elf`), `bin/fpu` (copia
   de `fpu.elf`), `bin/sig` (copia de `sig.elf`), `bin/polltest` (copia de
    `polltest.elf`), `bin/highmem` (copia de `highmem.elf`), `bin/filemap`
    (copia de `filemap.elf`), `bin/fsat` (copia de `fsat.elf`),
    `bin/xattrflock` (copia de `xattrflock.elf`), `bin/mknod` (copia de
    `mknod.elf`), `bin/net` (copia de `net.elf`), `bin/tcp` (copia de
    `tcp.elf`), `bin/tcp-server` (copia de `tcp-server.elf`), `bin/drm` (copia de `drm.elf`), `bin/input` (copia de `input.elf`), `bin/compositor` (copia de `compositor.elf`) cuando hay rlib, `bin/job` (copia de `job.elf`), `bin/pty` (copia de
    `pty.elf`) y `bin/ptyjob` (copia de `ptyjob.elf`), los ejecutables del
    initramfs (0755). Si
    existe `cache/rootfs` en el workspace, copia con `cp -a` la closure
    dinámica mínima a `usr/bin/hello-dyn`, `lib64/ld-linux-x86-64.so.2`,
    `lib/ld-linux-x86-64.so.2`, `usr/lib/libc.so.6` y, cuando están,
    `usr/lib/ld-linux-x86-64.so.2` y `usr/lib/libm.so.6`; desde el Bloque 4
    copia además los binarios de bash/coreutils que existan (`bash`, `ls`,
    `cat`, `grep`, `sort`, `wc`, `head`, `env`, `id`, `uname`, `echo`, `pwd`,
    `true`, `false`, `sleep`) y `usr/lib/libreadline.so.8`,
    `libncursesw.so.6`, `libcap.so.2` y `libpcre2-8.so.0`. Crea los
    directorios que falten, informa
    `cache rootfs: incluida (N archivos, M de bash/coreutils)` (o
    `cache rootfs: no encontrada`), avisa si falta `bash` o `readline` y nunca
    copia el rootfs completo. Si existe
   `build/busybox`,
   lo copia a `bin/busybox` (0755), crea en `bin/` symlinks relativos a
   `busybox` para los applets útiles (`ls`, `cat`, `sh`, `pwd`, `true`, `false`,
    `mkdir`, `rmdir`, `rm`, `mv`, `cp`, `ln`, `sleep`, `mount`, `umount`, `ps`,
    `kill`, `grep`, `sed`, `wc`, `head`, `tail`, `sort`, `uniq`, `env`, `id`,
    `df`, `du`, `find`, `tar`, `gzip`, `chmod`, `chown`, `readlink`, `stat` y
    `touch`) con `ln -sfn busybox bin/<applet>`, y los exige al verificar el
    cpio; si no existe, avisa y sigue sin busybox ni symlinks. Genera
   `build/initramfs.cpio` con `bsdcpio -o --format newc` o
   `cpio -o -H newc`. El `find` recorre todo el árbol (sin `-maxdepth`) para
   incluir `bin` y los symlinks. Si existe `cache/xpm/xpm-local`, copia
   `bin/xpm`, las bibliotecas de `lib/` y `share/*.xp` a
   `build/initramfs-root/usr/opt/xpm/`, copia el versionado `xpm-local.sh` y
   exige esas entradas al verificar el cpio; si la cache no existe, avisa y
   sigue sin el bundle. `xpm-net.sh` y `xpm-aur.sh` no se copian aquí: los
   inyectan `qemu/xpm-net-smoke.py` y `qemu/xpm-aur-smoke.py` en una copia
   temporal del initramfs.
5. Verifica con `file` y `readelf` (si están), comprueba que la entry sea
   `0x400000` en `hello.elf`, `shell.elf`, `echo.elf`, `spin.elf`,
    `fpu.elf`, `sig.elf`, `polltest.elf`, `highmem.elf`, `filemap.elf`,
    `fsat.elf`, `xattrflock.elf`, `mknod.elf`, `net.elf`, `tcp.elf`,
    `tcp-server.elf`,
    `job.elf`, `pty.elf` y `ptyjob.elf`, que exista el segmento R-X en
    `0x400000`, que `.bss` de `hello.elf` sea `NOBITS`, y que el cpio contenga
    `init`, `bin`, `bin/echo`, `bin/spin`, `bin/fpu`, `bin/sig`,
    `bin/polltest`, `bin/highmem`, `bin/filemap`, `bin/fsat`,
    `bin/xattrflock`, `bin/mknod`, `bin/net`, `bin/tcp`, `bin/tcp-server`,
    `bin/drm`, `bin/input`, `bin/compositor` cuando hay rlib, `bin/job`,
    `bin/pty` y `bin/ptyjob`,
    `usr/bin/pthread` cuando se compiló, la
    closure de cache (`usr/bin/hello-dyn` y `usr/lib/libc.so.6`) cuando existe,
    `usr/bin/bash` y `usr/lib/libreadline.so.8` cuando la cache los trae,
    `usr/opt/xpm/bin/xpm`, `usr/opt/xpm/xpm-local.sh` y el `.xp` cuando se
    copió el bundle `cache/xpm/xpm-local`, y, cuando se copió, `bin/busybox` y
    cada `bin/<applet>`. Con
   `bsdcpio -itv` (o `cpio -itv`)
   comprueba además que `bin/ls` y `bin/sh` (y el resto de applets) aparecen
   como `bin/<applet> -> busybox`, no como copias. Para `pthread.elf`
   comprueba `readelf -h`/`-l`/`-d`: tipo `ET_DYN`/`ET_EXEC`, interpreter
   `/lib64/ld-linux-x86-64.so.2` y `NEEDED libc.so.6`. Imprime tamaños.

### Presentación del compositor

El fixture `compositor.rs` no reimplementa la librería: enlaza el mismo rlib
`kernel-gfx` que usan el kernel y los tests de host. El camino de presentación
es:

1. `Compositor::with_background(640, 400)` crea una superficie en memoria con
   las ventanas `terminal`, `editor` y `monitor`.
2. `terminal.render`, `editor.render` y `monitor.render` pintan cada cliente;
   `Compositor::render` repinta el daño y compone la escena.
3. `copy_screen_to(&mut dst, pitch / 4)` copia la superficie al mapping del
   dumb buffer; `pitch` es el stride en bytes que devolvió `CREATE_DUMB` y
   `pitch / 4` el stride en píxeles.
4. `PAGE_FLIP` (tras `ADDFB2`/`SETCRTC`) publica el framebuffer; en el backend
   virtio-gpu el kernel hace `RESOURCE_FLUSH` de la misma memoria.
5. El fixture relee píxeles del mapping y comprueba que la copia es exacta y
   que hay píxeles de borde, título y texto distintos del fondo.

El arena de bump de 16 MiB es una sección `NOBITS` (`.arena`) en
`user-compositor.ld`, colocada en la ventana alta (64 GiB) y asignada a un
`PT_NULL` para que el cargador ELF no intente mapearla como un `PT_LOAD`. El
kernel solo admite la imagen estática en la ventana baja de 4 MiB, así que el
fixture la materializa antes de la primera asignación con
`mmap(MAP_FIXED|MAP_ANONYMOUS|MAP_PRIVATE)`; `dealloc` no hace nada y las
asignaciones se alinean. El binario final pesa unos 61 KiB porque el arena no
ocupa bytes en el ELF.

El build imprime los tamaños de cada `.elf` y del `initramfs.cpio`. No se fijan
cifras exactas en este documento porque cambian con el toolchain y con los
fixtures opcionales; el contrato es la entry `0x400000`, la disposición de
segmentos y el contenido del cpio. Los fixtures estáticos base incluyen
`fsat`, `xattrflock`, `mknod`, `net`, `tcp`, `tcp-server`, `job` y `ptyjob`. Con busybox y/o la closure completa de
`cache/rootfs` el cpio
crece, pero debe seguir por debajo del heap bump de 16 MiB que usa el stub UEFI
para leer el initramfs; la closure sin busybox cabe en el objetivo de 8 MiB del
initramfs dinámico descrito en el documento externo de kernel-meta
`docs/22-f2-dinamico-mmap-ldso.md`.

## ELF esperado

```text
ELF64, LSB, x86-64, ET_EXEC, static, stripped
Entry point: 0x400000

Type  Offset  VirtAddr          FileSiz  MemSiz  Flags  Align
LOAD  0x1000  0x0000000000400000  0x1040  0x1040  R E    0x1000   .text .rodata
LOAD  0x3000  0x0000000000402000  0x0008  0x1040  RW     0x1000   .data .bss
```

- `.text` empieza en `0x400000` y contiene `_start`.
- `.rodata` en `0x401000`: mensaje de 20 bytes y mensajes de error.
- `.data` en `0x402000`: 4 bytes con `0xC001D00D` (`DATA_MAGIC`), más relleno.
- `.bss` en `0x403000`, tipo `NOBITS`, 64 bytes: **no ocupa bytes en el
  archivo** y el cargador debe zerar la cola `p_memsz - p_filesz` del segmento
  RW (incluye el hueco entre `.data` y `.bss`).
- Sin `PT_INTERP`, sin relocations, sin secciones dinámicas.

`shell.elf`, `echo.elf`, `spin.elf`, `fpu.elf`, `sig.elf`, `polltest.elf`,
`highmem.elf`, `filemap.elf`, `fsat.elf`, `xattrflock.elf`, `mknod.elf`,
`net.elf`, `tcp.elf`, `tcp-server.elf`, `job.elf`, `pty.elf` y `ptyjob.elf` usan el
mismo script de enlace y comparten entry (`0x400000`); cambian los tamaños de
`.text`/`.rodata` y el contenido del segmento RW. `hello.elf`, `fpu.elf` y
`sig.elf` conservan un `.bss` `NOBITS` no vacío (64 bytes en `hello.elf`;
128 bytes en `fpu.elf` para el buffer `OUT`; 8 bytes en `sig.elf` para el
contador atómico `HANDLED`); en `shell.elf` y `echo.elf` el segmento RW solo
contiene `.data`. `spin.elf` es el más pequeño y solo tiene el `PT_LOAD` R-X:
no necesita segmento RW porque no declara `.data` ni `.bss`.

Los `p_offset` y `p_vaddr` de cada segmento son congruentes módulo 4 KiB, así
que un cargador simple puede copiar `p_filesz` bytes desde el archivo y zerar
el resto sin casos especiales.

