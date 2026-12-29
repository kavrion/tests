# userland — shell y fixtures de ejecución

[← Índice](../README.md) · [Anterior: ABI de syscalls](02-abi-syscalls.md) · [Siguiente: red, PTY, pthread y busybox →](04-red-pty-pthread-busybox.md)

Los fuentes de los fixtures y scripts viven en `linux/`; el build Linux explícito se ejecuta con `KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o `KAVRION_BUILD_LINUX_FIXTURES=1`), porque `build.sh` por defecto sale con rc=2.

## Qué ejecuta `linux/shell.rs`

El `init` muestra el prompt `kernel> `, lee líneas de stdin (fd 0) byte a byte,
gestiona retroceso y ejecuta estos builtins:

| Builtin | Efecto |
|---|---|
| `help` | Lista los builtins. |
| `echo [texto]` | Escribe el resto de la línea y un salto de línea. |
| `hello` | Escribe `hello from kavrion userland`. |
| `pid` | Llama a `getpid` (`rax = 39`) e imprime `pid <n>\n`. |
| `fork` | Ejecuta `fork` (`rax = 57`), espera al hijo con `wait4` (`rax = 61`, `WNOHANG`) y `sched_yield` (`rax = 24`), e imprime `wait pid=<pid> status=<code>\n` en el padre. El hijo imprime `child pid <n>\n` y sale con `exit(7)`. |
| `run` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/echo", argv, NULL)` con `argv = ["echo", "hello", "from", "exec"]`. El padre espera con `wait4` + `sched_yield` e imprime `run: status=<code>\n`. |
| `spin` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/spin", argv, NULL)` con `argv = ["spin", NULL]`. El padre imprime `spin: parent alive\n` justo después del `fork`, espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `spin: status=<code>\n` al cosechar. El hijo gira en ring 3 sin syscalls hasta escribir `spin done\n` y salir con 0. |
| `fpu` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/fpu", argv, NULL)` con `argv = ["fpu", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `fpu: status=<code>\n`; si el `execve` falla, el hijo imprime `fpu: exec error <errno>\n`. El hijo mantiene XMM0..XMM7 en SSE2 a través de 1000 `sched_yield` y un spin preemptable, y escribe `fpu ok\n` o `fpu mismatch\n`. |
| `sig` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/sig", argv, NULL)` con `argv = ["sig", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `sig: status=<code>\n`; si el `execve` falla, el hijo imprime `sig: exec error <errno>\n`. El hijo prueba handler + `rt_sigreturn` con `SIGUSR1` y `SIG_IGN` con `SIGTERM`, y escribe `sig handler ok\n` y `sig ignore ok\n`. |
| `poll` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/polltest", argv, NULL)` con `argv = ["polltest", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `poll: status=<code>\n`; el fixture imprime `poll ok\n` y `epoll ok\n` tras verificar los pipes. |
| `highmem` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/highmem", argv, NULL)` con `argv = ["highmem", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `highmem: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture valida la región alta y escribe `highmem: ok\n`. |
| `filemap` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/filemap", argv, NULL)` con `argv = ["filemap", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `filemap: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture valida el `mmap` file-backed de tmpfs (con `MAP_SHARED\|PROT_WRITE`, `msync` y `mprotect` RO->RW) y `CpioFs`, los pins compartidos con `/proc/meminfo` y escribe `filemap: shared rw ok`/`filemap: share ok`/`filemap: ok\n`. |
| `fsat` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/fsat", argv, NULL)` con `argv = ["fsat", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `fsat: status=<code>\n`; el fixture valida las syscalls `*at` con `dirfd` real y escribe `fsat: ok\n` o `fsat: fail\n`. |
| `xattrflock` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/xattrflock", argv, NULL)` con `argv = ["xattrflock", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `xattrflock: status=<code>\n`; el fixture valida xattrs y `flock` y escribe `xattrflock: ok\n` o `xattrflock: fail\n`. |
| `mknod` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/mknod", argv, NULL)` con `argv = ["mknod", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `mknod: status=<code>\n`; el fixture valida `mknod`/`mknodat`, FIFO y regulares y escribe `mknod: ok\n` o `mknod: fail\n`. |
| `net` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/net", argv, NULL)` con `argv = ["net", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `net: status=<code>\n`; el fixture hace UDP ping/pong contra `10.0.2.2:45678` y escribe `net: ok\n` o `net: fail\n`. |
| `tcp` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/tcp", argv, NULL)` con `argv = ["tcp", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `tcp: status=<code>\n`; el fixture hace TCP cliente ping/pong contra `10.0.2.2:45679` y escribe `tcp: ok\n` o `tcp: fail\n`. |
| `tcp-server` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/tcp-server", argv, NULL)` con `argv = ["tcp-server", NULL]` mediante `run_fixture_builtin`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime `tcp-server: status=<code>\n`; el fixture escucha en `0.0.0.0:45679`, acepta una conexión, responde `tcp-server: hello\n` y escribe `tcp-server: ok\n` o `tcp-server: fail\n`. |
| `job` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/job", argv, NULL)` con `argv = ["job", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `job: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture valida `SIGSTOP`/`WUNTRACED`, `SIGCONT`/`WCONTINUED` y `SIGKILL` al grupo y escribe `job: ok\n`. |
| `dyn` | Ejecuta `fork` y, en el hijo, `execve(59, "/usr/bin/hello-dyn", argv, NULL)` con `argv = ["hello-dyn", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `dyn: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El programa dinámico imprime `hello dynamic\n` y sale con 0 cuando el kernel carga `PT_INTERP`/`ld.so`. |
| `bash` | Ejecuta `fork` y, en el hijo, `execve(59, "/usr/bin/bash", argv, NULL)` con argv fijo `["bash", "-c", <comando>, NULL]`: `echo bash-ok`, un pipeline hacia `cat` con `pipe-ok` y `ls`/`head`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `bash: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. Bash, dinámico, imprime `bash-ok` y `pipe-ok`; es el fixture del Bloque 4. |
| `pty` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/pty", argv, NULL)` con `argv = ["pty", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `pty: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture abre `/dev/ptmx`, crea `/dev/pts/<N>`, ejecuta `bash -i` sobre el esclavo y escribe `pty: ok\n` o `pty: fail <step> [<errno>]\n`. |
| `ptyjob` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/ptyjob", argv, NULL)` con `argv = ["ptyjob", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `ptyjob: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture valida `bash -i` con `SIGWINCH`/`trap`, Ctrl-Z, `jobs`, `bg`, `fg`, `kill -9 %1` y `exit`, y escribe `ptyjob: ok\n` o `ptyjob: fail <step> [<errno>]\n`. |
| `pthread` | Ejecuta `fork` y, en el hijo, `execve(59, "/usr/bin/pthread", argv, NULL)` con `argv = ["pthread", NULL]`. El padre espera con `wait4` (`WNOHANG`) + `sched_yield` e imprime `pthread: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. El fixture usa pthreads de glibc (create/join, mutex y condición) y escribe `pthread: join ok`, `pthread: cond ok`, `pthread: ok` o `pthread: fail <step>`. |
| `bb [args]` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/busybox", argv, NULL)` con `argv = ["busybox", args..., NULL]`; acepta hasta 8 argumentos separados por espacios o tabs, cada uno de hasta 63 bytes. El padre espera con `wait4` + `sched_yield` e imprime `bb: status=<code>\n`; si el `execve` falla, el hijo imprime `bb: exec error <errno>\n`. |
| `bsh` | Ejecuta `fork` y, en el hijo, `execve(59, "/bin/busybox", argv, NULL)` con `argv = ["busybox", "sh", "-c", "echo hi", NULL]`. El padre espera con `wait4` + `sched_yield` e imprime `bsh: status=<code>\n`; si el `execve` falla, el hijo imprime `bsh: exec error <errno>\n`. No acepta argumentos. |
| `ls [ruta]` | Abre el directorio (por defecto `/`) con `openat(257)` y lista las entradas con `getdents64(217)`, un nombre por línea; omite `.` y `..`. |
| `cat <ruta>` | Abre el archivo con `openat(257)`, copia su contenido a stdout con `read(0)` y lo cierra con `close(3)`. |
| `mount <origen> <destino> <tipo>` | Llama a `mount(165)` con los tres argumentos NUL-terminados y sin flags; imprime `mount: status=0` o `mount: error <errno>`. Lo usa `nvme-smoke.py` para `/dev/nvme0n1` en `/mnt`. |
| `umount <destino>` | Llama a `umount2(166, 0)`; imprime `umount: status=0` o `umount: error <errno>`. |
| `sync` | Llama a `sync(162)`; imprime `sync: status=0` o `sync: error <errno>`. |
| `write <ruta> <texto>` | Abre con `openat(257, O_WRONLY|O_CREAT|O_TRUNC, 0644)`, escribe el resto de la línea más `\n`, cierra e imprime `write: status=0` o `write: error <errno>`. |
| `clear` | Emite `ESC[2J ESC[H`. |
| `exit` | Termina con estado 0. |

