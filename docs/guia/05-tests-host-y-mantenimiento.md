# Documentación — tests de host, límites y mantenimiento

[← Índice del portal](../README.md) · [Anterior: criterios y mapa de tareas](04-criterios-y-mapa.md)

## 7. Tests de host y build

La suite de host vive en los crates del workspace, no en este repo. Desde la
raíz del workspace:

```bash
source scripts/env.sh

cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings
cargo clippy -p kernel --target x86_64-unknown-uefi --features uefi \
  --bin kernel-uefi --offline -- -D warnings
cargo test --workspace --offline
bash repos/packaging/tests/run.sh

KAVRION_ABI=linux bash repos/tests/userland/build.sh
cargo xtask image
```

`cargo test --workspace --offline` ejecuta la suite de host de todos los crates.
Validación local de referencia (2026-12-29, extracción/neutralización de
semántica Linux residual en core/services/net/fs/gfx/drivers/fd y guard):
`cargo test --workspace --offline --no-fail-fast -- --test-threads=1` =
**3067 passed, 0 failed, 1 ignored** (`kavrion-abi` 33, `abi-native` 3,
`abi-linux` 811 = 50 contrato + 761 adaptador y 50 standalone, `kernel-boot` 3,
`kernel-core` 231 lib + 25 de arquitectura, `kernel-services` 703,
`kernel-fs` 285, `kernel-net` 168 = 82 unit + 86 integración, `kernel-gfx`
84 = 59 unit + 25 integración, `kernel-drivers` 404, `kernel-libs` 61,
`kernel-user` 22, `kernel-tools` 6, `kernel` 5 default y 5 con `abi-linux`,
`libs/ext4-ro` 120, `libs/free-list-alloc` 14, `kma` 88 + 1 doctest); `cargo
fmt --check`, clippy host/bare-metal/UEFI y builds release native-only/UEFI OK;
`repos/packaging/tests/run.sh` OK. `repos/tests/userland/build.sh` está
gateado: por defecto sale rc=2 con instrucciones; el build Linux explícito usa
`KAVRION_ABI=linux` (o `KAVRION_BUILD_LINUX_FIXTURES=1`). No se ejecutaron
smokes QEMU/libvirt/E2E, builds de ISO, `xtask image`, `mkxiso` ni
`xpm`/`xpkg`/`xpm-aur`; la última pasada histórica de `mkxiso` fue 785/786
(caso 629 preexistente). La pasada actual está commiteada y pusheada a `dev` (sin merge a `main`).

En la validación histórica del 2026-12-20 pasaron
`scripts/ci-release-matrix.sh` (16 PASS / 0 FAIL / 7 SKIP), `cargo fmt --check`,
clippy host+UEFI, `cargo test --workspace --offline`, los tests de
`kernel-packaging` (`bash repos/packaging/tests/run.sh`, 252 checks) y
los de `mkxiso` (785 tests); la integración del helper AUR vive en el repo
externo `xpm-aur`.
`kernel-tests` no tiene tests de host propios; el recuento de tests cambia con
cada bloque y no es un contrato de este repo.
`cargo xtask image` construye el PE UEFI y el initramfs, y copia el resultado a
`esp/`. Para generar el initramfs Linux hace falta ejecutar antes el build
explícito `KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`); el script por defecto sale con rc=2 sin
compilar ni empaquetar.

`userland/build.sh` compila `userland/linux/*.rs` con `rustc` y el target
`x86_64-unknown-none`, compila `userland/linux/pthread.c` con
`gcc`/`cc -O2 -pthread` cuando existen compilador y `cache/rootfs`, copia la
closure dinámica mínima de esa cache y verifica el `newc` resultante. Si existe
`cache/xpm/xpm-local`, copia el binario `xpm`, sus bibliotecas y el paquete
`.xp` a `/usr/opt/xpm`, junto con el script versionado
`userland/linux/xpm-local.sh` (hay enlaces simbólicos en `userland/` para
compatibilidad); sin esa cache el cpio sigue siendo válido y la matriz omite el
smoke `xpm`. Los fixtures opcionales no se versionan: busybox se deja en
`userland/build/busybox` y `pthread.elf` se genera en el mismo directorio.

No ejecutes `cargo test -p kernel-tests`: el repo no es un crate. Sus pruebas
son los smokes de `qemu/` y la matriz.

