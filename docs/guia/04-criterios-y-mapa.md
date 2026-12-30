# Documentación — criterios y mapa de tareas

[← Índice del portal](../README.md) · [Anterior: inventario y matriz](03-inventario-y-matriz.md) · [Siguiente: tests de host y mantenimiento →](05-tests-host-y-mantenimiento.md)

## 5. Criterios de aceptación verdes

Un smoke aislado está verde cuando imprime su marcador final y sale con 0:

- `boot-smoke: OK`
- `interactive-smoke: OK`, `ash-smoke: OK`, `signal-smoke: OK`, `poll-smoke: OK`,
  `preempt-smoke: OK`, `fpu-smoke: OK`, `high-smoke: OK`, `filemap-smoke: OK`,
  `fsmeta-smoke: OK`, `fsat-smoke: OK`, `xattrflock-smoke: OK`,
  `mknod-smoke: OK`, `net-smoke: OK`, `tcp-smoke: OK`, `e1000e-smoke: OK`,
  `iommu-smoke: OK`, `9p-smoke: OK`,
  `persist-smoke: OK`, `xpm-smoke: OK`, `xpm-net-smoke: OK`, `job-smoke: OK`,
  `dyn-smoke: OK`, `bash-smoke: OK`, `pty-smoke: OK`, `ptyjob-smoke: OK`,
  `pthread-smoke: OK`
- `virtio-smoke: OK`, `ext4-smoke: OK`, `partition-smoke: OK`,
  `overlay-smoke: OK`
- `screenshot: OK`
- `matrix-smoke: OK` para la matriz completa.
- Smokes de laboratorio/manuales (fuera de la matriz): `mesa-smoke: OK`,
  `wayland-smoke: OK`, `sandbox-smoke: OK`, `secureboot-smoke: OK` y
  `tpm-smoke: OK` (ACPI TPM2 CRB, `kernel: tpm2 ready`, PCR 16 extendida,
  `/sys/class/tpm/tpm0` y `/dev/tpm0`); los de prerrequisitos externos pueden
  salir con `SKIP` y código 0 si faltan (strict con `*_STRICT=1`).

Los marcadores de cada prueba están en su script y en `qemu/README.md`. Un fallo
sale con código distinto de 0 y no debe considerarse verde aunque el log
contenga líneas parciales. La mayoría de smokes imprime las últimas 40 líneas
de consola; `fsmeta-smoke.py` solo imprime el check que falta, así que conserva
`SERIAL_LOG`.

Los pasos que se omiten por falta de fixture o herramienta imprimen
`skipped (...)` y salen con 0. Un skip no es un fallo, pero tampoco es cobertura
completa: si el paso era obligatorio para la fase, instala el fixture o la
herramienta y repite. `fsmeta` es la excepción: no se omite si falta el fixture
busybox y falla con `fsmeta-smoke: FAILED`. `9p` tampoco se omite si falta
busybox: `bb stat` es obligatorio y el smoke falla en ese paso. `xpm` se omite
en la matriz si falta `cache/xpm/xpm-local`, pero el smoke individual no hace
preflight y falla si la imagen no lleva `/usr/opt/xpm` o `/bin/busybox`.
`xpm-net` se omite en la matriz y en el script si falta `cache/xpm/xpm-local` o
el fixture busybox; si el fixture existe pero la imagen no lleva
`/bin/busybox`, falla, y si el puerto 45680 está ocupado, falla antes de
arrancar QEMU. `persist` se omite si falta busybox; si el fixture existe pero la imagen
no lo lleva, falla. Si falta
`python3`, la matriz omite los pasos con un aviso; la excepción es
`INTERACTIVE=1` explícito, que falla porque el usuario pidió ese paso. El gate
de merge local de `ci/README.md` exige, además de la matriz, `fmt`, clippy
host+UEFI, los tests de host, los tests de `kernel-packaging`, el build UEFI
offline y el screenshot; no hay CI remoto.

## 6. Mapa orientado a tareas

