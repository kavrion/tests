# CI — matriz local y variables

[← Índice](../../README.md) · [Anterior: requisitos y checkout](02-requisitos-y-checkout.md) · [Siguiente: líneas serie y screenshot →](04-lineas-serie-y-screenshot.md)

## 4. Matriz local

```bash
# Fixtures Linux: fuentes en repos/tests/userland/linux/; build.sh sin gate
# sale rc=2, así que el build explícito es obligatorio antes de los smokes.
KAVRION_ABI=linux bash repos/tests/userland/build.sh
# o: KAVRION_BUILD_LINUX_FIXTURES=1 bash repos/tests/userland/build.sh

# TCG + KVM (si /dev/kvm) + interactivo + screenshot.
bash repos/tests/qemu/matrix-smoke.sh

# Solo boot, sin screenshot (paso local de humo).
SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh

# Matriz sin pasos concretos (cada variable 0 omite el suyo; los pasos que
# son 0 por defecto, como XHCI/NVME/IOMMU/E1000E/KMA, se activan con 1).
VIRTIO=0 bash repos/tests/qemu/matrix-smoke.sh
EXT4=0 bash repos/tests/qemu/matrix-smoke.sh
PARTITION=0 bash repos/tests/qemu/matrix-smoke.sh
OVERLAY=0 bash repos/tests/qemu/matrix-smoke.sh
INTERACTIVE=0 bash repos/tests/qemu/matrix-smoke.sh
ASH=0 bash repos/tests/qemu/matrix-smoke.sh
SIGNAL=0 bash repos/tests/qemu/matrix-smoke.sh
POLL=0 bash repos/tests/qemu/matrix-smoke.sh
PREEMPT=0 bash repos/tests/qemu/matrix-smoke.sh
FPU=0 bash repos/tests/qemu/matrix-smoke.sh
HIGH=0 bash repos/tests/qemu/matrix-smoke.sh
FILEMAP=0 bash repos/tests/qemu/matrix-smoke.sh
MKNOD=0 bash repos/tests/qemu/matrix-smoke.sh
DHCP=0 bash repos/tests/qemu/matrix-smoke.sh
NET=0 bash repos/tests/qemu/matrix-smoke.sh
TCP=0 bash repos/tests/qemu/matrix-smoke.sh
TCPSRV=0 bash repos/tests/qemu/matrix-smoke.sh
NINEP=0 bash repos/tests/qemu/matrix-smoke.sh
PERSIST=0 bash repos/tests/qemu/matrix-smoke.sh
XPM=0 bash repos/tests/qemu/matrix-smoke.sh
XPMNET=0 bash repos/tests/qemu/matrix-smoke.sh
XPMAUR=0 bash repos/tests/qemu/matrix-smoke.sh
GPG=0 bash repos/tests/qemu/matrix-smoke.sh
TLS=0 bash repos/tests/qemu/matrix-smoke.sh
DYN=0 bash repos/tests/qemu/matrix-smoke.sh
BASH=0 bash repos/tests/qemu/matrix-smoke.sh
PTY=0 bash repos/tests/qemu/matrix-smoke.sh
PTHREAD=0 bash repos/tests/qemu/matrix-smoke.sh

# Solo el smoke de mmap file-backed (tmpfs + CpioFs del initramfs).
python3 repos/tests/qemu/filemap-smoke.py

# Solo el smoke UDP (F3.2; puerto 45678 libre).
python3 repos/tests/qemu/net-smoke.py

# Solo el smoke TCP cliente (F3.2; puerto 45679 libre).
python3 repos/tests/qemu/tcp-smoke.py

# Solo el smoke 9p read-write (F3.3-c; share host0 en /host).
python3 repos/tests/qemu/9p-smoke.py

# Solo el smoke de overlay persistente sobre 9p (F3.4; dos arranques).
python3 repos/tests/qemu/persist-smoke.py

# Solo el smoke de instalación local de xpm (F3.4; requiere cache/xpm/xpm-local).
python3 repos/tests/qemu/xpm-smoke.py

# Solo el smoke de sincronización/búsqueda/instalación HTTP de xpm (F3.2-a/b;
# requiere cache/xpm/xpm-local, busybox y el puerto 45680 libre).
python3 repos/tests/qemu/xpm-net-smoke.py

# Solo xpm-aur tier 0, firmas GPG y TLS verificado.
python3 repos/tests/qemu/xpm-aur-smoke.py
python3 repos/tests/qemu/gpg-smoke.py
python3 repos/tests/qemu/tls-smoke.py

# Solo el smoke dinámico (hello-dyn + ld.so; requiere el Bloque 3).
python3 repos/tests/qemu/dyn-smoke.py

# Solo el smoke de bash/coreutils dinámicos (requiere el Bloque 4).
python3 repos/tests/qemu/bash-smoke.py

# Solo el smoke de PTY y bash -i (requiere el Bloque 6).
python3 repos/tests/qemu/pty-smoke.py

# Solo el smoke de pthread (requiere el Bloque 7).
python3 repos/tests/qemu/pthread-smoke.py

# Solo el smoke virtio legacy (disco temporal de 1 MiB + virtio-rng).
python3 repos/tests/qemu/virtio-smoke.py

# Solo el smoke ext4 read-only sobre virtio-blk (imagen real de 16 MiB).
python3 repos/tests/qemu/ext4-smoke.py

# Solo el smoke MBR/GPT de la primera partición (dos imágenes de 32 MiB).
python3 repos/tests/qemu/partition-smoke.py

# Solo el smoke de la demo overlay (lower, copy-up y whiteout; necesita busybox).
python3 repos/tests/qemu/overlay-smoke.py

# Forzar solo TCG en una máquina con KVM.
KVM=0 bash repos/tests/qemu/matrix-smoke.sh

# Matriz de release completa (host + TCG + KVM si hay /dev/kvm y rootfs).
scripts/ci-release-matrix.sh

# Matriz de release con opciones completas y tarball de fuentes.
FULL=1 DIST=1 scripts/ci-release-matrix.sh
```