## 8. Límites, deuda y próximos pasos

Límites actuales de la cobertura:

- **Smokes de laboratorio y sandbox**: `mesa-smoke.py`, `wayland-smoke.py`,
  `secureboot-smoke.py`, `tpm-smoke.py` y `sandbox-smoke.py` **no están
  cableados en `matrix-smoke.sh`** (no hay variables `MESA`, `WAYLAND`,
  `SECUREBOOT`, `TPM` ni `SANDBOX`) ni en CI remoto (no existe). Mesa llvmpipe
  y Wayland genérico pasan en el
  laboratorio sin shim (`WAYLAND_SMOKE_SHIM=0`, `F6_SYSTEMD_SHIM=0`) con la
  región alta de 4 GiB y `MAX_VMAS = 1024` (evidencia original con 1 GiB);
  `sandbox-smoke.py` pasa con
  namespaces, seccomp, file caps y VFS DAC; Secure Boot/TPM pasan y el kernel
  implementa TPM 2.0 CRB (`ACPI TPM2`, PCR 16, `/dev/tpm0`,
  `/sys/class/tpm/tpm0`). Quedan TPM 1.2/TIS/`/dev/tpmrm0`/log TCG2 y
  sellado/atestación.
- `SIGSTOP`/`SIGTSTP`/`SIGCONT` están cubiertos por `job-smoke.py` y
  `ptyjob-smoke.py`; `signal-smoke.py` sigue centrado en `SIGINT`, `SIGTERM`,
  `SIGUSR1` y Ctrl-C, no en la suspensión. `ptyjob` no envía Ctrl-C.
- ext4 cubre RO y RW acotado (`ext4-rw-smoke.py`); no hay journal replay,
  htree ni persistencia de metadatos mutados en memoria, y el page cache de
  disco es acotado.
- El overlay cubre copy-up, whiteout, symlink, copy-up de metadatos (chmod,
  chown y utimensat), hard link, rename de ficheros y set/remove de xattrs
  sobre el archivo copiado; no cubre ACL, copy-up de xattrs del lower, rename
  de directorios, directorios opacos ni redirect; el workdir se valida pero no
  se usa.
- F3.1-a cubre metadatos locales sobre tmpfs (symlink, hard link, rename,
  chmod, chown, utimensat y mkdir/rmdir), F3.1-b añade `*at` con `dirfd` real,
  xattrs y `flock`, y F3.1-c añade `mknod`/`mknodat` y FIFOs (con `O_RDWR` vía
  `PipeDual`). Queda deuda en nodos de carácter/bloque/socket, rename de
  directorios sobre overlay, un `dirfd` con la ruta ya borrada o renombrada y
  `fcntl` locks. `fsmeta-smoke.py` exige busybox con los applets de metadatos y
  no se omite si falta el fixture.
- No hay XSAVE/AVX: el fixture FPU usa solo XMM/SSE2 y una instrucción AVX
  provoca `#UD`.
- `epoll` soporta `EPOLLET` (por registro) y `EPOLLONESHOT` (rearme por
  `EPOLL_CTL_MOD`); faltan `epoll_create`, `EPOLLEXCLUSIVE` y anidamiento;
  `ppoll` ignora la máscara de señales.
- El job control de PTY de F2.1 está cubierto (`job` y `ptyjob`); `/dev/tty`
  por PTY y `pselect` completo siguen pendientes; `openat2` con `RESOLVE_*`,
  `rseq` (validación de registro/desregistro) y `timer_create`/`sigaltstack`
  están implementados.
- La red es local y hermética en los smokes: red user-mode de QEMU,
  `10.0.2.15/24` con puerta de enlace `10.0.2.2`, `AF_INET`/`AF_UNIX`/
  `AF_NETLINK`, `SCM_CREDENTIALS`/`SCM_RIGHTS`, `O_NONBLOCK`/`SOCK_NONBLOCK`/
  `MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg`, `listen`/`accept`/`accept4`
  con `Pending::NetAccept`, ICMP `SOCK_DGRAM`/`SOCK_RAW` con
  `ping_group_range`, DHCP con renovación/rebinding T1/T2 y TCP fiable
  (retransmisión SYN/datos/FIN, backoff RTO, timers en `poll`, reensamblado
  OOO, ventana del peer con scaling, congestión mínima, keepalive y TIME_WAIT
  60 s; sin SACK, SYN cookies ni PMTU). Deuda: IPv6, offloads/VLAN/jumbo/
  varias colas, NICs más allá de virtio/e1000e/r8169 y cobertura incompleta de
  errores ICMP. Los smokes requieren los puertos 45678/45679/45680/45681
  libres y no salen a Internet ni usan DNS externo; el DNS externo no es
  verificable en el host.
