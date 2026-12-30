# qemu — requisitos, laboratorio, KMA y KBI

[← Índice](../README.md) · [Siguiente: catálogo de smokes →](02-smokes.md)

## Requisitos

- `qemu-system-x86_64` con máquina `q35`.
- OVMF/edk2:
  - Arch: `edk2-ovmf`; por defecto se usan
    `/usr/share/edk2/x64/OVMF_CODE.4m.fd` y `OVMF_VARS.4m.fd`.
  - Debian/Ubuntu: exporta `OVMF_CODE` y `OVMF_VARS` si están en otra ruta.
- Una ESP preparada con `EFI/BOOT/BOOTX64.EFI` e `initramfs.cpio`, o solo con
  el KBI (`BOOTX64.EFI` con la sección `.kavrion`); `cargo xtask image` genera
  la ESP normal en `esp/` y `build-kbi.sh` construye el KBI. Los fixtures
  Linux fuente viven en `repos/tests/userland/linux/` y `build.sh` está
  gateado: por defecto sale rc=2 sin compilar ni empaquetar; para generar
  `initramfs.cpio` y `build/compositor.elf` hay que ejecutar
  `KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
  `KAVRION_BUILD_LINUX_FIXTURES=1 bash repos/tests/userland/build.sh`). Los
  scripts de la raíz de `userland/` son enlaces simbólicos a `linux/`.
- `qemu-img` y una ISO live para `ps2-tui-smoke.py` (prueba el teclado PS/2/VGA sobre el TUI de `xinstall`; por defecto usa la última ISO bajo `out/`).
- `python3` para los smokes interactivos, kmod KMA, fbcon, drm, gpu, compositor, virtio, ext4, nvme, partition,
  overlay, ash, signal, poll, preempt, fpu, high, filemap, fsmeta, fsat, xattrflock,
  mknod, dhcp, net, tcp, e1000e, tcp-server, 9p, persist, xpm, xpm-net,
  xpm-aur, gpg, tls, job, dyn, bash, pty, ptyjob y pthread. `matrix-smoke.sh` los omite con
  un aviso si falta, salvo que se haya pedido explícitamente el paso
  interactivo.
- Red user-mode de QEMU y los puertos 45678 (UDP), 45679 (TCP), 45680 (HTTP)
  y 45681 (HTTPS) libres en el host para `net-smoke.py`, `tcp-smoke.py`,
  `e1000e-smoke.py`, `tcp-server-smoke.py`, `xpm-net-smoke.py` y
  `tls-smoke.py`. `e1000e-smoke.py` usa el dispositivo `e1000e` estándar de
  QEMU y no necesita virtio-net. No hace falta
  conexión externa: el DHCP integrado de QEMU asigna `10.0.2.15/24` al guest y
  publica la puerta de enlace `10.0.2.2` y el DNS `10.0.2.3`; el kernel aplica
  el lease al arrancar, soporta renovación/rebinding T1/T2 y conserva esa
  configuración estática como fallback si la sonda DHCP no recibe ACK. Los
  smokes de red son herméticos: no salen a Internet ni usan DNS externo.
- QEMU con `virtio-9p-pci` para `9p-smoke.py` y `persist-smoke.py`; usan un
  share temporal read-write y lo verifican en el host. `persist-smoke.py` hace
  dos arranques y necesita busybox (`bb sh`); la matriz lo omite si falta el
  fixture o `python3`.
- `cache/xpm/xpm-local` (fixture externo del workspace) para `xpm-smoke.py` y
  `xpm-net-smoke.py`: aporta `bin/xpm`, las bibliotecas de `lib/` y el paquete
  `share/*.xp`; los scripts `userland/linux/xpm-local.sh` y `userland/linux/xpm-net.sh` sí
  están versionados. `build.sh` copia el bundle y `xpm-local.sh` a
  `/usr/opt/xpm`; `xpm-net.sh` lo inyecta su smoke en una copia temporal del
  initramfs. Ambos smokes ejecutan `bb sh`, así que necesitan busybox. Si el
  directorio no existe, `build.sh` genera el cpio sin él y la matriz omite
  `xpm` y `xpm-net`; el smoke individual de `xpm` no hace preflight y falla si
  la imagen no lleva el bundle o `/bin/busybox`, y el de `xpm-net` se omite si
  falta la cache o el fixture busybox.
- `cache/xpm/xpm-aur/bin/xpm-aur` (fixture externo del workspace) para
  `xpm-aur-smoke.py`: es el binario PIE dinámico `xpm-aur 0.1.4` (unos
  7.46 MiB), no versionado. Sus dependencias `liblzma.so.5` y `libgcc_s.so.1`
  salen de `cache/xpm/xpm-local/lib` o, si falta, de `cache/xpm/bundle/lib`;
  el smoke las inyecta solo cuando la imagen no las lleva ya en
  `/usr/opt/xpm/lib`. El loader `ld-linux-x86-64.so.2` y `libc.so.6` deben
  venir de la closure de `cache/rootfs` en el initramfs. Si falta el binario,
  el smoke se omite con código 0; si falta alguna biblioteca en ambas caches,
  también se omite con un motivo preciso.
- `gpg` del host, `ldd` y `cache/rootfs/usr/bin/gpg` para `gpg-smoke.py`:
  genera una clave RSA desechable en un `GNUPGHOME` temporal con fecha
  falsificada (2020-01-01), exporta un `pubring.gpg` legado (sin
  keyboxd/common.conf), firma un payload y prepara una copia manipulada. El
  smoke inyecta `gpg`, su closure `ldd` desde `cache/rootfs` y los fixtures en
  una ESP temporal; el guest copia el anillo a `/tmp`, ejecuta `gpg --verify`
  sobre los datos buenos (código 0 y `Good signature`) y exige el rechazo de
  los manipulados. Se omite con código 0 si falta `gpg` del host, la cache,
  `ldd`, `python3` o busybox.
- `openssl` y `ldd` del host para `tls-smoke.py`: genera una CA, una CA
  incorrecta y un certificado de servidor para `IP:10.0.2.2` con validez
  retrasada a 2020-01-01, y sirve un payload por HTTPS en `0.0.0.0:45681` con
  Python `ssl`.
  El cliente del guest se elige por orden: `openssl`, `gnutls-cli` o `python3`
  de `cache/rootfs`; si no hay ninguno, se compila en el host un cliente C
  pequeño contra OpenSSL (`-lssl -lcrypto`) y se inyecta con su closure `ldd`.
  Sin cliente hermético (ni toolchain/headers de OpenSSL) el smoke se omite con
  el motivo. El puerto 45681 debe estar libre.
- `gcc` o `cc` (opcional) para compilar el fixture C `userland/linux/pthread.c` con
  `-O2 -pthread`; sin compilador, `build.sh` lo omite con el aviso
  `pthread: fixture omitido (sin gcc)` y la matriz omite el paso pthread. El
  build debe ejecutarse con el gate Linux explícito
  (`KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`).
- `cache/rootfs` (fixture del workspace, fuera de este repo) para que el cpio
  incluya `usr/bin/hello-dyn`, la closure de bash/coreutils y las bibliotecas
  del `CpioFs`; si no existe, `build.sh` genera el initramfs sin esa closure y
  `filemap` imprime `filemap: cpio skip`, que el smoke acepta. `dyn-smoke.py`,
  `bash-smoke.py` y `pty-smoke.py` son más estrictos: inspeccionan el cpio y
  fallan con un mensaje claro si faltan `usr/bin/hello-dyn`,
  `lib64/ld-linux-x86-64.so.2` o `usr/lib/libc.so.6`, o la closure de bash
  (`usr/bin/bash`, `libreadline.so.8`, `libncursesw.so.6`, `libcap.so.2`, los
  coreutils `cat`/`ls`/`head` y el intérprete). `pty-smoke.py` exige además
  `bin/pty` (lo empaqueta `build.sh` siempre) y la closure de bash para
  `bash -i`. `pthread-smoke.py` exige `usr/bin/pthread` (solo se empaqueta si
  `build.sh` encontró `gcc`/`cc` y `cache/rootfs`), el intérprete y libc.
- `e2fsprogs` (`mkfs.ext4`, `debugfs`, `e2fsck`) para los smokes ext4, nvme y partition; `util-linux`
  (`sfdisk`) y `gdisk` (`sgdisk`) para el smoke partition. Si falta la
  herramienta correspondiente, el paso se omite con un aviso y código 0.
- `userland/build/busybox` (fixture opcional, no versionado) para el smoke
  overlay (`bb sh`, escrituras, whiteout, hard link, rename y set/remove de
  xattrs con el applet `setfattr`), para `fsmeta` (applets `rm`, `mkdir`,
  `dd`, `ln`, `mv`, `chmod`, `chown`, `stat`, `readlink` y `touch`), para los
  checks de `/dev/vda1` de `partition` (`stat`, `mkdir`, `mount`, `cat` y
  `umount`), para `9p` (`bb` y `bb sh`) y para `xpm-net` (`bb sh`). Si falta,
  overlay se omite con un aviso y código 0, partition omite solo los checks de
  bloque, fsmeta y 9p fallan (no hacen preflight del fixture) y xpm-net se omite
  con un aviso.
- `bash`, `timeout` y `grep` para `boot-smoke.sh` y `matrix-smoke.sh`.
- `objcopy`/`objdump` (binutils) solo para `build-kbi.sh`.
- `cache/f6/arch-rootfs.img` (rootfs Arch de laboratorio F6, 2 GiB, con Mesa
  26.3.1/llvmpipe, libdrm, Wayland, weston, libinput/seatd, systemd 262 y los
  probes `mesa_probe`/`wl_shm_probe`/`gap_probe` instalados por
  `cache/f6/install-wayland-lab.sh`) para `mesa-smoke.py` y `wayland-smoke.py`.
  `ROOTFS_IMG` permite otra ruta y `ROOTFS_BUS=virtio|nvme` elige el bus.
- OVMF Secure Boot (`OVMF_CODE.secboot.4m.fd`, `OVMF_VARS.4m.fd`), `openssl`,
  `sbsign`/`sbverify` (`sbsigntools`) y `virt-fw-vars` (`virt-firmware` con
  `python-cryptography`) para `secureboot-smoke.py`; se pueden dejar en
  `cache/tools/root` o indicar `SB_TOOLS_DIR`. `objcopy`/`objdump` habilitan el
  arranque del KBI firmado (`SB_KBI=1` por defecto; si faltan herramientas,
  `initramfs.cpio` o `build-kbi.sh`, solo se omite el KBI). `SB_STRICT=1`
  convierte un prerrequisito ausente en fallo (código 2).
- `swtpm` para `tpm-smoke.py` (`tpmdev emulator` + `tpm-crb`); `TPM_STRICT=1`
  convierte un prerrequisito ausente en fallo (código 2). Los logs de Secure
  Boot y TPM se guardan en `cache/sb/logs/` (work dir `cache/sb`, configurable
  con `SB_WORK_DIR`/`SB_LOG_DIR` y `TPM_WORK_DIR`/`TPM_LOG_DIR`).
- Los smokes `mesa`, `wayland`, `secureboot`, `tpm` y `sandbox` **no están
  cableados** en `matrix-smoke.sh` (no hay variables `MESA`/`WAYLAND`/
  `SECUREBOOT`/`TPM`/`SANDBOX`); se ejecutan a mano con
  `python3 repos/tests/qemu/<script>.py esp`. `F6_SYSTEMD_SHIM=0` y
  `WAYLAND_SMOKE_SHIM=0` son los valores por defecto.

## Smokes de laboratorio F6 y seguridad

- `mesa-smoke.py [ESP_DIR]`: EGL/GLES llvmpipe sobre `cache/f6/arch-rootfs.img`
  (virtio-blk o `ROOTFS_BUS=nvme`); monta el rootfs, entra con `chroot` y
  ejecuta `mesa-lab-probe.sh`; exige `mesa-probe: OK` y `mesa-lab: OK` con
  renderer `llvmpipe`/`softpipe`. Variables `ROOTFS_IMG`, `ROOTFS_BUS`,
  `TIMEOUT` (240), `ACCEL`, `SERIAL_LOG` (`cache/f6/logs/mesa-smoke.log`) y
  `QEMU_EXTRA_ARGS`. Detalle y bloqueos en
  [`docs/tecnica/03-smokes/06-wayland-mesa.md`](../../docs/tecnica/03-smokes/06-wayland-mesa.md).
- `wayland-smoke.py [ESP_DIR]`: systemd 262 como PID 1 en modo host, login
  serie y `wayland-lab-probe.sh`; exige los `WLCHK-*` (`session-env`,
  `session-runtime`, `runtime-dir`, `logind`, `seat`, `user-manager`,
  `user-bus`, `weston-headless`, `wayland-info`, `wl-shm`). Variables
  `ROOTFS_IMG`, `ROOTFS_BUS`, `TIMEOUT` (300), `ACCEL`, `SERIAL_LOG`
  (`cache/f6/logs/wayland-smoke.log`), `WAYLAND_SMOKE_DEVICES` (1),
  `WAYLAND_SMOKE_SHIM` (0; `1` activa el shim legado), `WAYLAND_SMOKE_COMMAND`,
  `WAYLAND_SMOKE_REQUIRED`, `WAYLAND_SMOKE_PROMPT` y `QEMU_EXTRA_ARGS`.
- `secureboot-smoke.py [ESP_DIR]`: OVMF Secure Boot con claves PK/KEK/db
  desechables y `OVMF_VARS` privada; exige rechazo del PE sin firmar
  (`sbverify` y arranque negativo), arranque del PE firmado con initramfs
  externo o embebido y, con `SB_KBI=1` (por defecto), arranque del KBI firmado
  si existen `build-kbi.sh`, `initramfs.cpio`, `objcopy` y `objdump` (si
  faltan, omite solo el KBI). Variables
  `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `ACCEL` (tcg por defecto), `TIMEOUT` (90),
  `NEG_TIMEOUT` (20), `SB_TOOLS_DIR`, `SBSIGN`, `SBVERIFY`, `VIRT_FW_VARS`,
  `OPENSSL`, `SB_WORK_DIR` (`cache/sb`), `SB_LOG_DIR` (`cache/sb/logs/`),
  `SB_KBI`, `SB_KEEP` y `SB_STRICT`. Logs: `secureboot-unsigned.log`,
  `secureboot-signed.log` y `secureboot-kbi.log`. Prerrequisitos ausentes:
  `SKIP` con 0 (`SB_STRICT=1` falla con 2).
- `tpm-smoke.py [ESP_DIR]`: `swtpm` + `tpm-crb`; comprueba arranque sin
  regresión, tabla ACPI TPM2 CRB por QMP `pmemsave`, comandos TPM2 en `swtpm`
  (`PCR_Extend`) y estado no vacío, `kernel: acpi tpm2 rev=`,
  `kernel: acpi rsdp=`, `kernel: tpm2 ready`, `kernel: tpm2 pcr16 extend ok`,
  `/sys/class/tpm/tpm0` (`dev=10:224`, `tpm_version_major=2`) y `/dev/tpm0`.
  Variables `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `SWTPM`, `ACCEL` (tcg por
  defecto), `TIMEOUT` (90), `TPM_WORK_DIR`, `TPM_STATE_DIR`, `TPM_LOG_DIR`,
  `TPM_KEEP` y `TPM_STRICT`. Logs: `tpm-boot.log`, `tpm-swtpm.log` y
  `tpm-acpi.txt`. Prerrequisitos ausentes: `SKIP` con 0 (`TPM_STRICT=1` falla
  con 2).
- `sandbox-smoke.py [ESP_DIR]`: ejecuta `/bin/sandbox`; valida namespace de
  montaje (`unshare`, tmpfs, `open_tree`/`move_mount`/`mount_setattr`), DAC y
  sticky, seccomp BPF (`ERRNO`/`KILL_PROCESS` y herencia exec), file caps,
  `no_new_privs`, nodo VFS de AF_UNIX, opciones tmpfs y timeouts de futex.
  Exige los marcadores `sandbox: <check> ok`, `sandbox: ok` y
  `sandbox: status=0`. Variables comunes (`OVMF_CODE`, `OVMF_VARS`, `QEMU`,
  `ACCEL`, `TIMEOUT`, `SERIAL_LOG`).

Los scripts de laboratorio se omiten con código 0 si faltan sus prerrequisitos
(o con 2 si se pide `*_STRICT=1`), salvo un fallo real del guest/probe, que
devuelve 1. Ninguno de `mesa`, `wayland`, `secureboot`, `tpm` ni `sandbox` está
cableado todavía en `matrix-smoke.sh`.

## KMA-M1

`kma-smoke.py [ESP_DIR]` arranca la ESP con QEMU/OVMF y exige
`kernel: boot ok`, `kernel: kma init=0x4b4d41`, `kernel: kma exit=ok`,
`kernel: kma imports=ok` y `kernel: kma tampered=rejected` (el fixture
manipulado no debe cargar). Falla si aparece `kernel: kma error`,
`imports error` o `tampered=accepted`. No espera al prompt: el
cargador se ejecuta después de paging/APs y antes de la primera sonda.

El fixture `repos/libs/kma/fixtures/demo.kmod` va embebido en el kernel;
se firma con `cargo xtask kma-sign repos/libs/kma/fixtures/demo.kmod`
(clave de desarrollo, `key_id 031520c1...`) y `demo-bad.kmod` es una copia con
un byte de `.text` alterado. No hay que copiarlos a la ESP.
Variables: `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `ACCEL` (tcg), `CPUS` (1),
`TIMEOUT` (30) y `SERIAL_LOG`. Con `CPUS=4` valida el mismo camino con APs
aparcadas.

```sh
python3 repos/tests/qemu/kma-smoke.py esp
CPUS=4 TIMEOUT=40 python3 repos/tests/qemu/kma-smoke.py esp
KMA=1 SMP=1 TIMEOUT=90 bash repos/tests/qemu/matrix-smoke.sh
# Matriz con el fallback e1000e (sin virtio-net)
SMP=1 KMA=1 NVME=1 XHCI=1 E1000E=1 IOMMU=1 IOMMU_IR=1 AML=1 TIMEOUT=90 bash repos/tests/qemu/matrix-smoke.sh
# Matriz focalizada con inventario ACPI/DMAR
SMP=1 KMA=1 NVME=1 XHCI=1 E1000E=1 IOMMU=1 SCREENSHOT=0 TIMEOUT=90 bash repos/tests/qemu/matrix-smoke.sh
```

## KBI: initramfs embebido

`build-kbi.sh <BOOTX64.EFI> <initramfs.cpio> <out.efi>` construye un Kavrion
Boot Image: el mismo PE del stub con una sección `.kavrion` que contiene el
initramfs. PE limita el nombre de sección a ocho bytes, así que
`.kavrion.initrd` se guarda como `.kavrion`; el stub busca exactamente ese
nombre. El script calcula la VMA (`ImageBase + align_up(SizeOfImage,
SectionAlignment)`) y ejecuta:

```sh
objcopy \
  --add-section .kavrion.initrd=initramfs.cpio \
  --set-section-flags .kavrion.initrd=alloc,load,readonly,data \
  --change-section-vma .kavrion.initrd=<VMA> \
  BOOTX64.EFI out.efi
```

Sin `--change-section-vma`, GNU objcopy coloca la sección en una VMA por
debajo de la imagen y no actualiza `SizeOfImage`; OVMF no la mapea y el stub
cae al fichero externo. Con la VMA explícita, el PE sigue siendo
`Subsystem = EFI application` y `objdump -h` muestra `.kavrion` con
`CONTENTS, ALLOC, LOAD, READONLY, DATA`.

Prueba de arranque con una ESP que solo lleva el KBI (el `initramfs.cpio`
debe haberse generado antes con el build Linux explícito):

```bash
./build-kbi.sh ../esp/EFI/BOOT/BOOTX64.EFI \
  ../userland/build/initramfs.cpio /tmp/kbi.efi
mkdir -p /tmp/kbi-esp/EFI/BOOT
cp /tmp/kbi.efi /tmp/kbi-esp/EFI/BOOT/BOOTX64.EFI
INITRD_MODE=embedded ./boot-smoke.sh /tmp/kbi-esp
```

El log debe incluir `initrd: embedded size=<n>`, `kernel: initrd len=<n>`,
`kernel: boot ok` y `kernel> `. Para el fallback sin sección, arranca la ESP
normal con `INITRD_MODE=file ./boot-smoke.sh ../esp`; el log muestra
`initrd: embedded none` e `initrd: file size=<n>`. `INITRD_MODE` es opcional:
sin él, `boot-smoke.sh` solo exige los patrones de arranque de siempre.