`scripts/ci-release-matrix.sh` es el ejecutor de matriz de release del
workspace. No usa `git` ni requiere `sudo`; escribe un log por paso en
`cache/logs/release-matrix-<timestamp>` (o en `LOG_DIR` si se define), imprime
un resumen `PASS/FAIL/SKIP` y devuelve código distinto de cero si algo falla.
Variables principales:

| Variable | Defecto | Uso |
|---|---|---|
| `DIST` | `0` | `1` ejecuta `CARGO_NET_OFFLINE=true cargo xtask dist --release` |
| `FULL` | `0` | `1` activa las opciones completas de `matrix-smoke.sh` (`SMP`, `KMA`, `NVMe`, `xHCI`, `e1000e`, `IOMMU`, `AML`) y deja `SECUREBOOT`/`TPM` a `1` salvo override |
| `SECUREBOOT` | `0` | `1` ejecuta `secureboot-smoke.py` en KVM si hay firmware Secure Boot y herramientas (`openssl`, `sbsign`, `sbverify`, `virt-fw-vars` en `PATH` o `cache/tools/root`) |
| `TPM` | `0` | `1` ejecuta `tpm-smoke.py` en KVM si hay `swtpm` |
| `LOG_DIR` | `cache/logs/release-matrix-<timestamp>` | Directorio de logs y resumen |
| `TIMEOUT` | `120` | Timeout de smokes TCG (`poll`, `filemap`, `pty`, `ptyjob`, `matrix-smoke.sh`) |
| `KVM_TIMEOUT` | `300` | Timeout de F6 contenedor y Mesa |
| `KVM_LOGIN_TIMEOUT` | `900` | Timeout de F6 login serie sin contenedor |
| `MESA_TIMEOUT` | `KVM_TIMEOUT` | Timeout de `mesa-smoke.py` |
| `WAYLAND_TIMEOUT` | `300` | Timeout de `wayland-smoke.py` |
| `SB_TIMEOUT` / `TPM_TIMEOUT` | `90` | Timeouts de los smokes Secure Boot y TPM |
| `ROOTFS_IMG` | `cache/f6/arch-rootfs.img` | Imagen ext4 del laboratorio F6 |
| `ROOTFS_BUS` | `virtio` | Bus del rootfs F6 (`virtio` o `nvme`) |
| `SKIP_ROOTFS` | `0` | `1` omite los cuatro smokes KVM de rootfs F6 (`f6-container`, `f6-login`, `mesa`, `wayland`) |
| `SCREENSHOT` | `0` | `1` deja que `matrix-smoke.sh` ejecute `cargo xtask screenshot` |

