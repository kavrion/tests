# CI — matriz F0/L0

[← Índice](../../README.md) · [Siguiente: requisitos y checkout →](02-requisitos-y-checkout.md)

## 1. Matriz F0/L0

F0/L0 valida el arranque verificable: PE UEFI, `ExitBootServices`, `BootInfo`,
GOP, RSDP/ACPI y framebuffer. La máquina es fija (`q35`, 2 GiB, 2 vCPU, OVMF,
sin legacy BIOS) para que los fallos sean reproducibles. La matriz completa de
CPUs, RAM, discos y UKI llega en fases posteriores.

| Test | Comando | Criterio | Artefacto |
|---|---|---|---|
| `fmt` | `cargo fmt --all -- --check` | sin diferencias | — |
| `clippy` | `cargo clippy --workspace --all-targets --offline -- -D warnings` | sin warnings | — |
| `clippy-uefi` | `cargo clippy -p kernel --target x86_64-unknown-uefi --features uefi --bin kernel-uefi --offline -- -D warnings` | sin warnings | — |
| `host` | `cargo test --workspace --offline` | todos los tests de host verdes (referencia 2026-12-29: 3067 passed, 0 failed, 1 ignored) | log local |
| `packaging` | `bash repos/packaging/tests/run.sh` | tests de empaquetado verdes | log local |
| `uefi-offline` | `CARGO_NET_OFFLINE=true cargo xtask uefi --release` | existe `target/x86_64-unknown-uefi/release/kernel-uefi.efi` | PE UEFI |
| `boot-tcg` | `SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh` | `kernel: boot ok` + líneas ACPI/GOP/memoria | log serie |
| `boot-kvm` | igual, si existe `/dev/kvm` | mismas líneas que TCG | log serie |
| `interactive` | `python3 repos/tests/qemu/interactive-smoke.py [ESP]` | prompt `kernel> ` + `ls`/`cat`/`pid`/`fork`/`run`/`exit` + `child pid 2`/`wait pid=2 status=7` + `hello from exec`/`run: status=0` | consola |
| `ash` | `python3 repos/tests/qemu/ash-smoke.py [ESP]` | `bb sh` sin aviso de tty + `ls`/`cat`/`ls -l`/`echo` + procfs `mount`/`ls`/`cat`/`umount` + `bb: status=0`; se omite sin fixture busybox | consola |
| `signal` | `python3 repos/tests/qemu/signal-smoke.py [ESP]` | `sig` + `sig handler ok` + `sig ignore ok` + `sig: status=0` + prompt + `bb sh` + Ctrl-C (0x03) devuelve el prompt + `after` + `bb: status=0` + `kernel: userland exit status=0`; necesita busybox en la imagen | consola |
| `poll` | `python3 repos/tests/qemu/poll-smoke.py [ESP]` | `poll ok` + `epoll ok` + `poll: status=0` + prompt; `epoll` cubre `EPOLLET`/`EPOLLONESHOT` por registro (faltan `epoll_create`, `EPOLLEXCLUSIVE` y anidamiento); no necesita busybox | consola |
| `preempt` | `python3 repos/tests/qemu/preempt-smoke.py [ESP]` | `spin` + `spin: parent alive` + `spin done` + `spin: status=0` + `kernel: preempt ` + `kernel: userland exit status=0`; no necesita busybox | consola |
| `fpu` | `python3 repos/tests/qemu/fpu-smoke.py [ESP]` | `fpu` + `fpu ok` + `fpu: status=0` + prompt + `kernel: userland exit status=0`; no necesita busybox | consola |
| `high` | `python3 repos/tests/qemu/high-smoke.py [ESP]` | `highmem` + `highmem: ok` + `highmem: status=0` + prompt; valida la región alta (base de 64 GiB, 4 GiB), W+X anónimo privado y transiciones `mprotect`, `EFAULT` y `SIGSEGV`; no necesita busybox y falla sin la región | consola |
| `filemap` | `python3 repos/tests/qemu/filemap-smoke.py [ESP]` | `filemap` + `filemap: ok` + `filemap: status=0` + prompt; valida `mmap` file-backed de tmpfs y `CpioFs`; acepta `filemap: cpio skip`; no necesita busybox | consola |
| `fsmeta` | `python3 repos/tests/qemu/fsmeta-smoke.py [ESP]` | `fsmeta-smoke: OK`; valida symlink, hard link, rename, chmod, chown y utimensat con `stat`/`readlink`; necesita busybox con los applets de metadatos y no se omite si faltan | consola |
| `fsat` | `python3 repos/tests/qemu/fsat-smoke.py [ESP]` | `fsat: ok` + `fsat: status=0` + prompt; valida `*at` con `dirfd` real, `EBADF`, `ENOTDIR` y ruta absoluta con fd inválido; no necesita busybox | consola |
| `xattrflock` | `python3 repos/tests/qemu/xattrflock-smoke.py [ESP]` | `xattrflock: ok` + `xattrflock: status=0` + prompt; valida xattrs, `XATTR_CREATE`/`REPLACE`, `ENODATA`, `flock` y `dup`/OFD; no necesita busybox | consola |
| `mknod` | `python3 repos/tests/qemu/mknod-smoke.py [ESP]` | `mknod` + `mknod: ok` + `mknod: status=0` + prompt; valida `mknodat` de FIFO y regular, `mknod` absoluto, tipos con `newfstatat`, I/O no bloqueante sobre FIFO, EOF y limpieza; no necesita busybox | consola |
| `dhcp` | `python3 repos/tests/qemu/dhcp-smoke.py [ESP]` | `kernel: dhcp lease ip=10.0.2.15 gw=... dns=...`, `cat /etc/resolv.conf` con `nameserver <dns>` si existe y `kernel: dhcp fallback static` con `DHCP_FALLBACK=1`; el kernel aplica renovación/rebinding T1/T2; no necesita busybox; smoke hermético sin Internet ni DNS externo | consola |
| `net` | `python3 repos/tests/qemu/net-smoke.py [ESP]` | `net` + `net: ok` + `net: status=0` + prompt; valida UDP sobre virtio-net legacy: `socket`, `bind` efímero, `getsockname`, `sendto` a `10.0.2.2:45678` y `recvfrom` bloqueante con ping/pong; exige que el servidor reciba el datagrama; el kernel soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` e ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range`; no necesita busybox | consola |
| `tcp` | `python3 repos/tests/qemu/tcp-smoke.py [ESP]` | `tcp` + `tcp: ok` + `tcp: status=0` + prompt; valida TCP cliente sobre virtio-net legacy: `connect` a `10.0.2.2:45679` con reintento `EAGAIN`, `write`/`read` ping/pong y cierre; exige que el servidor reciba el `ping`; el kernel implementa TCP fiable (retransmisión SYN/datos/FIN, RTO, timers en `poll`, OOO, ventana con scaling, congestión mínima, keepalive y TIME_WAIT 60 s; sin SACK/SYN cookies/PMTU); no necesita busybox | consola |
| `e1000e` | `python3 repos/tests/qemu/e1000e-smoke.py [ESP]` | Fallback e1000e sin virtio-net: MAC/link, lease DHCP, `resolv.conf` y UDP echo; smoke hermético sin Internet ni DNS externo | consola |
| `tcp-server` | `python3 repos/tests/qemu/tcp-server-smoke.py [ESP]` | TCP servidor pasivo `bind`/`listen`/`accept` (`Pending::NetAccept`), `hostfwd` `45682->45679`, `tcp-server: hello\n`, `tcp-server: ok` y `tcp-server: status=0`; fixture `tcp-server.elf` | consola |
| `9p` | `python3 repos/tests/qemu/9p-smoke.py [ESP]` | `9p-smoke: OK`; valida 9p read-write sobre virtio-9p legacy: fase de lectura (`ls`/`cat`/`bb stat`/`nested`/`9p-ok`) y fase RW (create/mkdir/symlink/hard link/FIFO/rename/chmod/truncate) con verificación del share en el host (contenido, modo `600`, mtime `1234567890`, `nlink = 2`); exige busybox (`bb` y `bb sh`); no necesita `mkfs` | consola |
| `persist` | `python3 repos/tests/qemu/persist-smoke.py [ESP]` | `persist-smoke: OK`; valida el overlay persistente `/persist` sobre 9p: dos arranques, `kernel: persist overlay ok`, escritura de `/persist/file.txt`, verificación de `root/upper/file.txt` y `root/lower` en el host y lectura tras el reinicio; requiere busybox (`bb sh`) y se omite si falta el fixture | consola |
| `xpm` | `python3 repos/tests/qemu/xpm-smoke.py [ESP]` | `xpm-smoke: OK`; instala localmente un `.xp` con el binario dinámico de `cache/xpm/xpm-local` en `/usr/opt/xpm`; exige `xpm 0.1.1`, `XPM-VERSION=0`, `XPM-INSTALL=0`, symlink `xaudit-link -> xaudit-hello`, payload y `XPM-SMOKE-DONE`; necesita busybox (`bb sh`); la matriz omite el paso si falta el fixture y el smoke individual falla sin el bundle | consola |
| `xpm-net` | `python3 repos/tests/qemu/xpm-net-smoke.py [ESP]` | `xpm-net-smoke: OK`; sincroniza, busca e instala por HTTP `xpm`/`xaudit-hello` (F3.2-a/b): repositorio local en `0.0.0.0:45680`, QEMU user-net y virtio-net legacy, `xpm -Sy`/`-Ss xaudit-hello`/instalación de `xaudit-hello`, `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, `xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`; valida binario, symlink, payload y base de datos local; HTTP plano con `sig_level`/`database_sig_level="never"`; inyecta `userland/linux/xpm-net.sh` en una ESP temporal y no toca `esp/`; requiere `cache/xpm/xpm-local`, busybox (`bb sh`) y el puerto 45680 libre | consola |
| `xpm-aur` | `python3 repos/tests/qemu/xpm-aur-smoke.py [ESP]` | Tier 0 hermético del PIE `xpm-aur 0.1.4`: `--version`, `--help` y `XPM-AUR-VERSION=0`/`XPM-AUR-HELP=0`/`XPM-AUR-SMOKE-DONE`; el flujo AUR real se validó en el E2E del instalador online (sin smoke QEMU AUR dedicado; integración del helper en `xpm-aur`) | consola |
| `gpg` | `python3 repos/tests/qemu/gpg-smoke.py [ESP]` | Firma GPG buena y manipulada con anillo legacy: `Good signature`, `GPG-GOOD=0`, `GPG-BAD=0` y `GPG-SMOKE-DONE` | consola |
| `tls` | `python3 repos/tests/qemu/tls-smoke.py [ESP]` | TLS verificado con CA local y CA incorrecta en `0.0.0.0:45681`: `TLS-SMOKE=OK`, `TLS-SMOKE-GOOD=0`, `TLS-SMOKE-BAD-CA=0` y `TLS-SMOKE-DONE`; smoke hermético sin Internet ni DNS externo | consola |
| `job` | `python3 repos/tests/qemu/job-smoke.py [ESP]` | `job: ok` + `job: status=0` + prompt; valida `SIGSTOP`/`SIGCONT`, `WUNTRACED`/`WCONTINUED` y `SIGKILL` por grupo; no necesita busybox | consola |
| `dyn` | `python3 repos/tests/qemu/dyn-smoke.py [ESP]` | `dyn` + `hello dynamic` + `dyn: status=0` + prompt; valida `/usr/bin/hello-dyn` (`ET_DYN` con `PT_INTERP` a `ld.so`) y falla claro si falta la closure; requiere el loader del Bloque 3 | consola |
| `bash` | `python3 repos/tests/qemu/bash-smoke.py [ESP]` | `bash` + `bash-ok` + `pipe-ok` + `bash: status=0` + prompt; valida `/usr/bin/bash -c` con pipe, `cat` y `ls`/`head` y falla claro si falta la closure de bash/coreutils; requiere el loader del Bloque 3 y el empaquetado del Bloque 4 | consola |
| `pty` | `python3 repos/tests/qemu/pty-smoke.py [ESP]` | `pty` + `pty-ok` + `pty: ok` + `pty: status=0` + prompt; valida `/dev/ptmx`, `TIOCSPTLCK`/`TIOCGPTN`/`TIOCSCTTY`, `/dev/pts/<N>`, `setsid`/`dup2` y `bash -i`; falla claro si faltan `bin/pty`, la closure de bash o `/dev/ptmx`; requiere el Bloque 6 | consola |
| `ptyjob` | `python3 repos/tests/qemu/ptyjob-smoke.py [ESP]` | `ptyjob: ok` + `ptyjob: status=0` + prompt; valida `bash -i` sobre PTY con `SIGWINCH`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill -9 %1` y `exit`; hace preflight de `bin/ptyjob` y la closure de bash | consola |
| `pthread` | `python3 repos/tests/qemu/pthread-smoke.py [ESP]` | `pthread` + `pthread: join ok` + `pthread: cond ok` + `pthread: ok` + `pthread: status=0` + prompt; valida `usr/bin/pthread` (C, glibc dinámica, create/join, mutex y condición) y falla claro si faltan el fixture, libc o `ld.so`; requiere el Bloque 7 y se omite si el fixture no se compiló | consola |
| `virtio` | `python3 repos/tests/qemu/virtio-smoke.py [ESP]` | `kernel: virtio-blk capacity=2048` + `kernel: virtio-blk sector0=0x000000004e52454b` + `kernel: virtio-rng ok`; disco temporal intacto | consola |
| `ext4` | `python3 repos/tests/qemu/ext4-smoke.py [ESP]` | `kernel: ext4 mounted` + `ls /mnt` (`hello.txt`, `subdir`) + `cat /mnt/hello.txt` (`hello from ext4`) + `kernel: userland exit status=0`; se omite sin `mkfs.ext4` | consola |
| `partition` | `python3 repos/tests/qemu/partition-smoke.py [ESP]` | `partition-smoke: MBR OK` + `partition-smoke: GPT OK` + `ls /mnt` (`hello.txt`, `subdir`) + `cat /mnt/hello.txt` (`hello from partition`) + prompt; con busybox, `/dev/vda1` como block special file y montaje por fuente en `/mnt2`; se omite sin `sfdisk`, `sgdisk` o `mkfs.ext4` | consola |
| `overlay` | `python3 repos/tests/qemu/overlay-smoke.py [ESP]` | `ls /overlay` (`hello.txt`, `dir`) + `cat /overlay/hello.txt` (`hello from overlay`) + `bb sh` + `echo >`/`cat` del archivo nuevo (`new`) + symlink/readlink/`stat %F` + copy-up de metadatos + set/remove de xattr + hard link (`nlink` 2→1) + rename de fichero + `rm` + `cat` con ENOENT (whiteout) + `bb: status=0` + `kernel: userland exit status=0`; se omite sin fixture busybox | consola |
| `screenshot` | `cargo xtask screenshot` | `screenshot: OK` y consola monocroma | PPM + log serie |

