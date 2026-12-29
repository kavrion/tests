# qemu — uso, variables y artefactos

[← Índice](../README.md) · [Anterior: catálogo de smokes](02-smokes.md) · [Siguiente: F6 y libvirt →](04-f6-y-libvirt.md)

## Uso

Desde la raíz del workspace:

```bash
cargo xtask image
bash repos/tests/qemu/matrix-smoke.sh

# Solo boot, sin screenshot
SCREENSHOT=0 bash repos/tests/qemu/matrix-smoke.sh

# Smokes individuales
python3 repos/tests/qemu/interactive-smoke.py
BUSYBOX=1 python3 repos/tests/qemu/interactive-smoke.py
python3 repos/tests/qemu/ash-smoke.py
python3 repos/tests/qemu/signal-smoke.py
python3 repos/tests/qemu/poll-smoke.py
python3 repos/tests/qemu/preempt-smoke.py
python3 repos/tests/qemu/smp-park-smoke.py
python3 repos/tests/qemu/fpu-smoke.py
python3 repos/tests/qemu/high-smoke.py
python3 repos/tests/qemu/filemap-smoke.py
python3 repos/tests/qemu/fsmeta-smoke.py
python3 repos/tests/qemu/fsat-smoke.py
python3 repos/tests/qemu/xattrflock-smoke.py
python3 repos/tests/qemu/mknod-smoke.py
python3 repos/tests/qemu/dhcp-smoke.py
python3 repos/tests/qemu/net-smoke.py
python3 repos/tests/qemu/tcp-smoke.py
python3 repos/tests/qemu/e1000e-smoke.py
python3 repos/tests/qemu/tcp-server-smoke.py
python3 repos/tests/qemu/9p-smoke.py
python3 repos/tests/qemu/persist-smoke.py
python3 repos/tests/qemu/compositor-smoke.py
python3 repos/tests/qemu/xpm-smoke.py
python3 repos/tests/qemu/xpm-net-smoke.py
python3 repos/tests/qemu/xpm-aur-smoke.py
python3 repos/tests/qemu/gpg-smoke.py
python3 repos/tests/qemu/tls-smoke.py
python3 repos/tests/qemu/job-smoke.py
python3 repos/tests/qemu/dyn-smoke.py
python3 repos/tests/qemu/bash-smoke.py
python3 repos/tests/qemu/pty-smoke.py
python3 repos/tests/qemu/ptyjob-smoke.py
python3 repos/tests/qemu/pthread-smoke.py
python3 repos/tests/qemu/virtio-smoke.py
python3 repos/tests/qemu/ext4-smoke.py
python3 repos/tests/qemu/ext4-rw-smoke.py
python3 repos/tests/qemu/partition-smoke.py
python3 repos/tests/qemu/overlay-smoke.py
cargo xtask screenshot
```

Desde `qemu/` (los comandos con `./` o `../esp` se ejecutan en ese
directorio), con una ESP concreta:

```bash
./boot-smoke.sh ../esp
INITRD_MODE=file ./boot-smoke.sh ../esp
./build-kbi.sh ../esp/EFI/BOOT/BOOTX64.EFI \
  ../userland/build/initramfs.cpio /tmp/kbi.efi
mkdir -p /tmp/kbi-esp/EFI/BOOT && cp /tmp/kbi.efi /tmp/kbi-esp/EFI/BOOT/BOOTX64.EFI
INITRD_MODE=embedded ./boot-smoke.sh /tmp/kbi-esp
bash matrix-smoke.sh ../esp
python3 compositor-smoke.py ../esp
python3 interactive-smoke.py ../esp
python3 ash-smoke.py ../esp
python3 signal-smoke.py ../esp
python3 poll-smoke.py ../esp
python3 preempt-smoke.py ../esp
python3 fpu-smoke.py ../esp
python3 high-smoke.py ../esp
python3 filemap-smoke.py ../esp
python3 fsmeta-smoke.py ../esp
python3 fsat-smoke.py ../esp
python3 xattrflock-smoke.py ../esp
python3 mknod-smoke.py ../esp
python3 dhcp-smoke.py ../esp
python3 net-smoke.py ../esp
python3 tcp-smoke.py ../esp
python3 e1000e-smoke.py ../esp
python3 tcp-server-smoke.py ../esp
python3 9p-smoke.py ../esp
python3 persist-smoke.py ../esp
python3 xpm-smoke.py ../esp
python3 xpm-net-smoke.py ../esp
python3 xpm-aur-smoke.py ../esp
python3 gpg-smoke.py ../esp
python3 tls-smoke.py ../esp
python3 job-smoke.py ../esp
python3 dyn-smoke.py ../esp
python3 bash-smoke.py ../esp
python3 pty-smoke.py ../esp
python3 ptyjob-smoke.py ../esp
python3 pthread-smoke.py ../esp
python3 virtio-smoke.py ../esp
python3 ext4-smoke.py ../esp
python3 ext4-rw-smoke.py ../esp
python3 partition-smoke.py ../esp
python3 overlay-smoke.py ../esp
```

## Variables

