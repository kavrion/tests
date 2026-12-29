# 03.4 — 9p, xpm y persistencia

[← Índice del catálogo](../../03-smokes.md) · [← Índice de almacenamiento y red](../03-almacenamiento-y-red.md) · [Anterior: red y particiones](03-red-y-particiones.md)

Guía de uso: [`docs/smokes-almacenamiento-y-red.md`](../../../smokes-almacenamiento-y-red.md) · Requisitos y comandos: [`qemu/README.md`](../../../../qemu/README.md).

## 26. 9p (`9p-smoke.py`)

**Qué valida.** El montaje 9p read-write de F3.3-c sobre virtio-9p legacy. Crea
un share temporal con `hello.txt` (`hello from 9p\n`), `subdir/` y
`subdir/nested.txt` (`nested\n`), arranca QEMU/OVMF con
`-fsdev local,id=fsdev0,path=<share>,security_model=none` y
`-device virtio-9p-pci,fsdev=fsdev0,mount_tag=host0,disable-legacy=off,disable-modern=on`,
y espera `kernel> `.

Fase de lectura, en orden:

- `ls /host` (exige `hello.txt`).
- `cat /host/hello.txt` (exige `hello from 9p`).
- `bb stat -c %F /host/hello.txt` (exige `regular file`).
- `cat /host/subdir/nested.txt` (exige `nested`).
- `echo 9p-ok` (exige `9p-ok`).

Fase RW en ash (`bb sh`):

- `echo rw > /host/rw.txt`, `mkdir /host/rwdir`, `ln -s rw.txt /host/link`.
- `mv /host/rw.txt /host/moved.txt`: rename con `Trenameat`.
- `chmod 600 /host/moved.txt` y `touch -d @1234567890 /host/moved.txt`.
- `ln /host/moved.txt /host/hard`: hard link con el mismo inodo.
- `busybox mknod /host/fifo p`: FIFO.
- `mkdir /host/rmdir` y `rmdir /host/rmdir`.
- `echo truncated > /host/trunc.txt` y `: > /host/trunc.txt`.
- `echo gone > /host/rm.txt` y `rm /host/rm.txt`.
- `cat /host/moved.txt` (`rw`), `ls -l` (`-rw-------`) y `readlink /host/link`
  (`rw.txt`).

Al cerrar QEMU inspecciona el share en el host: `moved.txt` contiene `rw\n`,
modo `600`, mtime `1234567890`; `hard` comparte inodo y `nlink = 2`; existe la
FIFO, `rwdir`, `link -> rw.txt` y `trunc.txt` vacío; ya no existen `rw.txt`,
`rm.txt` ni `rmdir`. Así se comprueba que 9P2000.L escribió de verdad en el
export y no solo en una caché del guest.

