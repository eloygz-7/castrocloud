# CastroCloud: cómo funciona todo y cómo trabajar desde otro ordenador

Guía completa del proyecto a 2 de diciembre de 2026: qué hay montado, cómo
funciona cada pieza, cómo preparar otro ordenador para seguir trabajando y qué
falta. Los comentarios del código y los entregables van en gallego; esta guía
va en castellano para que se entienda rápido.

---

## 1. Resumen

CastroCloud es una empresa simulada que ofrece a pymes y despachos una «oficina
en la nube» alojada en España (SaaS con Nextcloud) y, como producto ampliado,
servidores virtuales bajo demanda (IaaS). El argumento central es el RGPD y la
soberanía digital.

| Parte | Estado |
|---|---|
| Clúster Proxmox VE de 3 nodos, ZFS, replicación y alta disponibilidad | Funcionando |
| Copias con Proxmox Backup Server en los 3 nodos (RAID-Z1 y sincronización) | Funcionando |
| Terraform + Ansible + Docker: Nextcloud, WordPress, lldap, Bind9 y Zabbix | Funcionando y comprobado |
| Scripts: alta de clientes, IaaS, copia de MySQL e informe en Python | Funcionando y probados |
| WordPress publicado en Internet por un solo puerto con HTTPS | Funcionando |
| OPNsense y VLANs | **A medias** (ver el apartado 9) |
| Documento Word | Parte técnica escrita; falta el plan de empresa (ver el apartado 10) |
| Gantt, blog y vídeo | Sin empezar |

---

## 2. Qué hay en este repositorio

```
codigo/
├── LEEMEYARA.md           ← esta guía
├── terraform/             ← crea la infraestructura en Proxmox
│   ├── main.tf            contenedores LXC de los servicios
│   ├── almacenamento.tf   pool ZFS «datos» en cada nodo
│   ├── alta-disponibilidade.tf   replicación cada 5 min y HA
│   ├── copias.tf          los 3 PBS en el clúster y la copia diaria
│   ├── rede.tf            puentes vmbr1 (troncal VLAN) y vmbr2 (salida OPNsense)
│   ├── opnsense.tf        VM de OPNsense con HA
│   ├── variables.tf       IP, tamaños, VLANs… (los valores por defecto)
│   ├── outputs.tf         inventario de Ansible
│   └── terraform.tfvars.example   plantilla de los datos secretos
├── ansible/               ← configura lo que hay dentro de los servidores
│   ├── sitio.yml          playbook principal
│   ├── group_vars/all.yml variables comunes y versiones de las imágenes
│   └── roles/             comun, servizos, nextcloud, wordpress, zabbix,
│                          copias_mysql, informe
├── scripts/               ← Bash y el Python
├── opnsense/LEEME.md      ← pasos para instalar y configurar OPNsense
└── documentos/            ← Word del proyecto y PDF de repaso
```

**No están en GitHub (a propósito, `.gitignore`):** `terraform/terraform.tfvars`,
`terraform/*.tfstate`, `ansible/inventario.ini`, `ansible/segredos/` y `altas/`.
Llevan contraseñas, tokens o datos de clientes. Ver el apartado 6.

---

## 3. La infraestructura

### Los nodos

| Nodo | IP (wifi) | Dónde | Qué hace |
|---|---|---|---|
| pve1 | 192.168.0.211 | VirtualBox en el PC Linux de Eloy (8 GB) | Nextcloud, OPNsense, PBS principal |
| pve2 | 192.168.0.212 | VirtualBox en el PC Windows | Solo quórum y PBS secundario |
| pve3 | 192.168.0.213 | VirtualBox en el PC Linux de Eloy (8 GB) | Web, lldap/DNS, Zabbix, IaaS, PBS secundario |

- Los nodos van por la **wifi de casa (192.168.0.0/24)** en modo puente.
- **Discos de pve1 y pve3:** el de sistema está en `~/VirtualBox VMs/pveN/pveN.vdi`
  (disco interno del PC) y los demás (ZFS y 3 de copias) en el **disco externo
  USB**, montado en `/mnt/castrocloud/virtualbox/`.
- Con pve1 y pve3 encendidos ya hay quórum (2 de 3): **pve2 no hace falta** para
  trabajar.

