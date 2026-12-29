# CI — líneas serie esperadas y screenshot

[← Índice](../../README.md) · [Anterior: matriz local y variables](03-matriz-local-y-variables.md) · [Siguiente: validación local y reglas →](05-validacion-y-reglas.md)

## 5. Líneas serie esperadas

Salida observada en F0/L0 (los valores exactos dependen de QEMU/OVMF):

```text
kernel: boot ok
kernel: cpu ok
kernel: framebuffer 1280x800 stride=5120 format=2
kernel: memory free_mib=1995 frames=510772
kernel: paging root=0x0000000000100000 pages=39
kernel: acpi rsdp=0x...
kernel: acpi fadt ok
kernel: acpi madt cpus=2 entries=9
kernel: acpi mcfg entries=1
kernel: paging activating
kernel: paging active
kernel: timer post-cr3
kernel: virtio-blk sector0=0x000000004e52454b
kernel: virtio-blk capacity=2048
kernel: virtio-rng ok
kernel: entering userland
kernel>
hello.txt
hello from tmpfs
pid 1
child pid 2
wait pid=2 status=7
hello from exec
run: status=0
kernel: userland exit status=0
```

`boot-smoke.sh` exige estos patrones antes de dar el test por bueno:

| Patrón | Qué valida |
|---|---|
| `kernel: boot ok` | el kernel llegó al punto de arranque esperado |
| `kernel: cpu ok` | GDT/TSS/IDT cargados |
| `kernel: syscall ok` | entrada `syscall` operativa |
| `kernel: framebuffer ` | GOP framebuffer inicializado |
| `kernel: memory free_mib=` | frame allocator con mapa UEFI |
| `kernel: paging root=` | page tables construidas |
| `kernel: paging active` | CR3 cambiado a tablas propias |
| `kernel: acpi madt cpus=` | parser ACPI/MADT |
| `kernel: acpi fadt ok` | parser ACPI/FADT |
| `kernel: apic ok` | APIC inicializado |
| `kernel: ap parked=` | APs aparcadas (`=0` con `CPUS=1`) |
| `kernel: timer ok` | temporizador inicializado |
| `kernel: timer post-cr3` | temporizador tras el cambio de CR3 |
| `kernel: processes ok` | procesos iniciales creados |
| `kernel: entering userland` | paso a ring 3 |
| `kernel> ` | prompt de la shell del kernel |

`kernel: acpi rsdp=` y `kernel: acpi mcfg entries=` son informativos: se
esperan, pero el smoke no los exige. Con `INITRD_MODE=embedded` exige además
`initrd: embedded size=` y `kernel: initrd len=`; con `INITRD_MODE=file` exige
`initrd: file size=` y `kernel: initrd len=`. Si falta un patrón, el script
imprime las últimas 40 líneas del log y sale con código 1. El éxito se anuncia
como `boot-smoke: OK`.

Con el disco y el RNG virtio del smoke, la secuencia incluye además
`kernel: virtio-blk sector0=0x000000004e52454b`,
`kernel: virtio-blk capacity=2048` (1 MiB = 2048 sectores de 512 bytes) y
`kernel: virtio-rng ok` antes de `kernel: processes ok`, con
`kernel: ext4 none` porque ese disco no contiene ext4. Sin dispositivo, el
boot normal registra `kernel: virtio-blk none`, `kernel: ext4 none` y
`kernel: virtio-rng none`. `virtio-smoke.py` exige las dos líneas del disco y
la del RNG, y comprueba después que la imagen sigue empezando por `KERNEL0!`.
El smoke ext4 exige `kernel: ext4 mounted` y ejercita `ls`/`cat` sobre `/mnt`.

`interactive-smoke.py` espera el prompt `kernel> `, envía `ls\r`,
`cat /hello.txt\r`, `pid\r`, `fork\r`, `run\r` y `exit\r`, y exige `hello.txt`,
`hello from tmpfs`, `pid 1`, los dos marcadores del ciclo fork/wait
`child pid 2` y `wait pid=2 status=7`, los dos del ciclo fork/exec/wait
`hello from exec` y `run: status=0` (todos en cualquier orden) y
`kernel: userland exit status=0`. Tras `fork` y `run` espera ambos marcadores y
el prompt siguiente antes de enviar el comando siguiente (en particular, `exit`
solo se envía cuando la shell vuelve a estar lista). El `TIMEOUT` es global para
todo el arranque y los comandos; si no llega una marca, imprime las últimas
líneas recibidas, mata QEMU y sale con código 1. El script siempre termina QEMU y
borra el tmpfile de variables OVMF, también en caso de fallo. Su éxito se anuncia
como `interactive-smoke: OK`.

