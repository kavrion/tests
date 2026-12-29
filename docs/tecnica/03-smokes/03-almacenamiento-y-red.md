# 03 — almacenamiento, metadatos y red

[← Índice del catálogo](../03-smokes.md) · [Anterior: gráficos](02-graficos.md) · [Siguiente: ejecución y criterios →](04-ejecucion-y-criterios.md)

Guía de uso: [`docs/smokes-almacenamiento-y-red.md`](../../smokes-almacenamiento-y-red.md) · Requisitos y comandos: [`qemu/README.md`](../../../qemu/README.md).

Este archivo es el índice del bloque de almacenamiento, metadatos y red del
catálogo técnico. El detalle está dividido por bloques en la carpeta
[`03-almacenamiento-y-red/`](03-almacenamiento-y-red/) y conserva los
encabezados y la numeración `§N` originales.

## Subpáginas

| Subpágina | Contenido | Secciones |
|---|---|---|
| [`01-virtio-ext4-nvme.md`](03-almacenamiento-y-red/01-virtio-ext4-nvme.md) | virtio-blk/rng, ext4 RO/RW y NVMe. | 3, 4, 4b, 4c. |
| [`02-overlay-y-metadatos.md`](03-almacenamiento-y-red/02-overlay-y-metadatos.md) | overlay, fsmeta, fsat, xattrflock y mknod. | 5, 14, 15, 16, 17. |
| [`03-red-y-particiones.md`](03-almacenamiento-y-red/03-red-y-particiones.md) | red UDP/TCP, e1000e y particiones. | 18, 18bis, 25. |
| [`04-9p-xpm-y-persistencia.md`](03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md) | 9p read-write, `xpm` local, `xpm-net` y persistencia `/persist`. | 26, 27, 28, 29. |

## Orden de lectura

1. [`01-virtio-ext4-nvme.md`](03-almacenamiento-y-red/01-virtio-ext4-nvme.md):
   bloque y sistemas de archivos (virtio, ext4, ext4 RW y NVMe).
2. [`02-overlay-y-metadatos.md`](03-almacenamiento-y-red/02-overlay-y-metadatos.md):
   overlay y metadatos locales (`fsmeta`, `fsat`, `xattrflock` y `mknod`).
3. [`03-red-y-particiones.md`](03-almacenamiento-y-red/03-red-y-particiones.md):
   red virtual, fallback e1000e y particiones.
4. [`04-9p-xpm-y-persistencia.md`](03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md):
   `9p`, `xpm`, `xpm-net` y persistencia sobre 9p.

Para comandos y variables de ejecución, consulta [`qemu/README.md`](../../../qemu/README.md)
y [`docs/smokes-almacenamiento-y-red.md`](../../smokes-almacenamiento-y-red.md).