`matrix-smoke.sh` ejecuta TCG siempre y KVM solo cuando `/dev/kvm` existe y es
accesible. En una máquina local sin KVM, el paso KVM se omite con un mensaje; no es un
fallo. Si el dispositivo existe pero no es legible/escribible, el script falla
con un error claro: corrige permisos o usa `KVM=0` para omitir KVM.

Después de los boot smoke y antes del screenshot, `matrix-smoke.sh` ejecuta el
smoke interactivo con `ACCEL=tcg` y el mismo `TIMEOUT`; `INTERACTIVE=0` lo
omite. Si `python3` no está instalado, se omite con un aviso para no romper la
matriz, salvo que `INTERACTIVE=1` se haya definido explícitamente: en ese caso
falla con un mensaje claro. La matriz completa encadena los smokes virtio,
ext4, partition, overlay, interactivo, ash, signal, poll, preempt, fpu, high,
filemap, fsmeta, fsat, xattrflock, mknod, dhcp, net, tcp, e1000e (con
`E1000E=1`), tcp-server, 9p, persist, xpm, xpm-net, xpm-aur, gpg, tls, job,
dyn, bash, pty, ptyjob y pthread antes del screenshot; dhcp/net/tcp van después
de mknod y antes de job, usan virtio-net legacy y la red user-mode de QEMU
(hermética, sin Internet ni DNS externo); xpm-net va después de xpm y antes de
job, usa la misma red y virtio-net legacy con el puerto 45680, sirve un
repositorio `xaudit` local e instala `xaudit-hello` por HTTP plano
(`sig_level`/`database_sig_level="never"`), inyecta `userland/linux/xpm-net.sh` en
una ESP temporal y exige `cache/xpm/xpm-local` y busybox; xpm-aur/gpg/tls
tienen smokes propios con fixtures locales; 9p va después de tcp-server y antes
de persist/xpm/xpm-net/job, usa virtio-9p legacy y ejecuta la fase RW con
verificación en el host; persist hace dos arranques sobre 9p y requiere
busybox; xpm usa el fixture externo `cache/xpm/xpm-local`; pthread se ejecuta
después del pty y se omite si el fixture C no se compiló.