Los comandos desconocidos se reportan por stdout. `ls` y `cat` aceptan la ruta
como primer argumento (sin espacios); en caso de error imprimen
`ls: error <errno>` o `cat: error <errno>` con el errno positivo.

### `fork`: ciclo fork/exit/wait sin exec

`fork` demuestra el ciclo completo de procesos sin `exec`:

1. El shell llama a `fork` (`rax = 57`). El kernel devuelve **dos veces**:
   0 en el hijo y el pid del hijo en el padre.
2. El hijo continúa después del `syscall` con una copia del espacio de
   direcciones del shell, imprime `child pid <getpid()>\n` y llama a
   `exit(7)`. No vuelve al bucle de la shell.
3. El padre, en bucle, llama a `wait4(pid, &status, WNOHANG, 0)`:
   - devuelve `0` si el hijo aún no terminó; entonces llama a `sched_yield`
     (`rax = 24`) y reintenta;
   - devuelve el pid cuando el hijo terminó; el padre imprime
     `wait pid=<pid> status=<code>\n`, con
     `code = (status >> 8) & 0xff`;
   - un valor negativo es `-errno` y el padre imprime
     `fork: wait error <errno>\n`, abandonando el builtin.
4. Si `fork` falla, el shell imprime `fork: error <errno>\n`.