- **Instalación y disco instalado**: la instalación offline/online y el arranque
  del disco instalado están validados en QEMU/OVMF (ver [estado actual](02-estado-actual.md) §2), con `eth0`
  gestionada por NetworkManager y HTTP/TCP a `10.0.2.2`; LUKS y btrfs quedan
  fuera del MVP (ext4-only). La identidad visible es X + kernel Kavrion
  (`os-release` `NAME/PRETTY_NAME="X"`, `ID=x`, `ID_LIKE=arch`; hostname `x`;
  `/etc/issue` `X (Kavrion)`; `/proc/version` `Kavrion version 0.1.0-kavrion
  (Kavrion) #1 Kavrion 0.1.0`; `uname -s` `Linux` por ABI); systemd mantiene el
  aviso/taint `old-kernel` porque el número `0.1.0` es menor que 5.14, benigno.
  `polkit.service` falla en el perfil `core` mínimo.
- En el arranque del disco instalado el único aviso `kernel: enosys` observado
  fue `467` (`open_tree_attr`), benigno; no hubo crash de GLib.
- 9p es read-write (`9p-smoke.py`): cubre create/mkdir/symlink/hard link/FIFO/
  rename/chmod/truncate y verifica el share en el host. Siguen fuera los xattrs,
  `mknod` de char/block/socket, `fsync` desde el VFS y virtio-fs. Los nodos de
  bloque se cubren con `/dev/vda1` y el montaje por fuente en
  `partition-smoke.py` (con busybox); no hay nodos de carácter/socket ni `dev_t`
  reales.
- La instalación local de `xpm` (`xpm-smoke.py`) está verde con el binario
  dinámico de `cache/xpm/xpm-local`: ejercita el cargador high-PIE grande,
  `fsync`/`fdatasync`, `futimens` vía `utimensat` con `UTIME_NULL`, los flags de
  `getrandom` y la colocación concurrente de `mmap`. F3.2-a/b
  (`xpm-net-smoke.py`) cubre la sincronización, búsqueda e instalación HTTP de
  la base de datos y del paquete `xaudit-hello` desde un repositorio local por
  HTTP plano (`sig_level`/`database_sig_level="never"`), con verificación de
  binario, symlink, payload y base de datos local. `xpm-aur` tier 0, GPG y TLS
  con fixtures locales tienen smokes propios; el flujo AUR real se validó en el
  E2E del instalador online (sin smoke QEMU AUR dedicado) y la integración del
  helper se prueba en `xpm-aur`. El mirror HTTPS externo no se ejerce en smokes
  herméticos. Los fixtures son externos y la matriz omite los pasos si faltan.
- El overlay persistente `/persist` (`persist-smoke.py`) se apoya en un share 9p
  y dos arranques; no sustituye a ext4 RW ni a virtio-fs y requiere busybox
  (`bb sh`).
- Los fixtures opcionales (busybox, `pthread.elf`) reducen la cobertura cuando
  faltan y la matriz los omite con un aviso, salvo `fsmeta` y `9p`, que fallan
  si falta busybox. La closure dinámica de `cache/rootfs` no es opcional para
  `dyn`, `bash` y `pty`: sin ella esos pasos fallan en el preflight del cpio.

Pendientes obligatorios (cerrados): identidad X + kernel Kavrion
(2026-12-17, con hostname `x` y `/etc/issue` `X (Kavrion)` en la ISO online),
arranque reducido de ~41 s a ~28 s con la caché de directorios ext4 e
instalación completa de `xinstall` con validación post-instalación y
autoinstalación `cidata`.

Deuda y próximos pasos de pruebas, en orden:

1. F2 restante: `/dev/tty` por PTY y detalles de `pselect`; la page
   cache compartida y el job control de PTY de F2.1 ya están cubiertos.
