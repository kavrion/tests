# CI — validación local, futuro y reglas

[← Índice](../../README.md) · [Anterior: líneas serie y screenshot](04-lineas-serie-y-screenshot.md)

## 7. Validación local

No hay CI remoto: este repo y el workspace no dependen de GitHub Actions ni de
runners hospedados. Toda la validación se ejecuta en local:

- Host: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets
  --offline -- -D warnings`, `cargo clippy -p kernel --target
  x86_64-unknown-uefi --features uefi --bin kernel-uefi --offline -- -D
  warnings`, `cargo test --workspace --offline` y
  `bash repos/packaging/tests/run.sh`.
- Build: `CARGO_NET_OFFLINE=true cargo xtask uefi --release` y
  `cargo xtask image --release --offline`.
- Matriz: `scripts/ci-release-matrix.sh` (local, con `FULL=1` para opciones
  completas) o `matrix-smoke.sh` directamente; cuando existe `/dev/kvm` se
  ejecutan también los pasos KVM. La matriz funcional usa TCG y KVM local; los
  smokes de laboratorio/seguridad/sandbox se ejecutan a mano.

Validación local de referencia (2026-12-29, extracción/neutralización de
semántica Linux residual en core/services/net/fs/gfx/drivers/fd y guard):
`cargo test --workspace --offline --no-fail-fast -- --test-threads=1` =
**3067 passed, 0 failed, 1 ignored** (`kavrion-abi` 33, `abi-native` 3,
`abi-linux` 811 = 50 contrato + 761 adaptador y 50 standalone, `kernel-boot` 3,
`kernel-core` 231 lib + 25 de arquitectura, `kernel-services` 703,
`kernel-fs` 285, `kernel-net` 168 = 82 unit + 86 integración, `kernel-gfx`
84 = 59 unit + 25 integración, `kernel-drivers` 404, `kernel-libs` 61,
`kernel-user` 22, `kernel-tools` 6, `kernel` 5 default y 5 con `abi-linux`,
`libs/ext4-ro` 120, `libs/free-list-alloc` 14, `kma` 88 + 1 doctest); `cargo
fmt --check`, clippy host/bare-metal/UEFI, builds release native-only y UEFI
(`--features uefi,abi-linux`), `cargo tree -p kernel` (default sin `abi-linux`;
con feature lo incluye) y `repos/packaging/tests/run.sh` OK.
`repos/tests/userland/build.sh` está gateado: por defecto sale rc=2 con
instrucciones; el build explícito Linux usa `KAVRION_ABI=linux` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`), con fixtures fuente en `userland/linux/` y
enlaces simbólicos de scripts en `userland/`; el compositor define su uAPI DRM
Linux local y compila en ese build. No ejecutados smokes QEMU/libvirt/E2E,
builds de ISO, `xtask image`, `mkxiso` (última pasada previa 785/786, caso 629
preexistente) ni `xpm`/`xpkg`/`xpm-aur`. La pasada actual está en el commiteada y pusheada a `dev` (sin merge a `main`).

Validación histórica (2026-12-20): `scripts/ci-release-matrix.sh`
pasó con **16 PASS / 0 FAIL / 7 SKIP** (pasos opt-in o sin rootfs F6 cacheado),
el ISO online final `out/kavrion-online/kavrion-2026.12.20-x86_64.iso`
(SHA-256 `82243b58d2250a49b7fc25ee6b1905a849e3af086358465d6a7964bdd640b8a0`)
fue reproducible bit a bit, y la autoinstalación E2E `core` y el E2E
interactivo `full`/Hyprland (AUR real vía `xpm-aur`) pasaron; el disco
instalado arranca con identidad visible X + Kavrion (`os-release`
`NAME/PRETTY_NAME="X"`, `ID=x`, `ID_LIKE=arch`; hostname `x`; `/etc/issue`
`X (Kavrion)`; `/proc/version`
`Kavrion version 0.1.0-kavrion (Kavrion) #1 Kavrion 0.1.0`; `uname -s`
`Linux` por ABI) y login `x`/`kavrion`. Tests: `kernel-packaging` 252 checks,
`mkxiso` 785 tests y `xpm-aur` con suite externa; no hay smoke QEMU AUR
dedicado y los smokes herméticos no usan Internet ni DNS externo. La
validación histórica offline del 2026-12-17 llegó a `Multi-User System` en
~28 s de pared (`250ms` kernel + `24.897s` userspace). La serie de login
`serial-getty@ttyS0` quedó verificada con sonda el 2026-12-14 (autologin root,
shell interactiva, `id -u=0` y `F6-LOGIN-OK`); solo queda opcional la
verificación de `NETLINK_AUDIT` y un smoke permanente de login.

