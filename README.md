# kernel-tests

Pruebas de integración del kernel sobre QEMU/OVMF: arranque UEFI y KBI,
consola y shell, ABI, red virtual, almacenamiento, paquetes `xpm`, gráficos
e2e y laboratorio de hardware. No es un crate del workspace: se ejecuta con
scripts de `qemu/` y `python3`.

Estado del árbol: la pasada actual de extracción/neutralización de semántica
Linux (2026-12-30) está commiteada y pusheada a `dev` (mergeado a `main` mediante PR); los cortes
anteriores se conservan como referencia histórica.

**Estado:** F0 completo; aceptación F1; F2.1 cerrado; Bloques 3, 4, 6 y 7
integrados; F3.1-a/b/c, F3.2, F3.2-a/b, F3.3-a/b/c y F3.4 cerrados; ext4 RW
acotado, **NVMe real sobre QEMU (F5)** validado con `NVME=1`, el fallback
**e1000e sin virtio-net** y el **inventario ACPI/DMAR y VT-d implementado**
(`AcpiTables` + `Dmar`, remapping/IR y dominios por BDF validados por
`iommu-smoke`/`iommu-ir-smoke`; el parseo de rutas y la deuda de context
tables/fault queues/IOTLB avanzado siguen acotados). La red virtual cubre TCP
fiable (retransmisión SYN/datos/FIN, RTO, reensamblado OOO, ventana, keepalive
y TIME_WAIT), DHCP con renovación/rebinding T1/T2 e ICMP `SOCK_DGRAM`/`SOCK_RAW`
con `ping_group_range`; los smokes de red son herméticos con QEMU user-mode y
no usan Internet ni DNS externo. La identidad visible es X + kernel Kavrion
(`os-release` `NAME/PRETTY_NAME="X"`, `ID=x`, `ID_LIKE=arch`, hostname `x`,
`/etc/issue` `X (Kavrion)`, `/proc/version` `Kavrion version 0.1.0-kavrion
(Kavrion) #1 Kavrion 0.1.0`, `uname -s` `Linux` por ABI).

