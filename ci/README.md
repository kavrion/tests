# CI y matriz de pruebas — F0/L0

[← Índice del repositorio](../README.md)

Este directorio contiene la matriz ejecutable de F0/L0 y sus criterios. No hay
CI remoto en este repo ni en el workspace: todas las pruebas, builds y
verificaciones se ejecutan en local. `ci/github-actions.yml` es un boceto
histórico y no está activo; no se usa como gate ni como dependencia. Si se
conserva algún workflow en el workspace, queda limitado a `workflow_dispatch`
manual. El ejecutor local de la matriz de release es
`scripts/ci-release-matrix.sh`. Aquí se concretan comandos, criterios,
artefactos y aprovisionamiento de fixtures locales.

Estado del árbol: la pasada actual de extracción/neutralización (2026-12-30)
está commiteada y pusheada a `dev` (mergeado a `main` mediante PR); los cortes anteriores se
conservan como referencia histórica. El detalle de la matriz y de la validación
local está dividido por bloques en [`docs/`](docs/).

## Subpáginas

| Subpágina | Contenido |
|---|---|
| [`docs/01-matriz-f0-l0.md`](docs/01-matriz-f0-l0.md) | Matriz F0/L0 ejecutable, comandos, criterios y artefactos por test. |
| [`docs/02-requisitos-y-checkout.md`](docs/02-requisitos-y-checkout.md) | Requisitos de host/fixtures y pasos desde un checkout limpio. |
| [`docs/03-matriz-local-y-variables.md`](docs/03-matriz-local-y-variables.md) | Comandos de matriz local, ejecutor de release y tabla de variables/timeouts. |
| [`docs/04-lineas-serie-y-screenshot.md`](docs/04-lineas-serie-y-screenshot.md) | Líneas serie esperadas, patrones de `boot-smoke.sh`, smoke interactivo y criterios de screenshot. |
| [`docs/05-validacion-y-reglas.md`](docs/05-validacion-y-reglas.md) | Validación local vigente e histórica, fixtures locales, futuro LTP/syzkaller y reglas. |

## Orden de lectura

1. [`docs/01-matriz-f0-l0.md`](docs/01-matriz-f0-l0.md) para la matriz y sus
   criterios de aceptación.
2. [`docs/02-requisitos-y-checkout.md`](docs/02-requisitos-y-checkout.md) para
   preparar el host y la ESP.
3. [`docs/03-matriz-local-y-variables.md`](docs/03-matriz-local-y-variables.md)
   para ejecutar la matriz y ajustar variables/timeouts.
4. [`docs/04-lineas-serie-y-screenshot.md`](docs/04-lineas-serie-y-screenshot.md)
   para interpretar la salida serie y el screenshot.
5. [`docs/05-validacion-y-reglas.md`](docs/05-validacion-y-reglas.md) para la
   validación local, los fixtures y el criterio de merge.