| Quiero... | Documento o sección | Archivo | Comando |
|---|---|---|---|
| Validar que la imagen arranca | [inventario y matriz](03-inventario-y-matriz.md) §3 y `qemu/README.md`. | `qemu/boot-smoke.sh` | `bash repos/tests/qemu/boot-smoke.sh esp` |
| Validar shell, VFS y procesos | [inventario y matriz](03-inventario-y-matriz.md) §3 y `userland/README.md`. | `qemu/interactive-smoke.py` | `python3 repos/tests/qemu/interactive-smoke.py esp` |
| Validar ash y job control | `qemu/README.md` y [`tecnica/03-smokes/01-arranque-y-shell.md`](../tecnica/03-smokes/01-arranque-y-shell.md). | `qemu/ash-smoke.py` | `python3 repos/tests/qemu/ash-smoke.py esp` |
| Validar señales y Ctrl-C | `qemu/README.md` y `userland/README.md`. | `qemu/signal-smoke.py` | `python3 repos/tests/qemu/signal-smoke.py esp` |
| Validar memoria de usuario F2 | [`tecnica/03-smokes/01-arranque-y-shell.md`](../tecnica/03-smokes/01-arranque-y-shell.md) y `userland/README.md`. | `qemu/high-smoke.py`, `qemu/filemap-smoke.py` | `python3 repos/tests/qemu/high-smoke.py esp` |
| Validar stop/continue y job control | [`tecnica/03-smokes/01-arranque-y-shell.md`](../tecnica/03-smokes/01-arranque-y-shell.md) y `userland/README.md`. | `qemu/job-smoke.py`, `qemu/ptyjob-smoke.py` | `python3 repos/tests/qemu/job-smoke.py esp` |
| Validar loader dinámico y bash | [`tecnica/03-smokes/01-arranque-y-shell.md`](../tecnica/03-smokes/01-arranque-y-shell.md) y `userland/README.md`. | `qemu/dyn-smoke.py`, `qemu/bash-smoke.py` | `python3 repos/tests/qemu/dyn-smoke.py esp` |
| Validar terminal virtual e hilos | `qemu/README.md` y `userland/README.md`. | `qemu/pty-smoke.py`, `qemu/ptyjob-smoke.py`, `qemu/pthread-smoke.py` | `python3 repos/tests/qemu/pty-smoke.py esp` |
| Validar almacenamiento F3 | [`tecnica/03-smokes/03-almacenamiento-y-red.md`](../tecnica/03-smokes/03-almacenamiento-y-red.md). | `qemu/virtio-smoke.py`, `ext4-smoke.py`, `partition-smoke.py`, `overlay-smoke.py`, `9p-smoke.py` | `python3 repos/tests/qemu/ext4-smoke.py esp` |
| Validar metadatos locales F3.1-a | [`tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md`](../tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md) §14 y `qemu/README.md`. | `qemu/fsmeta-smoke.py` | `python3 repos/tests/qemu/fsmeta-smoke.py esp` |
| Validar `*at` con `dirfd` real (F3.1-b) | [`tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md`](../tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md) §15 y `qemu/README.md`. | `qemu/fsat-smoke.py` | `python3 repos/tests/qemu/fsat-smoke.py esp` |
| Validar xattrs y `flock` (F3.1-b) | [`tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md`](../tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md) §16 y `qemu/README.md`. | `qemu/xattrflock-smoke.py` | `python3 repos/tests/qemu/xattrflock-smoke.py esp` |
| Validar `mknod`/FIFO (F3.1-c) | [`tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md`](../tecnica/03-smokes/03-almacenamiento-y-red/02-overlay-y-metadatos.md) §17 y `qemu/README.md`. | `qemu/mknod-smoke.py` | `python3 repos/tests/qemu/mknod-smoke.py esp` |
| Validar UDP (F3.2) | [`tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md`](../tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md) §18 y `qemu/README.md`. | `qemu/net-smoke.py` | `python3 repos/tests/qemu/net-smoke.py esp` |
| Validar TCP cliente (F3.2) | [`tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md`](../tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md) §18 y `qemu/README.md`. | `qemu/tcp-smoke.py` | `python3 repos/tests/qemu/tcp-smoke.py esp` |
| Validar el fallback e1000e sin virtio-net (F5) | [`tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md`](../tecnica/03-smokes/03-almacenamiento-y-red/03-red-y-particiones.md) §18bis y `qemu/README.md`. | `qemu/e1000e-smoke.py` | `python3 repos/tests/qemu/e1000e-smoke.py esp` |
| Validar el inventario ACPI/DMAR (F5) | [`tecnica/03-smokes/01-arranque-y-shell.md`](../tecnica/03-smokes/01-arranque-y-shell.md) §2quinquies y `qemu/README.md`. | `qemu/iommu-smoke.py` | `python3 repos/tests/qemu/iommu-smoke.py esp` |
| Validar 9p read-write (F3.3-c) | [`tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md`](../tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md) §26 y `qemu/README.md`. | `qemu/9p-smoke.py` | `python3 repos/tests/qemu/9p-smoke.py esp` |
| Validar la instalación local de `xpm` (F3.4) | [`tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md`](../tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md) §27 y `qemu/README.md`. | `qemu/xpm-smoke.py` | `python3 repos/tests/qemu/xpm-smoke.py esp` |
| Validar sincronización/búsqueda/instalación HTTP de `xpm` (F3.2-a/b) | [`tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md`](../tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md) §28 y `qemu/README.md`. | `qemu/xpm-net-smoke.py` | `python3 repos/tests/qemu/xpm-net-smoke.py esp` |
| Validar el overlay persistente `/persist` (F3.4) | [`tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md`](../tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md) §29 y `qemu/README.md`. | `qemu/persist-smoke.py` | `python3 repos/tests/qemu/persist-smoke.py esp` |
| Añadir un smoke | `estructura.md` §3 y `qemu/README.md`. | `qemu/matrix-smoke.sh` y `ci/README.md` | `SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh` |
| Depurar un fallo en QEMU/TCG | `qemu/README.md` (requisitos) y [inventario y matriz](03-inventario-y-matriz.md) §4. | Log en `target/kernel-tests/` | `SERIAL_LOG=serial.log ACCEL=tcg TIMEOUT=90 python3 repos/tests/qemu/<smoke>.py esp` |
| Preparar la closure dinámica | [`userland/README.md`](../../userland/README.md), sección Build en [`userland/docs/01-contenido-y-build.md`](../../userland/docs/01-contenido-y-build.md). | `userland/build.sh` | `KAVRION_ABI=linux bash repos/tests/userland/build.sh` y `cargo xtask image` |
| Cambiar la matriz o CI | `ci/README.md` y `estructura.md` §3. | `qemu/matrix-smoke.sh`, `ci/github-actions.yml` | `SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh` |

Para depurar TCG, revisa primero `esp/EFI/BOOT/BOOTX64.EFI`, las rutas de OVMF y
el log de boot. Si el fallo solo aparece con KVM, compara con `KVM=0` y
`ACCEL=tcg`; si es una carrera, repite con `TIMEOUT` más alto antes de tocar
código. Los smokes de consola no necesitan `$DISPLAY`.