A continuación ejecuta `ash-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`,
siempre que exista el fixture opcional `userland/build/busybox`; `ASH=0` lo
omite y, si falta el fixture, se omite con un mensaje (no es un fallo). El
smoke ash entra en la ash interactiva de busybox con `bb sh`, ejecuta
`ls /`, `cat /hello.txt`, `echo hi`, `mount -t proc proc /proc`, `ls /proc`,
`cat /proc/version`, `umount /proc` y `exit`, y exige `hello.txt`,
`hello from tmpfs`, `hi`, `uptime`/`version`, `Kavrion version`,
`bb: status=0` y el prompt `kernel> `. Acepta los prompts `/ # `,
`/proc # ` y `# ` porque el prompt de ash puede incluir el cwd.

Después del ash y antes del preempt, `matrix-smoke.sh` ejecuta
`qemu/signal-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `SIGNAL=0` lo
omite y, si falta `python3`, se omite con un aviso. El test espera `kernel> `,
envía `sig` y exige `sig handler ok`, `sig ignore ok` y `sig: status=0` (en
cualquier orden) más el prompt siguiente: el builtin hace `fork` + `execve` de
`/bin/sig`, que cubre `rt_sigaction`/`rt_sigreturn` con `SIGUSR1`, `SIG_IGN`
para `SIGTERM`, `kill` sobre el propio proceso y el estado de salida cosechado
con `wait4`. Después entra en la ash interactiva con `bb sh`, envía `cat\r`,
espera 0,8 s y escribe el byte crudo `0x03` (`VINTR`, `Ctrl-C`) directamente en
el stdin de QEMU, sin el `\r` que añade el driver, para que la consola entregue
`SIGINT` al grupo de primer plano; exige que vuelva el prompt `# `, ejecuta
`echo after\r` y comprueba la salida `after` y el prompt, sale de ash con
`exit\r` y exige `bb: status=0` y `kernel> `, y por último `exit\r` con
`kernel: userland exit status=0`. Necesita busybox en la imagen (`bb sh`), es
decir, que el fixture `userland/build/busybox` exista al generar la ESP.
Limitaciones: no hay `stop`/`cont` ni suspensión con `SIGTSTP`; `kill` y
`tgkill` usan el modelo de un hilo por grupo (sin hilos reales) y `SIGKILL` no
se prueba porque no se puede capturar ni ignorar.

