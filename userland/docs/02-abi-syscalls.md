# userland — ABI de syscalls

[← Índice](../README.md) · [Anterior: contenido y build](01-contenido-y-build.md) · [Siguiente: shell y fixtures →](03-shell-y-fixtures.md)

Los fuentes de los fixtures (`shell.rs`, `hello.rs`, `net.rs`, etc.) viven en `linux/`; el build Linux explícito se ejecuta con `KAVRION_ABI=linux bash repos/tests/userland/build.sh` (o `KAVRION_BUILD_LINUX_FIXTURES=1`), porque `build.sh` por defecto sale con rc=2.

## ABI de syscalls

El fixture usa dos entradas distintas, a propósito.

### `linux/shell.rs` (init): `syscall` nativo x86_64

Usa la instrucción `syscall` con la ABI Linux x86_64:

- Número de syscall en `rax`.
- Argumentos en `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`.
- Retorno en `rax`; un valor negativo es `-errno` en complemento a dos.
- `syscall` guarda la dirección de retorno en `rcx` y `rflags` en `r11`; el
  kernel retorna con `iretq` desde el `InterruptFrame` canónico, así que ambos
  registros quedan clobbered.

| `rax` | Syscall | Argumentos | Retorno |
|---|---|---|---|
| `0` | `read` | `rdi` = fd, `rsi` = buf, `rdx` = len | bytes leídos, o `-errno` |
| `1` | `write` | `rdi` = fd, `rsi` = buf, `rdx` = len | bytes escritos, o `-errno` |
| `3` | `close` | `rdi` = fd | 0, o `-errno` |
| `7` | `poll` | `rdi` = fds, `rsi` = nfds, `rdx` = timeout ms | nº de fds listos, 0 si expira, o `-errno` |
| `9` | `mmap` | `rdi` = addr, `rsi` = len, `rdx` = prot, `r10` = flags, `r8` = fd, `r9` = offset | dirección mapeada, o `-errno` |
| `10` | `mprotect` | `rdi` = addr, `rsi` = len, `rdx` = prot | 0, o `-errno` |
| `11` | `munmap` | `rdi` = addr, `rsi` = len | 0, o `-errno` |
| `13` | `rt_sigaction` | `rdi` = sig, `rsi` = act, `rdx` = oldact, `r10` = sigsetsize (8) | 0, o `-errno` |
| `15` | `rt_sigreturn` | sin argumentos; lo emite el restorer con `rsp` sobre el frame guardado | restaura el contexto, o `-errno` |
| `16` | `ioctl` | `rdi` = fd, `rsi` = request, `rdx` = arg | 0/valor, o `-errno` |
| `24` | `sched_yield` | sin argumentos | 0, o `-errno` |
| `33` | `dup2` | `rdi` = oldfd, `rsi` = newfd | newfd, o `-errno` |
| `39` | `getpid` | sin argumentos | pid, o `-errno` |
| `57` | `fork` | sin argumentos | 0 en el hijo, pid del hijo en el padre, o `-errno` |
| `59` | `execve` | `rdi` = ruta NUL, `rsi` = argv (NUL final), `rdx` = envp (puede ser NULL) | solo retorna `-errno` si falla |
| `60` | `exit` | `rdi` = status | no retorna |
| `61` | `wait4` | `rdi` = pid, `rsi` = puntero a status, `rdx` = options, `r10` = rusage | 0 si sigue vivo con `WNOHANG`, pid si terminó, o `-errno` |
| `62` | `kill` | `rdi` = pid, `rsi` = sig | 0, o `-errno` |
| `109` | `setpgid` | `rdi` = pid, `rsi` = pgid | 0, o `-errno` |
| `112` | `setsid` | sin argumentos | sid, o `-errno` |
| `217` | `getdents64` | `rdi` = fd, `rsi` = buf, `rdx` = len | bytes leídos, o `-errno` |
| `257` | `openat` | `rdi` = dirfd, `rsi` = ruta NUL, `rdx` = flags | fd, o `-errno` |

`/bin/net`, `/bin/tcp` y `/bin/tcp-server` usan la ABI `syscall` con sus propios wrappers:
`socket` (41), `bind` (49), `getsockname` (51), `sendto` (44), `recvfrom` (45),
`connect` (42), `listen` (50), `accept` (43), `read` (0), `write` (1),
`close` (3) y `sched_yield` (24). El
dominio es `AF_INET` (`2`), el tipo `SOCK_DGRAM` (`2`) o `SOCK_STREAM` (`1`) y
el protocolo `0`; `sockaddr_in` ocupa 16 bytes con `sin_family` en orden de host
y `sin_port`/`sin_addr` en orden de red. `recvfrom`/`read` bloquean y `connect`
puede devolver `EAGAIN`; el kernel soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/
`MSG_DONTWAIT`, `sendmsg`/`sendmmsg`/`recvmsg`, `listen`/`accept`/`accept4` con
`Pending::NetAccept` e ICMP `SOCK_DGRAM`/`SOCK_RAW` con `ping_group_range`,
además de TCP fiable (retransmisión SYN/datos/FIN, backoff RTO, timers en
`poll`, reensamblado OOO, ventana del peer con scaling, congestión mínima,
keepalive y TIME_WAIT 60 s; sin SACK, SYN cookies ni PMTU). Los smokes de red
son herméticos (sin Internet ni DNS externo).

