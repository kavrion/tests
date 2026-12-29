# Documentación — inventario y matriz

[← Índice del portal](../README.md) · [Anterior: estado actual](02-estado-actual.md) · [Siguiente: criterios y mapa de tareas →](04-criterios-y-mapa.md)

## 3. Inventario de fixtures y smokes

Convención de comandos:

- Se ejecutan desde la raíz del workspace. `esp` es la ESP generada por
  `cargo xtask image`.
- Desde `repos/tests`, cambia `repos/tests/qemu/...` por
  `qemu/...` y `esp` por `../../esp`.
- Todos los smokes Python necesitan `qemu-system-x86_64`, OVMF, una ESP válida y
  `python3` con la biblioteca estándar. La columna «Requiere además» solo lista
  lo específico de cada fila.
- `cache/rootfs` es la cache del rootfs Arch de pruebas; vive fuera del repo y
  no se versiona. Solo se copia la closure mínima que necesita cada fixture.
- `cache/xpm/xpm-local` es el fixture externo de los smokes `xpm` y `xpm-net`:
  aporta el binario dinámico `bin/xpm`, sus bibliotecas `lib/` y el paquete
  `share/*.xp`. `userland/linux/xpm-local.sh` sí se versiona y `build.sh` (con el gate
  Linux explícito) lo copia junto al bundle a `/usr/opt/xpm`; `userland/linux/xpm-net.sh` se versiona y
  `xpm-net-smoke.py` lo inyecta en una copia temporal del initramfs, sin tocar
  la ESP.
- Los fuentes Linux de fixtures y scripts viven en `userland/linux/` (los
  scripts de la raíz de `userland/` son enlaces simbólicos a `linux/`).
  `userland/build.sh` está gateado: por defecto sale rc=2 con instrucciones; el
  build explícito usa `KAVRION_ABI=linux` o
  `KAVRION_BUILD_LINUX_FIXTURES=1`.
- Los smokes de consola comparten el driver `QemuSession`/`AnsiFilter` de
  `interactive-smoke.py` mediante `importlib`; no usan `pexpect`.

