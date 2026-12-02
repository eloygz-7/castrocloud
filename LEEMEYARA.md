# LEEMEYARA · Guía para el Claude que trabaje en este repositorio sin el clúster

Eres el asistente del proyecto **CastroCloud**. En este entorno **no tienes el
clúster**: ni las máquinas virtuales de Proxmox, ni los servidores, ni los
secretos. Solo tienes el código. Tu trabajo aquí es **cambiar el código y los
documentos** según lo que pida Eloy, **comprobar** los cambios sin el clúster y
**dejar anotado** qué hay que ejecutar cuando el código vuelva al PC de Eloy,
donde está el clúster, para aplicarlo.

Lee entera esta guía antes del primer cambio.

---

## 0. Reglas del usuario (obligatorias)

- **Idioma:** con Eloy se habla en **castellano**, y de forma **muy concisa**
  (qué se hizo, qué falta, qué tiene que decidir). Los **entregables, los
  comentarios del código y los mensajes de commit van en gallego**.
- **Commits:** sin «Co-Authored-By» ni ninguna mención a Claude. Mensaje en
  gallego, una línea clara (puede llevar más detalle debajo).
- **Una sola versión:** se edita el fichero en su sitio; no se crean copias.
- **Lo nuevo o cambiado se cuenta también en el chat**, para que Eloy no tenga
  que abrir el fichero. Las cifras inventadas se avisan como propuesta.
- **No preguntes por pasos que se deducen** de estas reglas: hazlos y dilo en una
  línea.
- **Secretos:** nunca escribas contraseñas, tokens, la IP pública de casa ni
  correos de personas en el repositorio, el Word, el blog o el vídeo.
- **Restricciones del proyecto (ciclo ASIR):** no se desarrolla ninguna
  aplicación; solo se instalan, configuran, integran y protegen programas
  existentes. Todo el software es gratuito. Python, poco: hay un único script
  (`scripts/informe-zabbix.py`). Se prefieren servicios conocidos.
- **Requisitos del profesor:** Docker, scripts en Bash, hipervisor de tipo 1
  (Proxmox VE), Terraform (sustituyó a Vagrant), diagrama de Gantt en el blog
  de WordPress. Sin correo electrónico (se quitó en la tutoría de noviembre).

---

## 1. El proyecto en pocas líneas

Empresa simulada que ofrece a pymes y despachos una «oficina en la nube» alojada
en España (SaaS con Nextcloud) y, como producto ampliado, servidores virtuales
bajo demanda (IaaS). Argumento: RGPD y soberanía digital. Grupo: Eloy y Yara.

**Planes del SaaS:** básico (hasta 5 personas, 50 GB cada una), profesional
(6 a 15, 100 GB) y empresa (16 a 30, 200 GB). **IaaS:** S (1 vCPU, 2 GB, 40 GB),
M (2, 4, 80) y L (4, 8, 160).

---

## 2. El clúster que NO tienes (para que entiendas el código)

```
Equipo Linux de Eloy (VirtualBox)              Equipo Windows (VirtualBox)
┌───────────────┐  ┌───────────────┐            ┌───────────────┐
│ pve1 .211     │  │ pve3 .213     │            │ pve2 .212     │
│ ct-nextcloud  │  │ ct-web        │            │ solo quórum y │
│ OPNsense (200)│  │ ct-servizos   │            │ PBS secundario│
│ PBS principal │  │ ct-zabbix     │            └───────────────┘
└───────────────┘  │ IaaS · PBS    │
                   └───────────────┘
Wifi de casa 192.168.0.0/24 (nodos) · troncal VLAN «solo anfitrión» 192.168.56.0/24
```

- **Proxmox VE 9.2**, 3 nodos. Los servicios solo en pve1 y pve3 (pve2 va lento).
  Con pve1 y pve3 hay quórum.
- **Servidores:** contenedores **LXC Debian 13** creados con Terraform; dentro,
  cada servicio en **Docker Compose** en `/opt/castrocloud/<servizo>/`.