El kernel ya soporta **`wait4` bloqueante**; el builtin `fork` (y el resto de
builtins que cosechan hijos) mantiene a propósito el sondeo con `WNOHANG` y
`sched_yield` entre intentos para no cambiar el flujo del fixture.

Ejemplo (el orden de las líneas del hijo y del padre puede variar según el
planificador; el pid es el que asigne el kernel):

```text
kernel> fork
child pid 2
wait pid=2 status=7
kernel>
```

### `run`: fork + execve(59)

`run` encadena `fork` y `execve`:

1. Construye en su frame de pila la ruta `/bin/echo\0` y el argv
   `["echo", "hello", "from", "exec"]` como un array local `[u64; 5]` de
   punteros terminado en NULL.
2. Llama a `fork` (`rax = 57`). En el hijo, `execve` (`rax = 59`) recibe
   `rdi` = ruta, `rsi` = argv y `rdx` = NULL (envp vacío). Si el kernel
   acepta la llamada, el hijo deja de ejecutar la shell y arranca en el
   `_start` de `/bin/echo` con un stack inicial nuevo.
3. Si `execve` devuelve un valor negativo, el hijo (que sigue siendo la
   shell) imprime `run: exec error <errno>\n` y sale con `exit(1)`.
4. El padre espera igual que en `fork` (`wait4` con `WNOHANG` y
   `sched_yield`) y, al cosechar, imprime `run: status=<code>\n` con
   `code = (status >> 8) & 0xff`.

Salida esperada (el orden de las líneas del hijo y del padre puede variar):

```text
kernel> run
hello from exec
run: status=0
kernel>
```

Los dos marcadores contractuales son `hello from exec` (lo escribe
`/bin/echo`) y `run: status=0` (lo escribe el padre tras el `exit(0)` del
programa ejecutado).

### `spin`: fixture de preempción por timer

`spin` valida la preempción por timer. El planificador combina las salidas de
syscall con la IRQ 32: un hijo que gira en ring 3 sin syscalls también puede
ser desalojado. El builtin encadena `fork` + `execve`:

1. Construye en su frame la ruta `/bin/spin\0`, el argv `["spin", NULL]` y
   llama a `fork` (`rax = 57`).
2. En el hijo, `execve` (`rax = 59`) recibe `rdi` = ruta, `rsi` = argv y
   `rdx` = NULL. Si falla, el hijo sigue ejecutando la shell, imprime
   `spin: exec error <errno>\n` y sale con `exit(1)`.
3. El padre imprime `spin: parent alive\n` inmediatamente después del `fork`
   y consulta `wait4(pid, &status, WNOHANG, 0)` en bucle, cediendo la CPU con
   `sched_yield` (`rax = 24`) mientras el hijo siga vivo. Al cosecharlo
   imprime `spin: status=<code>\n` con `code = (status >> 8) & 0xff`.
4. `/bin/spin` (`spin.rs`) ejecuta un bucle de 300.000.000 iteraciones con
   `core::hint::black_box` sobre el contador, sin ninguna syscall dentro del
   bucle. Al terminar escribe `spin done\n` por stdout (`write` 1) y sale con
   `exit(0)`; su panic handler sale con 1. La constante `SPIN_ITERS` se puede
   ajustar en el fuente. En QEMU/TCG el bucle tarda varios segundos, bastante
   más que el tick del LAPIC (`TIMER_INITIAL_COUNT = 100_000`, no calibrado).

Marcadores contractuales:

- `spin: parent alive`: el padre sobrevivió al `fork`, se ejecutó e imprime
  este marcador antes de entrar en el bucle de espera.
- `spin done`: el hijo completó el bucle; solo después usa `write`/`exit` para
  avisar y terminar.
- `spin: status=0`: el padre cosechó al hijo con `wait4` y el estado de salida
  es 0.

Para validar la preempción hay que mirar si el padre progresa **durante** el
bucle del hijo, no solo el orden de las líneas. Sin preempción por timer, una
vez que el planificador le da la CPU al hijo, este no vuelve al kernel hasta
terminar: el padre ya ha impreso `spin: parent alive` y queda desplanificado
en el bucle de `wait4`/`sched_yield` hasta que llega `spin done`. Con
preempción por timer, la interrupción del temporizador desaloja al hijo, el
kernel registra `kernel: preempt <n> from=<pid> to=<pid>` y el padre sigue
ejecutando su bucle de polling mientras el spin continúa; los tres marcadores
deben seguir apareciendo y el sistema no debe quedarse sin planificar al padre.
`qemu/preempt-smoke.py` automatiza esta comprobación y exige al menos una línea
`kernel: preempt `. El orden exacto entre las líneas del padre y del hijo
depende del planificador; lo contractual es que aparezcan las tres, que haya
preempción y que el último estado sea 0.

Salida esperada (el orden puede variar según el planificador):

```text
kernel> spin
kernel: preempt 1 from=2 to=1
spin: parent alive
kernel: preempt 2 from=1 to=2
...
spin done
spin: status=0
kernel>
```

### `fpu`: fixture de XMM a través de syscalls y preempción

`fpu` valida que el kernel conserva el estado FPU/SSE por tarea. El builtin
encadena `fork` + `execve` igual que `spin`:

1. Construye en su frame la ruta `/bin/fpu\0`, el argv `["fpu", NULL]` y llama
   a `fork` (`rax = 57`).
2. En el hijo, `execve` (`rax = 59`) recibe `rdi` = ruta, `rsi` = argv y
   `rdx` = NULL. Si falla, el hijo sigue ejecutando la shell, imprime
   `fpu: exec error <errno>\n` y sale con `exit(1)`.
3. El padre consulta `wait4(pid, &status, WNOHANG, 0)` en bucle, cediendo la
   CPU con `sched_yield` (`rax = 24`) mientras el hijo siga vivo. Al
   cosecharlo imprime `fpu: status=<code>\n` con `code = (status >> 8) & 0xff`.