La matriz TCG del script ejecuta `poll-smoke.py`, `filemap-smoke.py`,
`pty-smoke.py` y `ptyjob-smoke.py` (estos dos solo si el initramfs contiene la
closure dinámica de `cache/rootfs`) y `matrix-smoke.sh` con `KVM=0`,
`SCREENSHOT=0` y flags seguros según los fixtures presentes: sin closure
desactiva `DYN`, `BASH`, `PTY`, `PTYJOB` y `PTHREAD`; sin `bin/busybox` en el
cpio desactiva `ASH`, `OVERLAY`, `SIGNAL`, `FSMETA`, `NINEP`, `PERSIST`,
`XPMNET` y `XPMAUR`; sin `cache/xpm/xpm-local` desactiva `XPM`, `XPMNET` y
`XPMAUR`. Los smokes KVM solo se ejecutan si `/dev/kvm` es legible y
escribible y existe `cache/f6/arch-rootfs.img`; si faltan, se marcan `SKIP`.

| Variable | Defecto | Uso |
|---|---|---|
| `SCREENSHOT` | `1` | `0` omite `cargo xtask screenshot` |
| `KBI` | `1` | `0` omite el KBI embebido |
| `KMA` | `0` | `1` ejecuta KMA-M0..M3 |
| `SMP` | `1` | `0` omite el parking de APs |
| `FBCON` | `1` | `0` omite el smoke fbcon |
| `DRM` | `1` | `0` omite el smoke DRM |
| `GPU` | `1` | `0` omite el smoke virtio-gpu |
| `COMPOSITOR` | `1` | `0` omite el smoke compositor |
| `INPUT` | `1` | `0` omite el smoke virtio-input |
| `XHCI` | `0` | `1` añade el fallback xHCI |
| `OVERLAY` | `1` | `0` omite el smoke overlay; sin fixture busybox se omite igualmente |
| `INTERACTIVE` | `1` | `0` omite el smoke interactivo |
| `ASH` | `1` | `0` omite el smoke ash; sin fixture busybox se omite igualmente |
| `SIGNAL` | `1` | `0` omite el smoke de señales y Ctrl-C |
| `POLL` | `1` | `0` omite el smoke de poll/epoll bloqueante |
| `PREEMPT` | `1` | `0` omite el smoke de preempción por timer |
| `FPU` | `1` | `0` omite el smoke de estado FPU/SSE2 por tarea |
| `HIGH` | `1` | `0` omite el smoke de la región alta de usuario |
| `FILEMAP` | `1` | `0` omite el smoke de `mmap` file-backed (tmpfs + `CpioFs`) |
| `FSMETA` | `1` | `0` omite el smoke de metadatos/enlaces en tmpfs |
| `FSAT` | `1` | `0` omite el smoke de `*at` con dirfd real |
| `XATTRFLOCK` | `1` | `0` omite el smoke de xattrs y flock |
| `MKNOD` | `1` | `0` omite el smoke de `mknod`/FIFO |
| `DHCP` | `1` | `0` omite el smoke DHCP del arranque |
| `NET` | `1` | `0` omite el smoke UDP sobre virtio-net; también falla si el puerto 45678 está ocupado |
| `TCP` | `1` | `0` omite el smoke TCP cliente sobre virtio-net; también falla si el puerto 45679 está ocupado |
| `E1000E` | `0` | `1` añade el fallback e1000e |
| `TCPSRV` | `1` | `0` omite el smoke TCP servidor; requiere el fixture `tcp-server.elf` y el puerto 45682 libre |
| `NINEP` | `1` | `0` omite el smoke 9p read-write; sin busybox (`bb`/`bb sh`) falla |
| `PERSIST` | `1` | `0` omite el smoke de overlay persistente `/persist`; sin fixture busybox se omite |
| `XPM` | `1` | `0` omite la instalación local de `xpm`; sin `cache/xpm/xpm-local` se omite |
| `XPMNET` | `1` | `0` omite la sincronización/búsqueda/instalación HTTP de `xpm` (F3.2-a/b); sin cache, busybox o `python3` se omite; falla si el puerto 45680 está ocupado |
| `XPMAUR` | `1` | `0` omite el smoke tier 0 de `xpm-aur`; sin binario, bibliotecas o busybox se omite |
| `GPG` | `1` | `0` omite el smoke de firmas GPG; sin `gpg`/`ldd`/cache o busybox se omite |
| `TLS` | `1` | `0` omite el smoke TLS verificado; sin `openssl`, cliente hermético o busybox se omite; falla si el puerto 45681 está ocupado |
| `DYN` | `1` | `0` omite el smoke dinámico (`hello-dyn` + `ld.so`) |
| `BASH` | `1` | `0` omite el smoke de bash/coreutils dinámicos; se pasa en el entorno (`BASH=0 bash ...`) porque bash sobrescribe la variable |
| `PTY` | `1` | `0` omite el smoke de `/dev/ptmx`, `/dev/pts/<N>` y `bash -i` |
| `PTHREAD` | `1` | `0` omite el smoke de pthread (create/join, mutex y condición); sin fixture C se omite igualmente |
| `VIRTIO` | `1` | `0` omite el smoke virtio legacy (blk + rng) |
| `EXT4` | `1` | `0` omite el smoke ext4 read-only; también se omite sin `mkfs.ext4` |
| `EXT4RW` | `1` | `0` omite el smoke ext4 read-write acotado; también se omite sin `mkfs.ext4` |
| `AML` | `1` | `0` omite el smoke AML/poweroff |
| `NVME` | `0` | `1` añade NVMe real (`NVME=1` validado); se omite sin `mkfs.ext4` o dispositivo `nvme` |
| `IOMMU` | `0` | `1` añade ACPI/DMAR/VT-d; se omite sin `intel-iommu` |
| `IOMMU_IR` | `1` | `0` omite `iommu-ir` cuando `IOMMU=1` |
| `PARTITION` | `1` | `0` omite el smoke MBR/GPT; también se omite sin `sfdisk`, `sgdisk` o `mkfs.ext4` |
| `KVM` | `1` | `0` no prueba KVM aunque exista `/dev/kvm` |
| `TIMEOUT` | `60` | segundos por sesión; la matriz lo pasa a los smokes que lo aceptan. Por defecto de script: 90 s en `fsmeta`, `dhcp`, `net`, `tcp`, `tcp-server`, `e1000e`, `9p`, `gpu`, `compositor`, `input` y `xhci-input`; 60 s en `nvme`, `partition`/`persist` por arranque y `sandbox`; 90/120 s por arranque en `iommu`/`iommu-ir`; 240 s en `xpm`/`xpm-net`/`xpm-aur`/`mesa`; 180 s en `gpg`/`tls` y `f6-rootfs` por intento; 300 s en `wayland` |
| `QEMU` | `qemu-system-x86_64` | binario de QEMU |
| `OVMF_CODE` | ruta Arch | firmware UEFI |
| `OVMF_VARS` | ruta Arch | variables UEFI |

Los logs de `matrix-smoke.sh` quedan en:

```text
target/kernel-tests/boot-smoke-tcg.log
target/kernel-tests/boot-smoke-kvm.log   # solo si se ejecutó KVM
```

El screenshot escribe `/tmp/kernel-screenshot.ppm` y
`/tmp/kernel-screenshot-serial.log`. El paso screenshot siempre usa `esp/`
(comportamiento de `cargo xtask screenshot`), aunque pases otra `IMAGE`; usa
`SCREENSHOT=0` si no aplica.

Los smokes virtio, ext4, partition, overlay, interactivo, ash, signal, poll,
preempt, fpu, high, filemap, fsmeta, fsat, xattrflock, mknod, net, tcp, 9p,
persist, xpm, xpm-net, job, dyn, bash, pty, ptyjob y pthread no escriben un log
propio: anuncian su progreso por stdout
y, si fallan, imprimen las últimas 40 líneas de la consola serie (y el
`stderr` de QEMU) por stderr. `SERIAL_LOG=<ruta>` guarda la consola cruda en
todos ellos.

