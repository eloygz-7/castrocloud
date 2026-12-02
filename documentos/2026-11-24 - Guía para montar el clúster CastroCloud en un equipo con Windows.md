# Montar el clúster CastroCloud en un equipo con Windows

Guía para montar en tu equipo lo mismo que Eloy tiene funcionando: un **clúster de Proxmox VE de 3 nodos**, gestionado con **Terraform**, con **alta disponibilidad** y **copias de seguridad** con Proxmox Backup Server. Aquí los tres nodos son máquinas virtuales de VirtualBox en **tu equipo con Windows**, ajustadas a **16 GB de RAM y 80 GB de disco libres**.

Esta carpeta trae todo lo necesario:

| Carpeta / archivo | Qué es | Dónde se usa |
|---|---|---|
| `scripts/crear-nodo-proxmox.ps1` | Crea en VirtualBox cada nodo con todos sus discos y comprueba la ISO de Proxmox. | Windows (PowerShell) |
| `scripts/configurar-pbs.sh` | Prepara el Proxmox Backup Server de cada nodo: RAID-Z1, poda, verificación, tokens y sincronización. | Dentro de cada nodo |
| `scripts/probar-restauracion.sh` | Prueba que las copias se pueden restaurar. | Dentro de cada nodo |
| `terraform/` | El código de Terraform: contenedores, ZFS, replicación, alta disponibilidad y copias. | Windows |
| `terraform/terraform.tfvars.example` | Plantilla de tus datos (tu red, tu token…). | Windows |

Los comentarios del código están en gallego, como el resto de entregables. **No abras ni guardes los `.sh` con el Bloc de notas:** Windows les cambia los saltos de línea y dejan de funcionar en Proxmox.

## 1. Qué se monta

```
              Tu equipo con Windows (VirtualBox) · red de casa 192.168.X.0/24
 ┌────────────────────────┬────────────────────────┬────────────────────────┐
 │ pve1  .211 (principal) │ pve2  .212             │ pve3  .213             │
 │  3 GB de RAM, 2 CPU    │  3 GB de RAM, 2 CPU    │  3 GB de RAM, 2 CPU    │
 │  sda  sistema   16 GB  │  sda  sistema   16 GB  │  sda  sistema   16 GB  │
 │  sdb  ZFS datos  6 GB  │  sdb  ZFS datos  6 GB  │  sdb  ZFS datos  6 GB  │
 │  sdc-sde copias 3×1 GB │  sdc-sde copias 3×1 GB │  sdc-sde copias 3×1 GB │
 │  (RAID-Z1)  PBS :8007  │  (RAID-Z1)  PBS :8007  │  (RAID-Z1)  PBS :8007  │
 └────────────────────────┴────────────────────────┴────────────────────────┘
   Contenedores (Terraform): 3 en pve1 (.221-.223), 2 en pve2 (.224-.225), 3 en pve3 (.226-.228)
   Replicación ZFS: cada contenedor, cada 5 min, a los otros dos nodos
   02:00  copia de todo el clúster ──► PBS de pve1
   03:30  PBS de pve2 y pve3 ◄── sincronización ── PBS de pve1
```

- **Proxmox VE 9.2** en cada nodo: el hipervisor de tipo 1 del proyecto. Como no tenemos tres servidores, cada nodo es una máquina virtual.
- **Terraform** crea y gestiona todo lo que hay *dentro* del clúster: 8 contenedores Alpine Linux muy ligeros (128 MB de RAM y 1 GB de disco cada uno), el almacenamiento ZFS, la replicación, la alta disponibilidad y las copias.
- **Alta disponibilidad (HA):** si cae un nodo, sus contenedores arrancan solos en otro en 1 o 2 minutos y, cuando vuelve, regresan a él.
- **Copias:** un Proxmox Backup Server (PBS) dentro de cada nodo. El de pve1 recibe la copia diaria y los otros dos la copian de él, así que si cae un nodo las copias siguen en los otros dos. En cada nodo, las copias van en 3 discos en **RAID-Z1** (el RAID 5 de ZFS), que aguanta que falle uno.

### Cuánto ocupa en tu equipo

| Recurso | Uso |
|---|---|
| RAM | 3 GB por nodo, **9 GB en total**. A Windows le quedan unos 7 GB: mientras funciona el clúster, mejor no abrir programas pesados. |
| Disco | Los discos son dinámicos: solo ocupan lo que se usa. Al principio, unos **6 GB por nodo** (unos 20 GB en total, más 1,6 GB de la ISO). Aunque se llenaran del todo, como máximo serían 25 GB por nodo, **75 GB en total**: no pasa de tus 80 GB. |