4. `/bin/fpu` (`fpu.rs`) ejecuta esta secuencia usando solo SSE2 (sin AVX ni
   registros YMM):
   - `_start` naked carga ocho vectores de 16 bytes desde `.rodata` en
     XMM0..XMM7 con `movdqu`.
   - Ejecuta 1000 `sched_yield` (`rax = 24`) con el contador en `r8`. La ABI
     del kernel solo modifica `rax`, `rcx` y `r11` en cada syscall, así que
     `r8` debe sobrevivir; los XMM deben hacerlo gracias al FXSAVE/FXRSTOR por
     tarea.
   - Gira 300.000.000 iteraciones (`dec r9` / `jnz`) sin ninguna syscall. Solo
     la interrupción del timer puede desalojar la tarea, y el cambio de
     contexto debe guardar y restaurar los XMM.
   - Guarda XMM0..XMM7 en el buffer `OUT` de `.bss` con `movdqu`, llama a
     `verify_main` y ejecuta `ud2`.
   - `verify_main` compara `OUT` con los vectores de `.rodata`: si coinciden
     escribe `fpu ok\n` y sale con 0; si no, escribe `fpu mismatch\n` y sale
     con 1. El panic handler sale con 1.

Marcadores contractuales:

- `fpu ok`: el hijo verificó que los ocho registros XMM conservaron sus
  patrones a través de las 1000 syscalls y del spin preemptable.
- `fpu: status=0`: el padre cosechó al hijo con `wait4` y el estado de salida
  es 0.

Si el kernel no habilita SSE (`CR4.OSFXSR`) o no guarda/restaura el estado
FPU/SSE por tarea, el hijo puede fallar con `fpu mismatch` (estado 1) o
provocar un `#UD` en el primer `movdqu`; en ambos casos no aparece `fpu ok` y
el padre reporta un estado distinto de 0. El fixture no usa `fxsave` desde
usuario: se apoya en que el kernel lo haga en cada entrada/salida y en cada
cambio de contexto.

Salida esperada (el orden de `fpu ok` y `fpu: status=0` puede variar):

```text
kernel> fpu
fpu ok
fpu: status=0
kernel>
```

### `sig`: fixture de señales POSIX

`sig` valida el camino mínimo de señales sin libc: `rt_sigaction`, entrega de
`SIGUSR1`, `rt_sigreturn` desde el restorer y `SIG_IGN` para `SIGTERM`. El
builtin encadena `fork` + `execve` igual que `spin` y `fpu`:

1. Construye en su frame la ruta `/bin/sig\0`, el argv `["sig", NULL]` y llama
   a `fork` (`rax = 57`).
2. En el hijo, `execve` (`rax = 59`) recibe `rdi` = ruta, `rsi` = argv y
   `rdx` = NULL. Si falla, el hijo sigue ejecutando la shell, imprime
   `sig: exec error <errno>\n` y sale con `exit(1)`.
3. El padre consulta `wait4(pid, &status, WNOHANG, 0)` en bucle, cediendo la
   CPU con `sched_yield` (`rax = 24`) mientras el hijo siga vivo. Al
   cosecharlo imprime `sig: status=<code>\n` con
   `code = (status >> 8) & 0xff` (válido para salidas normales). Si el hijo
   muere por señal, ese decodificado simplificado también puede dar 0; por eso
   el contrato real son los marcadores del hijo y la ausencia de
   `sig ignore ok` delata la muerte por `SIGTERM`.
4. `/bin/sig` (`sig.rs`) hace:
   - Instala `handler` para `SIGUSR1` (10) con
     `rt_sigaction(13, SIGUSR1, &act, NULL, 8)`. El `struct sigaction` del
     kernel son cuatro `u64` (32 bytes): `handler`, `flags = 0`, `restorer` y
     `mask = 0`; `sigsetsize` es 8.
   - `kill(62, getpid(), SIGUSR1)`. El kernel entrega la señal al volver de la
     syscall: ejecuta `handler`, que guarda el número en el atómico `HANDLED`,
     y el `ret` del handler cae en el stub naked `restorer`
     (`mov eax, 15; syscall; ud2`). Ese stub ejecuta `rt_sigreturn` (15) con
     `rsp` apuntando al frame guardado y reanuda el contexto interrumpido.
   - Comprueba `HANDLED == 10`; si no, imprime `sig handler fail\n` y falla.
   - Instala `SIG_IGN` (`handler = 1`, `restorer = 0`, `mask = 0`) para
     `SIGTERM` (15) y ejecuta `kill(62, getpid(), SIGTERM)`. Si el kernel
     respeta `SIG_IGN`, el proceso sigue vivo e imprime `sig ignore ok\n`.
   - En éxito escribe `sig handler ok\n` y `sig ignore ok\n` y sale con
     `exit(0)`. Cualquier fallo de syscall imprime `sig: fail\n` y sale con 1;
     si el kernel mata al proceso con `SIGTERM`, no aparece `sig ignore ok` y
     el padre reporta un estado distinto de 0.

