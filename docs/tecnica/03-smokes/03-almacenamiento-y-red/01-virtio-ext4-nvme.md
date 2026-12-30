# 03.1 — virtio, ext4 y NVMe

[← Índice del catálogo](../../03-smokes.md) · [← Índice de almacenamiento y red](../03-almacenamiento-y-red.md) · [Siguiente: overlay y metadatos →](02-overlay-y-metadatos.md)

Guía de uso: [`docs/smokes-almacenamiento-y-red.md`](../../../smokes-almacenamiento-y-red.md) · Requisitos y comandos: [`qemu/README.md`](../../../../qemu/README.md).

## 3. Virtio (`virtio-smoke.py`)

**Qué valida.** El self-test de lectura de virtio-blk legacy y la inicialización
de virtio-rng. Arranca la ESP con un disco raw temporal de 1 MiB (`mkstemp`)
cuyo sector 0 empieza por `KERNEL0!`, adjuntado con
`-drive if=none,id=disk,file=<img>,format=raw` y
`-device virtio-blk-pci,disable-modern=on,drive=disk`, y añade
`-device virtio-rng-pci,disable-modern=on`. Exige:

- `kernel: virtio-blk capacity=2048` (1 MiB = 2048 sectores de 512 bytes).
- `kernel: virtio-blk sector0=0x000000004e52454b` (primer dword little-endian de
  `KERN`, calculado a partir del patrón).
- `kernel: virtio-rng ok`.

**Comportamiento.** Con los tres marcadores termina QEMU, comprueba que la
imagen sigue conteniendo `KERNEL0!` (el self-test de boot solo lee), borra la
imagen y las variables OVMF temporales y anuncia `virtio-smoke: OK`. En fallo
imprime las últimas 40 líneas de la consola y sale con 1. Reutiliza
`QemuSession`/`AnsiFilter` con `importlib`, usa solo la biblioteca estándar y no
depende de `pexpect`.

**Variables.** `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT`, `ACCEL` y
`SERIAL_LOG` (opcional).

**Limitaciones.** Solo prueba el self-test de lectura del bloque y la
inicialización del RNG; `write_sectors` y `fill_random` están cubiertos por
tests de host sin I/O real, pero no se ejercitan en el arranque. El disco no
contiene ext4, así que el boot registra `kernel: ext4 none`.

## 4. ext4 (`ext4-smoke.py`)

**Qué valida.** El filesystem ext4 read-only de F3. Crea una imagen real de
16 MiB con `mkfs.ext4 -q -F -b 4096 -d <root> <img> 16M` a partir de un
directorio con `hello.txt` (`hello from ext4\n`) y `subdir/`. Arranca QEMU/OVMF
con `-drive if=none,id=disk,file=<img>,format=raw` y
`-device virtio-blk-pci,disable-modern=on,drive=disk`, espera
`kernel: ext4 mounted`, envía `ls /mnt` (exige `hello.txt` y `subdir`),
`cat /mnt/hello.txt` (exige `hello from ext4`) y `exit` (exige
`kernel: userland exit status=0`).

**Requisitos y limpieza.** Si falta `mkfs.ext4`, imprime
`ext4-smoke: skipped (mkfs.ext4 not found...)` y sale con 0. Limpia siempre
imagen, árbol temporal y variables OVMF. Reutiliza `QemuSession`/`AnsiFilter`
con `importlib` y acepta `SERIAL_LOG`.

**Limitaciones.** Valida montaje y lectura, no escritura, journal ni page cache;
el overlay se prueba aparte en `overlay-smoke.py`.

## 4b. ext4 read-write (`ext4-rw-smoke.py`)