**Requisitos.** QEMU con `virtio-9p-pci`, una ESP válida, `python3` y busybox
en el initramfs (`bb` y `bb sh`). No usa `mkfs`, loop ni root. No hace
preflight de busybox: si falta `/bin/busybox`, el smoke falla; no se omite. El
share y las variables OVMF se crean en `TMPDIR` y se borran siempre.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` de
`interactive-smoke.py` con `importlib` y usa solo la biblioteca estándar. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (90 s por defecto para la sesión
completa), `ACCEL` y `SERIAL_LOG` (opcional). En fallo imprime
`9p-smoke: FAILED: ...`; en éxito anuncia `9p-smoke: OK`. Se ejecuta en la
matriz con `NINEP=1` (por defecto), después de `tcp` y antes de `persist`,
`xpm`, `xpm-net` y `job`.

**Limitación.** No cubre xattrs, `mknod` de char/block/socket, `fsync` desde el
VFS ni virtio-fs; `UTIME_NOW` fija la época y los wrappers creados antes de un
rename quedan obsoletos.

## 27. XPM local (`xpm-smoke.py`)

**Qué valida.** La instalación local de `xpm` de F3.4 con un binario dinámico
real. Arranca la ESP, espera `kernel> `, ejecuta
`bb sh /usr/opt/xpm/xpm-local.sh` y exige `xpm 0.1.1`, `XPM-VERSION=0`,
`XPM-INSTALL=0`, el symlink instalado `xaudit-link -> xaudit-hello`, el payload
`payload` y el marcador final `XPM-SMOKE-DONE`.

El script versionado `userland/linux/xpm-local.sh`, que `userland/build.sh`
(gateado: por defecto sale rc=2; usar `KAVRION_ABI=linux` o
`KAVRION_BUILD_LINUX_FIXTURES=1`) copia a `/usr/opt/xpm`, exporta
`LD_LIBRARY_PATH=/usr/opt/xpm/lib`, prepara la raíz
temporal `/tmp/xpmsmoke/root` y escribe la configuración con
`root_dir = /tmp/xpmsmoke/root`, `db_path`, `cache_dir`, `log_file`, `gpg_dir`,
`sig_level = "never"`, `scriptlet_mode = "skip"` y `parallel_downloads = 1`, y
ejecuta:

- `xpm --version` y comprueba `xpm 0.1.1` con estado 0 (`XPM-VERSION=0`).
- `xpm -c <config> --no-confirm --scriptlets skip install <paquete>.xp` con el
  paquete `xaudit-hello-1.0.0-1-x86_64.xp` y estado 0 (`XPM-INSTALL=0`).
- `ls -l` de los binarios instalados para validar el symlink
  `xaudit-link -> xaudit-hello`, y `cat` del payload instalado (`payload`).

El binario `xpm`, sus bibliotecas (`liblzma`, `libbz2` y `libgcc_s`) y el `.xp`
viven en el fixture externo `cache/xpm/xpm-local` (`bin/xpm`, `lib/`,
`share/*.xp`); `build.sh` los copia al initramfs en `/usr/opt/xpm`. El script
`xpm-local.sh` es parte del repo y no se toma de la cache.

**Requisitos y omisión.** Necesita busybox (`bb sh`) en la imagen. La matriz
ejecuta el paso por defecto con `XPM=1`, después de `persist` y antes de
`xpm-net`/`job`, con `ACCEL=tcg` y su `TIMEOUT`; si falta `python3` o el directorio
`cache/xpm/xpm-local`, lo omite con un aviso. El smoke individual no hace
preflight del bundle: si la imagen no lleva `/usr/opt/xpm` o `/bin/busybox`,
falla al no encontrar el script o los marcadores; no se omite. El bundle es
externo y no se versiona.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` de
`interactive-smoke.py` con `importlib`, usa solo la biblioteca estándar y
limpia QEMU y el tmpfile de variables OVMF. Acepta `OVMF_CODE`, `OVMF_VARS`,
`QEMU`, `ACCEL`, `SERIAL_LOG` (opcional) y `TIMEOUT` (240 s por defecto; la
matriz le pasa su `TIMEOUT`, 60 s por defecto). En éxito anuncia
`xpm-smoke: OK`.

**Estado y límites.** La instalación local está verde tras los cambios del
kernel en el cargador high-PIE grande, `fsync`/`fdatasync`, `futimens` vía
`utimensat` con `UTIME_NULL`, los flags de `getrandom` y la corrección de la
carrera de colocación concurrente de `mmap`. No cubre TLS/GPG ni el flujo AUR
real; la sincronización, búsqueda e instalación HTTP se cubren en
`xpm-net-smoke.py`, y `xpm-aur-smoke.py`/`gpg-smoke.py`/`tls-smoke.py` tienen
smokes propios. El paquete local y este smoke siguen verdes.

## 28. XPM net (`xpm-net-smoke.py`)

**Qué valida.** La sincronización, búsqueda e instalación de `xpm` por
HTTP (F3.2-a/b) sobre la red user-mode de QEMU y virtio-net legacy. El smoke
genera un repositorio `xaudit` a partir del paquete externo
`cache/xpm/xpm-local/share/xaudit-hello-1.0.0-1-x86_64.xp`: escribe `xaudit.db`
(tar gzip determinista con la entrada `xaudit/xaudit-hello 1.0.0-1`), copia el
`.xp` y sirve el directorio en `0.0.0.0:45680`. El host arranca QEMU con
`-netdev user,id=net0` y
`-device virtio-net-pci,netdev=net0,disable-legacy=off,disable-modern=on`; el
guest ve el host como `10.0.2.2` y usa el binario pristine
`/usr/opt/xpm/bin/xpm`.

**Inyección y ejecución.** El script versionado `userland/linux/xpm-net.sh`
(enlace simbólico en `userland/xpm-net.sh`) se inyecta en una copia temporal
de la ESP (dentro de
`EFI/BOOT/initramfs.cpio`, en `usr/opt/xpm/xpm-net.sh`) antes de arrancar; la
ESP de `esp/` no se modifica y el temporal se borra al terminar. El guest crea
una raíz temporal en `/tmp/xpmnet`, escribe la configuración con el repositorio
`http://10.0.2.2:45680`, `sig_level = "never"`,
`database_sig_level = "never"`, `scriptlet_mode = "skip"` y
`parallel_downloads = 1`, y ejecuta:

- `xpm -Sy` y comprueba el estado 0 (`XPM-NET-SYNC=0`).
- `xpm -Ss xaudit-hello` y comprueba el estado 0 (`XPM-NET-SEARCH=0`).
- `xpm -S xaudit-hello` y comprueba el estado 0 (`XPM-NET-INSTALL=0`).
- Verifica el binario instalado (`XPM-NET-BIN=0`), el symlink
  `xaudit-link -> xaudit-hello` (`XPM-NET-LINK=0`), el payload `payload`
  (`XPM-NET-PAYLOAD=0`) y la base de datos local
  (`XPM-NET-DB=0`, cabecera `%FILES%`); el script termina con
  `XPM-NET-SMOKE-DONE`.

El smoke exige `XPM-NET-SYNC=0`, `XPM-NET-SEARCH=0`, `XPM-NET-INSTALL=0`,
`XPM-NET-BIN=0`, `XPM-NET-LINK=0`, `XPM-NET-PAYLOAD=0`, `XPM-NET-DB=0`, la
entrada `xaudit/xaudit-hello 1.0.0-1` y `XPM-NET-SMOKE-DONE`, y anuncia
`xpm-net-smoke: OK`. Si falla, añade al diagnóstico las últimas peticiones HTTP
del servidor.

**Requisitos y omisión.** Necesita `cache/xpm/xpm-local` (el binario `xpm`, sus
bibliotecas y el `.xp`), busybox (`bb sh`) y el puerto 45680 libre. El script se
omite con código 0 si falta la cache o el fixture busybox; la matriz también lo
omite si falta `python3`. Si el fixture existe pero la imagen no lleva
`/bin/busybox`, falla al ejecutar `bb sh`. Si el puerto está ocupado, el smoke
falla antes de arrancar QEMU con un mensaje claro. `TIMEOUT` es de 240 s por
defecto; la matriz le pasa su `TIMEOUT` (60 s por defecto). Se ejecuta con
`XPMNET=1` (por defecto), después de `xpm` y antes de `xpm-aur`/`gpg`/`tls`/
`job`.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` de
`interactive-smoke.py` con `importlib`, usa solo la biblioteca estándar y limpia
QEMU, el servidor HTTP, la ESP temporal y las variables OVMF. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `ACCEL`, `SERIAL_LOG` (opcional) y `TIMEOUT`.

**Estado y límites.** F3.2-a/b cubre sincronización, búsqueda e instalación por
HTTP plano desde el repositorio local. Este smoke usa
`sig_level`/`database_sig_level = "never"` y no ejercita TLS ni verificación
GPG, que tienen smokes propios (`tls-smoke.py`, `gpg-smoke.py`); tampoco usa
repositorios externos ni Internet/DNS externo. `xpm-aur-smoke.py` cubre el
tier 0 del PIE; el flujo AUR real se validó en el E2E del instalador online y
la integración del helper se prueba en el repo externo `xpm-aur`. La
instalación local de `xpm` se sigue validando en `xpm-smoke.py`.

## 29. Persistencia (`persist-smoke.py`)

**Qué valida.** El overlay persistente `/persist` de F3.4 sobre legacy
virtio-9p. Crea un directorio temporal en el host con `root/{lower,upper,work}`,
lo exporta con `-fsdev local,id=fsdev0,path=<share>,security_model=none` y
`-device virtio-9p-pci,fsdev=fsdev0,mount_tag=host0,disable-legacy=off,disable-modern=on`,
y arranca la ESP dos veces contra el mismo share. El kernel monta el share en
`/host` con escritura y apila `/persist` sobre
`/host/root/{lower,upper,work}`; cada arranque debe registrar
`kernel: persist overlay ok` antes del prompt.

Primer arranque:

- `bb sh`, `echo persist-ok > /persist/file.txt`, `cat /persist/file.txt`
  (exige `persist-ok`) y `ls /persist` (exige `file.txt`).
- `exit` de ash (`bb: status=0`), `exit` de la shell
  (`kernel: userland exit status=0`) y cierre de QEMU.
- En el host, `root/upper/file.txt` debe contener `persist-ok\n` y
  `root/lower` debe seguir vacío (la escritura no toca el lower).

Segundo arranque:

- `cat /persist/file.txt` (exige `persist-ok`) y `ls /persist` (exige
  `file.txt`).
- `exit` de la shell y `kernel: userland exit status=0`.

Así se demuestra que el dato escrito en el primer arranque sobrevive al
reinicio a través de la capa superior del overlay en el share 9p.

**Requisitos y omisión.** Requiere busybox (`bb sh`). La matriz lo ejecuta por
defecto con `PERSIST=1`, después de `9p` y antes de `xpm`/`xpm-net`, con `ACCEL=tcg` y su
`TIMEOUT` por arranque; si falta `userland/build/busybox` o `python3`, lo omite
con un aviso. El smoke individual se omite con código 0 si falta el fixture
busybox; si el fixture existe pero la imagen no lleva `/bin/busybox`, falla al
no poder abrir ash.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` de
`interactive-smoke.py` con `importlib`, usa solo la biblioteca estándar y
limpia QEMU, share, log serie y variables OVMF. Acepta `OVMF_CODE`,
`OVMF_VARS`, `QEMU`, `ACCEL`, `SERIAL_LOG` (opcional; acumula los dos flujos) y
`TIMEOUT` (60 s por arranque). En éxito anuncia `persist-smoke: OK`.

**Limitación.** Depende de 9p y de busybox; no cubre ext4 RW, virtio-fs ni
persistencia sobre disco local.