Marcadores contractuales:

- `sig handler ok`: el handler de `SIGUSR1` se ejecutó, guardó 10 en
  `HANDLED` y el restorer completó `rt_sigreturn` sin perder el flujo.
- `sig ignore ok`: el proceso sobrevivió a `kill(self, SIGTERM)` con
  `SIG_IGN` instalado.
- `sig: status=0`: el padre cosechó al hijo con `wait4` y el estado de salida
  es 0.

Salida esperada (el orden de las líneas del hijo y del padre puede variar):

```text
kernel> sig
sig handler ok
sig ignore ok
sig: status=0
kernel>
```

El fixture no usa libc, allocador ni crates; el handler es una función
`extern "C"` normal y el restorer es naked. `SIGKILL` no se prueba porque no
se puede capturar ni ignorar; `Ctrl-C` sobre la consola se valida de forma
interactiva, no desde este programa.

### `highmem`: región alta de usuario, mmap y SIGSEGV

`highmem` valida la región alta de F2 descrita en el documento externo de
kernel-meta `docs/22-f2-dinamico-mmap-ldso.md` §2. El builtin
encadena `fork` + `execve` igual que `poll`:

1. Construye `/bin/highmem\0` y argv `["highmem", NULL]`, hace `fork` (57) y,
   en el hijo, `execve(59, "/bin/highmem", argv, NULL)`. Si falla, el hijo
   sigue ejecutando la shell, imprime `highmem: exec error <errno>\n` y sale
   con 1.
2. El padre consulta `wait4(pid, &status, WNOHANG, 0)` en bucle y cede la CPU
   con `sched_yield` (24) mientras el hijo siga vivo. Al cosecharlo imprime
   `highmem: status=<code>\n` con `code = (status >> 8) & 0xff`; si el hijo
   murió por señal añade ` raw=<status>` a la misma línea para que el smoke
   distinga ese caso de una salida normal.
3. `/bin/highmem` (`highmem.rs`) usa syscalls crudas y `core::hint::black_box`
   para que el compilador no elimine los accesos. En orden:
   - `mmap(NULL, 64 KiB, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1,
     0)` debe devolver una dirección en
     `[USER_HIGH_BASE, USER_HIGH_BASE+4 GiB)` (`0x0000_0010_0000_0000`).
     Escribe un patrón de 64 bits al inicio de cada página y lo relee.
   - `mmap(..., PROT_READ|PROT_WRITE|PROT_EXEC, MAP_PRIVATE|MAP_ANONYMOUS,
     ...)` debe tener éxito (W+X anónimo privado compatible Linux); otro mapeo
     anónimo privado RW recorre `mprotect` RW -> RWX -> RX -> RW sin error.
   - `mprotect` de la primera página a `PROT_READ`; un hijo que escribe en
     ella debe morir con `SIGSEGV` (`(status & 0x7f) == 11`) y nunca imprimir
     el marcador de éxito.
   - `munmap` de los 64 KiB; un hijo que lee la primera dirección debe morir
     con `SIGSEGV`.
   - `write(1, USER_HIGH_BASE+0x0200_0000, 1)` sobre una dirección alta sin
     mapear debe devolver `-EFAULT` (-14); la dirección no se toca desde modo
     usuario.
   - `mmap(USER_HIGH_BASE+0x0100_0000, 4096, PROT_READ|PROT_WRITE,
     MAP_PRIVATE|MAP_ANONYMOUS|MAP_FIXED, -1, 0)` debe devolver exactamente
     esa dirección; escribe, relee y `munmap` de una página.
   - Imprime `highmem: ok\n` y sale con 0. Cualquier resultado inesperado
     (incluido un `fork` o `wait4` con error) imprime `highmem: fail\n` y sale
     con 1.