| Fixture o entrada | Smoke | Variable de matriz | Qué valida | Requiere además | Comando exacto |
|---|---|---|---|---|---|
| ESP con `EFI/BOOT/BOOTX64.EFI` e `initramfs.cpio` (o solo el KBI), o imagen de disco | `boot-smoke.sh` | `KVM` solo para el paso KVM; TCG siempre; `INITRD_MODE=embedded|file` ad hoc | Arranque, syscall, framebuffer, memoria, paging, ACPI/APIC, `kernel: ap parked=`, timer, procesos, `kernel: entering userland` y prompt `kernel> `. Con `INITRD_MODE` exige el log del initramfs embebido o del fichero. | `bash`, `timeout`, `grep`; KVM opcional con `ACCEL=kvm`. | `bash repos/tests/qemu/boot-smoke.sh esp` |
| Stub PE + `initramfs.cpio` | `build-kbi.sh` + `boot-smoke.sh` | `INITRD_MODE=embedded` | Añade `.kavrion` con `objcopy` y arranca sin `initramfs.cpio`; exige `initrd: embedded size=`, `kernel: initrd len=`, `kernel: boot ok` y `kernel> `. | `objcopy`, `objdump`; ESP solo-KBI. | `repos/tests/qemu/build-kbi.sh esp/EFI/BOOT/BOOTX64.EFI repos/tests/userland/build/initramfs.cpio /tmp/kbi.efi` |
| KMA-M0..M3 | `kma-smoke.py` | `KMA` (matriz; `0` por defecto) | Carga, inicializa, comprueba `Busy`, descarga y valida imports/tampered con `KmaManager`; exige `kernel: kma init=0x4b4d41`, `kernel: kma exit=ok`, `kernel: kma imports=ok`, `kernel: kma tampered=rejected` y `kernel: boot ok`, y rechaza `kernel: kma error`. Con `SMP=1` arranca con `-smp 4`. | ESP, OVMF y `python3`; los fixtures van dentro del kernel. | `python3 repos/tests/qemu/kma-smoke.py esp` |
| Shell y `/bin/echo` estáticos | `interactive-smoke.py` | `INTERACTIVE`; `BUSYBOX=1` opcional | `ls`, `cat`, `pid`, ciclo `fork`/`wait4`, `run`/`execve` y salida. | Nada; busybox es opcional. | `python3 repos/tests/qemu/interactive-smoke.py esp` |
| busybox estático en `userland/build/busybox` | `ash-smoke.py` | `ASH` | ash interactiva, job control, `ls -l`, pipes, `dd`, redirecciones, `/dev/null` y procfs. | Fixture busybox y su cpio. | `python3 repos/tests/qemu/ash-smoke.py esp` |
| `/bin/sig` y busybox en la imagen | `signal-smoke.py` | `SIGNAL` | `rt_sigaction`/`rt_sigreturn`, `SIG_IGN`, `kill`, `wait4` y Ctrl-C sobre el grupo de primer plano. | Fixture busybox dentro de la ESP (`bb sh`). | `python3 repos/tests/qemu/signal-smoke.py esp` |
| `/bin/polltest` | `poll-smoke.py` | `POLL` | `poll`/`ppoll` bloqueantes, `epoll_create1`/`ctl`/`wait`, payload del pipe. | Nada. | `python3 repos/tests/qemu/poll-smoke.py esp` |
| `/bin/spin` | `preempt-smoke.py` | `PREEMPT` | La IRQ 32 desaloja un bucle de ring 3 sin syscalls; exige `kernel: preempt `. | Nada. | `python3 repos/tests/qemu/preempt-smoke.py esp` |
| `/bin/fpu` | `fpu-smoke.py` | `FPU` | XMM0..XMM7 sobreviven a 1000 `sched_yield` y a la preempción; SSE2 por tarea. | Nada. | `python3 repos/tests/qemu/fpu-smoke.py esp` |
| `/bin/highmem` | `high-smoke.py` | `HIGH` | Región alta en la base de 64 GiB con 4 GiB de tamaño, `mmap` anónimo, W+X anónimo privado y transiciones `mprotect`, `munmap`, `EFAULT`, `SIGSEGV` y `MAP_FIXED`. | Nada. | `python3 repos/tests/qemu/high-smoke.py esp` |
| `/bin/sandbox` | `sandbox-smoke.py` | — (manual, no cableado) | Namespaces de montaje (`unshare`, tmpfs, `open_tree`/`move_mount`/`mount_setattr`), DAC/sticky/`CAP_SYS_ADMIN`, seccomp BPF (`ERRNO`/`KILL_PROCESS`, herencia exec), file capabilities (`CAP_SETFCAP`/exec/`no_new_privs`), nodo `S_IFSOCK` de AF_UNIX, opciones tmpfs y timeouts de futex; marcadores `sandbox: <check> ok`, `sandbox: ok` y `sandbox: status=0`. | ESP, OVMF y `python3`; sin busybox. | `python3 repos/tests/qemu/sandbox-smoke.py esp` |
| `/bin/filemap` y, si existe, la closure de `cache/rootfs` | `filemap-smoke.py` | `FILEMAP` | `mmap` file-backed en tmpfs (con `MAP_SHARED\|PROT_WRITE`, writeback con `msync` y `mprotect` RO->RW) y `CpioFs` (donde `MAP_SHARED\|PROT_WRITE` y `mprotect` RO->RW siguen `EINVAL`); `EINVAL` por offset no alineado; pins compartidos con `/proc/meminfo` y `filemap: share ok`; exige `filemap: shared rw ok`; el kernel actual monta `/usr` como `CpioFs` y valida `filemap: cpio ok`, aunque el smoke sigue aceptando `filemap: cpio skip` como compatibilidad. | Nada obligatorio; sin `CpioFs` solo valida tmpfs. | `python3 repos/tests/qemu/filemap-smoke.py esp` |
| busybox con applets de metadatos (`rm`, `mkdir`, `dd`, `ln`, `mv`, `chmod`, `chown`, `stat`, `readlink`, `touch`) | `fsmeta-smoke.py` | `FSMETA` | Symlink, hard link, rename, chmod, chown y utimensat con `stat`/`readlink`; exige `600:1000:1000:2`, `symbolic link`, destino `a` y mtime `1234567890`; `mkdir` en preparación y `rmdir` sin check explícito. | Fixture busybox y applets; no se omite si faltan. | `python3 repos/tests/qemu/fsmeta-smoke.py esp` |
| `/bin/fsat` | `fsat-smoke.py` | `FSAT` | `openat`/`newfstatat`/`mkdirat`/`symlinkat`/`readlinkat`/`linkat`/`renameat`/`fchmodat`/`fchownat`/`utimensat`/`unlinkat` relativos a un `dirfd` real; `EBADF`, `ENOTDIR` y ruta absoluta con `dirfd` inválido. | Nada; el fixture se empaqueta siempre. | `python3 repos/tests/qemu/fsat-smoke.py esp` |
| `/bin/xattrflock` | `xattrflock-smoke.py` | `XATTRFLOCK` | `fsetxattr`/`fgetxattr`/`flistxattr`/`fremovexattr` y variantes por ruta; `XATTR_CREATE`/`XATTR_REPLACE`, `ENODATA`; `flock` `SH`/`EX`/`NB`/`UN`, `dup` comparte OFD y bloqueo real con `fork`+`pipe`. | Nada; el fixture se empaqueta siempre. | `python3 repos/tests/qemu/xattrflock-smoke.py esp` |
| `/bin/mknod` | `mknod-smoke.py` | `MKNOD` | `mknodat` de FIFO (`S_IFIFO`) y regular (`S_IFREG`), `mknod` absoluto, tipos con `newfstatat`, I/O no bloqueante sobre la FIFO, EOF al cerrar el último escritor y limpieza con `unlinkat`/`AT_REMOVEDIR`. | Nada; el fixture se empaqueta siempre. | `python3 repos/tests/qemu/mknod-smoke.py esp` |
| `/bin/net` | `net-smoke.py` | `NET` | UDP sobre virtio-net legacy: `socket(AF_INET, SOCK_DGRAM)`, `bind(0.0.0.0:0)`, `getsockname`, `sendto` a `10.0.2.2:45678` y `recvfrom` bloqueante con `ping`/`pong`; exige el origen y que el servidor reciba el datagrama. | Servidor UDP del smoke en `0.0.0.0:45678` (puerto libre); el fixture se empaqueta siempre. | `python3 repos/tests/qemu/net-smoke.py esp` |
| `/bin/net` (sin virtio-net) | `e1000e-smoke.py` | `E1000E` | Fallback e1000e: exige `kernel: virtio-net none`, `kernel: e1000e mac=... link=up`, `kernel: dhcp lease ip=10.0.2.15`, `kernel: net device=e1000e`, `cat /etc/resolv.conf` con el nameserver y el UDP echo del builtin `net`. | Puerto UDP 45678 libre; `QEMU` con `-device e1000e`; sin busybox. | `python3 repos/tests/qemu/e1000e-smoke.py esp` |
| ESP sin dispositivos extra (dos arranques) | `iommu-smoke.py` | `IOMMU` (0 por defecto) | Inventario ACPI/DMAR y VT-d: con `-device intel-iommu` exige `kernel: acpi tables=N dsdt=yes|no ssdt=N`, `kernel: iommu dmar units=N` con `N>0` y `kernel: iommu remap ok`; sin el dispositivo acepta `iommu dmar none` o ausencia. Rechaza `acpi error`, `iommu error`, `iommu remap error`, `boot error` y `panic`. | `QEMU` con `q35` e `intel-iommu`; sin busybox. | `python3 repos/tests/qemu/iommu-smoke.py esp` |
| `/bin/tcp` | `tcp-smoke.py` | `TCP` | TCP cliente sobre virtio-net legacy: `socket(AF_INET, SOCK_STREAM)`, `connect` a `10.0.2.2:45679` con reintento `EAGAIN`, `write`/`read` ping/pong y cierre; exige que el servidor reciba el `ping`. | Servidor TCP del smoke en `0.0.0.0:45679` (puerto libre); el fixture se empaqueta siempre. | `python3 repos/tests/qemu/tcp-smoke.py esp` |
| Share 9p temporal (`hello.txt`, `subdir/nested.txt`) | `9p-smoke.py` | `NINEP` | 9p read-write sobre virtio-9p legacy: lectura (`ls`/`cat`/`bb stat`) y fase RW con create/mkdir/symlink/hard link/FIFO/rename/chmod/truncate; verifica el share en el host (contenido, modo `600`, mtime `1234567890`, `nlink = 2`, ausencia de nombres viejos). | QEMU con `virtio-9p-pci` y busybox (`bb` y `bb sh`); sin él falla. | `python3 repos/tests/qemu/9p-smoke.py esp` |
| Share 9p temporal con `root/{lower,upper,work}` y la ESP | `persist-smoke.py` | `PERSIST` | Overlay persistente `/persist` sobre 9p: primer arranque escribe `/persist/file.txt`, el host comprueba `root/upper/file.txt` y que `root/lower` no cambia; segundo arranque lee el archivo. Exige `kernel: persist overlay ok` en ambos arranques. | Busybox (`bb sh`); la matriz omite el paso si falta el fixture o `python3`. | `python3 repos/tests/qemu/persist-smoke.py esp` |
| `cache/xpm/xpm-local` (`bin/xpm`, `lib/`, `share/*.xp`) copiado a `/usr/opt/xpm` | `xpm-smoke.py` | `XPM` | Instalación local de `xpm`: `xpm 0.1.1`, `XPM-VERSION=0`, `XPM-INSTALL=0`, symlink `xaudit-link -> xaudit-hello`, payload `payload` y `XPM-SMOKE-DONE`. | Fixture externo `cache/xpm/xpm-local` y busybox (`bb sh`); la matriz omite el paso si falta el fixture. El smoke individual no hace preflight y falla si la imagen no lleva el bundle o busybox. | `python3 repos/tests/qemu/xpm-smoke.py esp` |
| Repositorio `xaudit` generado desde `cache/xpm/xpm-local/share/xaudit-hello-1.0.0-1-x86_64.xp` y `userland/linux/xpm-net.sh` | `xpm-net-smoke.py` | `XPMNET` | Sincronización, búsqueda e instalación HTTP de `xpm` (F3.2-a/b): servidor local en `0.0.0.0:45680`, `xpm -Sy`, `xpm -Ss xaudit-hello`, instalación de `xaudit-hello`; exige `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, `xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`; verifica binario, symlink, payload y base de datos local; HTTP plano con `sig_level`/`database_sig_level="never"` e inyección en una ESP temporal sin tocar `esp/`. | Fixture externo `cache/xpm/xpm-local`, busybox (`bb sh`) y puerto 45680 libre; la matriz lo omite si falta `python3`, la cache o el fixture busybox. | `python3 repos/tests/qemu/xpm-net-smoke.py esp` |
| `cache/xpm/xpm-aur/bin/xpm-aur`, `xpm-aur.sh` y bibliotecas en `/usr/opt/xpm/lib` | `xpm-aur-smoke.py` | `XPMAUR` | Tier-0 hermético del PIE `xpm-aur 0.1.4`: `--version`, `--help` y marcadores `XPM-AUR-VERSION=0`, `XPM-AUR-HELP=0`, `XPM-AUR-SMOKE-DONE`; no ejecuta RPC AUR ni builds. | `cache/xpm/xpm-aur/bin/xpm-aur`, bibliotecas de `cache/xpm/xpm-local/lib` o `cache/xpm/bundle/lib` y busybox (`bb sh`); la matriz y el script lo omiten si falta el fixture. | `python3 repos/tests/qemu/xpm-aur-smoke.py esp` |
| `gpg` y closure de `cache/rootfs/usr/bin/gpg` + fixtures en `/usr/opt/f3` | `gpg-smoke.py` | `GPG` | Firma GPG buena y manipulada con anillo legacy; exige `Good signature`, `GPG-GOOD=0`, `GPG-BAD=0` y `GPG-SMOKE-DONE`. | `gpg` del host, `ldd`, `cache/rootfs/usr/bin/gpg` y busybox (`bb sh`); se omite si falta alguno. | `python3 repos/tests/qemu/gpg-smoke.py esp` |
| CA local, CA incorrecta, certificado y cliente TLS hermético en `/usr/opt/f3` | `tls-smoke.py` | `TLS` | TLS verificado por HTTPS en `0.0.0.0:45681`: payload servido, `TLS-SMOKE=OK`, `TLS-SMOKE-GOOD=0`, `TLS-SMOKE-BAD-CA=0` y `TLS-SMOKE-DONE`. | `openssl` del host, cliente hermético (`cache/rootfs` o compilado contra OpenSSL), busybox (`bb sh`) y puerto 45681 libre; se omite si falta. | `python3 repos/tests/qemu/tls-smoke.py esp` |
| `/bin/job` | `job-smoke.py` | `JOB` | `SIGSTOP`/`WUNTRACED`, `SIGCONT`/`WCONTINUED`, segundo stop y `SIGKILL` por grupo. | Nada. | `python3 repos/tests/qemu/job-smoke.py esp` |
| builtin `dyn` + `/usr/bin/hello-dyn` + `ld.so` + libc | `dyn-smoke.py` | `DYN` | `ET_DYN`, `PT_INTERP`, auxv, entrada en `ld.so` y salida `hello dynamic`. | Closure dinámica de `cache/rootfs`; preflight del cpio. | `python3 repos/tests/qemu/dyn-smoke.py esp` |
| builtin `bash` + `/usr/bin/bash` + coreutils | `bash-smoke.py` | `BASH` (especial) | bash dinámico, pipe hacia `cat`, `ls`/`head` y salida 0. | Closure de bash/coreutils de `cache/rootfs`; preflight del cpio. | `python3 repos/tests/qemu/bash-smoke.py esp` |
| `/bin/pty` + `/usr/bin/bash` + readline/ncursesw | `pty-smoke.py` | `PTY` | `/dev/ptmx`, `TIOCSPTLCK`/`TIOCGPTN`/`TIOCSCTTY`, `/dev/pts/<N>`, `setsid`/`dup2` y `bash -i`. | Fixture `bin/pty` y closure de bash en la ESP. | `python3 repos/tests/qemu/pty-smoke.py esp` |
| `/bin/ptyjob` + `/usr/bin/bash` + readline/ncursesw | `ptyjob-smoke.py` | `PTYJOB` | `bash -i` sobre PTY: `SIGWINCH` con `trap`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill -9 %1` y `exit`. | `bin/ptyjob` y closure de bash; preflight del cpio. | `python3 repos/tests/qemu/ptyjob-smoke.py esp` |
| `/usr/bin/pthread` + libc + `ld.so` | `pthread-smoke.py` | `PTHREAD` | `pthread_create`/`join`, mutex, condición y contador 20000 con hilos reales. | `gcc`/`cc` y `cache/rootfs`; si falta el fixture, la matriz lo omite. | `python3 repos/tests/qemu/pthread-smoke.py esp` |
| Disco raw temporal de 1 MiB con `KERNEL0!` y virtio-rng | `virtio-smoke.py` | `VIRTIO` | virtio-blk legacy: capacidad 2048, sector 0 y self-test de solo lectura; RNG inicializado. | Nada; crea y borra su disco. | `python3 repos/tests/qemu/virtio-smoke.py esp` |
| Imagen ext4 temporal de 16 MiB con `hello.txt` y `subdir/` | `ext4-smoke.py` | `EXT4` | Montaje ext4 read-only en `/mnt`, `ls /mnt`, `cat /mnt/hello.txt` y salida. | `mkfs.ext4`; sin él se omite con aviso. | `python3 repos/tests/qemu/ext4-smoke.py esp` |
| Dos imágenes de 32 MiB: MBR y GPT con ext4 en la primera partición | `partition-smoke.py` | `PARTITION` | Tabla MBR/GPT, geometría, magic ext4, montaje de la primera partición en `/mnt`, lectura y, con busybox, `/dev/vda1` como block special file y montaje por fuente en `/mnt2`. | `sfdisk`, `sgdisk` y `mkfs.ext4`; sin ellos se omite. Busybox es opcional: sin él se omiten los checks de `/dev/vda1`. | `python3 repos/tests/qemu/partition-smoke.py esp` |
| Demo overlay del kernel + busybox | `overlay-smoke.py` | `OVERLAY` | Lower `hello.txt`/`dir`, copy-up con `echo >`, symlink/readlink/`stat %F`, chmod 640, chown 1000:1000, `touch @1234567890` sobre archivo/directorio del lower, set/remove de xattr (`user.k`), hard link con `nlink` 2→1 y `cat`, rename de fichero con comprobación del nombre viejo, y whiteout tras `rm` (ENOENT). | Fixture busybox (`bb sh` y applet `setfattr`); no usa loop ni root. | `python3 repos/tests/qemu/overlay-smoke.py esp` |
| Framebuffer de la ESP | `cargo xtask screenshot` | `SCREENSHOT` | Consola monocroma con píxeles de texto (sin bandas de color). | `cargo`, QEMU/OVMF; siempre usa `esp/`. | `cargo xtask screenshot` |
| Rootfs F6 (`cache/f6/arch-rootfs.img`) y probes del laboratorio | `mesa-smoke.py` | — (manual, no cableado) | EGL/GLES llvmpipe: `mesa-probe: OK`, `mesa-lab: OK` (pasa con 4 GiB y 1024 VMAs; evidencia original con 1 GiB). | QEMU/OVMF, `cache/f6/arch-rootfs.img` (2 GiB), KVM recomendado; `ROOTFS_BUS=virtio` o `nvme`. | `python3 repos/tests/qemu/mesa-smoke.py esp` |
| Rootfs F6 y systemd 262 de laboratorio | `wayland-smoke.py` | — (manual, no cableado) | `logind`/`seat0`, `systemd --user`, D-Bus de usuario, `XDG_RUNTIME_DIR`, `weston --backend=headless`, `wayland-info`, `wl_shm_probe`; marcadores `WLCHK-*=ok` (pasa con `WAYLAND_SMOKE_SHIM=0`). | Imagen F6, `virtio-gpu-pci`/teclado/ratón (opcional `WAYLAND_SMOKE_DEVICES=0`); shim desactivado por defecto (`WAYLAND_SMOKE_SHIM=0`). | `python3 repos/tests/qemu/wayland-smoke.py esp` |
| ESP + OVMF Secure Boot + herramientas locales | `secureboot-smoke.py` | — (manual, no cableado) | PE sin firmar rechazado, PE firmado con initramfs externo o embebido arranca a userland; `sbverify` acepta/rechaza correctamente; con `SB_KBI=1` (por defecto) arranca el KBI firmado si hay `build-kbi.sh`, `initramfs.cpio`, `objcopy` y `objdump`; logs en `cache/sb/logs/`. | `OVMF_CODE.secboot.4m.fd`, `openssl`, `sbsign`/`sbverify`, `virt-fw-vars` (o `SB_TOOLS_DIR`); `objcopy`/`objdump` opcionales para KBI; `SB_STRICT=1` y `SB_KEEP=1` opcionales. | `python3 repos/tests/qemu/secureboot-smoke.py esp` |
| OVMF + `swtpm` (`tpm-crb`) | `tpm-smoke.py` | — (manual, no cableado) | ACPI TPM2 CRB leída por QMP, comandos TPM2 en `swtpm`, arranque sin regresión, `kernel: acpi tpm2 rev=`, `kernel: tpm2 ready`, `kernel: tpm2 pcr16 extend ok`, `/sys/class/tpm/tpm0` (`10:224`, versión 2) y `/dev/tpm0`; logs en `cache/sb/logs/` (`tpm-boot.log`, `tpm-swtpm.log`, `tpm-acpi.txt`). | `swtpm`, OVMF, QEMU; `TPM_WORK_DIR`/`TPM_STATE_DIR`/`TPM_LOG_DIR`, `TPM_STRICT=1`/`TPM_KEEP=1` opcionales. | `python3 repos/tests/qemu/tpm-smoke.py esp` |