Después del signal y antes del preempt, `matrix-smoke.sh` ejecuta
`qemu/poll-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `POLL=0` lo omite y,
si falta `python3`, se omite con un aviso. El test espera `kernel> `, envía
`poll` y exige `poll ok`, `epoll ok` y `poll: status=0` (en cualquier orden)
más el prompt siguiente. El builtin hace `fork` + `execve` de `/bin/polltest`:
el fixture se bloquea en `poll(read_fd, POLLIN, -1)` hasta que un hijo escribe,
verifica el payload y repite el intercambio con
`epoll_create1`/`epoll_ctl(ADD)`/`epoll_wait(-1)`, comprobando `events` y
`data`. El padre cosecha con `wait4(WNOHANG)` + `sched_yield`. No necesita
busybox. Limitaciones: timeout positivo aproximado por ticks del LAPIC; `epoll`
cubre `EPOLLET` y `EPOLLONESHOT` por registro; faltan `epoll_create`,
`EPOLLEXCLUSIVE` y anidamiento de epoll; `ppoll` ignora la máscara y las
señales pendientes devuelven `EINTR`.

Tras el smoke interactivo, el ash, el signal y el poll, `matrix-smoke.sh` ejecuta
`qemu/preempt-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `PREEMPT=0` lo
omite. El test arranca la ESP, espera `kernel> `, envía `spin` y exige
`spin: parent alive`, `spin done`, `spin: status=0` y al menos una línea
`kernel: preempt `; después envía `exit` y comprueba
`kernel: userland exit status=0`. El builtin `spin` hace `fork` + `execve` de
`/bin/spin`, cuyo hijo gira 300M iteraciones sin syscalls: sin preempción el
padre no recupera la CPU hasta que el hijo termina, así que la línea
`kernel: preempt` es la prueba directa del cambio de tarea por timer. No
necesita busybox y omite el paso si falta `python3` (con aviso).

