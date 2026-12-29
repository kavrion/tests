# Documentación — portal y estructura

[← Índice del portal](../README.md) · [Siguiente: estado actual →](02-estado-actual.md)

## 1. Qué hay en docs/ y cómo usarla

`docs/` no contiene scripts ni fixtures: contiene el portal, el índice, el
detalle técnico y el mapa de código, todo en Markdown. Los comandos concretos de
cada smoke están en [`qemu/README.md`](../../qemu/README.md), el recetario de
ejecución en [`ejecucion.md`](../ejecucion.md), y el contrato de los binarios de
prueba en [`userland/README.md`](../../userland/README.md).

| Documento | Responde a | Cuándo abrirlo |
|---|---|---|
| [`README.md`](../../README.md) | Índice del repositorio | Enlaces a las páginas de `docs/` |
| [`README.md`](../README.md) | Este portal: índice general y acceso a las guías, al detalle técnico y al mapa de código. | Para orientarse y elegir la prueba correcta. |
| [`guia/`](../guia/) | Detalle del portal por bloques: estructura, estado, inventario/matriz, criterios/mapa y tests/mantenimiento. | Para consultar el estado o el inventario. |
| [`tecnica.md`](../tecnica.md) | Índice técnico: tabla de archivos y orden de lectura. | Para localizar el dominio correcto antes de leer. |
| [`tecnica/`](../tecnica/) | Detalle por dominio: pirámide, QEMU, smokes, matriz, ABI/gráficos/estrés, validación local/release y próximos pasos. | Cuando necesites el diseño o los comandos de un área concreta. |
| [`estructura.md`](../estructura.md) | Árbol, responsabilidad de cada archivo, dónde añadir smokes/fixtures y qué no debe entrar. | Antes de crear un script o un fixture. |
| [`qemu/README.md`](../../qemu/README.md) | Índice de requisitos de QEMU/OVMF y catálogo de smokes (detalle en [`qemu/docs/`](../../qemu/docs/)). | Para ejecutar o depurar un smoke aislado. |
| [`userland/README.md`](../../userland/README.md) | Índice de fixtures, layout ELF, ABI de syscalls, `build.sh` y stack SysV (detalle en [`userland/docs/`](../../userland/docs/)). | Para entender o ampliar un binario de prueba. |
| [`ci/README.md`](../../ci/README.md) | Índice de matriz F0/L0, requisitos, logs, líneas serie y validación local (detalle en [`ci/docs/`](../../ci/docs/)). | Para consultar la matriz, criterios y validación local (no hay CI remoto). |
| [`ci/github-actions.yml`](../../ci/github-actions.yml) | Boceto histórico de workflow; no está activo ni se usa. | Solo como referencia histórica. |

### Páginas de dominio del README raíz

El README raíz quedó como índice. Estas páginas conservan su contenido
sustantivo, separado por responsabilidad:

| Página | Contenido |
|---|---|
| [`proposito-y-estado.md`](../proposito-y-estado.md) | Propósito, encaje en el workspace, niveles L0-L4 y estado. |
| [`smokes-arranque-y-shell.md`](../smokes-arranque-y-shell.md) | Arranque UEFI/KBI/KMA, shell, busybox, ash, señales, poll, preempt, FPU, memoria de usuario, loader dinámico, bash, PTY, job control y pthread. |
| [`smokes-graficos.md`](../smokes-graficos.md) | fbcon, DRM, virtio-gpu, virtio-input, compositor, Mesa llvmpipe y Wayland genérico (estado y bloqueos). |
| [`smokes-almacenamiento-y-red.md`](../smokes-almacenamiento-y-red.md) | virtio-blk/rng, ext4, particiones, overlay, metadatos, red virtual, 9p, `xpm` y persistencia. |
| [`fixtures-y-userland.md`](../fixtures-y-userland.md) | Fixture pthread, closure dinámica de `build.sh`, builtin `run` y syscalls del smoke interactivo. |
| [`matriz-y-variables.md`](../matriz-y-variables.md) | Orden y criterios de `matrix-smoke.sh`, variables, timeouts y logs. |
| [`ejecucion.md`](../ejecucion.md) | Comandos de la matriz y de cada smoke, desde el workspace y desde `kernel-tests`. |
| [`operacion-y-reglas.md`](../operacion-y-reglas.md) | Reglas, tests de host y validación local. |
| [`licencia.md`](../licencia.md) | Licencia dual y atribución. |
| [`login-serie.md`](../login-serie.md) | Mapa del rootfs/PAM/NSS, cobertura de `serial-getty@ttyS0`, verificación del login serie (2026-12-14), cobertura XTGETTCAP en modo no-contenedor y comandos exactos. |

### Estructura de la documentación técnica

`docs/` es el portal; no duplica el detalle. La documentación técnica se divide
así:

| Archivo | Contenido |
|---|---|
| [`tecnica.md`](../tecnica.md) | Índice: tabla archivo -> contenido y orden de lectura. |
| [`tecnica/01-piramide-y-objetivos.md`](../tecnica/01-piramide-y-objetivos.md) | Propósito, estado, pirámide y criterios generales. |
| [`tecnica/02-qemu-y-sesiones.md`](../tecnica/02-qemu-y-sesiones.md) | QEMU/OVMF, arranque, driver de consola y depuración. |
| [`tecnica/03-smokes.md`](../tecnica/03-smokes.md) | Índice del catálogo de fixtures y smokes; el detalle está en `tecnica/03-smokes/`. |
| [`tecnica/03-smokes/`](../tecnica/03-smokes/) | Subpáginas del catálogo: arranque/shell, gráficos, almacenamiento/red, ejecución/criterios, red/seguridad/consola (Secure Boot y TPM) y [`06-wayland-mesa.md`](../tecnica/03-smokes/06-wayland-mesa.md) (Mesa llvmpipe y Wayland genérico). |
| [`tecnica/04-matriz-y-variables.md`](../tecnica/04-matriz-y-variables.md) | Matriz, variables, timeouts, logs y criterios verdes. |
| [`tecnica/05-abi-graficos-estres.md`](../tecnica/05-abi-graficos-estres.md) | ABI, gráficos e2e y estrés/fuzz. |
| [`tecnica/06-ci-y-release.md`](../tecnica/06-ci-y-release.md) | Validación local, criterio de merge y puertas de release. |
| [`tecnica/07-proximos-pasos.md`](../tecnica/07-proximos-pasos.md) | Próximos pasos y deuda. |
| [`estructura.md`](../estructura.md) | Mapa del código: árbol, responsabilidades, extensión y límites. |

Regla de tamaño: si un documento de `tecnica/` supera ~400-600 líneas, se divide
por dominio, se actualiza este índice y se dejan enlaces cruzados; no se crea un
monolito nuevo.

Orden recomendado:

1. Lee el README raíz como índice y abre la página de dominio que corresponda.
2. Usa este índice para localizar el smoke o el fixture.
3. Consulta `qemu/README.md` para requisitos y `userland/README.md` para el ABI.
4. Si vas a añadir cobertura, lee `estructura.md` y `ci/README.md` antes de
   tocar `matrix-smoke.sh`.