`userland/linux/hello.rs` es el fixture de compatibilidad con `int 0x80`; no tiene smoke de consola propio: `build.sh` (ejecutado con `KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`) lo compila y valida entry, segmentos y `.bss`.

`BASH` es una variable especial de bash: `BASH=0` debe exportarse en el entorno
del comando (`BASH=0 bash repos/tests/qemu/matrix-smoke.sh`), porque el
script recupera el valor original desde `/proc/$$/environ`. `KVM` solo controla
el segundo boot smoke; el paso TCG no se omite.

## 4. Cómo funciona la matriz

La matriz se ejecuta con:

```bash
bash repos/tests/qemu/matrix-smoke.sh
```

Pasos, en orden:

1. Comprueba que la imagen y `qemu-system-x86_64` existen.
2. Boot smoke con `ACCEL=tcg`.
2a. KBI embebido (`kbi-smoke.sh`) con `ACCEL=tcg` salvo `KBI=0`.
2b. KMA-M0..M3 con `ACCEL=tcg` si `KMA=1` (con `SMP=1`, `-smp 4`).
2c. Parking de APs TCG (`smp-park-smoke.py`, `CPUS=4`) y KVM (`CPUS=4,12,16`) salvo `SMP=0`.
3. Boot smoke con `ACCEL=kvm` si `/dev/kvm` existe y es legible/escritible;
   `KVM=0` lo omite. Si el dispositivo existe pero no es accesible, la matriz
   falla en vez de continuar; tras el boot KVM repite el parking de APs.
