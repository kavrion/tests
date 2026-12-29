# Documentación — estado actual

[← Índice del portal](../README.md) · [Anterior: portal y estructura](01-portal-y-estructura.md) · [Siguiente: inventario y matriz →](03-inventario-y-matriz.md)

## 2. Estado actual

Estado del árbol: la pasada actual de extracción/neutralización (2026-12-29)
está commiteada y pusheada a `dev` (sin merge a `main`); los cortes anteriores se
conservan como referencia histórica.

Corte de diciembre de 2026. La matriz está pensada para ejecutarse en TCG y,
cuando existe, en KVM; las funcionalidades de F2 y F3 ya están integradas en el
kernel y sus smokes se ejecutan por defecto. Los pasos con fixture opcional se
omiten con aviso cuando la matriz detecta que falta, salvo `fsmeta` y `9p`, que
fallan si no encuentran busybox; `xpm`, `xpm-net` y `xpm-aur` se omiten en la
matriz si falta su bundle o fixture, y `persist` si falta el fixture busybox.
Los que exigen una
closure en la imagen fallan en el preflight del cpio con un mensaje claro.

No hay CI remoto: todas las pruebas y verificaciones se ejecutan en local; los
workflows del workspace solo pueden ser `workflow_dispatch` manuales y no se
depende de ellos.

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
fmt --check`, clippy host/bare-metal/UEFI y builds release native-only/UEFI
(`--features uefi,abi-linux`) OK; `repos/packaging/tests/run.sh` OK. Los
fixtures Linux fuente viven en `userland/linux/` y `userland/build.sh` está
gateado: por defecto sale rc=2; usar
`KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o
`KAVRION_BUILD_LINUX_FIXTURES=1`). El compositor ya define su uAPI DRM Linux
local y compila en el build Linux explícito. No se ejecutaron smokes
QEMU/libvirt/E2E, builds de ISO, `xtask image`, `mkxiso` ni
`xpm`/`xpkg`/`xpm-aur`; última pasada histórica de `mkxiso`: 785/786 (caso 629
preexistente). Deuda residual: modelo POSIX de sesión/tty/fork en services, DAC
chmod/chown en `services/vfs/permissions.rs`, nombres de opciones tmpfs en
`services/fd/mount.rs`, rutas/sysfs DRM en services, `ping_group_range` en
services, UTS names/comments, catálogo devfs de test-support, `signed=false`,
`TASK_SPAWN` reservado, timers/yield KNA, userland ring 3 nativo, ARM/microkernel
y release firmado/hardware.

Validación histórica (2026-12-20): ejecutó
`scripts/ci-release-matrix.sh` con **16 PASS / 0 FAIL / 7 SKIP** (pasos
opt-in o sin rootfs F6 cacheado), validó dos builds reproducibles bit a bit
del ISO online final `out/kavrion-online/kavrion-2026.12.20-x86_64.iso`
(SHA-256 `82243b58d2250a49b7fc25ee6b1905a849e3af086358465d6a7964bdd640b8a0`),
la autoinstalación E2E `core` (`X_AUR_TOOLS=0`) y el E2E interactivo
`full`/Hyprland con AUR real vía `xpm-aur`, y el arranque del disco instalado
(UEFI/OVMF) con login `x`/`kavrion`. La identidad visible es X + kernel
Kavrion: `/etc/os-release` con `NAME/PRETTY_NAME="X"`, `ID=x`,
`ID_LIKE=arch`; hostname `x`; `/etc/issue` `X (Kavrion)`; `/proc/version`
`Kavrion version 0.1.0-kavrion (Kavrion) #1 Kavrion 0.1.0`; `uname -s` sigue
siendo `Linux` por ABI. Los tests de host/materiales de la misma fecha:
`kernel-packaging` 252 checks y `mkxiso` 785 tests; la integración del helper
AUR se prueba en el repo externo `xpm-aur` (no hay smoke QEMU AUR dedicado; el
flujo AUR real se validó en el E2E del instalador online). Los smokes
herméticos no usan Internet ni DNS externo.