| Servidor | IP actual (wifi) | IP futura (VLAN) | Docker |
|---|---|---|---|
| ct-nextcloud | 192.168.0.231 | 10.10.10.11 (VLAN 10) | Nginx, Nextcloud 32-fpm, cron, MySQL 8.4 |
| ct-web | 192.168.0.232 | 10.10.10.12 (VLAN 10) | Nginx (80 y 443), WordPress php8.3-fpm, MySQL, WP-CLI |
| ct-servizos | 192.168.0.233 | 10.10.10.13 (VLAN 10) | lldap (17170 web, 3890 LDAP), Bind9 (53) |
| ct-zabbix | 192.168.0.234 | 10.10.20.11 (VLAN 20) | Zabbix 7.0 server y web, MySQL |

- **El código ya tiene las IP futuras** (`terraform/variables.tf`), pero en el
  clúster los servidores siguen en las IP de la wifi: **las VLANs están a medias**
  (apartado 6).
- **NAT en los nodos:** la wifi no deja pasar MAC anidadas, así que el tráfico
  sale por el nodo (`scripts/configurar-nat.sh`). Ahora cubre `10.99.0.0/30`
  (salida de OPNsense) y `192.168.0.224/27` (servidores actuales).
- **HA y copias:** replicación ZFS cada 5 minutos pve1 ↔ pve3 con HA y reglas de
  afinidad estrictas; PBS en los 3 nodos (02:00 copia, 03:30 sincronización,
  RAID-Z1); `copia-mysql.sh` a las 01:30; informe de Zabbix a las 07:00.
- **Web publicada:** router (puerto público 58843) → pve3:8443 → ct-web:443
  (`scripts/publicar-web.sh`). Cuentas de WordPress: `admin` y `yara` (editora).

---

## 3. Mapa del código

### Terraform (`terraform/`): crea la infraestructura

Proveedor **bpg/proxmox 0.121** (`versions.tf`, `.terraform.lock.hcl`). Terraform
1.17. Usa recursos con nombres nuevos (`proxmox_download_file`,
`proxmox_replication`, `proxmox_haresource`, `proxmox_harule`,
`proxmox_network_linux_bridge`, `proxmox_storage_*`) y alguno clásico
(`proxmox_virtual_environment_container`, `proxmox_virtual_environment_vm`).

| Fichero | Qué define |
|---|---|
| `provider.tf` | Conexión con token de la API (`var.proxmox_api_token`, en `terraform.tfvars`, que no está aquí) |
| `variables.tf` | Todo lo configurable: `contedores` (nodo, vm_id, vlan, ip, ram, disco, nucleos), `vlans`, `opnsense`, `pbs`, `plantilla_lxc`… |
| `main.tf` | Plantilla LXC y los 4 contenedores (`servizo`), en `vmbr1` con su VLAN y pasarela `.1` de la VLAN |
| `almacenamento.tf` | `locals` (`nodos`, `servizos`), pool ZFS `datos` en los 3 nodos y almacenamiento `zfs-datos` |
| `alta-disponibilidade.tf` | Replicaciones al otro nodo de servicios, recursos de HA y reglas `preferir-pveN` (incluye OPNsense) |
| `copias.tf` | Los PBS como almacenamiento del clúster y la tarea `copia-diaria` |
| `rede.tf` | Puentes `vmbr1` (troncal con VLANs, puerto `enp0s8`) y `vmbr2` (10.99.0.1/30, salida de OPNsense) |
| `opnsense.tf` | ISO de OPNsense 26.7, VM 200, su replicación y HA (`var.opnsense_instalado` quita el DVD) |
| `outputs.tf` | `inventario_ansible` (genera `ansible/inventario.ini`) |
| `terraform.tfvars.example` | Plantilla de los datos secretos |

### Ansible (`ansible/`): configura los servidores