4. fbcon, drm, gpu, compositor, input, xhci input si `XHCI=1`, virtio, ext4,
   ext4 rw, AML poweroff, nvme si `NVME=1`, iommu si `IOMMU=1` (e `iommu-ir`
   con `IOMMU_IR=1`), partition, overlay, interactivo, ash, signal, poll,
   preempt, fpu, high, filemap, fsmeta, fsat, xattrflock, mknod, dhcp, net,
   tcp, e1000e si `E1000E=1`, tcp-server, 9p, persist, xpm, xpm-net, xpm-aur,
   gpg, tls, job, dyn, bash, pty, ptyjob y pthread, todos con `ACCEL=tcg` y
   el mismo `TIMEOUT` (salvo partition, iommu, persist y xpm/xpm-net, que
   aplican o definen timeouts propios: 90 s en script para nets/iommu/nvme y
   240 s para xpm/xpm-net si no se define `TIMEOUT`; la matriz les pasa su
   `TIMEOUT`).
   `fsmeta` va después de `filemap` y antes de `fsat`; no hace preflight de
   busybox, así que si falta el fixture falla en vez de omitirse. `fsat`,
   `xattrflock`, `mknod`, `dhcp`, `net`, `tcp`, `e1000e`, `tcp-server`, `9p`,
   `persist`, `xpm`, `xpm-net`, `xpm-aur`, `gpg` y `tls` van entre `fsmeta` y
   `job`; `net`/`tcp` usan virtio-net legacy, la red user-mode de QEMU y los
   puertos 45678/45679 del host, y no necesitan busybox ni `cache/rootfs`.
   `xpm-net` usa la misma red y virtio-net legacy con el puerto 45680: sirve
   un repositorio local `xaudit`, instala `xaudit-hello` por HTTP plano
   (`sig_level`/`database_sig_level="never"`) y exige
   `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`,
   `XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0` y
   `XPM-NET-SMOKE-DONE`; requiere `cache/xpm/xpm-local` y busybox (`bb sh`).
   `xpm-aur` inyecta el PIE externo y sus bibliotecas en una ESP temporal y
   exige `--version`, `--help` y los marcadores `XPM-AUR-*`; `gpg` y `tls`
   usan fixtures locales y puertos/piezas propias sin salir a Internet. `9p`
   usa virtio-9p legacy, ejecuta la fase de lectura y la fase RW y no hace
   preflight de busybox: `bb` y `bb sh` son obligatorios y, sin `/bin/busybox`,
   falla. `persist` reutiliza virtio-9p legacy con dos arranques y requiere
   busybox. `xpm`, `xpm-net`, `xpm-aur`, `gpg` y `tls` usan fixtures externos
   o de `cache/rootfs`; la matriz los omite si faltan.