`ash-smoke.py` es el test e2e de aceptación F1/F2 con la ash interactiva de
busybox. Espera `kernel> `, envía `bb sh\r` y, tras el prompt de ash
(`/ # `, `/proc # ` o `# `, según el cwd), ejecuta `ls /\r`,
`cat /hello.txt\r`, `ls -l /hello.txt\r`, `echo hi\r`,
`mount -t proc proc /proc\r`, `ls /proc\r`, `cat /proc/version\r`,
`umount /proc\r` y `exit\r`. Exige `hello.txt`, `hello from tmpfs`, el modo
`-rw-r--r--` y el tamaño 17 de `ls -l`, `hi`, `uptime` y `version`,
`Kavrion version`, `bb: status=0` y el prompt `kernel> ` final. Falla si el
arranque de ash imprime `can't access tty; job control turned off`: con
termios real y `TIOCGPGRP`/`TIOCSPGRP` sobre `/dev/tty`, ash se convierte en el
grupo de primer plano y activa job control. El `TIMEOUT` es global; en fallo
imprime las últimas 40 líneas de la consola, termina QEMU y borra el tmpfile de
variables OVMF. Su éxito se anuncia como `ash-smoke: OK`. Si el fixture
`userland/build/busybox` no existe imprime
`ash-smoke: skipped (busybox fixture missing)` y sale con 0. Limitaciones: la
entrega de `SIGCHLD` es mínima; `SIGINT` se entrega por la consola (`Ctrl-C`),
pero `SIGTSTP`/`SIGCONT` no se ejercitan aquí (la suspensión la cubren
`job-smoke.py` y `ptyjob-smoke.py`). La secuencia observada es:

```text
kernel> bb sh
/ # ls /
bin        dev        etc        hello.txt  motd       proc       tmp
/ # cat /hello.txt
hello from tmpfs
/ # ls -l /hello.txt
-rw-r--r--    1 0        0               17 Jan  1  1970 /hello.txt
/ # echo hi
hi
/ # mount -t proc proc /proc
/ # ls /proc
1            filesystems  mounts       uptime
cmdline      meminfo      self         version
/ # cat /proc/version
Kavrion version 0.1.0-kavrion (Kavrion) #1 Kavrion 0.1.0
/ # umount /proc
/ # exit
bb: status=0
kernel>
```

`signal-smoke.py` es el test e2e de señales básicas y `Ctrl-C`. Espera
`kernel> `, envía `sig` y exige `sig handler ok`, `sig ignore ok` y
`sig: status=0` (en cualquier orden) más el prompt siguiente; el builtin hace
`fork` + `execve("/bin/sig")` y el fixture cubre `rt_sigaction`/`rt_sigreturn`
con `SIGUSR1`, `SIG_IGN` para `SIGTERM`, `kill` sobre el propio proceso y el
estado de salida cosechado con `wait4`. Después entra en ash con `bb sh`, envía
`cat\r`, espera 0,8 s y escribe el byte crudo `0x03` (`VINTR`) directamente en
el stdin de QEMU; la consola debe entregar `SIGINT` al grupo de primer plano y
devolver el prompt `# `. Ejecuta `echo after\r` y exige la salida `after` y el
prompt, sale de ash con `exit\r` (`bb: status=0` y `kernel> `) y por último
`exit\r` (`kernel: userland exit status=0`). En fallo imprime las últimas 40
líneas de la consola, termina QEMU y borra el tmpfile de variables OVMF; su
éxito se anuncia como `signal-smoke: OK`. Necesita busybox en la imagen
(`bb sh`). Limitaciones: este smoke no ejercita `SIGTSTP`/`SIGCONT` (la
suspensión la cubren `job-smoke.py` y `ptyjob-smoke.py`); `kill`/`tgkill` usan
un hilo por grupo (sin hilos reales) y `SIGKILL` no se prueba porque no se
puede capturar ni ignorar. Salida esperada (el eco de
`cat` y del byte de control puede variar; las líneas asíncronas
`kernel: enosys`/`kernel: preempt` no forman parte del contrato):

```text
kernel> sig
sig handler ok
sig ignore ok
sig: status=0
kernel> bb sh
/ # cat
/ # echo after
after
/ # exit
bb: status=0
kernel> exit
kernel: userland exit status=0
```