- `sitio.yml`: un play por servidor. `group_vars/all.yml`: dominio
  `castrocloud.lan`, `redes_internas`, versiones fijas de las imágenes Docker,
  ajustes de MySQL para poca RAM y **contraseñas con el lookup `password`**
  (se generan la primera vez en `ansible/segredos/`, que no está en git).
- Las IP de los servidores salen del inventario (`hostvars[...].ansible_host`):
  `ip_servizos`, `ip_nextcloud`, `ip_web`, `ip_zabbix`.
- Colecciones: `community.docker` y `community.general` (`requisitos.yml`).

| Rol | Servidor | Puntos clave |
|---|---|---|
| `comun` | todos | Docker CE del repo oficial; zabbix-agent2 con `HostMetadata=castrocloud` |
| `servizos` | ct-servizos | lldap y Bind9; `named.conf.j2` con `forward only; dnssec-validation no;` (por el doble NAT) |
| `nextcloud` | ct-nextcloud | `occ` configura `trusted_domains` (IP y nombre) y el LDAP contra lldap |
| `wordpress` | ct-web | WP-CLI instala en gl_ES; certificado propio con `openssl`; `nginx.conf` con dos `server` (80 y 443), `absolute_redirect off`, `limit_req` en `wp-login.php`, XML-RPC cerrado; `WORDPRESS_CONFIG_EXTRA` (WP_HOME según el host, `DISALLOW_FILE_EDIT`) |
| `zabbix` | ct-zabbix | API: contraseña, acción de autorregistro con plantillas, host de fábrica desactivado, macro de carga |
| `copias_mysql` | los 3 con MySQL | `copia-mysql.sh` en `/usr/local/sbin` y cron 01:30 |
| `informe` | ct-zabbix | `informe-zabbix.py` y su `.ini`, cron 07:00 |

**Patrones que hay que mantener:** idempotencia (`creates:`, `changed_when`,
comprobar antes de crear), `no_log: true` donde haya contraseñas, `$$` para
escapar `$` en los Compose (Docker interpola `$`), comentarios en gallego.

### Scripts (`scripts/`)

| Script | Dónde corre | Notas |
|---|---|---|
| `alta-cliente.sh` | Equipo de admin | lldap por GraphQL (curl, jq), contraseña con `lldap_set_password` por SSH, Nextcloud con `occ` por SSH; CSV en `altas/` |
| `crear-servidor-iaas.sh` | En un nodo (`ssh root@nodo 'bash -s' < script`) | Plantilla 900N desde Debian 13 cloud, clon ligado, cloud-init; **ya en VLAN 30** (vmbr1, tag 30, IP 10.10.30.100-199) |
| `copia-mysql.sh` | Cada servidor (cron) | Captura la salida antes de `grep -q` (por `pipefail`) |
| `informe-zabbix.py` | ct-zabbix | Solo biblioteca estándar; claves `system.cpu.util`, `vm.memory.util`, `vfs.fs.dependent.size[/,pused]` |
| `publicar-web.sh` | pve3 | nft: DNAT de un puerto a ct-web:443, masquerade para la red local, filtro del resto |
| `configurar-nat.sh` | pve1 y pve3 | Tabla nft `castrocloud_nat` y servicio systemd |
| `alta-editora-web.sh`, `novo-contrasinal-web.sh` | Equipo de admin | WP-CLI por SSH; la contraseña solo se muestra |
| `configurar-pbs.sh`, `probar-restauracion.sh`, `preparar-disco-externo.sh` | Nodos | Copias |
| `crear-nodo-proxmox.sh` / `.ps1`, `rede-laboratorio.sh` | Equipos anfitriones | Crear los nodos en VirtualBox |

### Otros

- `opnsense/LEEME.md`: instalación y configuración de OPNsense (en gallego).
- `documentos/`: el Word del proyecto y PDF de repaso (ver el apartado 7).

---

## 4. Cómo comprobar los cambios sin el clúster

Hazlo siempre antes de cada commit:

```bash
# Terraform (no necesita el clúster ni los secretos)
cd terraform && terraform init -backend=false && terraform fmt -check -recursive && terraform validate

# Ansible: sintaxis, con el inventario de ejemplo
cd ansible && ansible-galaxy collection install -r requisitos.yml
ansible-playbook -i inventario.exemplo.ini sitio.yml --syntax-check

# Bash y Python
bash -n scripts/*.sh
shellcheck scripts/*.sh            # si está instalado
python3 -m py_compile scripts/informe-zabbix.py
```

**Nunca** ejecutes aquí `terraform plan/apply`, `ansible-playbook` sin
`--syntax-check` ni los scripts contra IP reales: no hay clúster y fallarán.
Las plantillas Jinja (`*.j2`) y el `nginx.conf` revísalos a mano con cuidado:
el `--syntax-check` no las renderiza.

---

## 5. Cómo devolver el trabajo para aplicarlo en el PC de Eloy

1. Haz commits pequeños y claros (gallego, sin coautor) y súbelos.
2. **Anota en `CAMBIOS-PENDENTES.md`** (en la raíz) cada cambio que haya que
   aplicar en el clúster, con la orden exacta, el servidor y si corta algún
   servicio. Ejemplo:

   ```
   ## 2026-12-03 · Límite de subida en Nextcloud
   - Commit: abc1234
   - Aplicar: cd ansible && ansible-playbook sitio.yml --limit ct-nextcloud
   - Corte: ninguno (reinicia Nginx de Nextcloud)
   ```

3. Avisa en el chat de los cambios que **cortan servicio** (WordPress lo edita
   Yara desde fuera) o que **cambian IP o recrean recursos** en Terraform.
4. En el PC de Eloy, el Claude de allí hará `git pull`, leerá
   `CAMBIOS-PENDENTES.md`, lo aplicará en orden y vaciará las entradas aplicadas.

**Qué se aplica con qué:**

| Si cambias… | En el PC de Eloy se aplica con… |
|---|---|
| `terraform/*.tf` | `terraform plan` (revisar que no haya destroy inesperados) y `terraform apply`; si pve2 está apagado: `-refresh=false -target=RECURSO` |
| `ansible/**` | `ansible-playbook sitio.yml --limit SERVIDOR` |
| Script que instala Ansible (`copia-mysql.sh`, `informe-zabbix.py`) | Volver a lanzar su rol |
| Script que corre en un nodo | `ssh root@NODO 'bash -s' < scripts/SCRIPT.sh` (Eloy escribe la contraseña) |
| `opnsense/LEEME.md` | Lo hace Eloy a mano en la consola o la web de OPNsense |

---

## 6. Trabajo a medias: OPNsense y VLANs

| Red | Direcciones | Qué va |
|---|---|---|
| Administración (sin etiqueta) | 192.168.56.0/24 | OPNsense .2, PC de Eloy .1 |
| VLAN 10 Servizos | 10.10.10.0/24 | ct-nextcloud .11, ct-web .12, ct-servizos .13 |
| VLAN 20 Xestión | 10.10.20.0/24 | ct-zabbix .11 |
| VLAN 30 IaaS | 10.10.30.0/24 | Servidores de clientes .100-.199, aislados |
| Salida OPNsense | 10.99.0.0/30 | WAN .2, el nodo .1 hace NAT |

**Aplicado en el clúster:** `vmbr1` y `vmbr2`, VM 200 de OPNsense instalada en
disco (`opnsense_instalado = true`), NAT de salida, red «solo anfitrión».

**Falta** (pasos en `opnsense/LEEME.md`): consola de OPNsense (VLANs e IP), ruta
en el PC (`ip route add 10.10.0.0/16 via 192.168.56.2`), reglas web,
`terraform apply` completo + Ansible, publicar la web a través de OPNsense y
dejar el NAT de los nodos solo para `10.99.0.0/30`.