5. Screenshot con `cargo xtask screenshot` salvo `SCREENSHOT=0`.

Los logs de boot quedan en `target/kernel-tests/boot-smoke-tcg.log` y
`target/kernel-tests/boot-smoke-kvm.log`, con copias temporales de OVMF en el
mismo directorio. Los demás smokes anuncian su progreso por stdout y, al fallar,
imprimen las últimas 40 líneas de la consola serie y el `stderr` de QEMU; la
excepción es `fsmeta-smoke.py`, que solo imprime el check que falta. En los
smokes individuales, `SERIAL_LOG=<ruta>` guarda la consola cruda; la matriz usa
sus propios logs.

Variables de control:

- `SCREENSHOT`, `FBCON`, `DRM`, `GPU`, `COMPOSITOR`, `INPUT`, `VIRTIO`,
  `EXT4`, `EXT4RW`, `AML`, `PARTITION`, `OVERLAY`, `INTERACTIVE`, `ASH`,
  `SIGNAL`, `POLL`, `PREEMPT`, `FPU`, `HIGH`, `FILEMAP`, `FSMETA`, `FSAT`,
  `XATTRFLOCK`, `MKNOD`, `DHCP`, `NET`, `TCP`, `TCPSRV`, `NINEP`, `PERSIST`,
  `XPM`, `XPMNET`, `XPMAUR`, `GPG`, `TLS`, `JOB`, `DYN`, `BASH`, `PTY`,
  `PTYJOB`, `PTHREAD`: `1` por defecto; `0` omite el paso.