Marcadores contractuales: `highmem: ok` y `highmem: status=0`. El smoke
`../../qemu/high-smoke.py` los exige y además espera el prompt `kernel> `
siguiente. Este fixture necesita el kernel con la región alta; contra un
kernel sin ella imprime `highmem: fail` y el smoke falla, así que no debe
usarse como gate hasta que la integración de F2 aterrice.

### `filemap`: mmap file-backed sobre tmpfs y CpioFs

`filemap` valida el `mmap` file-backed del Bloque 2 de F2 descrito en el
documento externo de kernel-meta `docs/22-f2-dinamico-mmap-ldso.md` §3.3/§4.5.
El builtin encadena `fork` + `execve` igual que
`highmem`:

1. Construye `/bin/filemap\0` y argv `["filemap", NULL]`, hace `fork` (57) y,
   en el hijo, `execve(59, "/bin/filemap", argv, NULL)`. Si falla, el hijo
   sigue ejecutando la shell, imprime `filemap: exec error <errno>\n` y sale
   con 1.
2. El padre consulta `wait4(pid, &status, WNOHANG, 0)` en bucle y cede la CPU
   con `sched_yield` (24) mientras el hijo siga vivo. Al cosecharlo imprime
   `filemap: status=<code>\n` con `code = (status >> 8) & 0xff`; si el hijo
   murió por señal añade ` raw=<status>` a la misma línea.
3. `/bin/filemap` (`filemap.rs`) usa syscalls crudas y
   `core::hint::black_box` para que el compilador no elimine los accesos. En
   orden:
   - `openat(AT_FDCWD, "/hello.txt", O_RDWR)` y
     `mmap(NULL, 4096, PROT_READ, MAP_PRIVATE, fd, 0)` deben exponer el
     contenido del tmpfs; comprueba el prefijo `hello from tmpfs\n` y
     desmapea con `munmap`.
   - `mmap(..., MAP_PRIVATE, fd, 1)` con `offset` no alineado a 4 KiB debe
     devolver `-EINVAL` (-22).
   - `mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)` sobre tmpfs
     (`shared_writable`) debe devolver una dirección válida y alineada y ver
     el contenido original. Un segundo `mmap` `MAP_SHARED` de solo lectura
     comparte la misma página: tras escribir `shared-write` por el primer
     mapping, el segundo lo lee sin desmapear.
   - `msync` con `MS_SYNC` escribe de vuelta al inodo mientras el mapping
     sigue vivo y `pread64` ve el patrón; `MS_ASYNC` y
     `MS_ASYNC|MS_INVALIDATE` devuelven 0; `0` y `MS_SYNC|MS_ASYNC` devuelven
     `-EINVAL`.
   - `mprotect` RO->RW sobre el segundo mapping `MAP_SHARED` de tmpfs devuelve
     0 y conserva pin y compartición: una escritura `mprotect-rw` se ve en el
     primer mapping y, tras `msync(MS_SYNC)`, en el inodo. Después restaura
     `hello from tmpfs\n` por el mapping compartido, hace `msync`, lo
     comprueba por el primer mapping y por `pread64`, desmapea ambos mappings
     y escribe `filemap: shared rw ok\n`.
   - `openat("/usr/bin/hello-dyn")`: si devuelve `-ENOENT` (-2) imprime
     `filemap: cpio skip\n` y continúa; cualquier otro error falla. Si abre,
     `mmap(..., PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0)` debe devolver
     `-EINVAL` porque el `CpioFs` no es `shared_writable`; un `MAP_SHARED` de
     solo lectura seguido de `mprotect(PROT_WRITE)` también devuelve `-EINVAL`.
     Con `PageCacheRefs:` de `/proc/meminfo`, un `MAP_PRIVATE`
     `PROT_READ|PROT_EXEC` debe exponer el magic ELF (`\x7fELF`), añadir un
     pin, compartirlo al hacer `fork` y liberarlo con `munmap`; imprime
     `filemap: share ok\n` y `filemap: cpio ok\n`.
   - Imprime `filemap: ok\n` y sale con 0. Cualquier resultado distinto del
     esperado imprime `filemap: fail\n` y sale con 1.