**Consecuencias en el código mientras tanto:**
- `alta-cliente.sh` tiene por defecto las IP de las VLANs: en el clúster actual
  se usa con `IP_SERVIZOS=192.168.0.233 IP_NEXTCLOUD=192.168.0.231`.
- `crear-servidor-iaas.sh` solo acepta IP de la VLAN 30. La versión para la wifi
  está en el commit `b3e0516` (`git show b3e0516:scripts/crear-servidor-iaas.sh`).
- `publicar-web.sh` apunta por defecto a `192.168.0.232`; con las VLANs se lanza
  con `DESTINO=10.99.0.2 PORTO_DESTINO=8443`.

---

## 7. El documento Word

- Fichero de trabajo: `documentos/CastroCloud - documento do proxecto.docx`.
  Es una **copia**: el original está en el PC de Eloy
  (`revisado/2026-11-22 - Documento con la maqueta…docx`). Si lo editas aquí,
  anótalo en `CAMBIOS-PENDENTES.md` para copiarlo de vuelta a esa ruta.
- **Redacción:** gallego, formal e impersonal. Datos de mercado o legales con
  fuente citada. Cifras inventadas: propuesta y aviso en el chat.
- **Formato:** mantener los estilos (`Heading2`-`Heading4`, `ListParagraph` con
  `numId 5`, tablas `TableGrid` con cabecera gris `F2F2F2`), **nada de
  resaltado** (ni amarillo ni turquesa), y al completar un apartado **quitar su
  bloque «Pendente»** (un párrafo en negrita «Pendente» seguido de viñetas con lo
  que falta). La forma fiable es editar `word/document.xml` con Python
  (zipfile) y comprobar que el XML sigue siendo válido.
- **Estado:** hechos los apartados 2, 3, 4 (4.1-4.5, con 4 diagramas PNG) y 5.2-5.4.
  Faltan 1, 5.1 (Gantt), 6 (empresa), 7 (presupuesto y viabilidad), 8
  (marketing), 9 (conclusiones), portada, bibliografía final y formato
  (Arial 11-12, márgenes 2,5 cm, interlineado 1-1,5, portada con título,
  autores y fecha). La parte técnica (4 y 5) debe ser la mitad del documento.
- Cifras ya aprobadas: 4.591 empresas objetivo en Galicia (INE DIRCE 2025),
  1 % del mercado ≈ 46 clientes, 50-200 GB por persona, tamaños S/M/L.

---

## 8. Errores que ya pasaron (no los repitas)

| Error | Lección |
|---|---|
| Bind SERVFAIL | Con doble NAT, DNSSEC falla: `dnssec-validation no` y `forward only` |
| Nextcloud «Trusted domain» | Añadir IP y nombre con `occ` |
| `keyctl` con token | Solo root puede: Docker va solo con `nesting` |
| 256 MB en ct-servizos | Docker no se instala: mínimo 512 MB |
| `grep -q` con `pipefail` | Corta la tubería y da error: guardar la salida antes |
| Nginx detrás de redirección de puertos | `absolute_redirect off`, o redirige al puerto interno |
| `occ ldap:check-user` | No registra al usuario nuevo: usar `occ ldap:search` |
| Group folders | El campo es `mountPoint`, no `mount_point` |
| `__pycache__` en git | Está en `.gitignore` |
| Terraform con pve2 apagado | Falla al leer su ZFS: `-refresh=false -target=` |
| Tokens del PBS | Solo tienen los permisos que comparten con su usuario |

---

## 9. Lo que no hay en este repositorio (y está bien)

`terraform/terraform.tfvars`, `terraform/*.tfstate`, `ansible/inventario.ini`,
`ansible/segredos/`, `altas/` y la clave SSH: están en el PC de Eloy y **no deben
llegar nunca aquí ni a GitHub**. Si Eloy te pide algo que los necesite (por
ejemplo, leer una contraseña), díselo y deja la tarea anotada para su PC.
