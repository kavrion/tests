# 03.3 — red y particiones

[← Índice del catálogo](../../03-smokes.md) · [← Índice de almacenamiento y red](../03-almacenamiento-y-red.md) · [Anterior: overlay y metadatos](02-overlay-y-metadatos.md) · [Siguiente: 9p, xpm y persistencia →](04-9p-xpm-y-persistencia.md)

Guía de uso: [`docs/smokes-almacenamiento-y-red.md`](../../../smokes-almacenamiento-y-red.md) · Requisitos y comandos: [`qemu/README.md`](../../../../qemu/README.md).

## 18. Red (`net-smoke.py` y `tcp-smoke.py`)

**Qué valida.** La superficie de red de F3.2 sobre virtio-net legacy y la red
user-mode de QEMU. Ambos smokes arrancan la ESP con `-netdev user,id=net0` y
`-device virtio-net-pci,netdev=net0,disable-legacy=off,disable-modern=on`,
esperan `kernel> ` y usan los builtins `net` y `tcp` de la shell, que hacen
`fork` + `execve` de `/bin/net` y `/bin/tcp`.

- `net-smoke.py` levanta un servidor UDP de eco en `0.0.0.0:45678`, envía `net`
  y exige `net: ok`, `net: status=0` y el prompt siguiente. El fixture
  `userland/linux/net.rs` crea un socket UDP, hace `bind(0.0.0.0:0)`, valida el puerto
  efímero y la familia con `getsockname`, envía `ping` a `10.0.2.2:45678` con
  `sendto` y bloquea en `recvfrom` hasta recibir `pong`; comprueba que el origen
  es `10.0.2.2:45678`. El smoke exige además que el servidor haya recibido al
  menos un datagrama.
- `tcp-smoke.py` levanta un servidor TCP de eco en `0.0.0.0:45679`, envía `tcp`
  y exige `tcp: ok`, `tcp: status=0` y el prompt siguiente. El fixture
  `userland/linux/tcp.rs` crea un socket TCP, conecta a `10.0.2.2:45679` con un bucle
  acotado que reintenta `EAGAIN` y cede con `sched_yield`, escribe `ping` con
  `write` (reintentando `EAGAIN`), lee `pong` con `read` bloqueante y cierra. El
  smoke exige que el servidor haya recibido el `ping`.

**Requisitos.** `python3`, QEMU/OVMF, una ESP con la shell y los fixtures
`bin/net`/`bin/tcp` (los empaqueta siempre `build.sh`), virtio-net legacy y el
puerto libre correspondiente. No necesitan busybox ni `cache/rootfs`. Si el
puerto está ocupado, el smoke falla antes de arrancar QEMU con un mensaje claro.

**Driver y variables.** Reutilizan `QemuSession`/`AnsiFilter` con `importlib`,
usan solo la biblioteca estándar y aceptan `OVMF_CODE`, `OVMF_VARS`, `QEMU`,
`TIMEOUT` (90 s por defecto en el script; la matriz le pasa su `TIMEOUT`, 60 s
por defecto), `ACCEL` y `SERIAL_LOG` (opcional). En fallo imprimen las últimas
40 líneas de la consola, terminan QEMU, cierran el servidor y borran el tmpfile
de variables OVMF; el éxito se anuncia como `net-smoke: OK` o `tcp-smoke: OK`.
Se ejecutan en la matriz con `NET=1` y `TCP=1` (por defecto), después de
`mknod` y antes de `job`.

**Limitaciones y deuda.** La red user-mode es local y los smokes son
herméticos: usan `10.0.2.15/24`, puerta de enlace `10.0.2.2` y DNS
`10.0.2.3`, sin Internet ni DNS externo (el DNS externo no es verificable en el
host). El kernel soporta `O_NONBLOCK`/`SOCK_NONBLOCK`/`MSG_DONTWAIT`,
`sendmsg`/`sendmmsg`/`recvmsg`, ICMP `SOCK_DGRAM`/`SOCK_RAW` con
`ping_group_range`, DHCP con renovación/rebinding T1/T2, `listen`/`accept`/
`accept4` con `Pending::NetAccept` y TCP fiable con retransmisión SYN/datos/FIN,
backoff RTO, timers en `poll`, reensamblado OOO, ventana del peer con scaling,
congestión mínima, keepalive y TIME_WAIT 60 s (sin SACK, SYN cookies ni PMTU).
Los smokes cubren UDP, TCP cliente y servidor pasivo y requieren los puertos
libres en el host; quedan fuera IPv6, offloads/VLAN/jumbo/varias colas, NICs
más allá de virtio/e1000e/r8169 y cobertura incompleta de errores ICMP.

## 18bis. e1000e (`e1000e-smoke.py`)

