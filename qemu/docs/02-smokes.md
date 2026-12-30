# qemu — catálogo de smokes

[← Índice](../README.md) · [Anterior: requisitos y laboratorio](01-requisitos-y-laboratorio.md) · [Siguiente: uso y variables →](03-uso-y-variables.md)

## Smokes

| Script | Qué prueba | Necesita busybox |
|---|---|---|
| `boot-smoke.sh` | Arranque UEFI: exige `kernel: boot ok`, `cpu ok`, `syscall ok`, `framebuffer`, `memory free_mib=`, `paging root=`, `paging active`, `acpi madt cpus=`, `acpi fadt ok`, `apic ok`, `ap parked=`, `timer ok`, `timer post-cr3`, `processes ok`, `entering userland` y `kernel> `. Acepta una ESP (incluida solo-KBI) o una imagen de disco; `CPUS=1` y `ACCEL=tcg` por defecto; `INITRD_MODE=embedded|file` exige `initrd: embedded size=` o `initrd: file size=` y `kernel: initrd len=`. | No |
| `kbi-smoke.sh` | Construye un KBI con `build-kbi.sh` y arranca una ESP que solo contiene `EFI/BOOT/BOOTX64.EFI` (sin `initramfs.cpio`), exigiendo `initrd: embedded size=` y `kernel: boot ok`. La matriz lo ejecuta con `KBI=1` (por defecto) y `KBI=0` lo omite. | No |
| `smp-park-smoke.py` | Gate F5/ADR-0021: arranca con `-smp 4` (configurable con `CPUS`, admite lista `4,12,16`), exige `kernel: ap parked=N-1`, `kernel: ap online=N-1`, `kernel: ap ipi ok` y `kernel: tlb shootdown ok` (con CPUS=1 exige `online=0`), rechaza `ap error`/`ap timeout`/`ipi fail`/`shootdown fail` y ejecuta `ls`, `cat /hello.txt` y `exit`. Usa `MEMORY` (8G por defecto) para colocar la imagen del kernel por encima de la ventana de usuario. | No |
| `ps2-tui-smoke.py` | Teclado PS/2/VGA sobre el TUI de `xinstall`: arranca la ISO con `-display none` (VGA por defecto) y monitor HMP, inyecta `sendkey` (`ret`, `down`, `up`, `kp_enter` y texto) y recorre el configurador completo hasta la confirmación de `Dualboot: X will be installed...` (disco, modo, idioma, teclado, zona horaria, hostname, usuario/contraseña, perfil, escritorio, extras, virtualización y NetworkManager). Cubre Enter/Enter numérico como CR, flechas como secuencias de escape y entrada de texto fuera de la UART; valida con `screendump` que la pantalla final es consola monocroma sin bandas de color y se detiene antes de reparticionar. Requiere la ISO y `qemu-img`. | No |
| `fbcon-smoke.py` | Vista previa F4.0 de la consola de framebuffer: exige `kernel: fbcon ok`, espera `kernel> `, ejecuta `clear` y `echo FBCON_PROBE_12345` y comprueba el marcador; con `FBCON=0` se omite con código 0. No muestrea píxeles: eso queda en los tests de `kernel-gfx` y en `cargo xtask screenshot`. | No |
| `drm-smoke.py` | F4.1 `/dev/dri/card0` y dumb buffers: exige `kernel: drm ok`, `card0` en `ls /dev/dri`, ejecuta el builtin `drm` y comprueba `drm: version ok`, `dumb ok`, `map ok`, `flip ok` y `ok`; con `DRM=0` se omite con código 0. El fixture crea un dumb 256x128, lo mapea `MAP_SHARED`, rellena un patrón, hace `ADDFB2`/`SETCRTC`/`PAGE_FLIP` y limpia con `RMFB`/`munmap`/`DESTROY_DUMB`. | No |
| `gpu-smoke.py` | F4.1b moderno: arranca con `virtio-gpu-pci,disable-legacy=on` y exige `kernel: virtio-gpu ok width=... height=...`, `kernel: drm backend=virtio-gpu`, `kernel: drm ok`, `card0` y los mismos marcadores del fixture `drm`; con `GPU=0` o sin `virtio-gpu-pci` en QEMU se omite con código 0. | No |
| `compositor-smoke.py` | F4.3 presentación: arranca con `virtio-gpu-pci,disable-legacy=on`, exige `kernel: virtio-gpu ok`, `kernel: drm backend=virtio-gpu`, `kernel: drm ok` y ejecuta el builtin `compositor`. El fixture `userland/linux/compositor.rs` enlaza el rlib real de `kernel-gfx`, define su uAPI DRM Linux local y compila en el build Linux explícito (`KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`), compone terminal/editor/monitor en 640x400, copia la superficie al dumb buffer con `pitch / 4`, presenta con `ADDFB2`/`SETCRTC`/`PAGE_FLIP` y relee píxeles del mapping. Marcadores: `compositor: drm ok`, `render ok`, `flip ok`, `ok` y `status=0`. Se omite con `COMPOSITOR=0`, sin `virtio-gpu-pci`, sin `python3` o si el cpio no lleva `bin/compositor`. | No |
| `input-smoke.py` | F4.2b virtio-input: arranca con `virtio-keyboard-pci,disable-legacy=on` y monitor HMP, exige `kernel: virtio-input name=...`, ejecuta el builtin `input`, espera `input: name=`/`input: bits ok`, inyecta `sendkey a` y exige `input: key ok`, `input: ok` e `input: status=0`; con `INPUT=0` o sin `virtio-keyboard-pci` en QEMU se omite con código 0. | No |
| `xhci-input-smoke.py` | F5 fallback xHCI: arranca con `qemu-xhci` + `usb-kbd` (sin virtio), exige `kernel: virtio-input none`, `kernel: xhci ready` y `kernel: xhci msix=1`, ejecuta el builtin `input` con `input: name=xhci-kbd`, inyecta `sendkey a` y exige `input: key ok`, `input: ok`, `input: status=0` y, si hay MSI-X, `xhci irq=N>0`; rechaza `kernel: xhci error`/`input: fail`. Con `XHCI=0` (por defecto), sin `python3`, sin ESP o sin `qemu-xhci`/`usb-kbd` se omite con código 0. | No |
| `interactive-smoke.py` | Shell interactiva: `ls`, `cat`, `pid`, `fork`, `run`, `exit`; con `BUSYBOX=1`, `bb`, applets y `bsh`. | Opcional |
| `ash-smoke.py` | Aceptación F1/F2: ash interactiva, `ls -l`, pipes, `dd`, redirecciones, `/dev/null` y procfs. | Sí (si falta, se omite con código 0) |
| `signal-smoke.py` | `sig` (`rt_sigaction`/`rt_sigreturn`, `SIG_IGN`) y `Ctrl-C` (0x03) sobre ash. | Sí |
| `poll-smoke.py` | `poll`: bloqueo real en `poll(POLLIN, -1)` hasta que un hijo escribe, luego `epoll_create1`/`epoll_ctl`/`epoll_wait`; exige `poll ok`, `epoll ok` y `poll: status=0`. El kernel cubre `EPOLLET`/`EPOLLONESHOT` por registro; faltan `epoll_create`, `EPOLLEXCLUSIVE` y anidamiento. | No |
| `preempt-smoke.py` | Preempción por timer con `spin`: exige `kernel: preempt `. | No |
| `fpu-smoke.py` | Estado FPU/SSE2 por tarea con `fpu`: `fpu ok` y `fpu: status=0`. | No |
| `high-smoke.py` | Región alta de usuario (base de 64 GiB, 4 GiB) con `highmem`: `mmap`/`mprotect`/`munmap`, W+X anónimo privado y transiciones RW/RWX/RX, `EFAULT` y `SIGSEGV` en hijos; exige `highmem: ok` y `highmem: status=0`. Falla contra un kernel sin la región alta. | No |
| `filemap-smoke.py` | `mmap` file-backed con `filemap`: `/hello.txt` en tmpfs con `MAP_SHARED\|PROT_WRITE`, segundo mapping compartido, writeback con `msync` y `mprotect` RO->RW, más `/usr/bin/hello-dyn` en el `CpioFs` de `/usr` (donde `MAP_SHARED\|PROT_WRITE` y `mprotect` RO->RW siguen `EINVAL`); valida pins compartidos con `/proc/meminfo` y exige `filemap: share ok` cuando hay `CpioFs`. Exige `filemap: shared rw ok`, `filemap: ok` y `filemap: status=0` y acepta/registra `filemap: cpio skip`. | No |
| `fsmeta-smoke.py` | Metadatos locales F3.1-a con trece comandos `bb`: symlink, hard link, rename, chmod, chown y utimensat; exige `600:1000:1000:2`, `symbolic link`, el destino `a` y `1234567890` y anuncia `fsmeta-smoke: OK`. | Sí (sin fixture falla) |
| `fsat-smoke.py` | `*at` con `dirfd` real (F3.1-b): `openat`, `newfstatat`, `mkdirat`, `symlinkat`, `readlinkat`, `linkat`, `renameat`, `fchmodat`, `fchownat`, `utimensat` y `unlinkat`; `EBADF`, `ENOTDIR` y ruta absoluta con fd inválido; exige `fsat: ok` y `fsat: status=0`. | No |
| `xattrflock-smoke.py` | xattrs y `flock` (F3.1-b): xattrs por fd y por ruta, `XATTR_CREATE`/`REPLACE`, `ENODATA`, `flock` `SH`/`EX`/`NB`/`UN`, `dup` comparte OFD y bloqueo real con `fork`+`pipe`; exige `xattrflock: ok` y `xattrflock: status=0`. | No |
| `mknod-smoke.py` | `mknod`/`mknodat` y FIFOs (F3.1-c): FIFO y regulares con `mknodat`, `mknod` absoluto, tipos con `newfstatat`, I/O no bloqueante, EOF y limpieza; exige `mknod: ok` y `mknod: status=0`. | No |
| `dhcp-smoke.py` | Cliente DHCP del arranque sobre virtio-net legacy y el DHCP integrado de QEMU user-mode: espera el prompt y exige `kernel: dhcp lease ip=10.0.2.15 gw=... dns=<no vacío>`; después ejecuta `cat /etc/resolv.conf` y exige `nameserver <dns>` (el DNS del lease) si el fichero existe; en modo fallback exige una línea `nameserver`. Con `DHCP_FALLBACK=1` arranca con `ipv4=off`, fuerza el timeout de la sonda y exige `kernel: dhcp fallback static`. El kernel aplica renovación/rebinding T1/T2; el smoke valida el lease inicial. | No |
| `net-smoke.py` | UDP sobre virtio-net legacy y red user-mode (F3.2): `socket`, `bind` efímero, `getsockname`, `sendto` a `10.0.2.2:45678` y `recvfrom` bloqueante con ping/pong; exige `net: ok` y `net: status=0` y que el servidor reciba el datagrama. El kernel soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg` e ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range`. Requiere el puerto UDP 45678 libre; smoke hermético sin Internet ni DNS externo. | No |
| `tcp-smoke.py` | TCP cliente sobre virtio-net legacy y red user-mode (F3.2): `socket`, `connect` a `10.0.2.2:45679` con reintento `EAGAIN`, `write`/`read` ping/pong y cierre; exige `tcp: ok` y `tcp: status=0` y que el servidor reciba el `ping`. El kernel implementa TCP fiable (retransmisión SYN/datos/FIN, RTO, timers, OOO, ventana con scaling, congestión mínima, keepalive y TIME_WAIT 60 s; sin SACK/SYN cookies/PMTU). Requiere el puerto TCP 45679 libre; smoke hermético sin Internet ni DNS externo. | No |
| `e1000e-smoke.py` | Fallback e1000e (F5) sin virtio-net: arranca con `-netdev user,id=n0 -device e1000e,netdev=n0`, exige `kernel: virtio-net none`, `kernel: e1000e msix=1`, `kernel: e1000e mac=... link=up`, `kernel: e1000e irq=N` con N>0, `kernel: net device=e1000e`, lease DHCP `10.0.2.15`, `cat /etc/resolv.conf` con nameserver y el UDP echo del builtin `net`; rechaza `e1000e none/error`. Requiere el puerto UDP 45678 libre. La matriz lo activa con `E1000E=1` (por defecto 0). | No |
| `tcp-server-smoke.py` | TCP servidor pasivo sobre virtio-net legacy y `hostfwd` de QEMU: el guest ejecuta `tcp-server` (`bind`/`listen`/`accept` bloqueante en `0.0.0.0:45679`), el host conecta a `127.0.0.1:45682` (hostfwd `45682->45679`), envía `hello\n` y exige `tcp-server: hello\n`; exige además `tcp-server: ok` y `tcp-server: status=0`. Requiere el puerto TCP 45682 libre. El puerto 45679 del guest es independiente del 45679 del host que usa `tcp-smoke.py`. | No |
| `9p-smoke.py` | 9p read-write sobre virtio-9p legacy (F3.3-c): share `host0` en `/host`, `ls`/`cat`, `subdir/nested.txt`, `bb stat -c %F` (`regular file`), fase RW (create/mkdir/symlink/hard link/FIFO/rename/chmod/truncate) y verificación del share en el host. | Sí (`bb` y `bb sh`; sin busybox falla) |
| `persist-smoke.py` | Overlay persistente `/persist` sobre 9p (F3.4): dos arranques sobre el mismo share `host0`, escritura de `/persist/file.txt`, comprobación de `root/upper/file.txt` y `root/lower` en el host y lectura tras el reinicio; exige `kernel: persist overlay ok` en ambos arranques. | Sí (`bb sh`; la matriz lo omite si falta el fixture o `python3`) |
| `xpm-smoke.py` | Instalación local de `xpm` (F3.4): `bb sh /usr/opt/xpm/xpm-local.sh`, `xpm 0.1.1`, `XPM-VERSION=0`, `XPM-INSTALL=0`, symlink `xaudit-link -> xaudit-hello`, payload `payload` y `XPM-SMOKE-DONE`. | Sí (`bb sh`); además, fixture externo `cache/xpm/xpm-local`; la matriz omite el paso si falta y el smoke individual falla sin el bundle |
| `xpm-net-smoke.py` | Sincronización, búsqueda e instalación HTTP de `xpm` (F3.2-a/b): repositorio `xaudit` generado y servido en `0.0.0.0:45680`, QEMU user-net y virtio-net legacy, `xpm -Sy`/`-Ss xaudit-hello`/instalación de `xaudit-hello`, `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, `xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`; valida binario, symlink, payload y base de datos local; HTTP plano con `sig_level`/`database_sig_level="never"` e inyecta `userland/linux/xpm-net.sh` en una ESP temporal. TLS/GPG tienen smokes propios. | Sí (`bb sh`); además, `cache/xpm/xpm-local` y el puerto 45680 libre; la matriz y el script se omiten si falta la cache o el fixture busybox |
| `xpm-aur-smoke.py` | Tier-0 hermético del binario `xpm-aur 0.1.4` (F3.3): inyecta el PIE dinámico y, si faltan, `liblzma.so.5`/`libgcc_s.so.1` en una ESP temporal, ejecuta `userland/linux/xpm-aur.sh` (enlace simbólico en `userland/xpm-aur.sh`) con `LD_LIBRARY_PATH=/usr/opt/xpm/lib` y exige `xpm-aur 0.1.4` en `--version`, código 0 en `--help`, `XPM-AUR-VERSION=0`, `XPM-AUR-HELP=0` y `XPM-AUR-SMOKE-DONE`. Prueba la carga PIE y la ABI; el flujo AUR real se validó en el E2E del instalador online (sin smoke QEMU AUR dedicado) y la integración del helper se prueba en el repo externo `xpm-aur`; las compilaciones quedan fuera de este smoke. | Sí (`bb sh`); además, `cache/xpm/xpm-aur/bin/xpm-aur` y las bibliotecas de `cache/xpm/xpm-local/lib` o `cache/xpm/bundle/lib`; se omite con código 0 si falta el binario, las bibliotecas o busybox |
| `gpg-smoke.py` | Verificación de firmas GPG (F3): clave RSA desechable generada con `--faked-system-time 20200101T000000`, `pubring.gpg` legado sin keyboxd/common.conf, payload firmado y copia manipulada; inyecta `gpg` más su closure `ldd` de `cache/rootfs` y los fixtures en una ESP temporal, el guest copia el anillo a `/tmp` (chmod 700) y ejecuta `gpg --verify`; exige `Good signature`, `GPG-GOOD=0`, `GPG-BAD=0` y `GPG-SMOKE-DONE`. | Sí (`bb sh`); además, `gpg` del host, `ldd` y `cache/rootfs/usr/bin/gpg`; se omite si falta alguno |
| `tls-smoke.py` | TLS verificado (F3): CA, CA incorrecta y certificado de servidor para `10.0.2.2` con validez retrasada, HTTPS en `0.0.0.0:45681` y cliente hermético (OpenSSL/gnutls-cli/python de `cache/rootfs` o cliente C compilado contra OpenSSL del host); exige el payload servido, `TLS-SMOKE=OK`, `TLS-SMOKE-GOOD=0`, `TLS-SMOKE-BAD-CA=0` y `TLS-SMOKE-DONE`, con preflight en el host (127.0.0.1) antes del arranque. | Sí (`bb sh`); además, `openssl` del host, el puerto 45681 libre y un cliente hermético; se omite con motivo preciso si falta |
| `job-smoke.py` | Job control con `job`: `SIGSTOP`/`WUNTRACED`, `SIGCONT`/`WCONTINUED`, segundo stop y `SIGKILL` por grupo; exige `job: ok` y `job: status=0`. | No |
| `dyn-smoke.py` | Bloque 3: `dyn` ejecuta `/usr/bin/hello-dyn` (`ET_DYN` con `PT_INTERP` a `ld.so`); exige `hello dynamic` y `dyn: status=0` y falla con un mensaje claro si el cpio no lleva la closure dinámica. | No |
| `bash-smoke.py` | Bloque 4: `bash` ejecuta `/usr/bin/bash -c` con `echo` y un pipeline hacia `cat`; exige `bash-ok`, `pipe-ok` y `bash: status=0` y falla con un mensaje claro si el cpio no lleva bash/readline/coreutils. | No |
| `pty-smoke.py` | Bloque 6: `pty` abre `/dev/ptmx`, desbloquea el esclavo (`TIOCSPTLCK`), obtiene `N` (`TIOCGPTN`), abre `/dev/pts/<N>`, hace `setsid`/`TIOCSCTTY`/`dup2` y ejecuta `bash -i`; exige `pty-ok`, `pty: ok` y `pty: status=0` y falla claro si faltan `bin/pty`, la closure de bash o `/dev/ptmx`. | No |
| `ptyjob-smoke.py` | `ptyjob` ejecuta `bash -i` sobre el esclavo y valida `SIGWINCH` con `trap`, Ctrl-Z (`SIGTSTP`), `jobs`, `bg`, `fg`, `kill -9 %1` y `exit`; exige `ptyjob: ok` y `ptyjob: status=0` y hace preflight de `bin/ptyjob` más la closure de bash. | No |
| `pthread-smoke.py` | Bloque 7: `pthread` ejecuta `/usr/bin/pthread` (`gcc -O2 -pthread`, dinámico glibc), con dos hilos de contador y mutex, `join` y condición; exige `pthread: join ok`, `pthread: cond ok`, `pthread: ok` y `pthread: status=0`, y falla claro si faltan el fixture, libc, `ld.so` o el soporte `CLONE_THREAD`/futex. | No |
| `virtio-smoke.py` | virtio-blk legacy de lectura (disco temporal de 1 MiB) y virtio-rng. | No |
| `ext4-smoke.py` | ext4 read-only sobre virtio-blk: imagen real de 16 MiB con `mkfs.ext4 -d`, `ls /mnt`, `cat /mnt/hello.txt` y salida. | No |
| `ext4-rw-smoke.py` | ext4 read-write sobre virtio-blk: imagen real de 16 MiB con `mkfs.ext4 -d`, el fixture estático `ext4rw` hace umount/remount RW, crea/escribe, `mkdir`, rename, append, `O_TRUNC`, hard link, symlink/readlink, unlink y rmdir; el host verifica con `debugfs` y `e2fsck -fn`. | No (fixture estático incluido en el initramfs; `debugfs`/`e2fsck` son opcionales para los checks de host) |
| `nvme-smoke.py` | F5 NVMe real sobre QEMU: imagen ext4 de 16 MiB (`mkfs.ext4 -d`) como namespace de `-device nvme,serial=deadbeef,drive=...`; exige `kernel: nvme ready`, capacidad y `/dev/nvme0n1`, monta en `/mnt` con el builtin `mount`, hace `ls`/`cat`, `write` de un fichero nuevo, `sync`, `umount` y salida; el host valida el fichero con `debugfs` y `e2fsck -fn`. | No; se omite si falta `mkfs.ext4` o QEMU no tiene `nvme`; `debugfs`/`e2fsck` opcionales |
| `iommu-smoke.py` | F5 ACPI/DMAR + VT-d: arranca q35 con `-device intel-iommu` y exige `kernel: acpi tables=N dsdt=yes|no ssdt=N`, `kernel: iommu dmar units=N` con `N>0`, `kernel: iommu remap ok`, `kernel: boot ok` y prompt, sin `acpi error`/`iommu error`/`iommu remap error`; repite sin `intel-iommu` y acepta `iommu dmar none` o la ausencia de la línea. Con `IOMMU=0` (por defecto), sin `python3` o sin `intel-iommu` en QEMU se omite. | No |
| `nvme-smoke.py` con `IOMMU_DEV=1` | Añade `-device intel-iommu` al arranque NVMe y exige `kernel: iommu remap ok` además de los marcadores NVMe/`nvme msix=1`/`irq>0`; la matriz lo ejecuta como `nvme+iommu` cuando `NVME=1` e `IOMMU=1`. | No |
| `iommu-ir-smoke.py` | VT-d interrupt remapping: arranca con `intel-iommu,intremap=on,caching-mode=on` + e1000e y exige `iommu remap ok`, `iommu ir ok`, `iommu domains=N>0`, `e1000e msix=1` e `irq>0`; repite con `intremap=off` y exige que no aparezca `iommu ir`. La matriz lo activa con `IOMMU=1` e `IOMMU_IR=1`. | No |
| `aml-poweroff-smoke.py` | F5 AML/power: exige `kernel: acpi aml objects=N s5=yes`, envía `poweroff`, espera `kernel: acpi poweroff` y que QEMU termine; rechaza `poweroff: ` y pánicos. La matriz lo activa con `AML=1` (por defecto 1). | No |
| `partition-smoke.py` | MBR/GPT sobre virtio-blk: dos imágenes de 32 MiB (`sfdisk` tipo 83 en 2048/32768 y `sgdisk -n 1:2048:32767 -t 1:8300`), ext4 con `-E offset` sin loop/root, `ls /mnt`, `cat /mnt/hello.txt` y `hello from partition`; con busybox, `/dev/vda1` como block special file y montaje por fuente en `/mnt2`. | Opcional (sin busybox omite los checks de bloque) |
| `overlay-smoke.py` | Demo overlay en `/overlay`: lower `hello.txt`/`dir`, copy-up con `echo >`, `cat` del archivo nuevo, symlink/readlink/`stat %F`, copy-up de metadatos con chmod 640, chown 1000:1000 y `touch @1234567890` sobre archivo/directorio del lower, set/remove de xattr (`user.k`), hard link (`nlink` 2→1), rename de fichero con comprobación del nombre viejo, y whiteout tras `rm` (cat con ENOENT); ash y shell salen con 0. | Sí (si falta, se omite con código 0) |
| `sandbox-smoke.py` | Sandbox: namespace de montaje (`unshare`, tmpfs, `open_tree`/`move_mount`/`mount_setattr`), VFS DAC/sticky, seccomp BPF, file capabilities/`no_new_privs`, nodo AF_UNIX, opciones tmpfs y futex con timeout; marcadores `sandbox: * ok` y `sandbox: status=0`. No cableado en la matriz (manual). | No |
| `mesa-smoke.py` | Laboratorio F4.4: EGL/GLES llvmpipe sobre `cache/f6/arch-rootfs.img`; exige `mesa-probe: OK` y `mesa-lab: OK` con renderer `llvmpipe`/`softpipe` (pasa con 4 GiB/1024 VMAs; evidencia original con 1 GiB). No cableado en la matriz (manual). | No |
| `wayland-smoke.py` | Laboratorio F4.4: systemd/logind/seat, `systemd --user`, D-Bus, `weston --backend=headless`, `wayland-info` y `wl_shm_probe` con marcadores `WLCHK-*=ok`; pasa con `WAYLAND_SMOKE_SHIM=0`. No cableado en la matriz (manual). | No (usa la imagen F6) |
| `secureboot-smoke.py` | Secure Boot con OVMF secboot y claves locales: rechazo del PE sin firmar, arranque del PE firmado y, con `SB_KBI=1` (por defecto) si hay herramientas, del KBI firmado; `sbverify` coherente. No cableado en la matriz (manual). | No |
| `tpm-smoke.py` | TPM 2.0 con `swtpm`: ACPI TPM2 CRB por QMP, comandos TPM2 en `swtpm`, sin regresión, `kernel: acpi tpm2 rev=`, `kernel: tpm2 ready`, PCR 16 extendida, `/sys/class/tpm/tpm0` y `/dev/tpm0`. No cableado en la matriz (manual). | No |
| `matrix-smoke.sh` | Orquesta todos los anteriores y, opcionalmente, el screenshot. | Según el paso |

`sandbox-smoke.py`, `mesa-smoke.py`, `wayland-smoke.py`, `secureboot-smoke.py`
y `tpm-smoke.py` no están cableados en `matrix-smoke.sh`: no existen variables
`MESA`, `WAYLAND`, `SECUREBOOT`, `TPM` ni `SANDBOX` en la matriz. Se lanzan a
mano (`python3 repos/tests/qemu/<script>.py esp`) y los de laboratorio
omiten con código 0 si faltan `cache/f6/arch-rootfs.img`,
`cache/sb`/herramientas locales o `swtpm` (modo estricto `*_STRICT=1` falla con
2). El estado de Mesa/Wayland está en
[`docs/tecnica/03-smokes/06-wayland-mesa.md`](../../docs/tecnica/03-smokes/06-wayland-mesa.md);
Secure Boot/TPM, en
[`docs/tecnica/03-smokes/05-red-seguridad-consola.md`](../../docs/tecnica/03-smokes/05-red-seguridad-consola.md).

`matrix-smoke.sh` ejecuta, en este orden: boot TCG, boot KVM si `/dev/kvm` está
disponible, KBI, KMA (con `KMA=1`), smp-park, fbcon, drm, gpu, compositor, input,
xhci (con `XHCI=1`), virtio, ext4, ext4 rw, nvme (con `NVME=1`), iommu (con
`IOMMU=1`), partition, overlay, interactivo, ash, signal, poll,
preempt, fpu, high, filemap, fsmeta, fsat, xattrflock, mknod, dhcp, net, tcp,
e1000e (con `E1000E=1`), tcp-server, 9p, persist, xpm, xpm-net, xpm-aur, gpg,
tls, job, dyn, bash, pty, ptyjob, pthread y screenshot. El paso fbcon va después de los dos arranques y antes de virtio: se ejecuta por
defecto (`FBCON=1`), se omite con `FBCON=0`, si falta `python3` o si la entrada
no es una ESP, y usa `ACCEL=tcg` y el mismo `TIMEOUT`. El paso fsmeta va después
del filemap y antes de fsat: se
ejecuta por defecto (`FSMETA=1`), usa `ACCEL=tcg` y el mismo `TIMEOUT`, se omite
con `FSMETA=0` o si falta `python3`, y falla si falta el script o si la imagen
no lleva los applets de metadatos (no hace preflight de busybox). Los pasos
fsat, xattrflock, mknod, dhcp, net, tcp, tcp-server, 9p, persist, xpm, xpm-net,
xpm-aur, gpg y tls van entre fsmeta y job, se ejecutan por defecto (`FSAT=1`,
`XATTRFLOCK=1`, `MKNOD=1`, `DHCP=1`, `NET=1`, `TCP=1`, `TCPSRV=1`, `NINEP=1`,
`PERSIST=1`, `XPM=1`, `XPMNET=1`, `XPMAUR=1`, `GPG=1`, `TLS=1`), usan
`ACCEL=tcg` y el mismo
`TIMEOUT`, se omiten con `0` o si falta `python3`, y fallan si falta el script
o si el guest reporta `fsat: fail`/`xattrflock: fail`/`mknod: fail`/
`net: fail`/`tcp: fail`/`tcp-server: fail`, falla la fase RW o no llegan los
marcadores de 9p.
`dhcp` va antes de `net` y `tcp`: comprueba el lease del DHCP integrado de QEMU
(`kernel: dhcp lease ip=10.0.2.15 ... dns=...`), la escritura de
`/etc/resolv.conf` y, con `DHCP_FALLBACK=1`, el camino `kernel: dhcp fallback
static`; se omite con `DHCP=0` o sin `python3` y no necesita busybox ni
`cache/rootfs`. `net` y `tcp` usan virtio-net legacy y la red user-mode de
QEMU; requieren los puertos 45678/45679 libres y no necesitan busybox ni
`cache/rootfs`. `xpm-net`
usa la misma red y virtio-net legacy con el puerto 45680, sirve un repositorio
local `xaudit`, inyecta `userland/linux/xpm-net.sh` en una ESP temporal y exige
`cache/xpm/xpm-local` y busybox; sincroniza, busca e instala `xaudit-hello` por
HTTP plano (`sig_level`/`database_sig_level="never"`) y valida
`XPM-NET-SYNC=0`/`SEARCH=0`/`INSTALL=0`/`BIN=0`/`LINK=0`/`PAYLOAD=0`/`DB=0` y
`XPM-NET-SMOKE-DONE`, además de binario, symlink, payload y base de datos local.
`9p` usa virtio-9p legacy, no necesita
`cache/rootfs` y usa `bb`/`bb sh`, así que sin busybox falla; la fase RW se
contrasta en el share del host. `persist` usa el mismo virtio-9p legacy, hace
dos arranques, exige busybox y la matriz lo omite si falta el fixture o
`python3`. `xpm` requiere el fixture externo `cache/xpm/xpm-local`; la matriz lo
omite si falta, mientras que el smoke individual falla si la imagen no lleva el
bundle en `/usr/opt/xpm`. `xpm-net` se omite en la matriz y en el script si
falta la cache o el fixture busybox; si el puerto 45680 está ocupado, falla
antes de arrancar QEMU. `xpm-aur` inyecta el binario externo
`cache/xpm/xpm-aur/bin/xpm-aur` y sus bibliotecas en una ESP temporal y exige
`xpm-aur 0.1.4`, `--help` con código 0 y los marcadores
`XPM-AUR-VERSION=0`/`XPM-AUR-HELP=0`/`XPM-AUR-SMOKE-DONE`; es un tier-0
hermético que prueba la carga PIE dinámica y la ABI, no el RPC de AUR ni las
compilaciones (el flujo AUR real se validó en el E2E del instalador online y la
integración del helper se prueba en el repo externo `xpm-aur`). La matriz y el
script lo omiten si falta el binario, las bibliotecas o busybox. `gpg` usa
`bb sh`, inyecta `gpg` y su closure en una
ESP temporal y verifica una firma buena y una manipulada; se omite si falta
`gpg` del host, la cache, `ldd` o busybox. `tls` usa la misma red user-mode con
el puerto 45681, inyecta el cliente hermético y las CA en una ESP temporal,
comprueba el payload por TLS y rechaza una CA incorrecta; se omite si falta
`openssl` del host, busybox o no hay cliente hermético.
El paso partition se ejecuta por defecto (`PARTITION=1`) tras ext4, usa
`ACCEL=tcg` y el mismo `TIMEOUT` por arranque, y requiere `sfdisk`, `sgdisk`,
`mkfs.ext4` y un kernel que lea la tabla y monte la primera partición en
`/mnt`; con busybox exige además `/dev/vda1` como block special file y el
montaje por fuente en `/mnt2`, y sin busybox omite esos checks. Se omite con
`PARTITION=0` o si falta alguna herramienta, y falla si el kernel no expone
`kernel-fs::partition::read_partitions` o `/mnt`.
Los logs de boot quedan en `target/kernel-tests/`. El paso dyn se ejecuta por
defecto (`DYN=1`) y requiere el loader de `PT_INTERP` del Bloque 3; si falta,
falla con `ENOEXEC` o marcadores ausentes y se omite con `DYN=0`. El paso bash
se ejecuta por defecto (`BASH=1`), va después del dyn y requiere la closure de
bash/coreutils en la imagen y el loader dinámico integrado; se omite con
`BASH=0` (exportada en el entorno del comando, porque bash sobrescribe la
variable `BASH` con la ruta del shell) y falla con
`ENOEXEC`/`ENOENT`/marcadores ausentes si el kernel no integra el Bloque 4.
El paso pty se ejecuta por defecto (`PTY=1`), va después del bash y requiere
`/dev/ptmx`, `/dev/pts/N` y los ioctls del Bloque 6; se omite con `PTY=0` y
falla con `pty: fail open-master`/`open-slave`/`ptnum` si falta el soporte de
PTY. El paso ptyjob se ejecuta por defecto (`PTYJOB=1`) después del pty y
requiere `/dev/ptmx`, `/dev/pts/N`, `SIGTSTP`/`SIGCONT` y el control de trabajos
de `bash -i`; se omite con `PTYJOB=0` y falla con `ptyjob: fail <step>` si falta
el fixture o el soporte. El paso pthread se ejecuta por defecto (`PTHREAD=1`),
va después del ptyjob y requiere el fixture `usr/bin/pthread` en la imagen y el
soporte de hilos
del Bloque 7 (`CLONE_THREAD`/`CLONE_VM`, futex compartido y `exit_group`); se
omite con `PTHREAD=0` y, si el fixture no se compiló (sin `gcc`/`cc` o sin
`cache/rootfs`), se omite con un aviso. Si el fixture está en la imagen pero el
kernel no tiene hilos reales, falla con `pthread: fail <step>` o marcadores
ausentes.