Validación histórica: la instalación offline con QEMU/OVMF y el arranque del
disco instalado (2026-12-17) llegaron a `Multi-User System` en ~28 s de pared
(`250ms` kernel + `24.897s` userspace; validación post-instalación superada),
sin crash de GLib y con `kernel: enosys 467` como único aviso `enosys` benigno;
NetworkManager gestionaba `lo` y `eth0` como `connected (externally)`, con
`ip a`/`route`, `/etc/resolv.conf` (`nameserver 10.0.2.3`) y HTTP/TCP contra
`10.0.2.2` operativos. La serie de login `serial-getty@ttyS0` quedó
verificada con sonda el 2026-12-14 (autologin root, shell interactiva,
`id -u=0` y `F6-LOGIN-OK`); solo queda como opcional la verificación de
`NETLINK_AUDIT` y un smoke permanente de login.

| Área | Estado | Dónde se prueba |
|---|---|---|
| Arranque UEFI, memoria, paging, ACPI/APIC y shell | Integrado. | `boot-smoke.sh`, `interactive-smoke.py`. |
| Initramfs embebido en el KBI (`.kavrion`) y fallback al fichero | Integrado; ESP solo-KBI y `INITRD_MODE=embedded`, fallback con `INITRD_MODE=file`. | `build-kbi.sh`, `boot-smoke.sh`. |
| Parking de APs tras `ExitBootServices` (F5/ADR-0021) | Integrado; `-smp 4` en TCG y `-smp 4,12,16` en KVM. | `smp-park-smoke.py`. |
| Teclado PS/2/VGA en el TUI de `xinstall` | Integrado; Enter/Enter numérico como CR, flechas como secuencias de escape en modo raw. | `ps2-tui-smoke.py`. |
| Inventario ACPI/DMAR y VT-d (F5) | Integrado; `AcpiTables` (FACP/DSDT/SSDT) y `Dmar` (DRHD/RMRR/ATSR) se publican en serie, el kernel programa VT-d (remap/IR/dominios por BDF) y el smoke arranca con y sin `-device intel-iommu` (`IOMMU=1`, por defecto 0). | `iommu-smoke.py`, `iommu-ir-smoke.py`. |
| Módulo de demostración KMA-M0..M3 | Integrado; el kernel embebe los fixtures y usa `KmaManager` (`init`/`exit`/`Busy`/imports/tampered con W^X). | `kma-smoke.py` (`KMA=1` en la matriz). |
| Shell, VFS tmpfs, `fork`/`wait4` y `execve` | Integrado. | `interactive-smoke.py`. |
| ash interactiva, job control, pipes y redirecciones | Integrado. | `ash-smoke.py`. |
| Señales básicas y Ctrl-C | Integrado. | `signal-smoke.py`. |
| `poll`/`ppoll` y `epoll` básico | Integrado; `epoll` soporta `EPOLLET` y `EPOLLONESHOT` por registro; faltan `epoll_create`, `EPOLLEXCLUSIVE` y anidamiento. | `poll-smoke.py`. |
| Scheduler preemptivo y FPU/SSE2 por tarea | Integrado. | `preempt-smoke.py`, `fpu-smoke.py`. |
| Región alta de usuario, VMAs y `SIGSEGV` | Integrado. | `high-smoke.py`. |
| Page cache, `CpioFs` y `mmap` file-backed | Integrado; `MAP_SHARED\|PROT_WRITE` en tmpfs con writeback/`msync` y `mprotect` RO->RW, y pins compartidos validados con `/proc/meminfo`. | `filemap-smoke.py`. |
| Cargador dinámico y `ld.so` | Integrado. | `dyn-smoke.py`. |
| bash y coreutils dinámicos | Integrado. | `bash-smoke.py`. |
| PTY, `/dev/pts` y `bash -i` | Integrado. | `pty-smoke.py`. |
| Job control PTY (`SIGWINCH`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill`) | Integrado (F2.1). | `ptyjob-smoke.py`. |
| Stop/continue y estados `WUNTRACED`/`WCONTINUED` | Integrado (F2.1). | `job-smoke.py`. |
| Hilos, futex, mutex y condición | Integrado. | `pthread-smoke.py`. |
| virtio-blk legacy y virtio-rng | Integrado. | `virtio-smoke.py`. |
| ext4 read-only sobre virtio-blk | Integrado (F3). | `ext4-smoke.py`. |
| MBR/GPT, primera partición en `/mnt` y `/dev/vda1` como block special file (con busybox) | Integrado (F3.3-a). | `partition-smoke.py`. |
| Overlay con copy-up, whiteout, copy-up de metadatos, hard link, rename de ficheros y xattrs | Integrado (F3.1-c). | `overlay-smoke.py`. |
| Metadatos locales F3.1-a: symlink, hard link, rename, chmod, chown, utimensat y mkdir/rmdir | Implementado en tmpfs y smoke en la matriz (`FSMETA=1`). | `fsmeta-smoke.py`. |
| Syscalls `*at` con `dirfd` real | Integrado (F3.1-b) y smoke en la matriz (`FSAT=1`); deuda en `dirfd` con ruta obsoleta. | `fsat-smoke.py`. |
| xattrs y `flock` | Integrado (F3.1-b) y smoke en la matriz (`XATTRFLOCK=1`); deuda en `fcntl` locks. | `xattrflock-smoke.py`. |
| `mknod`/`mknodat` y FIFOs | Integrado (F3.1-c) y smoke en la matriz (`MKNOD=1`); FIFOs admiten `O_RDWR`; deuda en nodos de carácter/bloque/socket. | `mknod-smoke.py`. |
| UDP, ICMP y DHCP sobre virtio-net legacy y red user-mode | Integrado (F3.2) y smokes en la matriz (`DHCP=1`, `NET=1`); soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg`, ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range` y renovación/rebinding DHCP T1/T2. Deuda: IPv6, offloads/VLAN/jumbo/varias colas, NICs más allá de virtio/e1000e/r8169 y cobertura incompleta de errores ICMP; los smokes son herméticos sin Internet ni DNS externo. | `dhcp-smoke.py`, `net-smoke.py`. |
| TCP cliente y servidor sobre virtio-net legacy y red user-mode | Integrado (F3.2) y smokes en la matriz (`TCP=1`, `TCPSRV=1`); TCP fiable con retransmisión SYN/datos/FIN, backoff RTO, timers en `poll`, reensamblado OOO, ventana del peer con scaling, congestión mínima, keepalive y TIME_WAIT 60 s; `listen`/`accept`/`accept4` y `Pending::NetAccept`. Sin SACK, SYN cookies ni PMTU. | `tcp-smoke.py`, `tcp-server-smoke.py`. |
| e1000e (Intel 82574L) sin virtio-net | Integrado (F5) y smoke opcional en la matriz (`E1000E=1`, por defecto 0); exige MAC/link/DHCP, `/etc/resolv.conf`, MSI-X (`msix=1`, `irq>0`) y UDP echo sobre `-device e1000e`. Sin offloads/VLAN/jumbo ni varias colas. | `e1000e-smoke.py`. |
| 9p read-write sobre virtio-9p legacy (`/host`) | Integrado (F3.3-c) y smoke en la matriz (`NINEP=1`); deuda en xattrs, `mknod` char/block/socket, `fsync` desde el VFS y virtio-fs. | `9p-smoke.py`. |
| Instalación local de `xpm` (binario dinámico, `.xp`, symlink y payload) | Integrado (F3.4) y smoke en la matriz (`XPM=1`); usa `cache/xpm/xpm-local` y `/usr/opt/xpm`. | `xpm-smoke.py`. |
| Sincronización, búsqueda e instalación HTTP de `xpm` | Integrado (F3.2-a/b) y smoke en la matriz (`XPMNET=1`): repositorio local en `0.0.0.0:45680`, QEMU user-mode y virtio-net legacy; `xpm -Sy`, `-Ss xaudit-hello` e instalación de `xaudit-hello` con `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0` y `XPM-NET-SMOKE-DONE`. Verifica binario, symlink, payload y base de datos local; HTTP plano con `sig_level`/`database_sig_level="never"`. TLS y GPG tienen smokes propios. | `xpm-net-smoke.py`, `tls-smoke.py`, `gpg-smoke.py`. |
| Overlay persistente `/persist` sobre 9p (dos arranques) | Integrado (F3.4) y smoke en la matriz (`PERSIST=1`); requiere busybox. | `persist-smoke.py`. |
| Framebuffer por píxeles | Integrado. | `cargo xtask screenshot`. |
| DRM de memoria, `/dev/dri/card0` y dumb buffers | Integrado (F4.1) y smoke en la matriz (`DRM=1`). | `drm-smoke.py`. |
| virtio-gpu moderno sobre `/dev/dri/card0` | Integrado (F4.1b) y smoke en la matriz (`GPU=1`); se omite si QEMU no anuncia `virtio-gpu-pci`. | `gpu-smoke.py`. |
| virtio-input y `/dev/input/event0` con lectura, `poll` e ioctls evdev | Integrado (F4.2b) y smoke en la matriz (`INPUT=1`); se omite si QEMU no anuncia `virtio-keyboard-pci`. | `input-smoke.py`. |
| Compositor de usuario y presentación por DRM dumb buffer | Integrado (F4.3) y smoke en la matriz (`COMPOSITOR=1`); enlaza el rlib de `kernel-gfx`, compone 640x400 y presenta con `ADDFB2`/`SETCRTC`/`PAGE_FLIP`; se omite sin `virtio-gpu-pci`, `python3` o `bin/compositor`. | `compositor-smoke.py`. |
| Mesa llvmpipe / EGL/GLES sobre rootfs F6 | Pasa en el laboratorio (llvmpipe, píxel 0,128,255,255) con la región alta de 4 GiB y `MAX_VMAS = 1024` (la evidencia original se tomó con 1 GiB). No cableado en la matriz (se ejecuta a mano). | `mesa-smoke.py` (log `cache/f6/logs/mesa-smoke.log`). |
| Wayland genérico (logind, seat, systemd --user, D-Bus, weston headless, wl_shm) | Pasa con `WAYLAND_SMOKE_SHIM=0` (todos los `WLCHK`); `F6_SYSTEMD_SHIM=0` por defecto. No cableado en la matriz (se ejecuta a mano). | `wayland-smoke.py` (log `cache/f6/logs/wayland-smoke.log`). |
| Secure Boot (OVMF secboot + claves locales) | Positivo y negativo verificados en el laboratorio con herramientas locales bajo `cache/tools`; no cableado en la matriz (se ejecuta a mano). | `secureboot-smoke.py` (logs `cache/sb/logs/`). |
| TPM 2.0 (firmware/ACPI y driver con `swtpm`) | Arranque sin regresión, tabla ACPI TPM2 CRB leída por QMP, `kernel: acpi tpm2 rev=`, `kernel: tpm2 ready`, PCR 16 extendida, `/sys/class/tpm/tpm0` (`10:224`, versión 2), `/dev/tpm0` y actividad de OVMF en `swtpm`; no cableado en la matriz (se ejecuta a mano). | `tpm-smoke.py` (logs `cache/sb/logs/`: `tpm-boot.log`, `tpm-swtpm.log`, `tpm-acpi.txt`). |
| Instalación offline/online QEMU/OVMF y disco instalado | Validado en local (2026-12-20): ISO online final reproducible y E2E `core` + interactivo `full`/Hyprland; el arranque instalado muestra identidad X + Kavrion y login `x`/`kavrion`. La validación histórica offline (2026-12-17) llegó a login en ~28 s (`250ms` kernel + `24.897s` userspace; `polkit.service` falla en el perfil `core` mínimo), con NetworkManager gestionando `lo` y `eth0`, `ip a`/`route`, `/etc/resolv.conf` (`nameserver 10.0.2.3`) y HTTP/TCP a `10.0.2.2` OK; sin crash GLib y solo `kernel: enosys 467` benigno. Limitaciones: DNS externo no verificable en el host y no usado por los smokes herméticos, LUKS/btrfs fuera del MVP y aviso `old-kernel` de systemd por el número `0.1.0` (menor que 5.14), benigno. | Validación local E2E (fuera de la matriz de `qemu/`). |

F2.1 quedó cerrado: page cache compartida con pins/refcounts y job control de
PTY (`SIGSTOP`/`SIGCONT`, `WUNTRACED`/`WCONTINUED`, `SIGWINCH`, `jobs`, `bg`,
`fg`). Los smokes `job` y `ptyjob` lo cubren. F3.1-a cubre los metadatos del
filesystem local sobre tmpfs: symlink, hard link, rename, chmod, chown,
utimensat y mkdir/rmdir; `fsmeta-smoke.py` los ejercita con busybox y
`stat`/`readlink`. F3.1-b añade las syscalls `*at` con un `dirfd` real
(`fsat-smoke.py`), los xattrs y `flock` (`xattrflock-smoke.py`) y el copy-up de
metadatos (symlink, chmod, chown y utimensat) sobre `/overlay`
(`overlay-smoke.py`). F3.1-c añade `mknod`/`mknodat` y FIFOs
(`mknod-smoke.py`) y amplía `overlay-smoke.py` con hard link, rename de
ficheros y set/remove de xattrs sobre el archivo copiado. F3.2 cierra la red
virtual: UDP (`net-smoke.py`: socket, bind efímero, `getsockname`, `sendto` y
`recvfrom` bloqueante) y TCP cliente (`tcp-smoke.py`: `connect`, `write` y
`read`) sobre virtio-net legacy y la red user-mode de QEMU, con ping/pong contra
`10.0.2.2`; los smokes son herméticos (sin Internet ni DNS externo). El kernel
soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/
`recvmsg`, ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range`, DHCP con
renovación/rebinding T1/T2, `listen`/`accept`/`accept4` y `Pending::NetAccept`,
y TCP fiable con retransmisión SYN/datos/FIN, backoff RTO, timers en `poll`,
reensamblado OOO, ventana del peer con scaling, congestión mínima, keepalive y
TIME_WAIT 60 s (sin SACK, SYN cookies ni PMTU). F5 añade `e1000e-smoke.py`: el
mismo DHCP/UDP sin virtio-net, con `-device e1000e`, MAC/link y
`/etc/resolv.conf` (matriz `E1000E=1`). F3.3-a cierra los nodos de bloque:
`partition-smoke.py` comprueba `/dev/vda1` como block special file y el montaje
por fuente en `/mnt2` cuando hay busybox, además de la tabla MBR/GPT y `/mnt`;
`kernel-fs::partition::read_partitions` está integrado y el paso está validado.
F3.3-b cerró 9p de solo
lectura y F3.3-c lo amplió a read-write: `9p-smoke.py` expone un share `host0`
que el kernel monta en `/host` sobre virtio-9p legacy, lista y lee `hello.txt`,
comprueba `subdir/nested.txt` y el tipo regular con `bb stat`, y después crea
`rw.txt`/`rwdir`/symlink/hard link/FIFO/`trunc.txt`, renombra, aplica `chmod
600` y `touch -d @1234567890`; al cerrar QEMU verifica el contenido, modo,
mtime, `nlink` y la ausencia de nombres viejos en el share del host; el paso
está verde en la matriz. Queda deuda en nodos de carácter/bloque/socket, rename
de directorios sobre overlay, un `dirfd` con la ruta ya borrada o renombrada,
`fcntl` locks, IPv6, offloads/VLAN/jumbo/varias colas, NICs más allá de
virtio/e1000e/r8169 y cobertura incompleta de errores ICMP. F3.4 cierra la
instalación local de `xpm` y el overlay persistente sobre 9p: `xpm-smoke.py`
instala el paquete `.xp` con el binario dinámico de `cache/xpm/xpm-local` en
una raíz temporal y valida versión, salida 0, symlink y payload;
`persist-smoke.py` escribe `/persist/file.txt` en un primer arranque, verifica
`root/upper/file.txt` en el host y lo lee en un segundo arranque sobre el mismo
share `host0`. Ambos están verdes en la matriz (`XPM=1`, `PERSIST=1`). F3.2-a/b
añade `xpm-net-smoke.py` (`XPMNET=1`): genera un repositorio `xaudit` desde el
paquete externo, lo sirve en `0.0.0.0:45680` sobre HTTP plano, inyecta
`userland/linux/xpm-net.sh` en una copia temporal del initramfs y valida con el `xpm`
pristine `-Sy`, `-Ss xaudit-hello` e instalación de `xaudit-hello`
(`XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`,
`XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, la entrada
`xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`), verificando binario,
symlink, payload y base de datos local; usa `sig_level="never"` y
`database_sig_level="never"`. TLS y GPG se validan con smokes propios; `xpm-aur`
tiene cobertura tier 0 en QEMU, la integración del helper se prueba en el repo
externo `xpm-aur` y el flujo AUR real se validó en el E2E del instalador online
(sin smoke QEMU AUR dedicado). El siguiente bloque es F5 (hardware real/SMP);
builds en chroot y virtio-fs quedan para más adelante. Los smokes se documentan
en `docs/tecnica/03-smokes/05-red-seguridad-consola.md`.
En el corte actual la matriz funcional está verde (incluidos XPMNET, XPM,
PERSIST, NET, TCP, NINEP y el boot KVM); el screenshot se ejecutó aparte y
también pasó.