Tras el preempt y antes del screenshot, `matrix-smoke.sh` ejecuta
`qemu/fpu-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `FPU=0` lo omite con
un mensaje y, si falta `python3`, se omite con un aviso. El smoke arranca la
ESP, espera `kernel> `, envía `fpu` y exige `fpu ok` y `fpu: status=0` (en
cualquier orden) más el prompt siguiente; después envía `exit` y comprueba
`kernel: userland exit status=0`. El builtin `fpu` hace `fork` + `execve` de
`/bin/fpu`: el hijo carga XMM0..XMM7 con SSE2, los conserva durante 1000
`sched_yield` y un spin sin syscalls, y verifica la copia; el padre reporta el
estado con `wait4(WNOHANG)` + `sched_yield`. El test valida el `FXSAVE`/
`FXRSTOR` por tarea y `CR4.OSFXSR` a través de syscalls y de la preempción por
timer. No necesita busybox. Limitación: sin XSAVE/AVX; `CR4.OSXSAVE` se limpia,
una instrucción AVX provoca `#UD` y el fixture solo usa XMM (SSE2).

El smoke de la región alta (`qemu/high-smoke.py`) se ejecuta tras el fpu y
antes del screenshot con `ACCEL=tcg` y el mismo `TIMEOUT`; `HIGH=0` lo omite y,
si falta `python3`, se omite con un aviso. Espera `kernel> `, envía `highmem`
y exige `highmem: ok`, `highmem: status=0` y el prompt siguiente. El fixture
usa `mmap` anónimo en la región alta (base de 64 GiB, 4 GiB), comprueba W+X
anónimo privado y `mprotect` RW/RWX/RX, `munmap`, `EFAULT` en un `write` alto y
que los hijos que tocan
páginas read-only o desmunmapadas mueren con `SIGSEGV`. No necesita busybox y
el kernel ya integra la región alta de 4 GiB y 1024 VMAs (la evidencia original
se tomó con 1 GiB).

El smoke de `mmap` file-backed (`qemu/filemap-smoke.py`) se ejecuta tras el high
y antes del screenshot con `ACCEL=tcg` y el mismo `TIMEOUT`; `FILEMAP=0` lo
omite y, si falta `python3`, se omite con un aviso. Espera `kernel> `, envía
`filemap` y exige `filemap: ok`, `filemap: status=0` y el prompt siguiente. El
fixture mapea `/hello.txt` (tmpfs) en solo lectura, exige `EINVAL` para
`offset` no alineado y `MAP_SHARED|PROT_WRITE`, y mapea `/usr/bin/hello-dyn`
desde el `CpioFs` de `/usr` con `PROT_READ|PROT_EXEC` para comprobar el magic
ELF. Si el fichero no existe (`ENOENT`), imprime `filemap: cpio skip`; el smoke
lo registra pero no falla. No necesita busybox.

El smoke dinámico (`qemu/dyn-smoke.py`) se ejecuta tras el filemap y antes del
screenshot con `ACCEL=tcg` y el mismo `TIMEOUT`; `DYN=0` lo omite y, si falta
`python3`, se omite con un aviso. Espera `kernel> `, envía `dyn` y exige
`hello dynamic`, `dyn: status=0` y el prompt siguiente. El builtin hace `fork` +
`execve("/usr/bin/hello-dyn")`, un `ET_DYN` con
`PT_INTERP = /lib64/ld-linux-x86-64.so.2`; el smoke inspecciona el
`initramfs.cpio` y falla con un mensaje claro si falta `usr/bin/hello-dyn`,
`lib64/ld-linux-x86-64.so.2` o `usr/lib/libc.so.6`. Un `dyn: exec error 2`
se reporta como binario/intérprete no visible en la imagen y un
`dyn: exec error 8` como loader sin `PT_INTERP`/`ET_DYN`. Requiere el loader
del Bloque 3 integrado; no necesita busybox.

El smoke de bash/coreutils (`qemu/bash-smoke.py`) se ejecuta tras el dyn y
antes del screenshot con `ACCEL=tcg` y el mismo `TIMEOUT`; `BASH=0` lo omite y,
si falta `python3`, se omite con un aviso. Espera `kernel> `, envía `bash` y
exige `bash-ok`, `pipe-ok`, `bash: status=0` y el prompt siguiente. El builtin
hace `fork` + `execve("/usr/bin/bash")` con argv fijo
`["bash", "-c", "echo bash-ok; echo pipe-ok | cat; ls /usr | head -n 1",
NULL]`; el smoke inspecciona el `initramfs.cpio` y falla con un mensaje claro
si falta la closure de bash/coreutils (`usr/bin/bash`,
`lib64/ld-linux-x86-64.so.2`, `usr/lib/libc.so.6`, `libreadline.so.8`,
`libncursesw.so.6`, `libcap.so.2`, `usr/bin/cat`, `usr/bin/ls` o
`usr/bin/head`). Un `bash: exec error 2` se reporta como binario/intérprete/
biblioteca no visible en la imagen y un `bash: exec error 8` como loader sin
`PT_INTERP`/`ET_DYN`. Requiere el Bloque 4 integrado; no necesita busybox.
`BASH` es una variable especial de bash, así
que el valor se recupera del entorno original (`/proc/$$/environ`); para
omitir el paso se pasa en el comando (`BASH=0 bash .../matrix-smoke.sh`).

