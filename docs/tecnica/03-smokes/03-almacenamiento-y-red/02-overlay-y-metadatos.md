# 03.2 — overlay, metadatos y nodos

[← Índice del catálogo](../../03-smokes.md) · [← Índice de almacenamiento y red](../03-almacenamiento-y-red.md) · [Anterior: virtio, ext4 y NVMe](01-virtio-ext4-nvme.md) · [Siguiente: red y particiones →](03-red-y-particiones.md)

Guía de uso: [`docs/smokes-almacenamiento-y-red.md`](../../../smokes-almacenamiento-y-red.md) · Requisitos y comandos: [`qemu/README.md`](../../../../qemu/README.md).

## 5. Overlay (`overlay-smoke.py`)

**Qué valida.** La demo `/overlay` del kernel: un lower tmpfs read-only con
`hello.txt` (`hello from overlay\n`) y `dir/a`, un upper tmpfs writable y un
work tmpfs validado pero sin usar. Espera `kernel> `, comprueba el lower con
`ls /overlay` (`hello.txt`, `dir`) y `cat /overlay/hello.txt`
(`hello from overlay`), entra en ash con `bb sh` y ejercita el copy-up, el
copy-up de metadatos, el whiteout y las operaciones de F3.1-c:

- `echo new > /overlay/new.txt`: el archivo nuevo queda en el upper.
- `cat /overlay/new.txt`: exige `new`.
- `ln -s hello.txt /overlay/link`, `readlink /overlay/link` (exige
  `hello.txt`) y `stat -c %F /overlay/link` (exige `symbolic link`): el
  symlink se crea en el upper.
- `chmod 640 /overlay/hello.txt` con `stat -c %a` (exige `640`), `chown
  1000:1000 /overlay/hello.txt` con `stat -c %u:%g` (exige `1000:1000`) y
  `touch -d @1234567890 /overlay/dir/a` con `stat -c %Y` (exige `1234567890`):
  fuerzan el copy-up de metadatos de un archivo y de un hijo de directorio del
  lower.
- `busybox setfattr -n user.k -v v /overlay/hello.txt && busybox setfattr -x
  user.k /overlay/hello.txt && echo xattr-ok`: set/remove de xattr sobre el
  archivo copiado; exige `xattr-ok`.
- `ln /overlay/hello.txt /overlay/hard`, `stat -c %h /overlay/hello.txt`
  (exige `2`), `cat /overlay/hard` (exige `hello from overlay`), `rm
  /overlay/hard` y `stat -c %h /overlay/hello.txt` (exige `1`): hard link en
  el upper y recuento de enlaces.
- `mv /overlay/new.txt /overlay/moved`, `cat /overlay/moved` (exige `new`) y
  `[ ! -e /overlay/new.txt ] && echo rename-ok`: rename de fichero y
  comprobación de que el nombre viejo desaparece.
- `rm /overlay/hello.txt`: al existir solo en el lower, el upper recibe el
  whiteout `.wh.hello.txt`.
- `cat /overlay/hello.txt`: debe fallar con ENOENT (`No such file` o
  `cat: error`).

Un `true` posterior restaura `$?` porque `exit` sin argumentos usa el estado del
último comando; después exige `bb: status=0` y el prompt `kernel> `, y el
`exit` final `kernel: userland exit status=0`.