- `KVM`, `SMP`, `KBI`, `IOMMU_IR`: `1` por defecto; `KVM=0` evita el boot KVM
  aunque exista `/dev/kvm`, `SMP=0` omite el parking de APs y `KBI=0` omite el
  KBI embebido.
- `KMA`, `XHCI`, `NVME`, `IOMMU`, `E1000E`: `0` por defecto; `1` añade el
  smoke correspondiente (el de IOMMU arranca dos veces, con y sin
  `-device intel-iommu`).
- `TIMEOUT`: segundos por sesión (60 por defecto en la matriz). Valores por
  defecto de los scripts si no se define: 90 s en `fsmeta`, `dhcp`, `net`,
  `tcp`, `tcp-server`, `e1000e`, `9p`, `gpu`, `compositor`, `input` y
  `xhci-input`; `iommu-smoke.py` 90 s por arranque e `iommu-ir-smoke.py` 120 s
  por arranque; `nvme-smoke.py`, `partition-smoke.py` y `persist-smoke.py`
  usan 60 s (los dos últimos por arranque); `xpm`, `xpm-net` y `xpm-aur` 240 s;
  `gpg` y `tls` 180 s. La matriz les pasa su `TIMEOUT` cuando aplica.
- `QEMU`, `OVMF_CODE`, `OVMF_VARS`, `CARGO`: binario y firmware alternativos.
- **No cableados en la matriz**: `matrix-smoke.sh` no define variables `MESA`,
  `WAYLAND`, `SECUREBOOT`, `TPM` ni `SANDBOX` y no ejecuta `sandbox-smoke.py`;
  estos smokes se lanzan a mano con
  `python3 repos/tests/qemu/<script>.py esp`. No hay CI remoto.
  `mesa-smoke.py` y `wayland-smoke.py` pasan en el laboratorio (sin shim por
  defecto); sus variables propias están en `qemu/README.md` y en
  [`tecnica/03-smokes/06-wayland-mesa.md`](../tecnica/03-smokes/06-wayland-mesa.md)
  y [`tecnica/03-smokes/05-red-seguridad-consola.md`](../tecnica/03-smokes/05-red-seguridad-consola.md).

Tiempos orientativos en una máquina de desarrollo (no son un contrato):

| Paso | Orden de magnitud |
|---|---|
| Boot TCG | 10-25 s |
| Boot KVM | 3-10 s |
| Shell, ash, signal, poll, pty, ptyjob o bash | 10-40 s |
| preempt, fpu, high, filemap, fsmeta, fsat, xattrflock, mknod, net, tcp, 9p, persist, xpm, xpm-net, job, dyn o pthread | 10-35 s |
| virtio, ext4, partition u overlay | 15-60 s |
| Screenshot | 10-20 s |
| Matriz completa en TCG | varios minutos |

El límite duro es `TIMEOUT` por sesión: un paso que lo agota falla, aunque el
guest siga vivo. Sube `TIMEOUT` solo para diagnosticar; no lo uses para ocultar
un cuelgue.

