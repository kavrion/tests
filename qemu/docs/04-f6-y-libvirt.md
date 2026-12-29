# qemu — F6 rootfs Arch y aceptación libvirt real

[← Índice](../README.md) · [Anterior: uso y variables](03-uso-y-variables.md)

## F6 rootfs Arch

`f6-rootfs-smoke.py` monta `cache/f6/arch-rootfs.img` y prueba `chroot` + exec
de binarios dinámicos (`systemctl --version`, bash). `F6_SYSTEMD=1` arranca
`/usr/lib/systemd/systemd` como PID1 con el laboratorio de `cache/f6/`
(`container=docker`, cgroup2 pre-montado; el shim legado está desactivado por
defecto con `F6_SYSTEMD_SHIM=0`); el marcador por defecto es
`Startup finished in`. `F6_STRESS=1` ejecuta el estrés de librerías.

`F6_SYSTEMD_NOCONTAINER=1` mantiene los mismos pre-montajes y quita
`container=docker`, de modo que systemd corre como init de host (implica
`F6_SYSTEMD=1`). `F6_SYSTEMD_TERM` (por defecto `dumb`), `F6_SYSTEMD_SHIM`
(por defecto `0`; `1` activa el shim legado de sysconf) y `F6_SYSTEMD_XTGETTCAP`
(`auto`, `0` o `1`) ajustan el entorno. En los modos RAW/NOCONTAINER el smoke
responde por la entrada serie las consultas de terminal de systemd (XTGETTCAP
del nombre y CSI 18 del tamaño); sin la respuesta de tamaño, systemd se queda
en `terminal_fix_size()` porque el `ppoll` de espera no expira.

El modo sin contenedor llega a `Multi-User System` con `Detected virtualization
kvm` y el login serie (`serial-getty@ttyS0`, autologin root) da shell
interactiva en `/dev/ttyS0` (verificado con sonda 2026-12-14: `id -u=0` y
`F6-LOGIN-OK`); `dev-ttyS0.device`, udev, `prctl(PR_CAP_AMBIENT)`, `clone3` y la
API nueva de montaje están implementados y se validan con
`F6_SYSTEMD_SHIM=0`. `devtmpfs` implementa `set_owner`/`set_mode`;
`PR_GET_DUMPABLE`, `getpriority`/`setpriority`, `alarm`/`setitimer`, `vhangup`
y `keyctl` básico/no-op están implementados; solo queda opcional la
verificación de `NETLINK_AUDIT` y un smoke permanente de login.

## Aceptación libvirt real

`libvirt-live-smoke.py` es el smoke de aceptación de la ISO online en libvirt
real (no usa QEMU directo). Requiere `virsh` con acceso a `qemu:///system`,
OVMF 4m (`/usr/share/edk2/x64/OVMF_CODE.4m.fd` + `OVMF_VARS.4m.fd`),
`qemu-system-x86_64`, `qemu-img`, `mkfs.fat`/`mkfs.vfat`, `mcopy` y `script`
(util-linux), además de red libvirt `default`.

```bash
python3 repos/tests/qemu/libvirt-live-smoke.py \
  --iso out/kavrion-live-final69/kavrion-2026.12.20-x86_64.iso \
  --phase all --keep --workdir /tmp/kav-all --timeout-install 1500
```

Fases: `live` (arranque UEFI con Kavrion, ISO9660/SquashFS/loop/overlay,
marcadores de branding, `/proc/version`, nodos `/dev` y captura de pantalla),
`auto` (autoinstalación `core` por `cidata`, con `X_AUR_TOOLS=0`, hasta
`KAVRION_INSTALL_DONE` y comprobaciones de validación post-instalación) e
`installed` (arranque del disco solo, login `x`/`kavrion`, `/proc/version`
Kavrion y `os-release` X). `--phase auto` incluye `installed` al terminar y
`--phase all` encadena las tres. Crea dominios temporales con UUID propio, q35,
OVMF 4m + NVRAM privada, virtio-blk, virtio-gpu, virtio-rng, xHCI, CD SATA,
PS/2 y red virtio; no toca dominios ni UUID del usuario. Los artefactos quedan
en `--workdir` si se pasa `--keep` (o siempre en caso de fallo):
`*-serial.log`, `disk.qcow2`, XML de los dominios, `live-screen.ppm` y
`x-install.json`/`x-install.env`.