Los discos de copias (1 GB) y de datos (6 GB) son pequeños a propósito: sobran para los contenedores de prueba, pero no valdrían para datos reales.

## 2. Antes de empezar

### 2.1 Que Windows no estorbe a VirtualBox

Si Windows tiene activado Hyper-V o la «integridad de memoria», VirtualBox va lento y puede colgarse con un error «Guru Meditation» al instalar Proxmox (le pasó a Eloy en su portátil con Windows). Para evitarlo:

1. *Seguridad de Windows → Seguridad del dispositivo → Aislamiento del núcleo → Integridad de memoria*: **desactivada**.
2. PowerShell **como administrador** (clic derecho en el menú Inicio → *Terminal (administrador)*):

   ```powershell
   bcdedit /set hypervisorlaunchtype off
   ```

3. Reiniciar Windows.

Que no se suspenda mientras trabajas: *Configuración → Sistema → Inicio/apagado y suspensión* → «Nunca» con el cargador conectado. Si Windows se suspende, los nodos se paran.

### 2.2 Tu red y tus IP

En PowerShell:

```powershell
ipconfig
```

Busca tu tarjeta conectada (wifi o Ethernet) y apunta:
- **Dirección IPv4**, por ejemplo `192.168.1.35`. Los tres primeros números (`192.168.1`) son tu red: en esta guía se llama **`192.168.X`**.
- **Puerta de enlace predeterminada**, por ejemplo `192.168.1.1`: es el router.

Las IP del clúster serán:

| Equipo | IP |
|---|---|
| Router (puerta de enlace y DNS) | `192.168.X.1` (la que dio `ipconfig`) |
| pve1 / pve2 / pve3 | `192.168.X.211` / `.212` / `.213` |
| Contenedores | `192.168.X.221` a `.228` |

**Comprueba que están libres** (no tiene que salir nada; cambia `192.168.1` por tu red):

```powershell
@(211,212,213) + (221..228) | ForEach-Object { if (Test-Connection -Quiet -Count 1 "192.168.1.$_") { "192.168.1.$_ OCUPADA" } }
```

Lo ideal es que estén fuera del rango que reparte el router por DHCP.

## 3. Instalar los programas y preparar la carpeta

**VirtualBox 7.2:** virtualbox.org → *Downloads* → *Windows hosts*. Instalar con las opciones por defecto. Si pide *Microsoft Visual C++ Redistributable*, aceptar. Avisa de que la red se cortará un momento: es normal.

**Terraform**, en PowerShell normal:

```powershell
winget install --id Hashicorp.Terraform -e
```

Cerrar y volver a abrir PowerShell, y comprobar (tiene que salir la 1.17.1 o posterior):

```powershell
terraform version
```

**La carpeta de trabajo:** crea `C:\CastroCloud` y copia dentro el contenido de esta carpeta (`scripts`, `terraform` y esta guía).

**La ISO de Proxmox** (1,6 GB), descargada en esa carpeta:

```powershell
curl.exe -L -o C:\CastroCloud\proxmox-ve_9.2-1.iso https://enterprise.proxmox.com/iso/proxmox-ve_9.2-1.iso
```

El nombre tiene que quedar exactamente `proxmox-ve_9.2-1.iso`: el script comprueba su suma con ese nombre. Tiene que ocupar 1.706.178.560 bytes.

## 4. Crear los tres nodos en VirtualBox

En PowerShell, ve a la carpeta y crea un atajo a VirtualBox (hay que repetir esta línea cada vez que abras PowerShell):

```powershell
cd C:\CastroCloud; $VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
```

**Nombre de tu tarjeta de red** tal y como la llama VirtualBox:

```powershell
& $VBox list bridgedifs | Select-String "^(Name|Wireless|Status):"
```

Sale un grupo de líneas por tarjeta. La buena es la que tiene `Status: Up` (si es wifi, también `Wireless: Yes`). Copia lo que pone en su `Name:`, por ejemplo `Intel(R) Wi-Fi 6 AX201 160MHz`.

**Crear los tres nodos**, cambiando `NOMBRE_DE_LA_TARJETA` por lo copiado (entre comillas). Cada uno lleva 3 GB de RAM, 2 CPU, disco de sistema de 16 GB, disco ZFS de 6 GB y 3 discos de copias de 1 GB:

```powershell
foreach ($n in "pve1","pve2","pve3") { powershell -ExecutionPolicy Bypass -File .\scripts\crear-nodo-proxmox.ps1 -Nome $n -RamMB 3072 -Cpus 2 -DiscoGB 16 -DatosGB 6 -CopiasMB 1024 -Iso C:\CastroCloud\proxmox-ve_9.2-1.iso -Adaptador "NOMBRE_DE_LA_TARJETA" }
```

Los tres aparecen en VirtualBox en el grupo *CastroCloud*. Si sale «Sen virtualización aniñada», no importa: los contenedores LXC no la necesitan.

## 5. Instalar Proxmox en cada nodo

Uno a uno: en VirtualBox, seleccionar `pve1` → *Iniciar*. Elegir *Install Proxmox VE (Graphical)* (si la pantalla va mal, *Terminal UI*).

**Disco de destino — muy importante:**
- Elegir **`/dev/sda` (16 GB)**. Hay más discos: no elegir ninguno de los otros ni opciones de ZFS o RAID en el instalador.
- Pulsar **Options** junto al disco y poner: **swapsize = 1** y **maxvz = 0**. Así no se crea el almacenamiento `local-lvm` (no se usa: los contenedores van en ZFS) y todo el disco queda para el sistema. Si no, el sistema se quedaría sin sitio.

El resto de pantallas:

| Pantalla | pve1 | pve2 | pve3 |
|---|---|---|---|
| País, zona y teclado | Spain, Europe/Madrid, Spanish | igual | igual |
| Contraseña de root | la misma en los tres; guárdala fuera de la guía | | |
| Correo | `admin@castrocloud.lan` (ficticio) | | |
| Hostname | `pve1.castrocloud.lan` | `pve2.castrocloud.lan` | `pve3.castrocloud.lan` |
| IP (CIDR) | `192.168.X.211/24` | `192.168.X.212/24` | `192.168.X.213/24` |
| Gateway y DNS | `192.168.X.1` | igual | igual |

Para soltar el ratón de la ventana: tecla `Ctrl` derecha. Al acabar se reinicia sola. Haz lo mismo con `pve2` y `pve3`.

Cuando estén los tres instalados, **apágalos, quita la ISO y arráncalos sin ventana** (así no se paran si cierras VirtualBox):

```powershell
foreach ($n in "pve1","pve2","pve3") { & $VBox controlvm $n acpipowerbutton }
```

Espera a que se apaguen (este comando no tiene que mostrar nada):

```powershell
& $VBox list runningvms
```

```powershell
foreach ($n in "pve1","pve2","pve3") { & $VBox storageattach $n --storagectl SATA --port 1 --device 0 --type dvddrive --medium emptydrive }
```

```powershell
foreach ($n in "pve1","pve2","pve3") { & $VBox startvm $n --type headless }
```

A los 2 minutos, la web de cada nodo está en `https://192.168.X.211:8006` (y `.212`, `.213`): usuario `root`, dominio *Linux PAM*. El aviso del certificado es normal: se acepta.

## 6. Repositorio gratuito (en la *Shell* de cada nodo)

En la web: clic en el nodo → *Shell*. Sin esto, `apt` falla con «exit code 100», porque Proxmox trae activado el repositorio de pago:

```bash
for f in /etc/apt/sources.list.d/pve-enterprise.sources /etc/apt/sources.list.d/ceph.sources; do
  [ -f "$f" ] && ! grep -q '^Enabled:' "$f" && echo 'Enabled: no' >> "$f"
done
cat > /etc/apt/sources.list.d/proxmox.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
apt update && apt full-upgrade -y
```

El aviso «No valid subscription» al entrar es normal. Si el upgrade instala un kernel nuevo, reinicia el nodo con el botón **Reiniciar** de la web.

## 7. Crear el clúster

En la *Shell* de **pve1**:

```bash
pvecm create castrocloud
```

En la *Shell* de **pve2** y después en la de **pve3** (pide la contraseña de root de pve1; aceptar la huella con `yes`). Cambia la IP por la de tu pve1:

```bash
pvecm add 192.168.X.211
```

Comprobar en cualquiera:

```bash
pvecm status
```

Tiene que salir `Quorate: Yes` y 3 nodos. En la web, en *Datacenter*, se ven los tres en verde.

## 8. Limitar la memoria de ZFS (en la *Shell* de los tres nodos)

ZFS usa mucha RAM como caché por defecto. Con 256 MB sobra, y con 3 GB por nodo es importante:

```bash
echo "options zfs zfs_arc_max=268435456" > /etc/modprobe.d/zfs.conf && update-initramfs -u -k all && echo 268435456 > /sys/module/zfs/parameters/zfs_arc_max 2>/dev/null; echo ok
```

El mensaje «No /etc/kernel/proxmox-boot-uuids found, skipping ESP sync» es normal.

## 9. Comprobar los discos (en la *Shell* de los tres nodos)

```bash
lsblk -o NAME,SIZE,TYPE
```

Tiene que haber, vacíos, `sdb` (6 GB) y `sdc`, `sdd` y `sde` (1 GB cada uno).

## 10. Instalar el Proxmox Backup Server (en la *Shell* de los tres nodos)

```bash
cat > /etc/apt/sources.list.d/pbs-no-subscription.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pbs
Suites: trixie
Components: pbs-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
apt update && apt install -y proxmox-backup-server
```

Desde **Windows** (PowerShell trae `scp`), copiar los dos scripts a los tres nodos. Pide la contraseña de root de cada uno; la primera vez, escribir `yes` para aceptar la huella. Cambia `192.168.1` por tu red:

```powershell
foreach ($ip in 211,212,213) { scp C:\CastroCloud\scripts\configurar-pbs.sh C:\CastroCloud\scripts\probar-restauracion.sh "root@192.168.1.${ip}:/root/" }
```

## 11. Token para Terraform (en la *Shell* de pve1, una sola vez)

Terraform entra en Proxmox con un usuario propio y un token, no con root. La lista de permisos es la que recomienda la documentación del proveedor de Terraform:

```bash
pveum role add Terraform -privs "Realm.AllocateUser, VM.PowerMgmt, VM.GuestAgent.Unrestricted, Sys.Console, Sys.Audit, Sys.AccessNetwork, VM.Config.Cloudinit, VM.Replicate, Pool.Allocate, SDN.Audit, Realm.Allocate, SDN.Use, Mapping.Modify, VM.Config.Memory, VM.GuestAgent.FileSystemMgmt, VM.Allocate, SDN.Allocate, VM.Console, VM.Clone, VM.Backup, Datastore.AllocateTemplate, VM.Snapshot, VM.Config.Network, Sys.Incoming, Sys.Modify, VM.Snapshot.Rollback, VM.Config.Disk, Datastore.Allocate, VM.Config.CPU, VM.Config.CDROM, Group.Allocate, Datastore.Audit, VM.Migrate, VM.GuestAgent.FileWrite, Mapping.Use, Datastore.AllocateSpace, Sys.Syslog, VM.Config.Options, Pool.Audit, User.Modify, VM.Config.HWType, VM.Audit, Sys.PowerMgmt, VM.GuestAgent.Audit, Mapping.Audit, VM.GuestAgent.FileRead, Permissions.Modify"
pveum user add terraform@pve
pveum aclmod / -user terraform@pve -role Terraform
pveum user token add terraform@pve provider --privsep=0
```

El último comando muestra el **secreto** (`value`) una sola vez: cópialo.

## 12. Configurar los tres PBS: primero pve1, después pve2 y pve3

**En pve1** (*Shell*):

```bash
bash /root/configurar-pbs.sh
```

Crea con `sdc`, `sdd` y `sde` un pool ZFS en **RAID-Z1** (tiene que salir `raidz1-0` con los tres discos `ONLINE`), el almacén `copias`, la poda (7 diarias, 4 semanales y 3 mensuales), la verificación semanal y los tokens. Al final muestra:
1. Las líneas de pve1 para `terraform.tfvars` (`pbs` y `pbs_segredos`).
2. El comando para pve2 y pve3 (con `ORIXE` y `ORIXE_PEGADA`) y el **secreto de sincronización**.

**Cópialo todo**: los secretos solo se ven esta vez.

**En pve2 y en pve3**, pegar el comando que dio pve1, cambiando `./configurar-pbs.sh` por `bash /root/configurar-pbs.sh`:

```bash
ORIXE=192.168.X.211 ORIXE_PEGADA=LA_HUELLA_QUE_DIO_PVE1 bash /root/configurar-pbs.sh
```

Pide el secreto de sincronización (no se ve al escribirlo: es normal). Cada uno muestra sus líneas para `terraform.tfvars`: cópialas también.

## 13. Terraform: tus datos y el `apply` (en Windows)

```powershell
cd C:\CastroCloud\terraform; Copy-Item terraform.tfvars.example terraform.tfvars
```