**Comportamiento.** En fallo imprime las últimas 40 líneas de la consola,
termina QEMU y borra el tmpfile de variables OVMF; en éxito anuncia
`overlay-smoke: OK`. Reutiliza el driver con `importlib`, usa solo la biblioteca
estándar y acepta `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (global, 60 s por
defecto), `ACCEL` y `SERIAL_LOG` (opcional).

**Requisitos.** Necesita el fixture `userland/build/busybox` (`bb sh` y el
applet `setfattr`); si falta el fixture, imprime
`overlay-smoke: skipped (busybox fixture missing)` y sale con 0; si falta el
applet, el comando de xattrs falla y el smoke no queda verde.

**Limitaciones.** Cubre hard link y rename de ficheros en el upper y set/remove
de xattrs sobre un fichero copiado; no cubre ACL, copy-up de xattrs del lower,
rename de directorios, directorios opacos ni redirect, ni copia de metadatos de
directorios más allá del modo necesario para crear hijos; el workdir se valida
pero no se usa. La escritura y el whiteout usan `openat`/`unlink` (syscall 87)
y el VFS existente.

## 14. Fsmeta (`fsmeta-smoke.py`)

**Qué valida.** El estado F3.1-a de metadatos del filesystem local sobre
tmpfs. Arranca la ESP, espera `kernel> ` y conduce busybox con el builtin `bb`
(que ejecuta `/bin/busybox` y usa el applet como `argv[1]`) a través de trece
comandos en `/tmp/fsmeta`:

- `bb rm -rf /tmp/fsmeta` limpia restos de una ejecución anterior y
  `bb mkdir -p /tmp/fsmeta` crea el directorio de trabajo.
- `bb dd if=/dev/zero of=/tmp/fsmeta/a bs=4 count=1` crea el archivo.
- `bb ln -s a /tmp/fsmeta/link` crea el symlink y
  `bb ln /tmp/fsmeta/a /tmp/fsmeta/hard` el hard link.
- `bb chmod 600 /tmp/fsmeta/a` y `bb chown 1000:1000 /tmp/fsmeta/a` cambian
  modo y propietario.
- `bb mv /tmp/fsmeta/hard /tmp/fsmeta/moved` ejercita el rename.
- `bb stat -c %a:%u:%g:%h /tmp/fsmeta/a`, `bb stat -c %F /tmp/fsmeta/link`,
  `bb readlink /tmp/fsmeta/link`, `bb touch -d @1234567890 /tmp/fsmeta/a` y
  `bb stat -c %Y /tmp/fsmeta/a` comprueban el resultado.

Cada comando espera el prompt siguiente. Después exige en la salida
`600:1000:1000:2` (modo, uid, gid y dos enlaces duros), `symbolic link` como
tipo del symlink, el destino `a` de `readlink` y `1234567890` como mtime
(`utimensat`). Anuncia `fsmeta-smoke: <descripción> OK` por check y
`fsmeta-smoke: OK` al final; si falta un marcador imprime
`fsmeta-smoke: FAILED: missing ...` y sale con 1.

**Requisitos.** Fixture `userland/build/busybox` con los applets `rm`,
`mkdir`, `dd`, `ln`, `mv`, `chmod`, `chown`, `stat`, `readlink` y `touch`;
el builtin `bb` de la shell y el soporte F3.1-a del kernel. No necesita
`cache/rootfs`, bash ni un binario de fixture propio. A diferencia de
`overlay-smoke.py` y `ash-smoke.py`, no se omite si falta busybox: los
comandos `bb` fallan y el smoke termina con `fsmeta-smoke: FAILED`; la matriz
tampoco hace preflight del fixture para este paso.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` con `importlib`,
usa solo la biblioteca estándar y limpia el tmpfile de variables OVMF. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (90 s por defecto en el script; la
matriz le pasa su `TIMEOUT`, 60 s por defecto), `ACCEL` y `SERIAL_LOG`
(opcional). En fallo imprime el mensaje del check que falta y termina QEMU; no
vuelca el tail de la consola, así que conserva el log con `SERIAL_LOG` si
necesitas diagnosticar. Un `TIMEOUT` no numérico o menor o igual que cero sale
con 2, y `Ctrl-C` sale con 130 tras `fsmeta-smoke: interrupted`.

**Estado y deuda.** F3.1-a cubre symlink, hard link, rename, chmod, chown,
utimensat y mkdir/rmdir sobre tmpfs. `mkdir` se ejercita en la preparación y
`rmdir` no tiene un check explícito (solo la limpieza con `rm -rf` de una
ejecución previa). F3.1-b añade `*at` con `dirfd` real (`fsat-smoke.py`),
xattrs y `flock` (`xattrflock-smoke.py`) y el copy-up de metadatos sobre
overlay (`overlay-smoke.py`); F3.1-c añade `mknod`/`mknodat` y FIFOs
(`mknod-smoke.py`) y amplía el overlay con hard link, rename de ficheros y
xattrs. Quedan fuera nodos de carácter/bloque/socket,
rename de directorios sobre overlay, un `dirfd` con la ruta ya borrada o
renombrada y `fcntl` locks.

## 15. Fsat (`fsat-smoke.py`)

**Qué valida.** Las syscalls `*at` con un descriptor de directorio real
(F3.1-b). Espera `kernel> `, envía `fsat` y exige `fsat: ok`, `fsat: status=0`
(en cualquier orden) y el prompt siguiente. El builtin `fsat` de la shell usa
`run_fixture_builtin` para hacer `fork` + `execve("/bin/fsat")`; el fixture
abre `/tmp` con `openat(AT_FDCWD, O_RDONLY|O_DIRECTORY)` y usa ese `dirfd` en
`openat`, `newfstatat`, `mkdirat`, `symlinkat`, `readlinkat`, `linkat`,
`renameat`, `fchmodat`, `fchownat`, `utimensat` y `unlinkat` con rutas
relativas. También comprueba que un descriptor cerrado devuelve `EBADF`, que un
archivo normal devuelve `ENOTDIR` al usarse como `dirfd` y que una ruta
absoluta (`/hello.txt`) se resuelve aunque el `dirfd` sea inválido. Cualquier
resultado inesperado imprime `fsat: fail` y sale con 1.