### Los servidores (contenedores LXC con Debian 13 y Docker dentro)

| Servidor | IP actual | Nodo | Docker | Web |
|---|---|---|---|---|
| ct-nextcloud | 192.168.0.231 | pve1 | Nginx, Nextcloud 32 (PHP-FPM), cron, MySQL 8.4 | http://192.168.0.231 |
| ct-web | 192.168.0.232 | pve3 | Nginx (HTTP y HTTPS), WordPress, MySQL | https://192.168.0.232 |
| ct-servizos | 192.168.0.233 | pve3 | lldap y Bind9 (`castrocloud.lan`) | http://192.168.0.233:17170 |
| ct-zabbix | 192.168.0.234 | pve3 | Zabbix 7.0 (servidor y web), MySQL | http://192.168.0.234 |

Cuando se terminen las VLANs, las IP pasarán a 10.10.10.11-13 y 10.10.20.11
(ya está así en `terraform/variables.tf`; ver el apartado 9).

### Red actual: NAT en los nodos

La wifi no deja pasar las direcciones MAC de las máquinas anidadas
(contenedores dentro de VMs de VirtualBox), así que los servidores salen a
Internet **a través de su nodo**, que hace NAT (`scripts/configurar-nat.sh`).
Ahora mismo el NAT de pve1 y pve3 cubre `10.99.0.0/30` (OPNsense) y
`192.168.0.224/27` (los servidores actuales).

### Alta disponibilidad y copias

- Cada servidor se **replica cada 5 minutos** al otro nodo de servicios
  (pve1 ↔ pve3). Si cae uno, la HA arranca sus servidores en el otro.
- **PBS:** uno en cada nodo. 02:00 copia de todo el clúster al de pve1; 03:30 los
  de pve2 y pve3 se sincronizan. Poda 7 diarias, 4 semanales y 3 mensuales;
  verificación los sábados; prueba de restauración mensual.
- **01:30:** `copia-mysql.sh` hace `mysqldump` de las tres bases de datos.

---

## 4. Cómo funciona cada pieza

### Terraform (crea)

Con el proveedor `bpg/proxmox` 0.121 crea en Proxmox los contenedores, el ZFS,
la replicación, la HA, los PBS, los puentes de red y la VM de OPNsense. Entra
con un **token de la API** (en `terraform.tfvars`), no con root.

```bash
cd terraform
terraform init          # solo la primera vez en un ordenador nuevo
terraform plan          # qué cambiaría
terraform apply
terraform output -raw inventario_ansible > ../ansible/inventario.ini
```

**Truco si pve2 está apagado:** Terraform no puede leer su ZFS y falla. Usa
`-refresh=false` y `-target=` con lo que quieras cambiar, por ejemplo:
`terraform apply -refresh=false -target=proxmox_virtual_environment_vm.opnsense`.

### Ansible (configura)

`ansible-playbook sitio.yml` entra por SSH como root (con la clave
`~/.ssh/id_ed25519`) en cada servidor y lo deja funcionando. Se puede repetir
sin romper nada. Para un solo servidor: `--limit ct-web`.

| Rol | Servidor | Qué hace |
|---|---|---|
| comun | todos | Docker CE y agente de Zabbix 2 |
| servizos | ct-servizos | lldap y Bind9 |
| nextcloud | ct-nextcloud | Nextcloud + Nginx + MySQL, conectado a lldap |
| wordpress | ct-web | WordPress en gallego, HTTPS con certificado propio, límite de intentos |
| zabbix | ct-zabbix | Zabbix; por API: contraseña, autorregistro y plantillas |
| copias_mysql | los 3 con MySQL | `copia-mysql.sh` a las 01:30 |
| informe | ct-zabbix | `informe-zabbix.py` a las 07:00 |

Las contraseñas las genera Ansible la primera vez y las guarda en
`ansible/segredos/`. **Si ese directorio no está, Ansible inventa contraseñas
nuevas y rompe los servicios**: cópialo siempre (apartado 6).

### Scripts (`scripts/`)

