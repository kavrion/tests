# userland — fixture mínimo para L0

[← Índice del repositorio](../README.md)

Programas de usuario x86_64, estáticos y sin libc, pensados como **prueba de
humo** del cargador ELF y de las entradas de syscalls del kernel. Los fuentes
Linux viven en `linux/` (`*.rs`, `pthread.c`, `gpg-smoke.sh`, `tls-smoke.sh` y
`xpm-*.sh`); los scripts de la raíz (`gpg-smoke.sh`, `tls-smoke.sh`,
`xpm-local.sh`, `xpm-net.sh`, `xpm-aur.sh`) son enlaces simbólicos a `linux/`.
`linux/hello.rs` escribe `hello from userland\n` por stdout y usa `int 0x80`
como fixture de compatibilidad; `linux/shell.rs` es el `init` interactivo del
initramfs con ABI Linux x86_64 (`syscall`), y el resto de fixtures cubre
`execve`, señales, memoria de usuario, `mmap` file-backed, `*at`,
xattrs/`flock`, `mknod`/FIFO, red virtual, PTY/job control, hilos glibc y
busybox opcional.

`build.sh` está gateado al ABI Linux: por defecto sale con rc=2 sin compilar
ni empaquetar y muestra las instrucciones; hay que ejecutarlo explícitamente
con `KAVRION_ABI=linux bash repos/tests/userland/build.sh` o con
`KAVRION_BUILD_LINUX_FIXTURES=1`.

> **Esto es un fixture de pruebas, no un producto.** No hay ABI estable; puede
> cambiar o desaparecer cuando el kernel avance de nivel.

El detalle está dividido por bloques en la carpeta [`docs/`](docs/).

## Subpáginas

| Subpágina | Contenido |
|---|---|
| [`docs/01-contenido-y-build.md`](docs/01-contenido-y-build.md) | Introducción, tabla de archivos y salidas de `build/`, requisitos, `build.sh`, presentación del compositor y layout ELF esperado. |
| [`docs/02-abi-syscalls.md`](docs/02-abi-syscalls.md) | ABI de syscalls de `shell.rs` (`syscall` x86_64), wrappers de red y `int 0x80` de `hello.rs`. |
| [`docs/03-shell-y-fixtures.md`](docs/03-shell-y-fixtures.md) | Builtins de `shell.rs` y fixtures `fork`, `run`, `spin`, `fpu`, `sig`, `highmem`, `filemap`, `dyn` y `bash`. |
| [`docs/04-red-pty-pthread-busybox.md`](docs/04-red-pty-pthread-busybox.md) | Fixtures `pty`, `mknod`, `net`, `tcp`, `tcp-server`, `job`, `ptyjob`, `pthread`; busybox (`bb`, `bsh`, `bb sh`) y filesystem de prueba. |
| [`docs/05-stack-kernel-verificacion.md`](docs/05-stack-kernel-verificacion.md) | Stack inicial SysV y `echo.rs`, `hello.rs`, cómo consume el kernel los fixtures, verificación manual, limpieza y aviso. |

## Orden de lectura

1. [`docs/01-contenido-y-build.md`](docs/01-contenido-y-build.md) para el
   inventario de fixtures, requisitos y `build.sh`.
2. [`docs/02-abi-syscalls.md`](docs/02-abi-syscalls.md) para la ABI que espera
   el kernel.
3. [`docs/03-shell-y-fixtures.md`](docs/03-shell-y-fixtures.md) y
   [`docs/04-red-pty-pthread-busybox.md`](docs/04-red-pty-pthread-busybox.md)
   para el contrato y los marcadores de cada fixture.
4. [`docs/05-stack-kernel-verificacion.md`](docs/05-stack-kernel-verificacion.md)
   para el stack inicial, el consumo desde el kernel y la verificación manual.