**Requisitos.** `bin/fsat` en la imagen (lo empaqueta siempre `build.sh`), el
builtin `fsat` de la shell y el soporte del kernel para `*at`. No necesita
busybox ni `cache/rootfs`.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` con `importlib`,
usa solo la biblioteca estándar y limpia el tmpfile de variables OVMF. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (60 s por defecto), `ACCEL` y
`SERIAL_LOG` (opcional). En éxito anuncia `fsat-smoke: OK`; en fallo imprime el
mensaje y las últimas 40 líneas de la consola. Se ejecuta en la matriz con
`FSAT=1` (por defecto), después de `fsmeta` y antes de `xattrflock`.

**Limitación.** El `dirfd` apunta a un directorio que sigue existiendo; no
cubre un descriptor con la ruta ya borrada o renombrada.

## 16. Xattrflock (`xattrflock-smoke.py`)

**Qué valida.** Los xattrs y los locks advisory `flock` (F3.1-b). Espera
`kernel> `, envía `xattrflock` y exige `xattrflock: ok`,
`xattrflock: status=0` (en cualquier orden) y el prompt siguiente. El builtin
`xattrflock` usa `run_fixture_builtin` para hacer `fork` +
`execve("/bin/xattrflock")`; el fixture crea `/tmp/xafl/f` y ejercita
`fsetxattr`, `fgetxattr`, `flistxattr` y `fremovexattr`, más las variantes por
ruta. Comprueba el valor y la lista (`user.k\0`), `XATTR_REPLACE`, que un
segundo `set` con `XATTR_CREATE` devuelve `EEXIST`, y que tras `remove` la
consulta devuelve `ENODATA`. Para `flock` valida `LOCK_SH`, `LOCK_EX`, `LOCK_NB`
y `LOCK_UN`: dos descripciones abiertas no comparten el lock (`EAGAIN`), un
`dup` sí comparte la open-file-description (cerrar el original no libera el
lock y cerrar el duplicado sí) y un hijo creado con `fork` + `pipe` se bloquea
en `LOCK_EX` hasta que el padre libera el suyo. Cualquier resultado inesperado
imprime `xattrflock: fail` y sale con 1.

**Requisitos.** `bin/xattrflock` en la imagen (lo empaqueta siempre `build.sh`),
el builtin `xattrflock` de la shell y el soporte del kernel para xattrs y
`flock`. No necesita busybox ni `cache/rootfs`.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` con `importlib`,
usa solo la biblioteca estándar y limpia el tmpfile de variables OVMF. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (60 s por defecto), `ACCEL` y
`SERIAL_LOG` (opcional). En éxito anuncia `xattrflock-smoke: OK`; en fallo
imprime el mensaje y las últimas 40 líneas de la consola. Se ejecuta en la
matriz con `XATTRFLOCK=1` (por defecto), después de `fsat` y antes de `mknod`.
Limitación: cubre `flock`, no `fcntl` locks.

## 17. Mknod (`mknod-smoke.py`)

**Qué valida.** El estado F3.1-c de `mknod`/`mknodat` y las FIFOs con nombre.
Espera `kernel> `, envía `mknod` y exige `mknod: ok`, `mknod: status=0` (en
cualquier orden) y el prompt siguiente. El builtin `mknod` de la shell usa
`run_fixture_builtin` para hacer `fork` + `execve("/bin/mknod")`; el fixture
`userland/linux/mknod.rs` abre `/tmp` con `openat(AT_FDCWD, O_RDONLY|O_DIRECTORY)` y:

- limpia restos de una ejecución anterior con `unlinkat` (y `AT_REMOVEDIR` para
  el directorio) y crea `/tmp/mknod` con `mkdirat`.
- crea una FIFO con `mknodat(S_IFIFO|0600)`, comprueba el tipo con
  `newfstatat`, abre lector y escritor con `O_NONBLOCK`, escribe y lee un byte,
  cierra el último escritor y verifica que la lectura siguiente devuelve EOF
  (0) sin bloquear.
- crea un fichero regular con `mknodat(S_IFREG|0640)` y otro con `mknod`
  absoluto (`/tmp/mknod/abs`, `S_IFREG|0600`), y comprueba `S_IFREG` con
  `newfstatat`.
- borra las entradas con `unlinkat` (incluido `AT_REMOVEDIR` para el
  directorio), cierra el descriptor de `/tmp` e imprime `mknod: ok`; cualquier
  fallo imprime `mknod: fail` y sale con 1.

**Requisitos.** `bin/mknod` en la imagen (lo empaqueta siempre `build.sh`), el
builtin `mknod` de la shell y el soporte del kernel para `mknod`/`mknodat`,
FIFOs, `O_NONBLOCK` y `newfstatat`. No necesita busybox ni `cache/rootfs`.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` con `importlib`,
usa solo la biblioteca estándar y limpia el tmpfile de variables OVMF. Acepta
`OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT` (60 s por defecto), `ACCEL` y
`SERIAL_LOG` (opcional). En éxito anuncia `mknod-smoke: OK`; en fallo imprime
el mensaje y las últimas 40 líneas de la consola. Se ejecuta en la matriz con
`MKNOD=1` (por defecto), después de `xattrflock` y antes de `job`.

**Limitación.** Solo cubre FIFO y nodos regulares; no valida `O_RDWR` sobre
FIFO, nodos de carácter/bloque/socket, `dev_t`, apertura bloqueante ni permisos
efectivos.

