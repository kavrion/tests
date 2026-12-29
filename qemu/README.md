# qemu — requisitos y smokes

[← Índice del repositorio](../README.md)

Smokes de arranque e integración sobre QEMU/OVMF. Todos usan la consola serie
para sincronizarse y comparten el driver `QemuSession`/`AnsiFilter` de
`interactive-smoke.py` (importado con `importlib`, sin `pexpect`).

El detalle está dividido por bloques en [`docs/`](docs/).

## Subpáginas

| Subpágina | Contenido |
|---|---|
| [`docs/01-requisitos-y-laboratorio.md`](docs/01-requisitos-y-laboratorio.md) | Requisitos de QEMU/OVMF y fixtures, smokes de laboratorio F6 y seguridad, KMA-M1 y KBI/initramfs embebido. |
| [`docs/02-smokes.md`](docs/02-smokes.md) | Catálogo de smokes y script `matrix-smoke.sh`, con lo que valida cada uno y si necesita busybox. |
| [`docs/03-uso-y-variables.md`](docs/03-uso-y-variables.md) | Comandos de uso, variables comunes y por smoke, y artefactos generados. |
| [`docs/04-f6-y-libvirt.md`](docs/04-f6-y-libvirt.md) | Rootfs F6, aceptación libvirt real y validaciones registradas. |

## Orden de lectura

1. [`docs/01-requisitos-y-laboratorio.md`](docs/01-requisitos-y-laboratorio.md)
   para preparar QEMU/OVMF, los fixtures y los smokes de laboratorio.
2. [`docs/02-smokes.md`](docs/02-smokes.md) para elegir un smoke y conocer su
   contrato y marcadores.
3. [`docs/03-uso-y-variables.md`](docs/03-uso-y-variables.md) para ejecutar la
   matriz o smokes sueltos y ajustar variables.
4. [`docs/04-f6-y-libvirt.md`](docs/04-f6-y-libvirt.md) para F6 y la validación
   libvirt real.