Cambiar `192.168.1.` por el comienzo de tu red (si tu red ya es `192.168.1`, sáltate este comando; cambia la `X`):

```powershell
(Get-Content terraform.tfvars) -replace '192\.168\.1\.', '192.168.X.' | Set-Content terraform.tfvars
```

```powershell
notepad terraform.tfvars
```

En el archivo:
1. En `proxmox_api_token`, cambia los ceros por el secreto del paso 11.
2. Si tu router no es `.1`, cambia `pasarela`.
3. Al final, quita los `#` del bloque de copias y pon las huellas (`pegada`) y los secretos que dieron los tres nodos en el paso 12.

Guardar y cerrar. Después:

```powershell
terraform init
```

```powershell
terraform plan
```

Tiene que decir **«Plan: 47 to add»**: 3 plantillas, 1 contraseña, 3 pools ZFS, 1 almacenamiento, 8 contenedores, 16 replicaciones, 8 recursos de HA, 3 reglas, 3 PBS y 1 tarea de copia.

```powershell
terraform apply
```

Escribir `yes`. Tarda unos minutos (la primera vez descarga la plantilla de Alpine, 3,5 MB, en cada nodo). La contraseña de root de los contenedores:

```powershell
terraform output -raw contrasinal_root
```

## 14. Comprobar en la web (`https://192.168.X.211:8006`)

- *Datacenter → Storage*: `zfs-datos`, `pbs-pve1`, `pbs-pve2` y `pbs-pve3`.
- *Datacenter → Replication*: 16 tareas en OK.
- *Datacenter → HA*: los 8 contenedores `started`. En *Reglas de afinidad con el nodo HA*, 3 reglas: cada grupo de contenedores tiene prioridad 2 en su nodo y 1 en los otros, sin ser estrictas.
- *Datacenter → Backup*: `copia-diaria` a las 02:00 en `pbs-pve1`.

> Hasta aquí está probado en el clúster de Eloy. Los pasos 15 a 18 aún no se han probado: si algo falla, avisa.

## 15. Probar la alta disponibilidad

Simular que «se rompe» pve3, apagándolo de golpe:

```powershell
& $VBox controlvm pve3 poweroff
```

En la web de pve1, en 1 o 2 minutos, `ct-pve3-1`, `ct-pve3-2` y `ct-pve3-3` arrancan en pve1 o pve2. Volver a encender pve3 y, al rato, regresan:

```powershell
& $VBox startvm pve3 --type headless
```

## 16. Probar las copias

1. *Datacenter → Backup → copia-diaria → Ejecutar ahora*. Se copian los 8 contenedores en `pbs-pve1`.
2. Para no esperar a las 03:30, en la *Shell* de pve2 y de pve3:

   ```bash
   proxmox-backup-manager sync-job run desde-principal
   ```

3. En la web, `pbs-pve1`, `pbs-pve2` y `pbs-pve3` → *Copias de seguridad*: los tres tienen lo mismo.
4. **La prueba importante:** apagar pve1 (`& $VBox controlvm pve1 poweroff`), entrar en la web de pve2 (`https://192.168.X.212:8006`) y restaurar una copia desde `pbs-pve2`. Funciona sin pve1. Después, encender pve1.

## 17. Probar el RAID-Z1

Con pve3 **apagado**, quitarle un disco de copias:

```powershell
& $VBox storageattach pve3 --storagectl SATA --port 4 --device 0 --medium none
```

Arrancar pve3 y, en su *Shell*, `zpool status copias`: pone `DEGRADED`, pero las copias se siguen viendo y restaurando. Para volver a ponerlo (con pve3 apagado):

```powershell
& $VBox storageattach pve3 --storagectl SATA --port 4 --device 0 --type hdd --medium "$env:USERPROFILE\VirtualBox VMs\pve3\pve3-pbs2.vdi"
```

Al arrancar, ZFS lo resincroniza solo.

## 18. Prueba de restauración automática (mensual)

En la *Shell* de cada nodo, una vez a mano (usa el PBS de ese nodo):

```bash
bash /root/probar-restauracion.sh 201
```

Tiene que acabar con «OK ct 201: restaurado e arrancado en … s». Para programarlo cada mes (día 1 en pve1, día 2 en pve2 y día 3 en pve3, a las 04:00). En pve1:

```bash
cp /root/probar-restauracion.sh /usr/local/sbin/ && echo '0 4 1 * * root /usr/local/sbin/probar-restauracion.sh 201' > /etc/cron.d/castrocloud-restauracion
```