Marcadores contractuales: `filemap: shared rw ok`, `filemap: ok` y
`filemap: status=0`; además, si el kernel ya monta el initramfs como `CpioFs`
en `/usr`, aparecen `filemap: share ok` y `filemap: cpio ok`.
`filemap: cpio skip` es válido y el smoke `../../qemu/filemap-smoke.py` lo
registra sin fallar,
para que el fixture pueda usarse antes de que aterrice el montaje del
Bloque 2. El smoke exige también el prompt `kernel> ` siguiente.

### `dyn`: hello-dyn dinámico con ld.so

`dyn` es el builtin del test e2e del Bloque 3. No hay binario propio: la shell
hace `fork` y el hijo ejecuta `execve(59, "/usr/bin/hello-dyn", argv, NULL)`
con `argv = ["hello-dyn", NULL]`. El fichero viene de `cache/rootfs` y
`build.sh` lo empaqueta como `usr/bin/hello-dyn`; es un `ET_DYN` dinámico con
`PT_INTERP = /lib64/ld-linux-x86-64.so.2`, imprime `hello dynamic\n` y sale con
0 cuando el kernel mapea el intérprete, construye el auxv completo y entra en
`ld.so`. El padre espera con `wait4(WNOHANG)` + `sched_yield` e imprime
`dyn: status=<code>\n`; si el hijo muere por señal añade ` raw=<status>`. Si el
`execve` falla, el hijo imprime `dyn: exec error <errno>\n` y sale con 1.
Marcadores contractuales: `hello dynamic` y `dyn: status=0`. El smoke
`../../qemu/dyn-smoke.py` los exige, espera el prompt siguiente y falla con un
mensaje claro si la imagen no contiene `/usr/bin/hello-dyn`, el intérprete o
`libc.so.6`, o si el loader devuelve `ENOEXEC`/`ENOENT`. Requiere el loader del
Bloque 3 integrado; contra un kernel sin él, el paso se omite con `DYN=0`.

### `bash`: bash y coreutils dinámicos

`bash` es el builtin del test e2e del Bloque 4. No hay binario propio: la shell
hace `fork` y el hijo ejecuta `execve(59, "/usr/bin/bash", argv, NULL)` con
`argv = ["bash", "-c", "echo bash-ok; echo pipe-ok | cat; ls /usr | head -n
1", NULL]`. La línea de comandos es una cadena estática NUL-terminada porque el
parser de la shell no admite comillas; el array local `[u64; 4]` solo guarda
sus punteros y el NULL final. El padre espera con `wait4(WNOHANG)` +
`sched_yield` e imprime `bash: status=<code>\n`; si el hijo muere por señal
añade ` raw=<status>`. Si el `execve` falla, el hijo imprime
`bash: exec error <errno>\n` y sale con 1.

Bash viene de `cache/rootfs` y `build.sh` lo empaqueta como `usr/bin/bash`
junto con `libreadline.so.8`, `libncursesw.so.6`, `libcap.so.2`,
`libpcre2-8.so.0` y los coreutils `ls`, `cat`, `grep`, `sort`, `wc`, `head`,
`env`, `id`, `uname`, `echo`, `true`, `false` y `sleep`. Es un binario
dinámico de Arch con `PT_INTERP = /lib64/ld-linux-x86-64.so.2`; el comando
ejercita el intérprete, `libc`, readline/ncurses, `pipe`/`fork`/`execve`/
`wait4` dentro de bash y las bibliotecas de `ls` (`libcap`) y `cat`. Marcadores
contractuales: `bash-ok`, `pipe-ok` y `bash: status=0`. El smoke
`../../qemu/bash-smoke.py` los exige, espera el prompt siguiente y falla con un
mensaje claro si la imagen no contiene bash, readline, ncurses, libc, el
intérprete o los coreutils del comando, o si el loader devuelve
`ENOEXEC`/`ENOENT`. Requiere el Bloque 4 integrado; contra un kernel sin él, el
paso se omite con `BASH=0`.