El smoke de PTY (`qemu/pty-smoke.py`) se ejecuta tras el bash y antes del
screenshot con `ACCEL=tcg` y el mismo `TIMEOUT`; `PTY=0` lo omite y, si falta
`python3`, se omite con un aviso. Espera `kernel> `, envía `pty` y exige
`pty-ok`, `pty: ok`, `pty: status=0` y el prompt siguiente. El builtin hace
`fork` + `execve("/bin/pty")`; el fixture abre `/dev/ptmx`, desbloquea el
esclavo con `TIOCSPTLCK`, obtiene `N` con `TIOCGPTN`, abre `/dev/pts/<N>`,
hace `setsid`/`TIOCSCTTY`/`dup2` y ejecuta `bash -i` con `TERM=dumb`; el padre
escribe `echo pty-ok`, lee el maestro con `poll` y valida el eco y la salida.
El smoke inspecciona el `initramfs.cpio` y falla con un mensaje claro si falta
`bin/pty` o la closure de bash (`usr/bin/bash`, el intérprete, `libc.so.6`,
readline o ncursesw). Un `pty: fail open-master` se reporta como
`/dev/ptmx` ausente, `open-slave` como `/dev/pts/N` inaccesible y
`ptnum`/`unlock` como ioctls sin implementar. Requiere el Bloque 6 integrado y
no necesita busybox. Limitación: esta prueba solo valida el eco y `exit`; el
job control de `bash -i` (`SIGWINCH`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill`) se
prueba en `ptyjob-smoke.py`.

Tras los boot smoke y antes del interactivo, `matrix-smoke.sh` ejecuta
`qemu/virtio-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `VIRTIO=0` lo
omite con un mensaje y, si falta `python3`, se omite con un aviso. El smoke
crea un disco raw temporal de 1 MiB cuyo sector 0 empieza por `KERNEL0!` y lo
adjunta con `-drive if=none,id=disk,file=<img>,format=raw` y
`-device virtio-blk-pci,disable-modern=on,drive=disk`; además añade
`-device virtio-rng-pci,disable-modern=on`. Exige
`kernel: virtio-blk capacity=2048`,
`kernel: virtio-blk sector0=0x000000004e52454b` (primer dword little-endian de
`KERN`) y `kernel: virtio-rng ok`, termina QEMU, verifica que la imagen no
cambió y la borra junto con las variables OVMF temporales. Limitación: cubre
solo el self-test de lectura del boot y la inicialización del RNG;
`write_sectors` y `fill_random` existen pero no se ejercitan en el arranque. El
disco del smoke no es ext4, así que el boot registra `kernel: ext4 none`.

Después del virtio y antes del interactivo, `matrix-smoke.sh` ejecuta
`qemu/ext4-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `EXT4=0` lo omite,
igual que si falta `python3` o `mkfs.ext4`. El smoke crea un directorio
temporal con `hello.txt` (`hello from ext4\n`) y `subdir/`, genera una imagen
de 16 MiB con `mkfs.ext4 -q -F -b 4096 -d <dir> <img> 16M`, la adjunta como
`-device virtio-blk-pci,disable-modern=on,drive=disk` y exige
`kernel: ext4 mounted`, `ls /mnt` (`hello.txt`, `subdir`),
`cat /mnt/hello.txt` (`hello from ext4`) y
`kernel: userland exit status=0`. Limpia siempre la imagen, el árbol temporal
y las variables OVMF. Limitación: valida montaje y lectura, no escritura,
journal, overlay ni page cache.

Después del ext4 y antes del overlay, `matrix-smoke.sh` ejecuta
`qemu/partition-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT` por arranque;
`PARTITION=0` lo omite, igual que si falta `python3`, `sfdisk`, `sgdisk` o
`mkfs.ext4`. El smoke crea dos imágenes de 32 MiB (MBR con
`sfdisk --label dos`, partición tipo 83 en 2048/32768; GPT con
`sgdisk -n 1:2048:32767 -t 1:8300`), formatea la partición en el mismo
fichero con `mkfs.ext4 -F -E offset=1048576 -d <dir> <img> <bloques>` (sin
loop ni root), valida la tabla y el magic ext4, arranca QEMU/OVMF con la
imagen como virtio-blk legacy y exige `ls /mnt` (`hello.txt`, `subdir`),
`cat /mnt/hello.txt` (`hello from partition`) y el prompt siguiente, con
`partition-smoke: MBR OK` y `partition-smoke: GPT OK`. Con busybox exige
además `bb stat -c %F /dev/vda1` (`block special file`),
`bb stat -c %t:%T /dev/vda1` (solo status; `0:0` es válido),
`bb mkdir -p /mnt2`, `bb mount -n -t ext4 /dev/vda1 /mnt2`,
`bb cat /mnt2/hello.txt` (`hello from partition`) y `bb umount -n /mnt2`; sin
busybox omite esos checks con un aviso. `kernel-fs::partition::read_partitions`
está integrado y monta la primera partición en `/mnt`; con busybox se validan
además `/dev/vda1` como block special file y el montaje por fuente (F3.3-a).
Limitación: una partición primaria MBR (sin extendidas/lógicas) y la primera
entrada GPT, en lectura.

Después del partition y antes del interactivo, `matrix-smoke.sh` ejecuta
`qemu/overlay-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `OVERLAY=0` lo
omite, igual que si falta `python3` o el fixture `userland/build/busybox`. El
smoke espera `kernel> `, comprueba el lower con `ls /overlay`
(`hello.txt`, `dir`) y `cat /overlay/hello.txt` (`hello from overlay`), entra
en ash con `bb sh` y valida copy-up/whiteout y las operaciones de F3.1-c:
`echo new > /overlay/new.txt`, `cat /overlay/new.txt` (`new`), symlink y
`readlink`/`stat %F`, chmod 640, chown 1000:1000, `touch @1234567890`,
set/remove de xattr (`user.k`), hard link (`nlink` 2→1), rename de fichero con
comprobación del nombre viejo, `rm /overlay/hello.txt` (crea el whiteout
`.wh.hello.txt` en el upper) y `cat /overlay/hello.txt`, que debe fallar con
ENOENT (`No such file` o `cat: error`). Un `true` posterior restaura `$?`
porque `exit` sin argumentos devuelve el estado del último comando; después
exige `bb: status=0` y el prompt `kernel> `, y el `exit` final
`kernel: userland exit status=0`. Limitaciones del overlay: cubre hard link y
rename de ficheros en el upper y set/remove de xattrs sobre un fichero copiado,
pero no ACL, copy-up de xattrs del lower, rename de directorios, directorios
opacos ni redirect, ni copia de metadatos de directorios; el workdir se valida
pero no se usa. El applet `setfattr` de busybox es necesario para el tramo de
xattrs.

Después del xattrflock y antes del job, `matrix-smoke.sh` ejecuta
`qemu/mknod-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `MKNOD=0` lo omite
y, si falta `python3`, se omite con un aviso. Espera `kernel> `, envía `mknod`
y exige `mknod: ok`, `mknod: status=0` y el prompt siguiente. El fixture crea
una FIFO y ficheros regulares con `mknodat` (y uno con `mknod` absoluto),
comprueba los tipos con `newfstatat`, hace I/O no bloqueante sobre la FIFO,
verifica el EOF al cerrar el último escritor y limpia con `unlinkat`; no
necesita busybox ni `cache/rootfs`.

Después del mknod y antes del job, `matrix-smoke.sh` ejecuta
`qemu/dhcp-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `DHCP=0` lo omite y,
si falta `python3`, se omite con un aviso. El smoke exige el lease
`kernel: dhcp lease ip=10.0.2.15 gw=... dns=...`, `cat /etc/resolv.conf` con
`nameserver <dns>` si el fichero existe y, con `DHCP_FALLBACK=1`, el camino
`kernel: dhcp fallback static`. El kernel aplica renovación/rebinding T1/T2; el
smoke valida el lease inicial. No necesita busybox ni `cache/rootfs`; los smokes
de red usan QEMU user-mode hermético, sin Internet ni DNS externo.

Después del dhcp y antes del job, `matrix-smoke.sh` ejecuta
`qemu/net-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `NET=0` lo omite y, si
falta `python3`, se omite con un aviso. Espera `kernel> `, envía `net` y exige
`net: ok`, `net: status=0` y el prompt siguiente. El smoke levanta un servidor
UDP de eco en `0.0.0.0:45678`; el fixture crea un socket UDP, hace `bind` a un
puerto efímero, valida `getsockname`, envía `ping` a `10.0.2.2:45678` con
`sendto` y bloquea en `recvfrom` hasta recibir `pong`. El smoke comprueba que el
servidor recibió el datagrama. El kernel soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/
`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` e ICMP `SOCK_DGRAM`/`SOCK_RAW`
con `ping_group_range`; quedan fuera IPv6, offloads/VLAN/jumbo/varias colas,
NICs más allá de virtio/e1000e/r8169 y cobertura incompleta de errores ICMP. Si
el puerto está ocupado, falla antes de arrancar QEMU; no necesita busybox ni
`cache/rootfs`.

Después del net y antes del job, `matrix-smoke.sh` ejecuta
`qemu/tcp-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `TCP=0` lo omite y, si
falta `python3`, se omite con un aviso. Espera `kernel> `, envía `tcp` y exige
`tcp: ok`, `tcp: status=0` y el prompt siguiente. El smoke levanta un servidor
TCP de eco en `0.0.0.0:45679`; el fixture conecta a `10.0.2.2:45679` con
reintento `EAGAIN`, escribe `ping` con `write`, lee `pong` con `read`
bloqueante y cierra. El smoke comprueba que el servidor recibió el `ping`. El
kernel implementa TCP fiable con retransmisión SYN/datos/FIN, backoff RTO,
timers en `poll`, reensamblado OOO, ventana del peer con scaling, congestión
mínima, keepalive y TIME_WAIT 60 s (sin SACK, SYN cookies ni PMTU). Si el
puerto está ocupado, falla antes de arrancar QEMU; no necesita busybox ni
`cache/rootfs`. `e1000e` añade el mismo UDP echo con `-device e1000e` sin
virtio-net y `tcp-server` cubre `bind`/`listen`/`accept` con `Pending::NetAccept`
y `hostfwd 45682->45679`.

Después del tcp y antes del job, `matrix-smoke.sh` ejecuta
`qemu/9p-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `NINEP=0` lo omite y,
si falta `python3`, se omite con un aviso. El smoke crea un share temporal con
`hello.txt` (`hello from 9p`), `subdir/` y `nested.txt`, arranca QEMU/OVMF con
`-fsdev local,id=fsdev0,path=<share>,security_model=none` y
`-device virtio-9p-pci,fsdev=fsdev0,mount_tag=host0,disable-legacy=off,disable-modern=on`,
espera `kernel> `, exige la fase de lectura (`ls /host`, `cat
/host/hello.txt` = `hello from 9p`, `bb stat -c %F` = `regular file`, `cat
/host/subdir/nested.txt` = `nested` y `echo 9p-ok`) y ejecuta la fase RW en
ash (`bb sh`): crea `rw.txt`, `rwdir`, un symlink, un hard link, una FIFO y
`trunc.txt`, renombra `rw.txt` a `moved.txt`, aplica `chmod 600` y
`touch -d @1234567890`, y borra `rm.txt`. Al cerrar QEMU comprueba el share en
el host: contenido `rw`, modo `600`, mtime `1234567890`, `nlink = 2`, FIFO,
directorio, `trunc.txt` vacío y ausencia de nombres viejos. No necesita `mkfs`,
loop ni root; crea y borra share y variables OVMF. No hace preflight de
busybox: `bb` y `bb sh` son obligatorios y, sin `/bin/busybox`, falla.

Después del 9p y antes de xpm/xpm-net/job, `matrix-smoke.sh` ejecuta
`qemu/persist-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT` por arranque;
`PERSIST=0` lo omite y, si falta `python3` o el fixture busybox, se omite con
un aviso. El smoke exporta un directorio temporal por virtio-9p legacy
(`mount_tag=host0`), arranca dos veces la ESP y exige
`kernel: persist overlay ok` en ambos arranques. El primer arranque escribe
`/persist/file.txt` con `bb sh`; el host comprueba `root/upper/file.txt` y que
`root/lower` no cambia; el segundo arranque recupera el archivo por `/persist`.
Si el fixture existe pero la imagen no lleva `/bin/busybox`, falla.

Después del persist y antes de xpm-net/job, `matrix-smoke.sh` ejecuta
`qemu/xpm-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `XPM=0` lo omite y,
si falta `python3` o `cache/xpm/xpm-local`, se omite con un aviso. El smoke
arranca la ESP, ejecuta `bb sh /usr/opt/xpm/xpm-local.sh` y exige
`xpm 0.1.1`, `XPM-VERSION=0`, `XPM-INSTALL=0`, el symlink
`xaudit-link -> xaudit-hello`, el payload `payload` y `XPM-SMOKE-DONE`.
`userland/linux/xpm-local.sh` está versionado (enlace simbólico en
`userland/xpm-local.sh`); la cache externa solo aporta `bin/xpm`, `lib/` y
`share/*.xp`, que `build.sh` copia a `/usr/opt/xpm` cuando se ejecuta con el
gate Linux explícito (`KAVRION_ABI=linux` o
`KAVRION_BUILD_LINUX_FIXTURES=1`; por defecto sale rc=2). El smoke individual
no hace preflight del bundle y falla si la imagen no lo lleva.

Después del xpm y antes de job, `matrix-smoke.sh` ejecuta
`qemu/xpm-net-smoke.py` con `ACCEL=tcg` y el mismo `TIMEOUT`; `XPMNET=0` lo
omite y, si falta `python3`, `cache/xpm/xpm-local` o el fixture busybox, se
omite con un aviso. El smoke genera un repositorio `xaudit` desde
`cache/xpm/xpm-local/share/xaudit-hello-1.0.0-1-x86_64.xp`, lo sirve en
`0.0.0.0:45680`, arranca QEMU con red user-mode y virtio-net legacy, inyecta
`userland/linux/xpm-net.sh` en una copia temporal del initramfs y ejecuta el `xpm`
pristine `-Sy`/`-Ss xaudit-hello` e instala `xaudit-hello`. Exige
`XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`,
`XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, la entrada
`xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`; valida binario, symlink,
payload y base de datos local, usa HTTP plano con
`sig_level`/`database_sig_level="never"` y no modifica `esp/`. Si el puerto
45680 está ocupado, falla antes de arrancar QEMU. `userland/linux/xpm-net.sh` está
versionado, pero `build.sh` no lo empaqueta: lo inyecta el smoke.
Después del xpm-net se ejecutan `xpm-aur-smoke.py` (`XPMAUR=0` lo omite; tier 0
del PIE `xpm-aur 0.1.4` con `XPM-AUR-VERSION=0`/`XPM-AUR-HELP=0`/
`XPM-AUR-SMOKE-DONE`; el flujo AUR real se validó en el E2E del instalador
online y la integración del helper se prueba en `xpm-aur`, sin smoke QEMU AUR
dedicado), `gpg-smoke.py` (`GPG=0`; `GPG-GOOD=0`/`GPG-BAD=0`/`GPG-SMOKE-DONE`)
y `tls-smoke.py` (`TLS=0`; `TLS-SMOKE=OK`/`TLS-SMOKE-GOOD=0`/
`TLS-SMOKE-BAD-CA=0`/`TLS-SMOKE-DONE`), todos con fixtures locales y puertos
libres, sin Internet ni DNS externo.