**Qué valida.** El camino de escritura de ext4 a través del VFS. Crea la misma
imagen real de 16 MiB con `hello.txt`, arranca QEMU/OVMF con un único
virtio-blk legacy y ejecuta el fixture estático `ext4rw` desde el initramfs.
El fixture comprueba primero que el montaje de arranque sigue siendo de solo
lectura (`O_CREAT` en `/mnt` devuelve `EROFS`), hace `umount2("/mnt")`,
`mount("/dev/vda", "/mnt", "ext4", 0)`
(sin `MS_RDONLY`), comprueba que `hello.txt` sigue intacto, crea
`/mnt/new.txt`, `mkdir /mnt/newdir`, escribe `child.txt`, renombra
`new.txt` a `renamed.txt`, añade con `O_APPEND`, trunca `child.txt` con
`O_TRUNC`, crea un hard link y un symlink, lee el symlink, hace `unlink` de
`gone.txt` y `rmdir` de `emptydir`.

**Verificación de host.** Tras terminar QEMU, `debugfs` comprueba el contenido
exacto de `/hello.txt`, `/renamed.txt`, `/hard` y `/newdir/child.txt`, que
`/renamed.txt` tenga `Links: 2`, que `/link` apunte a `/mnt/renamed.txt` y que
`/gone.txt`, `/emptydir` y `/new.txt` ya no existan. Después ejecuta
`e2fsck -fn` y exige código 0 (imagen limpia). Los checks con `debugfs` o
`e2fsck` se omiten con aviso si falta el binario.

**Requisitos y limpieza.** Si falta `mkfs.ext4`, imprime
`ext4-rw-smoke: skipped (mkfs.ext4 not found...)` y sale con 0. Si falta
`userland/build/ext4rw.elf`, intenta ejecutar `userland/build.sh` (que está
gateado: por defecto sale rc=2, por lo que el rebuild requiere
`KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`); si el
`initramfs.cpio` de userland es más nuevo que el de la ESP, lo copia antes de
arrancar. Limpia siempre imagen, árbol temporal y variables OVMF. Acepta
`SERIAL_LOG`, `ACCEL` y `TIMEOUT` (90 s en la ejecución recomendada).

**Limitaciones.** No hay journal ni consistencia ante caídas: la librería
`ext4-ro` escribe metadatos y datos sin transacciones, no replica el journal y
rechaza directorios htree. El `barrier` del bloque es un no-op porque el
driver legacy no negocia `VIRTIO_BLK_F_FLUSH`; la imagen se valida tras el
cierre ordenado de QEMU. Las escrituras offset se implementan como
lectura+splice+reescritura completa del fichero.

## 4c. NVMe (`nvme-smoke.py`)

Arranca la ESP con QEMU/OVMF y una imagen ext4 real de 16 MiB (`hello.txt`,
`subdir/`) adjuntada como namespace NVMe
(`-drive if=none,id=nvmeblk,...` + `-device nvme,serial=deadbeef,drive=nvmeblk`).
Antes del prompt exige `kernel: nvme ready`, `kernel: nvme capacity=` y
`kernel: nvme block devices nvme0n1`; después usa los builtins del shell:
`mount /dev/nvme0n1 /mnt ext4` (`mount: status=0`), `ls /mnt` (`hello.txt`,
`subdir`), `cat /mnt/hello.txt` (`hello from ext4`), `write
/mnt/nvme-smoke.txt nvme smoke write` (`write: status=0`), `sync`
(`sync: status=0`), `umount /mnt` (`umount: status=0`) y `exit`. Al cerrar
QEMU, `debugfs` exige el contenido exacto de `/nvme-smoke.txt` y
`/hello.txt`, y `e2fsck -fn` exige el filesystem limpio. Se omite si falta
`mkfs.ext4`; la matriz lo ejecuta solo con `NVME=1` (apagado por defecto) y
también comprueba que QEMU anuncia el dispositivo `nvme`.

**Estado.** `kernel-services::nvme` (`repos/services/src/nvme.rs`; clase PCI `01:08:02`, BAR0 MMIO, admin/I/O queues,
Identify, PRP, polling y `/dev/nvme0n1`) está integrado y el shell expone
`mount`, `umount`, `sync` y `write`; el smoke está validado con `NVME=1`.