Comunes: `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (segundos, 60 por
defecto), `ACCEL` (`tcg` por defecto) y `SERIAL_LOG` (opcional; guarda la
consola cruda).

`boot-smoke.sh` añade `CPUS` (1 por defecto), `OVMF_VARS_TMP` e
`INITRD_MODE` (`embedded` o `file`; vacío por defecto), y usa `SERIAL_LOG` con
un valor por defecto propio. La matriz usa `KBI=1` por defecto para arrancar el KBI embebido y `KBI=0` para omitirlo. `smp-park-smoke.py` acepta
`CPUS` (4 por defecto, o lista `4,12,16`) y `MEMORY` (8G por defecto); `ps2-tui-smoke.py` acepta la ruta de la ISO (o `ISO`) y usa `MEMORY` (8G por defecto). `matrix-smoke.sh` añade `KVM`, `SMP`, `FBCON`, `DRM`,
`GPU`, `COMPOSITOR`, `INPUT`,
`VIRTIO`, `EXT4`, `EXT4RW`, `PARTITION`,
`OVERLAY`, `INTERACTIVE`, `ASH`, `SIGNAL`, `POLL`, `PREEMPT`, `FPU`, `HIGH`,
`FILEMAP`, `FSMETA`, `FSAT`, `XATTRFLOCK`, `MKNOD`, `DHCP`, `NET`, `TCP`,
`TCPSRV`, `NINEP`,
`PERSIST`, `XPM`, `XPMNET`, `XPMAUR`, `GPG`, `TLS`, `JOB`, `DYN`, `BASH`,
`PTY`, `PTYJOB`, `PTHREAD` y `SCREENSHOT`; cada uno se omite con `0`. `BASH`
es una variable especial de bash, así que el script recupera el valor exportado
desde `/proc/$$/environ`; para omitir el paso hay que pasarla en el entorno
(`BASH=0 bash repos/tests/qemu/matrix-smoke.sh`).
`job-smoke.py` no necesita fixtures opcionales: usa `/bin/job` y `/proc` ya
presentes en la imagen. `ptyjob-smoke.py` inspecciona el cpio y exige
`bin/ptyjob` y la closure de bash antes de arrancar.
`pthread-smoke.py` se omite en la matriz si no existe
`userland/build/pthread.elf` (sin `gcc`/`cc` o sin `cache/rootfs`).
`ext4-smoke.py` se omite solo si falta `mkfs.ext4` (o `python3` en la matriz).
`ext4-rw-smoke.py` se omite por la misma condición; si falta `userland/build/ext4rw.elf`
intenta ejecutar `userland/build.sh` (gateado: por defecto sale rc=2; el build
Linux explícito es `KAVRION_ABI=linux bash repos/tests/userland/build.sh` o
`KAVRION_BUILD_LINUX_FIXTURES=1`) y refresca `EFI/BOOT/initramfs.cpio` en la ESP
cuando el cpio es más nuevo. Los checks de host con `debugfs`/`e2fsck -fn` se
omiten si falta el binario correspondiente.
`partition-smoke.py` se omite si falta `sfdisk`, `sgdisk` o `mkfs.ext4` (o
`python3` en la matriz); usa un `TIMEOUT` por arranque (MBR y GPT) y, si se
define `SERIAL_LOG`, escribe ambos flujos en orden.
`overlay-smoke.py` se omite si falta `userland/build/busybox` (o `python3` en la
matriz) porque necesita `bb sh`; el applet `setfattr` es necesario para el
tramo de xattrs.
`fsmeta-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 90 s por
defecto si no se define `TIMEOUT` (la matriz le pasa su valor, 60 s por
defecto) y necesita el fixture busybox con los applets de metadatos; no se
omite si falta el fixture.
`fsat-smoke.py` y `xattrflock-smoke.py` aceptan las comunes más `SERIAL_LOG`
(opcional), usan 60 s por defecto y no necesitan busybox ni `cache/rootfs`:
`build.sh` empaqueta siempre `bin/fsat` y `bin/xattrflock`.
`mknod-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 60 s por
defecto y tampoco necesita busybox ni `cache/rootfs`: `build.sh` empaqueta
siempre `bin/mknod`.
`dhcp-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 90 s por
defecto (la matriz le pasa su `TIMEOUT`, 60 s por defecto) y no necesita
busybox ni `cache/rootfs`. `DHCP_EXPECT_IP` cambia la IP esperada (por defecto
`10.0.2.15`) y `DHCP_FALLBACK=1` arranca con `ipv4=off` para forzar el timeout
de la sonda y exigir `kernel: dhcp fallback static`; en ese modo la comprobación
de `resolv.conf` solo exige una línea `nameserver`.
`net-smoke.py`, `tcp-smoke.py` y `tcp-server-smoke.py` aceptan las comunes
más `SERIAL_LOG` (opcional), usan 90 s por defecto en el script (la matriz les
pasa su `TIMEOUT`, 60 s por defecto) y no necesitan busybox ni `cache/rootfs`:
`build.sh` empaqueta siempre `bin/net`, `bin/tcp` y `bin/tcp-server`. Los tres
requieren los puertos 45682/45679 libres en el host (45678 para UDP); si están ocupados,
fallan antes de arrancar QEMU. `tcp-server-smoke.py` además se omite en la
matriz si falta `userland/build/tcp-server.elf`.
`9p-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 90 s por
defecto en el script (la matriz le pasa su `TIMEOUT`, 60 s por defecto), no
necesita `mkfs` ni `cache/rootfs` y no hace preflight de busybox: `bb` y
`bb sh` son obligatorios y, sin `/bin/busybox`, falla. La fase RW se verifica
en el share del host tras cerrar QEMU.
`persist-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional; acumula los
dos arranques), aplica `TIMEOUT` por arranque (60 s por defecto), se omite si
falta el fixture busybox y falla si el fixture existe pero la imagen no lleva
`/bin/busybox`.
`xpm-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 240 s por
defecto (la matriz le pasa su `TIMEOUT`, 60 s por defecto), necesita busybox
(`bb sh`) y no hace preflight del bundle: si la imagen no lleva `/usr/opt/xpm`
o `/bin/busybox`, falla; la matriz omite el paso si falta
`cache/xpm/xpm-local`.
`xpm-net-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 240 s
por defecto (la matriz le pasa su `TIMEOUT`, 60 s por defecto), necesita
`cache/xpm/xpm-local`, busybox (`bb sh`) y el puerto HTTP 45680 libre;
sincroniza, busca e instala `xaudit-hello` por HTTP plano
(`sig_level`/`database_sig_level="never"`) y valida `XPM-NET-SYNC=0`,
`XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`, `XPM-NET-BIN=0`, `XPM-NET-LINK=0`,
`XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0` y `XPM-NET-SMOKE-DONE`, además de binario,
symlink, payload y base de datos local. Se omite si falta la cache o el fixture
busybox; si el puerto está ocupado, falla antes de arrancar QEMU.
`xpm-aur-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 240 s
por defecto (la matriz le pasa su `TIMEOUT`, 60 s por defecto), necesita
`cache/xpm/xpm-aur/bin/xpm-aur`, las bibliotecas de `cache/xpm/xpm-local/lib`
o `cache/xpm/bundle/lib` y busybox (`bb sh`), e inyecta el binario, las
bibliotecas que falten y `userland/linux/xpm-aur.sh` (enlace simbólico en
`userland/xpm-aur.sh`) en una ESP temporal. Se omite
con código 0 si falta el binario, las bibliotecas o el fixture busybox; si el
binario no arranca por un problema de loader/ABI, falla e imprime el tail
serial.
`gpg-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 180 s por
defecto (la matriz le pasa su `TIMEOUT`), necesita `gpg` del host, `ldd`,
`cache/rootfs/usr/bin/gpg` y busybox, y se omite con código 0 si falta alguno.
`tls-smoke.py` acepta las comunes más `SERIAL_LOG` (opcional), usa 180 s por
defecto, necesita `openssl` del host, busybox y el puerto 45681 libre, y se
omite con un motivo preciso cuando no hay cliente hermético. Si el handshake
falla en el guest, imprime el error de OpenSSL y el `SERIAL_LOG` conserva la
causa a nivel de syscall (por ejemplo `EAGAIN`/`ENOSYS`).
`interactive-smoke.py` añade `BUSYBOX` (`0` por defecto; `1` ejecuta la
secuencia busybox si existe el fixture).

