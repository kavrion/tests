# CI — requisitos y checkout limpio

[← Índice](../../README.md) · [Anterior: matriz F0/L0](01-matriz-f0-l0.md) · [Siguiente: matriz local y variables →](03-matriz-local-y-variables.md)

## 2. Requisitos

- Linux x86_64 con `bash`, `timeout` y `grep`.
- `python3` para los smokes virtio, ext4, ext4-rw, nvme, iommu/iommu-ir, aml,
  partition, overlay, interactivo, ash, signal, poll, preempt, fpu, high,
  filemap, fsmeta, fsat, xattrflock, mknod, dhcp, net, tcp, e1000e,
  tcp-server, 9p, persist, xpm, xpm-net, xpm-aur, gpg, tls, job, dyn, bash,
  pty, ptyjob, pthread y los de laboratorio/seguridad (solo biblioteca
  estándar). Si falta, `matrix-smoke.sh` omite el paso con un aviso; con
  `INTERACTIVE=1` explícito el fallo es intencionado.
- `gcc` o `cc` (opcional) para compilar el fixture C `userland/linux/pthread.c`;
  sin compilador, `userland/build.sh` avisa
  `pthread: fixture omitido (sin gcc)` y la matriz omite el paso pthread.
- `userland/build.sh` está gateado al ABI Linux: por defecto sale rc=2 con
  instrucciones; para generar `userland/build/*.elf` e `initramfs.cpio` hay
  que ejecutarlo con `KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`.
  Los fuentes Linux viven en `userland/linux/` y los scripts de la raíz de
  `userland/` son enlaces simbólicos a `linux/`.
- `cache/rootfs` (fixture externo del workspace) para que el initramfs incluya
  la closure de hello-dyn y la de bash/coreutils; sin ella, `bash-smoke.py` y
  `pty-smoke.py` fallan en el preflight del cpio con un mensaje claro y
  `pthread-smoke.py` falla si el fixture C no se compiló (la matriz lo omite
  con aviso cuando falta `build/pthread.elf`).
- `cache/xpm/xpm-local` (fixture externo) para `xpm-smoke.py` y
  `xpm-net-smoke.py`: aporta `bin/xpm`, `lib/` y `share/*.xp`;
  `userland/linux/xpm-local.sh` y `userland/linux/xpm-net.sh` se versionan
  (enlaces simbólicos en la raíz de `userland/`). `build.sh` (con el gate Linux
  explícito) copia el bundle y `xpm-local.sh` a `/usr/opt/xpm`; `xpm-net.sh` lo
  inyecta su smoke en una ESP temporal. Sin este directorio la matriz omite `xpm` y
  `xpm-net`; el smoke individual de `xpm` falla si la imagen no lleva el bundle
  y el de `xpm-net` se omite si falta la cache o el fixture busybox.
- `cache/xpm/xpm-aur/bin/xpm-aur` (fixture externo) y sus bibliotecas de
  `cache/xpm/xpm-local/lib` o `cache/xpm/bundle/lib` para `xpm-aur-smoke.py`;
  `gpg` del host, `ldd` y `cache/rootfs/usr/bin/gpg` para `gpg-smoke.py`;
  `openssl` del host y un cliente hermético (`openssl`/`gnutls-cli`/`python3`
  de `cache/rootfs` o cliente C contra OpenSSL) para `tls-smoke.py`.
- `e2fsprogs` (`mkfs.ext4`, `debugfs`, `e2fsck`) para los smokes ext4, ext4-rw,
  nvme y partition; `util-linux` (`sfdisk`) y `gdisk` (`sgdisk`) para el smoke
  partition. Sin la herramienta correspondiente se omite con aviso.
- Espacio en `TMPDIR` para el disco raw temporal de 1 MiB del smoke virtio, la
  imagen de 16 MiB del smoke ext4/nvme, las dos imágenes de 32 MiB del smoke
  partition, el share temporal de 9p y las copias temporales de `OVMF_VARS`.
- Red user-mode de QEMU y los puertos UDP 45678, TCP 45679/45682 y HTTP
  45680/45681 libres en el host para `net-smoke.py`, `tcp-smoke.py`,
  `e1000e-smoke.py`, `tcp-server-smoke.py`, `xpm-net-smoke.py` y
  `tls-smoke.py`; no hace falta salida a Internet ni DNS externo. Si un puerto
  está ocupado, el smoke falla antes de arrancar QEMU. Los smokes de red son
  herméticos.
- QEMU con `virtio-9p-pci` para `9p-smoke.py`; el share es temporal read-write,
  se verifica en el host y no necesita herramientas de imagen ni root.