**Qué valida.** El fallback Intel 82574L (F5) sin virtio-net. Arranca la ESP con
`-netdev user,id=n0 -device e1000e,netdev=n0` y exige
`kernel: virtio-net none`, `kernel: e1000e mac=<mac> link=up`,
`kernel: net device=e1000e`, el lease `kernel: dhcp lease ip=10.0.2.15 ...`,
`cat /etc/resolv.conf` con `nameserver <dns>` y el UDP echo del builtin `net`
(`net: ok`/`net: status=0`, servidor en `0.0.0.0:45678`). Rechaza
`kernel: e1000e none/error`, un link distinto de `up` o cualquier MAC virtio.

**Requisitos.** `python3`, QEMU/OVMF, una ESP con `bin/net` y el dispositivo
`e1000e` de QEMU (incluido en la build estándar), la red user-mode y el puerto
UDP 45678 libre. No necesita busybox ni `cache/rootfs`.

**Driver y variables.** Reutiliza `QemuSession`/`AnsiFilter` con `importlib` y
solo la biblioteca estándar. Acepta `OVMF_CODE`, `OVMF_VARS`, `QEMU`, `TIMEOUT`
(90 s por defecto), `ACCEL`, `SERIAL_LOG` y `DHCP_EXPECT_IP` (por defecto
`10.0.2.15`). En éxito imprime `e1000e-smoke: OK`. La matriz lo activa con
`E1000E=1` (por defecto 0 para no alargar la matriz).

**Contrato del adaptador.** `repos/services/src/e1000e.rs` (con el soporte de dispositivo/DMA/registros/anillos en `repos/drivers/src/e1000e/`) enumera
`8086:10d3/10f6/150c`, activa `COMMAND.MEMORY|BUS_MASTER`, mapea BAR0 (128 KiB
en QEMU) con `ActivePageTablesMapper`/`MmioRegion`, reserva un `DmaBuffer` de 17
frames y publica `E1000eNet` (`eth0`) sobre `NetStack<Nic>`. Usa MSI-X (vector
0x50) con IRQ e IOMMU/IR; sin VLAN, checksum offload, EEPROM/PHY avanzado,
jumbo ni varias colas; el DMA no se libera y virtio-net sigue teniendo
prioridad si
ambos existen. La integración corrigió `STATUS.LU` (bit 1, no bit 2) y la base
`TDBAL0/TDBAH0` (`dma.phys + 0x100`).

## 25. Partition (`partition-smoke.py`)

**Qué valida.** La tabla MBR/GPT, el montaje de la primera partición y los
nodos de bloque de F3.3-a. Crea dos imágenes temporales de 32 MiB: una MBR con
`sfdisk --quiet --label dos` y el script `start=2048,size=32768,type=83`, y
otra GPT con `sgdisk -o -n 1:2048:32767 -t 1:8300`. Ambas se formatean en el
mismo fichero con
`mkfs.ext4 -q -F -b 4096 -E offset=1048576 -d <root> <img> <bloques>` (sin
loop ni root; 4096 bloques en MBR y 3840 en GPT) a partir de un árbol con
`hello.txt` (`hello from partition\n`) y `subdir/`. Antes de arrancar valida la
tabla (firma `0x55AA` o `EFI PART`, tipo Linux y geometría) y el magic ext4 en
el offset de la partición.

Arranca QEMU/OVMF con `-drive if=none,id=disk,file=<img>,format=raw` y
`-device virtio-blk-pci,disable-modern=on,drive=disk`, espera `kernel> `, envía
`ls /mnt` (exige `hello.txt` y `subdir`), `cat /mnt/hello.txt` (exige
`hello from partition`) y el prompt siguiente. Si el initramfs contiene
`/bin/busybox`, conduce además la interfaz de bloque con `bb`:

- `bb stat -c %F /dev/vda1` exige `block special file`.
- `bb stat -c %t:%T /dev/vda1` solo exige `bb: status=0`; `0:0` es válido.
- `bb mkdir -p /mnt2`, `bb mount -n -t ext4 /dev/vda1 /mnt2`,
  `bb cat /mnt2/hello.txt` (exige `hello from partition`) y
  `bb umount -n /mnt2`; cada comando exige `bb: status=0`.

Sin busybox, esos checks se omiten con un aviso y los de `/mnt` siguen
corriendo. Anuncia `partition-smoke: MBR OK`, `partition-smoke: GPT OK` y
`partition-smoke: OK`. Usa un `TIMEOUT` por arranque; si se define
`SERIAL_LOG`, escribe los dos flujos en orden. Limpia siempre imágenes, árbol y
variables OVMF. Si falta `sfdisk`, `sgdisk` o `mkfs.ext4`, imprime
`partition-smoke: skipped (...)` y sale con 0.

**Estado.** `kernel-fs::partition::read_partitions` está integrado y monta la
primera partición en `/mnt`; con busybox se validan además `/dev/vda1` como
block special file y el montaje por fuente (F3.3-a). Limitación: solo cubre una
partición primaria en MBR (sin extendidas/lógicas) y la primera entrada GPT, en
lectura; los nodos de bloque se limitan a `/dev/vda1`.

