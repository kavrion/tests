# Operación y reglas

Reglas de los tests, recuento de tests de host y validación local. El mapa de
código y las reglas de extensión están en [`estructura.md`](estructura.md); la
matriz F0/L0 y sus criterios, en [`../ci/README.md`](../ci/README.md) y
[`../ci/docs/01-matriz-f0-l0.md`](../ci/docs/01-matriz-f0-l0.md).

## Reglas

- Tests herméticos: sin red externa salvo el job explícito de pacman. Los
  smokes de red (`dhcp`, `net`, `tcp`, `e1000e`, `tcp-server`, `xpm-net` y
  `tls`) usan la red user-mode local de QEMU y puertos del host; no salen a
  Internet ni usan DNS externo.
- Cada fallo deja log y (si aplica) screenshot.
- Un test que no se puede reproducir no cuenta.
- No hay CI remoto: todo se ejecuta en local. La matriz completa se ejecuta en
  local antes de release y el subconjunto de humo, en la validación de cada
  cambio. Si se conserva algún workflow, queda limitado a `workflow_dispatch`
  manual y no se usa como gate ni dependencia.

## Tests de host

El workspace ejecuta su suite con `cargo test --workspace --offline`. Validación
local de referencia (2026-12-29, extracción/neutralización de semántica Linux
residual en core/services/net/fs/gfx/drivers/fd y guard):
`cargo test --workspace --offline --no-fail-fast -- --test-threads=1` =
**3067 passed, 0 failed, 1 ignored** (`kavrion-abi` 33, `abi-native` 3,
`abi-linux` 811 = 50 contrato + 761 adaptador y 50 standalone, `kernel-boot` 3,
`kernel-core` 231 lib + 25 de arquitectura, `kernel-services` 703,
`kernel-fs` 285, `kernel-net` 168 = 82 unit + 86 integración, `kernel-gfx`
84 = 59 unit + 25 integración, `kernel-drivers` 404, `kernel-libs` 61,
`kernel-user` 22, `kernel-tools` 6, `kernel` 5 default y 5 con `abi-linux`,
`libs/ext4-ro` 120, `libs/free-list-alloc` 14, `kma` 88 + 1 doctest).
También pasaron `cargo fmt --check`, clippy host/bare-metal/UEFI, los builds
release native-only y UEFI (`--features uefi,abi-linux`), `cargo tree -p kernel`
(default sin `abi-linux`; con feature lo incluye) y
`repos/packaging/tests/run.sh` OK. `repos/tests/userland/build.sh` está
gateado: por defecto sale rc=2 con instrucciones; el build Linux explícito usa
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`) y genera `build/compositor.elf` y
`build/initramfs.cpio`. No se ejecutaron smokes QEMU/libvirt/E2E, builds de
ISO, `xtask image`, `mkxiso` ni `xpm`/`xpkg`/`xpm-aur`; la última pasada
histórica de `mkxiso/tests/test.sh` dio 785/786 (caso 629 preexistente). El
detalle histórico del 2026-12-20 (matriz 16 PASS / 0 FAIL / 7 SKIP, packaging
252 checks, `mkxiso` 785 tests, AUR en `xpm-aur`) se conserva como referencia.
`kernel-tests` no tiene tests de host propios: las pruebas de este repo son los
smokes y la matriz. El recuento de tests del workspace cambia con cada bloque y
no es un contrato de este repo.

## Validación local

La matriz F0/L0, los requisitos de OVMF/QEMU, las líneas serie esperadas y los
criterios están documentados en `ci/README.md` y `ci/docs/`. La validación local de
referencia vigente es del 2026-12-29 (suite de host 3067 passed/0 failed/1
ignored, fmt/clippy host/bare-metal/UEFI, builds native-only/UEFI y packaging
OK; `userland/build.sh` gateado con rc=2 por defecto y build explícito Linux
OK; sin reejecutar smokes QEMU/libvirt/E2E, ISO, `xtask image`, `mkxiso` ni
`xpm`/`xpkg`/`xpm-aur`; pasada actual commiteada y pusheada a `dev` (sin merge a `main`)).
El detalle histórico del 2026-12-20 (matriz 16 PASS / 0 FAIL / 7 SKIP, ISO
online reproducible bit a bit y E2E de instalación `core`/`full`+Hyprland) y de
la validación offline del 2026-12-17 está en
[`guia/02-estado-actual.md`](guia/02-estado-actual.md) §2.
`ci/github-actions.yml` es un boceto histórico no activo; no hay CI remoto ni
runners hospedados.