Validación local de referencia (2026-12-30, cierre A–E, extracción Linux completada y validación real):
`cargo test --workspace --offline --no-fail-fast -- --test-threads=1` =
**3251 passed, 0 failed, 7 ignored** (`kavrion-abi` 37, `abi-native` 3,
`abi-linux` 880 = 60 contrato + 820 adaptador y 60 standalone, `kernel-boot` 3,
`kernel-core` 252 lib + 29 de arquitectura, `kernel-services` 773,
`kernel-fs` 289, `kernel-net` 169 = 82 unit + 87 integración, `kernel-gfx` 91 = 65 unit + 26 integración, `kernel-drivers` 406, `kernel-libs` 62,
`kernel-user` 22, `kernel-tools` 6, `kernel` 5 default y 5 con `abi-linux`,
`libs/ext4-ro` 120, `libs/free-list-alloc` 15, `kma` 88 + 1 doctest). Pasaron
`cargo fmt --check`, clippy host/bare-metal/UEFI, los builds release
native-only y UEFI (`--features uefi,abi-linux`), `cargo tree -p kernel`
(default sin `abi-linux`; con feature lo incluye), `repos/packaging/tests/run.sh`
OK. `repos/tests/userland/build.sh` está gateado: sin entorno sale rc=2 con
instrucciones y no compila/empaqueta; el build explícito con
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`) genera `build/compositor.elf` y
`build/initramfs.cpio`. Los fixtures fuente Linux viven en `userland/linux/`
(`*.rs`, `pthread.c`, `gpg-smoke.sh`, `tls-smoke.sh`, `xpm-*.sh`) y los scripts
de la raíz de `userland/` son enlaces simbólicos a `linux/`; `compositor.rs`
define su uAPI DRM Linux local y compila en el build Linux explícito. No se
ejecutaron smokes QEMU/libvirt/E2E, builds de ISO, `xtask image`, `mkxiso` ni
`xpm`/`xpkg`/`xpm-aur`; la última pasada histórica de `mkxiso` dio 785/786
(caso 629 preexistente). La deuda residual honesta está en `HANDOFF.md` y en
[`docs/guia/05-tests-host-y-mantenimiento.md`](docs/guia/05-tests-host-y-mantenimiento.md):
modelo POSIX de sesión/tty/fork en services, DAC chmod/chown en
`services/vfs/permissions.rs`, nombres de opciones tmpfs en
`services/fd/mount.rs`, rutas/sysfs DRM en services, `ping_group_range` en
`abi-linux/src/dispatch/net/ping_group_range.rs`, UTS names/comments, catálogo devfs de test-support, `signed=false` en
`abi-linux.toml`, `TASK_SPAWN` reservado, timers/yield KNA, userland ring 3
nativo, ARM/microkernel y release firmado/hardware.

Validación histórica (2026-12-20): `scripts/ci-release-matrix.sh` pasó con
**16 PASS / 0 FAIL / 7 SKIP** (pasos opt-in o sin rootfs F6 cacheado), dos
builds reproducibles bit a bit del ISO online final
`out/kavrion-online/kavrion-2026.12.20-x86_64.iso` (SHA-256
`82243b58d2250a49b7fc25ee6b1905a849e3af086358465d6a7964bdd640b8a0`), la
autoinstalación E2E `core` y el E2E interactivo `full`/Hyprland (AUR real vía
`xpm-aur`), y el arranque del disco instalado con identidad visible X + Kavrion y login
`x`/`kavrion`; la validación histórica offline (2026-12-17) llegó a
`Multi-User System` en ~28 s. La serie de login `serial-getty@ttyS0` quedó
verificada con sonda el 2026-12-14. El detalle y los pendientes están en
[`docs/guia/02-estado-actual.md`](docs/guia/02-estado-actual.md) y
[`docs/guia/05-tests-host-y-mantenimiento.md`](docs/guia/05-tests-host-y-mantenimiento.md).
No hay CI remoto: todo se ejecuta en local.

## Documentación

| Página | Qué contiene |
|---|---|
| [`docs/README.md`](docs/README.md) | Portal e índice general; el detalle está dividido en [`docs/guia/`](docs/guia/). |
| [`docs/proposito-y-estado.md`](docs/proposito-y-estado.md) | Propósito, encaje en el workspace, niveles L0-L4 y estado detallado. |
| [`docs/smokes-arranque-y-shell.md`](docs/smokes-arranque-y-shell.md) | Arranque UEFI/KBI/KMA, inventario ACPI/DMAR, shell, busybox, ash, señales, poll, preempt, FPU, memoria de usuario, loader dinámico, bash, PTY, job control y pthread. |
| [`docs/smokes-graficos.md`](docs/smokes-graficos.md) | fbcon, DRM de memoria, virtio-gpu, virtio-input, fallback xHCI y compositor. |
| [`docs/smokes-almacenamiento-y-red.md`](docs/smokes-almacenamiento-y-red.md) | virtio-blk/rng, ext4, NVMe, particiones, overlay, metadatos, red virtual, 9p, `xpm` y persistencia. |
| [`docs/fixtures-y-userland.md`](docs/fixtures-y-userland.md) | Fixture pthread, closure dinámica de `build.sh`, builtin `run` y syscalls del smoke interactivo. |
| [`docs/matriz-y-variables.md`](docs/matriz-y-variables.md) | Orden y criterios de `matrix-smoke.sh`, variables comunes y por smoke, timeouts y logs. |
| [`docs/ejecucion.md`](docs/ejecucion.md) | Comandos de uso: matriz, smokes individuales y arranque con una ESP concreta. |
| [`docs/operacion-y-reglas.md`](docs/operacion-y-reglas.md) | Reglas de los tests, recuento de tests de host y validación local. |
| [`docs/login-serie.md`](docs/login-serie.md) | Mapa del rootfs/PAM/NSS, cobertura de `serial-getty@ttyS0`, verificación del login (2026-12-14) y cobertura XTGETTCAP. |
| [`docs/licencia.md`](docs/licencia.md) | Licencia dual y atribución. |

Documentación canónica:

| Documento | Qué contiene |
|---|---|
| [`docs/tecnica.md`](docs/tecnica.md) | Índice de la documentación técnica (pirámide, QEMU, smokes, matriz, ABI, CI y release); el detalle por dominio está en [`docs/tecnica/`](docs/tecnica/). |
| [`docs/estructura.md`](docs/estructura.md) | Árbol, responsabilidad de cada archivo, dónde añadir smokes/fixtures y qué no debe entrar. |
| [`qemu/README.md`](qemu/README.md) | Índice de requisitos de QEMU/OVMF y catálogo de smokes; detalle en [`qemu/docs/`](qemu/docs/). |
| [`userland/README.md`](userland/README.md) | Índice de fixtures, layout ELF, ABI de syscalls y `build.sh`; detalle en [`userland/docs/`](userland/docs/). |
| [`ci/README.md`](ci/README.md) | Índice de la matriz F0/L0, requisitos, líneas serie y validación local; detalle en [`ci/docs/`](ci/docs/). |

**Licencia:** doble, GPL-3.0-or-later o comercial Kavrion - X - Xscriptor; véase [`docs/licencia.md`](docs/licencia.md) y [`COMMERCIAL.md`](COMMERCIAL.md).