`preempt-smoke.py` es el test e2e de la preempción por timer. Espera
`kernel> `, envía `spin` y exige, en este orden, `spin: parent alive`,
`spin done` y `spin: status=0`; además busca al menos una línea
`kernel: preempt ` desde el momento en que envió `spin` (la primera preempción
puede ocurrir antes de que el padre imprima su marcador). Después espera el
prompt, envía `exit` y exige `kernel: userland exit status=0`. El builtin
`spin` hace `fork` y el hijo ejecuta `execve("/bin/spin")`: 300M iteraciones
de usuario sin syscalls. El padre imprime `spin: parent alive` y hace polling
con `wait4(WNOHANG)` + `sched_yield`; sin preempción no vuelve a ejecutar hasta
que el hijo termina, por lo que la línea del kernel demuestra el cambio de
tarea desde la IRQ 32. El `TIMEOUT` es global (60 s por defecto); en fallo
imprime las últimas 40 líneas de la consola, termina QEMU y borra el tmpfile de
variables OVMF. Su éxito se anuncia como `preempt-smoke: OK`. No necesita
busybox ni el fixture `userland/build/busybox`. Salida esperada (los valores de
`from`/`to` dependen del orden de planificación):

```text
kernel> spin
kernel: preempt 1 from=2 to=1
kernel: preempt 2 from=1 to=2
spin: parent alive
...
spin done
spin: status=0
kernel>
exit
kernel: userland exit status=0
```

`fpu-smoke.py` es el test e2e del estado FPU/SSE por tarea. Espera `kernel> `,
envía `fpu` y exige `fpu ok` y `fpu: status=0` (el orden puede variar) y el
prompt siguiente; después envía `exit` y comprueba
`kernel: userland exit status=0`. El builtin `fpu` hace `fork` + `execve` de
`/bin/fpu`, que carga XMM0..XMM7 con SSE2 `movdqu`, los mantiene vivos durante
1000 `sched_yield` y un spin de 300M iteraciones sin syscalls, y verifica la
copia. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime
`fpu: status=<code>`. El paso demuestra que el kernel habilita SSE en ring 3
(`CR4.OSFXSR`) y guarda/restaura el estado XMM por tarea con `FXSAVE`/`FXRSTOR`
tanto en la entrada/salida de syscalls como en la preempción por timer. El
`TIMEOUT` es global; en fallo imprime las últimas 40 líneas de la consola,
termina QEMU y borra el tmpfile de variables OVMF. Su éxito se anuncia como
`fpu-smoke: OK`. Si el kernel pierde los XMM, el hijo imprime `fpu mismatch` y
sale con 1, o sufre `#UD` en el primer `movdqu`; en ambos casos faltan los
marcadores. Limitación: no hay XSAVE/AVX; `CR4.OSXSAVE` se limpia y una
instrucción AVX provoca `#UD`, así que el fixture solo usa SSE2 (XMM), no YMM.
No necesita busybox.

Salida esperada (el orden de `fpu ok` y `fpu: status=0` puede variar):

```text
kernel> fpu
fpu ok
fpu: status=0
kernel>
exit
kernel: userland exit status=0
```

`run` hace `fork` y el hijo ejecuta `execve` (`rax = 59`) de `/bin/echo` con
argv `["echo", "hello", "from", "exec"]` y entorno `NULL`; `/bin/echo` imprime
`hello from exec\n` y el padre espera con `wait4` y escribe `run: status=0\n`.
Syscalls que el kernel debe soportar para el smoke interactivo:

| Syscall | Número | Uso en el smoke |
|---|---|---|
| `read` | 0 | lectura de la shell |
| `write` | 1 | salida de los builtins, `fork` y `run` |
| `close` | 3 | `ls` y `cat` |
| `sched_yield` | 24 | espera no bloqueante del padre en `fork` |
| `getpid` | 39 | `pid` y el hijo de `fork` |
| `fork` | 57 | `fork` y `run` |
| `execve` | 59 | `run` ejecuta `/bin/echo` |
| `exit` | 60 | hijo de `fork` y `exit` de la shell |
| `wait4` | 61 | `fork` y `run` |
| `getdents64` | 217 | `ls` |
| `openat` | 257 | `ls` y `cat` |

## 6. Screenshot

`cargo xtask screenshot` compila y prepara `esp/`, arranca QEMU sin pantalla,
espera `kernel: framebuffer ` y pide `screendump` por el monitor Unix. Después
comprueba que la consola es monocroma y tiene texto en el PPM:

- rojo, verde, azul y blanco;
- en `x = width * (2 * banda + 1) / 8`, `y = height / 2`;
- tolerancia de 8 por canal.

El éxito se anuncia como `screenshot: OK /tmp/kernel-screenshot.ppm`. Este test
no necesita servidor gráfico ni `$DISPLAY`.