2. F3.2-a/b, F3.3-a/b/c y F3.4 cerrados: sincronización/búsqueda/instalación
   HTTP de `xpm` (`xpm-net-smoke.py`), nodos de bloque
   (`partition-smoke.py`), 9p RO y 9p RW (`9p-smoke.py`), instalación local de
   `xpm` (`xpm-smoke.py`) y overlay persistente `/persist`
   (`persist-smoke.py`). Siguiente: F5 (hardware real/SMP); builds en chroot y
   virtio-fs quedan para más adelante; el AUR real ya se validó en el E2E del
   instalador online y no tiene smoke QEMU dedicado. En metadatos queda nodos
   de carácter/bloque/socket, rename de directorios sobre overlay, `dirfd` con
   ruta obsoleta y `fcntl` locks; en red, IPv6, offloads/VLAN/jumbo/varias
   colas, NICs más allá de virtio/e1000e/r8169 y cobertura incompleta de
   errores ICMP.
3. Aparcado de F1: SMP, higher-half y crecimiento del heap por frames.
4. Añadir LTP subset, `strace` diff, syzkaller y la matriz ampliada (SMP, RAM,
   NVMe, UKI) en ejecución local programada, según `ci/README.md`; no hay CI
   remoto.

## 9. Documentos relacionados y mantenimiento

| Documento | Uso |
|---|---|
| [`README.md`](../../README.md) | Índice breve del repositorio y enlaces a las páginas de dominio. |
| [`tecnica.md`](../tecnica.md) | Índice técnico y orden de lectura. |
| [`tecnica/`](../tecnica/) | Detalle por dominio: pirámide, QEMU, smokes, matriz, ABI/gráficos/estrés, validación local/release y próximos pasos. |
| [`estructura.md`](../estructura.md) | Árbol, extensiones y límites del repo. |
| [`qemu/README.md`](../../qemu/README.md) | Índice de requisitos y detalle de cada smoke (subpáginas en [`qemu/docs/`](../../qemu/docs/)). |
| [`userland/README.md`](../../userland/README.md) | Índice de fixtures, ELF, ABI y `build.sh` (subpáginas en [`userland/docs/`](../../userland/docs/)). |
| [`ci/README.md`](../../ci/README.md) | Índice de matriz, logs, criterios y validación local (subpáginas en [`ci/docs/`](../../ci/docs/)). |
| [`ci/github-actions.yml`](../../ci/github-actions.yml) | Boceto histórico de workflow, no usado. |

Mantenimiento del índice:

- Al añadir o quitar un smoke, actualiza la tabla de [inventario y matriz](03-inventario-y-matriz.md) §3, la variable en
  `matrix-smoke.sh`, `qemu/README.md` (y sus subpáginas en `qemu/docs/`), la página de dominio de `docs/`
  (`smokes-arranque-y-shell.md`, `smokes-graficos.md` o
  `smokes-almacenamiento-y-red.md`), el índice `tecnica.md`, la subpágina
  correspondiente de `tecnica/03-smokes/` y su índice, `userland/README.md`
  (si trae fixture; subpáginas en `userland/docs/`) y `ci/README.md`
  (subpáginas en `ci/docs/`). Si la página es nueva, actualiza también
  el portal [`docs/README.md`](../README.md) y la tabla de páginas de dominio de [portal y estructura](01-portal-y-estructura.md) §1.
- Al cambiar un fixture o la closure dinámica, actualiza `userland/README.md` y
  la columna «Requiere además». El bundle `cache/xpm/xpm-local`,
  `userland/linux/xpm-local.sh` y `userland/linux/xpm-net.sh` se documentan en
  `userland/README.md` (y sus subpáginas en `userland/docs/`) y en [inventario y matriz](03-inventario-y-matriz.md) §3; el layout de `/persist` y su
  verificación en el host, en
  `tecnica/03-smokes/03-almacenamiento-y-red/04-9p-xpm-y-persistencia.md`.
- Al cerrar un bloque, corrige el estado en [estado actual](02-estado-actual.md) §2 y en los documentos de diseño;
  no dejes una nota de fase antigua como si fuera el estado actual.
- Mantén los enlaces relativos y comprueba que existen; no enlaces a rutas
  locales ni a artefactos generados.
- No versiones logs, screenshots, `userland/build/` ni `__pycache__/`.