`ci/github-actions.yml` es solo un boceto histórico: no está activo, no debe
copiarse ni activarse y no se depende de él. Si se conserva algún workflow en
el workspace, queda limitado a `workflow_dispatch` manual, sin disparos
automáticos ni programados, y sin usarse como gate o entrega.

### Fixtures locales

Los fixtures no se versionan y deben existir en `cache/` de la máquina local:

- `cache/f6/arch-rootfs.img`: imagen ext4 de laboratorio Arch + systemd 262 +
  pila Mesa/Wayland y probes (`/usr/local/bin/mesa-lab-probe.sh`,
  `/usr/local/bin/wayland-lab-probe.sh`, shim `f6-sysconf.so`). Sin ella,
  F6/Mesa/Wayland se omiten.
- `cache/rootfs`: closure dinámica mínima (glibc, `ld.so`, bash/coreutils,
  `hello-dyn`) que `userland/build.sh` (con `KAVRION_ABI=linux` o
  `KAVRION_BUILD_LINUX_FIXTURES=1`) empaqueta en el `initramfs.cpio` cuando
  existe. Sin ella, `dyn`/`bash`/`pty`/`ptyjob`/`pthread` no pueden ejecutarse.
- `cache/xpm/xpm-local`: bundle opcional de `xpm` para `xpm-smoke.py` y
  `xpm-net-smoke.py`.
- `cache/xpm/xpm-aur/bin/xpm-aur`: binario PIE externo para `xpm-aur-smoke.py`
  (bibliotecas en `cache/xpm/xpm-local/lib` o `cache/xpm/bundle/lib`).
- `cache/tools/root`: herramientas extraídas localmente para Secure Boot
  (`sbsign`, `sbverify`, `virt-fw-vars` y sus dependencias Python); alternativa
  a instalarlas en el `PATH`. `swtpm` se instala aparte o se extrae en la misma
  ruta.

La máquina local necesita además `qemu-system-x86_64`, OVMF/`edk2-ovmf`,
`python3`, `gcc`, `cpio`, `tar`, `zstd`, `fakeroot`, `e2fsprogs`, `binutils` y
`git`; los pasos KVM requieren `/dev/kvm` con permisos de lectura/escritura.
Los detalles de cada smoke están en [`../../qemu/README.md`](../../qemu/README.md) y
[`../../docs/matriz-y-variables.md`](../../docs/matriz-y-variables.md).

## 8. Futuro: LTP y syzkaller

F0/L0 **no** ejecuta LTP ni syzkaller: ambos necesitan syscalls y un rootfs
estable (F2/F3). El plan es:

- **LTP subset** (`syscalls/`, `fs/`, `mm/`, `sched/`) en guest, con tarball
  pinneado y cacheado; ejecución local programada, no gate de cada cambio.
- **strace diff** contra Arch para las syscalls usadas.
- **syzkaller** cuando L2 sea estable; corpus versionado y triage de crashes.
  Ejecución local separada, sin red externa salvo el job explícito de pacman.
- Los fallos nuevos bloquean release, no cada cambio.

La matriz completa (SMP, RAM, NVMe, UKI, hardware) también será local y
programada; ver la documentación del proyecto, §4, §6 y §11. No hay CI remoto.

## 9. Reglas

- Tests herméticos: sin red externa salvo el job explícito de pacman. Los
  smokes de red (`dhcp`, `net`, `tcp`, `e1000e`, `tcp-server`, `xpm-net` y
  `tls`) usan la red user-mode local de QEMU y puertos del host; no salen a
  Internet ni usan DNS externo.
- Todo fallo deja log y, si aplica, screenshot.
- Un test que no se reproduce no cuenta.
- Gate de merge local (sin CI remoto): `cargo fmt --check`, `cargo clippy`
  host+UEFI, `cargo test --workspace --offline`, tests de `kernel-packaging`,
  `cargo xtask uefi --release --offline`, el screenshot y los smokes de la
  matriz que apliquen; los pasos sin fixture se omiten o desactivan.
- La matriz completa TCG/KVM y el estrés se ejecutan en local antes de release
  (`scripts/ci-release-matrix.sh` o `matrix-smoke.sh`); los smokes de
  laboratorio/seguridad/sandbox se lanzan a mano. `cargo xtask screenshot`
  queda como paso local/opcional (`SCREENSHOT=1` en
  `scripts/ci-release-matrix.sh`).