**Última validación registrada (2026-12-25):** ISO
`out/kavrion-live-final69/kavrion-2026.12.20-x86_64.iso` (871.362.560 bytes,
SHA-256
`bb7c9166efcc76690623df12dda4ddad0a54dc50f8584d3664b7c623cb87e038`,
systemd 263-1), reproducible bit a bit con `out/kavrion-live-final70/`.
`--phase all` pasó `live`, `auto` (`core`, `X_AUR_TOOLS=0`) e `installed`;
evidencia en `.local/tmp/final69-all/`. `ps2-tui-smoke.py` recorre el
configurador completo con teclado PS/2/VGA hasta la confirmación de dualboot,
y `smp-park-smoke.py` valida 12 y 16 vCPU (`ap parked/online=11/11` y `15/15`). El `screendump` final del TUI y la captura live de libvirt son monocromos (sin bandas de color).

Validación histórica (2026-12-23): ISO final
`out/kavrion-live-final65/kavrion-2026.12.20-x86_64.iso` (870.498.304 bytes,
SHA-256
`616997ff3358909a37fbee90251b6f1ecc8ce667f5e96a9510e171d2924cb665`,
`SOURCE_DATE_EPOCH=1797724800`), reproducible bit a bit con el segundo build
`out/kavrion-live-final66/` (mismo SHA-256). `--phase all` pasó `live`, `auto`
(`core`, `X_AUR_TOOLS=0`) e `installed` en 13 min 25 s en la VM de 14 GiB/4
vCPU; la autoinstalación core quedó en ~12 min 20 s (frente a ~23-24 min antes) tras
amortiguar la extracción regular de `xpm` con `BufWriter` de 1 MiB, fijar
`parallel_downloads = 32` en el instalador y usar bins por tamaño en el heap del
kernel (`free-list-alloc`). El harness drena la salida serie del invitado tras
`shut off` antes de declarar ausente `KAVRION_INSTALL_DONE`, evitando falsos
negativos cuando `poweroff -f` cierra el chardev con bytes en vuelo.
Marcadores observados: `X (Kavrion): medium /dev/sr0`, `ISO9660 mounted`, `loop
attached /dev/loop0`, `SquashFS mounted`, `overlay ready`,
`Startup finished in 3.628s`, `kavrion-init: root mounted /dev/vda2
init=/usr/lib/systemd/systemd`, `KAVRION_INSTALL_DONE`, `post-install
validation passed`, login `x`/`kavrion`, `/proc/version`
`Kavrion version 0.1.0-kavrion (Kavrion) #1 Kavrion 0.1.0` y `os-release`
`NAME="X"`/`PRETTY_NAME="X"`/`ID=x`/`ID_LIKE=arch`; sin `Linux version`,
`target is busy` ni `warning: target filesystems busy`. Evidencia: logs
locales de validación (no versionados) con `live-serial.log`,
`autoinstall-serial.log`, `installed-serial.log` y `live-screen.ppm`. El E2E
interactivo full/Hyprland con `final65` instaló 623 paquetes oficiales, 6 bases
AUR y `xfetch`/`xtop`; el wrapper de 3 h agotó el tiempo en el último paso de
`x setup --user`, la finalización se completó manualmente y el disco instalado
arranca con KBI/systemd-boot y SDDM activo. El login gráfico Hyprland con
contraseña y con autologin funciona (Hyprland 0.57.2 + Quickshell; `hyprctl
version` responde). La limitación previa de `dbus-broker` de usuario quedó
resuelta en el kernel (`SCM_RIGHTS` compartido, `FIONREAD` de inotify,
notificación en `listen` y registro actualizado en `rename` de sockets Unix).
No se re-ejecutaron smokes QEMU/libvirt/E2E, builds de ISO ni `mkxiso` tras
la oleada del 2026-12-29; la validación vigente de host está en
[`../../README.md`](../../README.md). Quedan pendientes el release firmado de
producción y la validación en hardware físico UEFI/Secure Boot/TPM.