La shell usa las llamadas de proceso, consola y archivos; `/bin/sig` añade
`rt_sigaction` (13), `rt_sigreturn` (15) y `kill` (62) con la misma ABI,
`/bin/highmem` añade `mmap` (9), `mprotect` (10) y `munmap` (11), y
`/bin/filemap` usa `openat` (257), `close` (3), `mmap` (9) con `fd` y
`offset`, `mprotect` (10), `munmap` (11), `pread64` (17), `msync` (26) y
`write` (1). `/bin/job` usa `setpgid` (109), `kill`
(62) con pid negativo de grupo y `wait4` (61) con `WUNTRACED`/`WCONTINUED`.
`/bin/pty` usa además `ioctl` (16) con `TIOCSPTLCK` (`0x4004_5431`),
`TIOCGPTN` (`0x8004_5430`) y `TIOCSCTTY` (`0x540e`), `setsid` (112), `dup2`
(33), `poll` (7), `kill` (62) y `wait4` (61); `/dev/ptmx` y `/dev/pts/<N>` se
abren con `openat`. `/bin/ptyjob` añade `TIOCSWINSZ` (`0x5414`) y usa el mismo
job control de `bash -i`. `/bin/fsat` usa `openat` (257), `mkdirat` (258),
`fchownat` (260), `newfstatat` (262), `unlinkat` (263), `renameat` (264),
`linkat` (265), `symlinkat` (266), `readlinkat` (267), `fchmodat` (268) y
`utimensat` (280), casi siempre con un `dirfd` real. `/bin/xattrflock` usa
`pipe` (22), `dup` (32), `fork` (57), `wait4` (61), `flock` (73),
`setxattr`/`getxattr`/`listxattr`/`removexattr` (188/191/194/197), sus
variantes por fd (190/193/196/199), `openat` (257), `mkdirat` (258) y
`unlinkat` (263). `/bin/mknod` usa `mknod` (133), `mknodat` (259), `openat`
(257), `mkdirat` (258), `newfstatat` (262) y `unlinkat` (263); abre la FIFO
con `O_RDONLY|O_NONBLOCK` y `O_WRONLY|O_NONBLOCK`.

Reglas:

- `write` recibe la longitud explícita: **no** se asume terminación en NUL.
- `openat` se llama con `AT_FDCWD` (`-100`) y flags `O_RDONLY` (`0`) o
  `O_RDONLY | O_DIRECTORY` (`0o200000`). La ruta se copia a un buffer de pila
  de 256 bytes con NUL final; si no cabe, el wrapper devuelve `-ENAMETOOLONG`
  (`-36`) sin entrar al kernel.
- `wait4` usa cuatro argumentos: `pid`, puntero al `int` de status, `options`
  (`WNOHANG = 1`) y `rusage` (`0`). El cuarto viaja en `r10`, por eso el shell
  tiene el wrapper `syscall4`; `syscall3` se mantiene para el resto.
- `wait4` escribe el wait status de Linux (un `int`) en el buffer del llamante;
  el shell usa un `i32` local alineado y lo decodifica con
  `(status >> 8) & 0xff`.
- `fork` no recibe argumentos. El hijo hereda una copia del espacio de
  direcciones del shell y continúa justo después del `syscall` con `rax = 0`;
  el padre recibe el pid del hijo.
- `execve` reemplaza la imagen del proceso y arranca en el `_start` del nuevo
  ELF con un stack inicial SysV nuevo (ver más abajo). Solo retorna `-errno`
  si falla; en ese caso el proceso sigue ejecutando la imagen anterior.
- `exit` no vuelve; el bucle de `spin_loop` posterior solo existe para
  satisfacer al compilador.

### `hello.rs`: `int 0x80` como fixture de compatibilidad

Se mantiene la convención clásica i386 con registros de 32 bits:

| `eax` | Syscall | Argumentos | Retorno |
|---|---|---|---|
| `1` | `write` | `ebx` = fd, `ecx` = buf, `edx` = len | bytes escritos, o `-errno` |
| `60` | `exit` | `ebx` = status | no retorna |

Reglas:

- Número de syscall en `eax`; resultado en `eax`.
- Un valor negativo en `eax` es `-errno` en complemento a dos de 32 bits.
- `write` recibe la longitud explícita: **no** se asume terminación en NUL
  (el mensaje la lleva por comodidad, pero `len = 20` es lo que cuenta).
- El handler debe preservar `ebx`, `ecx`, `edx`, `esi`, `edi` y `ebp` al
  retornar de la interrupción; solo `eax` es de salida. El compilador asume
  esa convención en los wrappers.
- Los argumentos son de 32 bits: los punteros deben caber en 32 bits. El
  fixture está en `0x400000`/`0x402000`, así que cumple.
- `exit` no vuelve; el `ud2` que sigue solo existe para satisfacer al
  compilador.

**Numeración:** ambos usan `1`/`60` (estilo Linux x86_64). Si el kernel elige
la numeración i386 clásica (`4` = write, `1` = exit) para `int 0x80`, basta
cambiar `SYS_WRITE` y `SYS_EXIT` en `hello.rs`; el resto del fixture no
depende de esos valores.