- `userland/build/busybox` (fixture opcional, no versionado) para los smokes
  ash, signal, overlay, persist, xpm, xpm-net, xpm-aur, gpg y tls (`bb sh` y,
  en overlay, el applet `setfattr`), para `fsmeta` (applets de metadatos), para
  los checks de `/dev/vda1` de partition y para `9p` (`bb` y `bb sh`). Sin él,
  `ash-smoke.py`, `overlay-smoke.py`, `persist-smoke.py`, `xpm-net-smoke.py`,
  `xpm-aur-smoke.py`, `gpg-smoke.py` y `tls-smoke.py` imprimen
  `skipped (...)` y salen con 0 (la matriz omite esos pasos con un mensaje);
  `xpm` falla si la imagen no lleva `/bin/busybox`, `signal` necesita busybox
  dentro de la imagen generada y `fsmeta`/`9p` no se omiten y fallan.
  Partition omite solo los checks de bloque; `persist` falla si el fixture
  existe pero la imagen no lleva `/bin/busybox`.
- Rust **1.100.0** vía rustup; `rust-toolchain.toml` fija toolchain, targets y
  componentes. Si `cargo` no resuelve, usa `source scripts/env.sh`.
- `qemu-system-x86_64`.
- OVMF/edk2. `boot-smoke.sh` busca por defecto
  `/usr/share/edk2/x64/OVMF_CODE.4m.fd` y `OVMF_VARS.4m.fd` (Arch). En
  Debian/Ubuntu se exportan las rutas de `/usr/share/OVMF/` (ver abajo).
- `vendor/` versionado en el checkout: los tests no descargan crates.

```bash
# Arch
sudo pacman -S --needed qemu-system-x86 edk2-ovmf

# Debian/Ubuntu
sudo apt-get update && sudo apt-get install -y qemu-system-x86 ovmf
export OVMF_CODE=/usr/share/OVMF/OVMF_CODE.fd
export OVMF_VARS=/usr/share/OVMF/OVMF_VARS.fd
```

`cargo xtask screenshot` detecta OVMF por su cuenta. Si la distribución solo
instala los ficheros `*_4M.fd`, crea los enlaces que espera
`/usr/share/OVMF/OVMF_CODE.fd` y `OVMF_VARS.fd`, o ejecuta el paso equivalente
en local.

Los fixtures `cache/rootfs`, `cache/xpm/xpm-local`, `cache/f6/arch-rootfs.img`,
`cache/tools/root` y `userland/build/busybox` no se versionan. Si faltan, los
pasos que dependen de ellos se omiten con aviso o se desactivan; para cubrir la
closure dinámica (`dyn`, `bash`, `pty`, `ptyjob`, `pthread`) hay que aportar
`cache/rootfs` y generar el initramfs con
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1 bash repos/tests/userland/build.sh`) antes de
`cargo xtask image` en la máquina local. No hay CI remoto ni runner hospedado.

## 3. Desde un checkout limpio

```bash
cd kernel
source scripts/env.sh
rustup show

cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

# Gate de build offline: no debe tocar la red.
CARGO_NET_OFFLINE=true cargo xtask uefi --release
test -f target/x86_64-unknown-uefi/release/kernel-uefi.efi

# Fixtures Linux y staging de la ESP para el smoke (debug por defecto).
KAVRION_ABI=linux bash repos/tests/userland/build.sh
cargo xtask image
SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh
python3 repos/tests/qemu/virtio-smoke.py
python3 repos/tests/qemu/ext4-smoke.py
python3 repos/tests/qemu/partition-smoke.py
python3 repos/tests/qemu/overlay-smoke.py
python3 repos/tests/qemu/interactive-smoke.py
python3 repos/tests/qemu/ash-smoke.py
python3 repos/tests/qemu/signal-smoke.py
python3 repos/tests/qemu/preempt-smoke.py
python3 repos/tests/qemu/fpu-smoke.py
python3 repos/tests/qemu/high-smoke.py
python3 repos/tests/qemu/filemap-smoke.py
python3 repos/tests/qemu/mknod-smoke.py
python3 repos/tests/qemu/net-smoke.py
python3 repos/tests/qemu/tcp-smoke.py
python3 repos/tests/qemu/9p-smoke.py
python3 repos/tests/qemu/dyn-smoke.py
python3 repos/tests/qemu/bash-smoke.py
python3 repos/tests/qemu/pty-smoke.py
python3 repos/tests/qemu/pthread-smoke.py
```

El build UEFI deja el PE en:

- debug: `target/x86_64-unknown-uefi/debug/kernel-uefi.efi`
- release: `target/x86_64-unknown-uefi/release/kernel-uefi.efi`

`cargo xtask image [--release]` copia ese fichero a
`esp/EFI/BOOT/BOOTX64.EFI`. `esp/` es un artefacto local ignorado por git.
`cargo xtask screenshot` vuelve a compilar y a preparar `esp/` en debug, así que
no mezclar su salida con un staging release que se quiera conservar.