| Script | Dónde se ejecuta | Para qué |
|---|---|---|
| `alta-cliente.sh CLIENTE PLAN usuario…` | Equipo de administración | Alta de un despacho: lldap, cuota de Nextcloud y carpeta común; CSV con contraseñas en `altas/` |
| `crear-servidor-iaas.sh CLIENTE S/M/L IP "CLAVE"` | En un nodo, por SSH | Servidor del IaaS como clon ligado con cloud-init |
| `copia-mysql.sh` | En cada servidor (cron) | `mysqldump` de las bases de datos, 7 días |
| `informe-zabbix.py` | ct-zabbix (cron) o a mano | Informe diario en HTML desde la API de Zabbix |
| `alta-editora-web.sh USUARIO CORREO` | Equipo de administración | Cuenta de WordPress con rol de editora |
| `novo-contrasinal-web.sh USUARIO` | Equipo de administración | Contraseña nueva de WordPress (se muestra una vez) |
| `publicar-web.sh` | En pve3 | Publica solo el HTTPS de WordPress por un puerto |
| `configurar-nat.sh` | En pve1 y pve3 | NAT de salida |
| `configurar-pbs.sh`, `probar-restauracion.sh`, `preparar-disco-externo.sh` | En los nodos | Copias |
| `crear-nodo-proxmox.sh` / `.ps1` | Linux / Windows | Crea la VM de un nodo en VirtualBox |

Los scripts de los nodos no se copian: se pasan por SSH (`ssh root@NODO 'bash -s' < script.sh`). Ejemplos en el apartado 7.

### WordPress publicado en Internet

```
Internet → router (TCP 58843) → pve3 (8443) → ct-web (443, HTTPS)
```

- En el router de casa hay una única redirección: TCP **58843** →
  192.168.0.213:**8443**. Ningún otro puerto.
- pve3 (`publicar-web.sh`) solo traduce ese puerto al HTTPS de ct-web y su
  cortafuegos tira lo demás.
- Dirección para entrar: `https://TU_IP_PUBLICA:58843/wp-admin` (aceptar el aviso
  del certificado).
- **Desde dentro de casa** la IP pública no funciona (el router no hace NAT
  loopback). Para usar la misma dirección desde el PC:
  `sudo iptables -t nat -A OUTPUT -p tcp -d TU_IP_PUBLICA --dport 58843 -j DNAT --to-destination 192.168.0.213:8443`
  (se borra al reiniciar).
- Cuentas: `admin` (contraseña en `ansible/segredos/wordpress_admin`) y `yara`
  (editora).

---

## 5. Encender y apagar

**Encender (en el PC Linux):**

```bash
sudo mount /mnt/castrocloud                 # primero el disco externo
VBoxManage startvm pve1 --type headless
VBoxManage startvm pve3 --type headless
```

Los servidores tardan 2-3 minutos en arrancar después de los nodos.

**Apagar:**

```bash
VBoxManage controlvm pve1 acpipowerbutton; VBoxManage controlvm pve3 acpipowerbutton
VBoxManage list runningvms                  # repetir hasta que no salga nada (~3 min)
udisksctl unmount -b /dev/sda1              # solo con los nodos apagados
udisksctl power-off -b /dev/sda             # para poder desenchufarlo
```

**Nunca desmontes el disco con los nodos encendidos.**

---

## 6. Trabajar desde otro ordenador

### 6.1 Programas

| Programa | Linux | Windows |
|---|---|---|
| Git | `sudo apt install git` | `winget install Git.Git` |
| Terraform 1.17 | repositorio de HashiCorp | `winget install Hashicorp.Terraform` |
| Ansible | `python3 -m venv ~/venv-ansible && ~/venv-ansible/bin/pip install ansible` | Solo dentro de WSL (Ubuntu) |
| curl, jq, openssl | `sudo apt install curl jq openssl` | En WSL |
| VirtualBox 7.2 | Solo si mueves el clúster (6.4) | Solo si mueves el clúster |

En Windows, lo más cómodo es instalar **WSL con Ubuntu** (`wsl --install`) y
trabajar ahí como en Linux.

### 6.2 Descargar el código

```bash
git clone https://github.com/eloygz-7/castrocloud.git
cd castrocloud
ansible-galaxy collection install -r ansible/requisitos.yml
cd terraform && terraform init
```

### 6.3 Copiar los secretos (por USB, NUNCA por GitHub ni por chat)

Sin estos ficheros no se puede administrar el clúster. Cópialos del PC de
Eloy a las mismas rutas del repositorio clonado:

| Fichero | Por qué es imprescindible |
|---|---|
| `~/.ssh/id_ed25519` y `id_ed25519.pub` | Los servidores **solo aceptan esta clave**. Sin ella, ni Ansible ni los scripts pueden entrar. Permisos: `chmod 600 ~/.ssh/id_ed25519` |
| `terraform/terraform.tfvars` | Token de la API de Proxmox y secretos de los PBS |
| `terraform/terraform.tfstate` (y `.backup`) | Lo que Terraform sabe que ha creado. **Sin él, Terraform intentaría crearlo todo otra vez** |
| `ansible/segredos/` | Contraseñas de todos los servicios |
| `ansible/inventario.ini` | Lista de servidores (o regenerarlo con `terraform output`) |
| `altas/` | CSV de las altas de clientes (si hay) |

Al terminar la temporada en el otro ordenador, **devuelve al PC de Eloy el
`terraform.tfstate`** si has hecho algún `apply`, y borra los secretos del USB.
Solo debe haber una copia «viva» del estado de Terraform.

### 6.4 ¿Y el clúster?

**Opción A (recomendada): el clúster se queda en el PC de Eloy.** El otro
ordenador, en la misma wifi, lo administra por red: Terraform, Ansible, los
scripts y las webs funcionan igual. Solo hace falta que el PC de Eloy esté
encendido con pve1 y pve3.

**Opción B: mover el clúster al otro ordenador** (necesita Linux o Windows con
VirtualBox 7.2, unos 20 GB libres y 16 GB de RAM como mínimo):

1. Con los nodos **apagados**, copiar `~/VirtualBox VMs/pve1/`, `~/VirtualBox VMs/pve3/`
   y `~/VirtualBox VMs/CastroCloud/` (configuración `.vbox`) al otro equipo, y
   llevar el disco externo.
2. Montar el disco externo en la misma ruta (`/mnt/castrocloud`) o, si cambia,
   volver a enlazar los discos en VirtualBox.
3. Registrar las VMs: `VBoxManage registervm "RUTA/pve1.vbox"` (igual pve3).
4. Cambiar el adaptador puente al nombre de la wifi del otro equipo:
   `VBoxManage modifyvm pve1 --bridgeadapter1 NOMBRE_WIFI` (igual pve3).
5. Crear la red de la troncal: `VBoxManage hostonlyif create` y
   `VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0`.
6. **La wifi tiene que ser 192.168.0.0/24** (la de casa). En otra red, las IP de
   los nodos y servidores no funcionarían sin cambiarlas todas.

---

## 7. Tareas habituales

```bash
# Alta de un cliente
scripts/alta-cliente.sh asesoria-rias basico ana.lopez xan.vila

# Servidor del IaaS (tamaño S) en pve3 (hasta tener las VLANs, con la versión
# anterior del script, que usa la wifi; ver el aviso de abajo)
git show b3e0516:scripts/crear-servidor-iaas.sh > /tmp/iaas-wifi.sh
ssh root@192.168.0.213 "bash -s -- asesoria-rias S 192.168.0.241 '$(cat ~/.ssh/id_ed25519.pub)'" < /tmp/iaas-wifi.sh

# Borrarlo (en el nodo)
qm stop 301 && qm destroy 301 --purge

# Informe de Zabbix desde el equipo de administración
python3 scripts/informe-zabbix.py --url http://192.168.0.234 --contrasinal-ficheiro ansible/segredos/zabbix_admin --saida informe.html

# Contraseña nueva de WordPress para Yara
scripts/novo-contrasinal-web.sh yara

# Volver a aplicar la configuración de un servidor
cd ansible && ansible-playbook sitio.yml --limit ct-web
```

⚠ `alta-cliente.sh` y `crear-servidor-iaas.sh` ya tienen por defecto las IP de
las VLANs (10.10.x.x). Hasta que se terminen las VLANs:

- `alta-cliente.sh`: pásale las IP actuales delante:
  `IP_SERVIZOS=192.168.0.233 IP_NEXTCLOUD=192.168.0.231 scripts/alta-cliente.sh …`
- `crear-servidor-iaas.sh`: usa la versión anterior (la de la wifi, IP de
  192.168.0.240 a .254), como en el ejemplo de arriba. La nueva solo admite
  IP de la VLAN 30 (10.10.30.100-199).

