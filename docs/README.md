# kernel-tests — documentación

[← Índice del repositorio](../README.md)

`kernel-tests` reúne las pruebas de integración del sistema completo: arranque
UEFI en QEMU/OVMF, smokes por consola serie, fixtures de userland para el
cargador ELF, matriz de humo y validación local (sin CI remoto). No es un crate del workspace: no
tiene `Cargo.toml` y no se ejecuta con `cargo test -p kernel-tests`. Los tests se
lanzan con scripts de `qemu/` y `python3`.

Los fixtures Linux fuente viven en `userland/linux/`; `userland/build.sh` está
gateado y por defecto sale con rc=2: el build explícito es
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`). La pasada actual de código y documentación (2026-12-30)
está commiteada y pusheada a `dev` (mergeado a `main` mediante PR).

Este directorio es el portal de navegación. [`tecnica.md`](tecnica.md) es el
índice de la documentación técnica; el detalle por dominio vive en
[`tecnica/`](tecnica/) y el mapa de código y las reglas de extensión, en
[`estructura.md`](estructura.md).

El portal conserva la introducción y el mapa general; el detalle está dividido
por bloques en [`guia/`](guia/).

## Subpáginas

| Subpágina | Contenido |
|---|---|
| [`guia/01-portal-y-estructura.md`](guia/01-portal-y-estructura.md) | Qué hay en `docs/`, cómo usarla, páginas de dominio, estructura de la documentación técnica y orden recomendado. |
| [`guia/02-estado-actual.md`](guia/02-estado-actual.md) | Estado vigente, validación local de referencia e histórica y tabla de áreas/estado. |
| [`guia/03-inventario-y-matriz.md`](guia/03-inventario-y-matriz.md) | Inventario de fixtures y smokes y funcionamiento de la matriz. |
| [`guia/04-criterios-y-mapa.md`](guia/04-criterios-y-mapa.md) | Criterios de aceptación verdes y mapa orientado a tareas. |
| [`guia/05-tests-host-y-mantenimiento.md`](guia/05-tests-host-y-mantenimiento.md) | Tests de host y build, límites y deuda, próximos pasos y mantenimiento del portal. |

## Orden de lectura

1. Lee este portal y abre la página de dominio que corresponda.
2. Consulta [`guia/01-portal-y-estructura.md`](guia/01-portal-y-estructura.md)
   para orientarte entre `docs/`, `docs/tecnica/` y las guías de dominio.
3. Usa [`guia/02-estado-actual.md`](guia/02-estado-actual.md) y
   [`guia/03-inventario-y-matriz.md`](guia/03-inventario-y-matriz.md) para el
   estado y el inventario de smokes.
4. Revisa [`guia/04-criterios-y-mapa.md`](guia/04-criterios-y-mapa.md) para
   criterios verdes y tareas, y
   [`guia/05-tests-host-y-mantenimiento.md`](guia/05-tests-host-y-mantenimiento.md)
   para límites, deuda y mantenimiento.