En pve2, igual con `0 4 2 * *`, y en pve3, con `0 4 3 * *`.

## 19. Encender y apagar

**Una sola vez, antes de apagar por primera vez:** *Datacenter → Opciones → Configuración de HA → Editar → Política de apagado: Freeze*. Así, al apagar, los contenedores se quedan en su nodo en vez de saltar a los otros.

**Apagar** (botón **Apagar** de cada nodo en la web, no «Apagado masivo», o en PowerShell). Hay que apagar los nodos **antes de apagar Windows**:

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"; foreach ($n in "pve1","pve2","pve3") { & $VBox controlvm $n acpipowerbutton }
```

**Encender:**

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"; foreach ($n in "pve1","pve2","pve3") { & $VBox startvm $n --type headless }
```

Arrancan en unos 2 minutos. El clúster necesita al menos 2 nodos encendidos para hacer cambios.

## 20. Si algo falla

| Problema | Solución |
|---|---|
| «A suma da ISO non coincide» | La ISO se descargó mal: bórrala y vuelve a descargarla con el `curl.exe` del paso 3 (tiene que ocupar 1.706.178.560 bytes). |
| «Xa existe unha MV chamada 'pveN'» | Ya la creaste: bórrala en VirtualBox (*clic derecho → Eliminar → Eliminar todos los archivos*) si quieres repetirla. |
| «O adaptador '…' non existe» | El nombre de la tarjeta no es correcto: el script muestra la lista de nombres válidos. |
| «Guru Meditation» o el equipo se para al instalar | Revisa el apartado 2.1 (integridad de memoria y `bcdedit`) y cierra programas. Si sigue, instala los nodos de uno en uno, con los otros apagados. |
| El instalador dice que el disco es pequeño o el sistema se queda sin espacio | Falta poner `maxvz = 0` y `swapsize = 1` en *Options* del disco (paso 5). |
| Un nodo se para al cerrar VirtualBox | Se arrancó con ventana: arráncalo con `--type headless`. |
| `apt` o la web: «exit code 100» | Falta el paso 6 en ese nodo. |
| `pvecm add` no conecta | Los nodos no se ven: prueba `ping 192.168.X.211` desde la *Shell* del nodo. |
| Un `.sh` da errores raros como `$'\r': command not found` | Se guardó con el Bloc de notas. En la *Shell* del nodo: `sed -i 's/\r$//' /root/configurar-pbs.sh` (o el script que sea). |
| `terraform apply`: «disk is in use» al crear el ZFS | `sdb` no está vacío. Tras comprobarlo con `lsblk`: `wipefs -a /dev/sdb`. |
| `terraform apply`: «Cannot find datastore 'copias', check permissions» | En la *Shell* de cada nodo: `proxmox-backup-manager acl update /datastore/copias DatastorePowerUser --auth-id castrocloud@pbs` y repetir el `apply`. (El script ya lo hace; solo pasaría con una versión antigua.) |
| `terraform apply`: «permission denied» en HA o discos | `pveum role modify Terraform -append 1 -privs "Sys.Modify,Sys.Console"` en pve1. |
| `configurar-pbs.sh`: «non existe o disco» | Mira los nombres con `lsblk` y pásalos: `DISCOS=sdX,sdY,sdZ bash /root/configurar-pbs.sh`. |
| `configurar-pbs.sh` en pve2/pve3: error al crear el remoto | Revisa la huella (con los `:`) y el secreto de sincronización. Para repetir: `proxmox-backup-manager remote remove principal`. |
| Los contenedores no tienen Internet | Es normal por wifi en modo puente (VirtualBox cambia las direcciones MAC). Por cable no pasa. No afecta a nada de esta guía. |
| Los contenedores no se mueven al apagar un nodo | Espera 2 o 3 minutos y comprueba el quórum (`pvecm status`). |
| Windows va muy lento | Es la RAM: los nodos usan 9 GB. Cierra el navegador y otros programas, o apaga el clúster cuando no lo uses. |

## 21. Secretos: dónde no deben aparecer

Son secretos: el **token de Terraform**, los **secretos de los PBS**, la **contraseña de root** de los nodos y la de los contenedores. Quien los tenga controla el clúster.

- No se suben a GitHub: `terraform.tfvars` y `terraform.tfstate` ya están en `.gitignore`.
- No se enseñan en el vídeo ni en el blog.
- No se pegan en el documento del proyecto.