## Artefactos

- `userland/build/*.elf` y `userland/build/initramfs.cpio`: se generan solo
  ejecutando `userland/build.sh` con el gate Linux explícito
  (`KAVRION_ABI=linux` o `KAVRION_BUILD_LINUX_FIXTURES=1`); por defecto el
  script sale rc=2.
- `target/kernel-tests/boot-smoke-tcg.log` y `boot-smoke-kvm.log`.
- `target/kernel-tests/ovmf-vars-*.fd` (copias temporales de las variables).
- `/tmp/kernel-screenshot.ppm` y `/tmp/kernel-screenshot-serial.log` con
  `cargo xtask screenshot`.
- `userland/build/busybox` es el fixture opcional, no versionado.
- `userland/build/pthread.elf` es el fixture C opcional; solo existe si
  `build.sh` encontró `gcc`/`cc` y `cache/rootfs`.
- `xpm-net-smoke.py`, `xpm-aur-smoke.py`, `gpg-smoke.py` y `tls-smoke.py`
  trabajan sobre una copia temporal de la ESP en el directorio temporal del
  sistema y la borran al terminar; `esp/` no se modifica.

Para el detalle de comandos y marcadores, consulta el
[`README` del repo](../../README.md), el índice
[`docs/tecnica.md`](../../docs/tecnica.md) y el catálogo
[`docs/tecnica/03-smokes.md`](../../docs/tecnica/03-smokes.md), con una subpágina
por tema:
[arranque y shell](../../docs/tecnica/03-smokes/01-arranque-y-shell.md),
[gráficos](../../docs/tecnica/03-smokes/02-graficos.md),
[almacenamiento y red](../../docs/tecnica/03-smokes/03-almacenamiento-y-red.md) y
[ejecución y criterios](../../docs/tecnica/03-smokes/04-ejecucion-y-criterios.md).