---

## 8. Problemas que ya salieron (y su solución)

| Problema | Causa | Solución |
|---|---|---|
| Sin Internet en los servidores | La wifi no deja pasar MAC anidadas | NAT en los nodos |
| DNS con SERVFAIL | DNSSEC falla con doble NAT | Bind9 reenvía sin validar |
| Falta de memoria al instalar Docker | 256 MB | ct-servizos a 512 MB |
| Terraform no activa keyctl | Solo root puede | Docker solo con nesting |
| Alertas falsas de carga en Zabbix | LXC ve la carga del nodo | Límite subido |
| Nextcloud «Trusted domain» | Solo aceptaba el nombre | Ansible añade IP y nombre |
| Web publicada no cargaba | Nginx redirigía al 443 | `absolute_redirect off` |
| PBS: «Cannot find datastore» | Los tokens solo tienen los permisos de su usuario | `DatastorePowerUser` al usuario |
| `terraform plan` falla con pve2 apagado | No puede leer su ZFS | `-refresh=false -target=…` |

---

## 9. Lo que falta: OPNsense y VLANs

Diseño:

| Red | Direcciones | Qué va |
|---|---|---|
| Administración (sin etiqueta) | 192.168.56.0/24 | OPNsense .2, PC de administración .1 |
| VLAN 10 Servizos | 10.10.10.0/24 | ct-nextcloud .11, ct-web .12, ct-servizos .13 |
| VLAN 20 Xestión | 10.10.20.0/24 | ct-zabbix .11 |
| VLAN 30 IaaS | 10.10.30.0/24 | Servidores de clientes .100-.199, aislados |
| Salida de OPNsense | 10.99.0.0/30 | WAN .2, el nodo .1 hace NAT |

**Hecho:** puentes `vmbr1` y `vmbr2` en pve1 y pve3, VM 200 de OPNsense instalada
en disco (sin DVD, `opnsense_instalado = true`), NAT de salida preparado, tarjeta
«solo anfitrión» (`vboxnet0`) en pve1 y pve3.

**Falta** (pasos detallados en `opnsense/LEEME.md`):
1. Consola de OPNsense (Proxmox → 200 → Console): opción 1 (VLANs 10, 20 y 30
   sobre `vtnet1`; WAN `vtnet0`, LAN `vtnet1`) y opción 2 (las IP de la tabla).
2. En el PC: `sudo ip route add 10.10.0.0/16 via 192.168.56.2`.
3. Web de OPNsense (`https://192.168.56.2`): desmarcar «Block private networks»
   en la WAN y crear las reglas.
4. `terraform apply` completo (los servidores pasan a las VLANs) y
   `ansible-playbook sitio.yml`.
5. Publicar la web a través de OPNsense (apartado 7 del LEEME de OPNsense).
6. Dejar el NAT de los nodos solo para `10.99.0.0/30`.

⚠ **Avisar a Yara antes:** la web estará cortada unos minutos.

---

## 10. Lo que falta del resto del proyecto

- **Documento** (`documentos/CastroCloud - documento do proxecto.docx`): hecho
  2, 3, 4 y 5.2-5.4. Falta 1 (introducción), 5.1 (Gantt), 6 (empresa), 7
  (presupuesto), 8 (marketing), 9 (conclusiones), portada, bibliografía final y
  formato (Arial 11-12, márgenes 2,5 cm). Al completar un apartado, quitar su
  bloque «Pendente».
- **Gantt y blog**: el WordPress ya está; falta el diagrama y las entradas.
- **Vídeo** de 5 a 15 minutos.
- **Página de privacidad** de la web y desactivar los avatares (Gravatar) en
  Ajustes → Comentarios.

---

## 11. Reglas que no hay que romper

- **Nunca** subir a GitHub, al vídeo, al blog ni al Word: contraseñas, tokens,
  `tfvars`, `tfstate`, `segredos/`, `altas/` ni la clave SSH privada.
- Los commits, sin «Co-Authored-By».
- Antes de `terraform apply`, leer el `plan`: si dice «destroy» o «must be
  replaced» en algo que no esperas, para.
- Los nodos se apagan antes de desmontar el disco externo.
