---
title: Marco de Seguridad Integral para PYME
description: Diseño e implementación de una infraestructura de red segura, segmentada y monitorizada con software Open Source (pfSense, Docker, Wazuh SIEM, Suricata y TrueNAS ZFS).
sidebar:
  order: 1
  badge:
    text: TFG
    variant: success
---

Diseño e implementación de una arquitectura de seguridad perimetral, segmentación de red, despliegue contenerizado, monitorización SIEM/IDS y respaldo automatizado para **Consultoría Legal R&G** (PYME de 20 empleados con datos sensibles sujetos a RGPD y LOPDGDD).

> **Trabajo Fin de Grado (2º ASIR — ILERNA, mayo 2026)** · Autores: Pablo Calderón de Alba y Miguel González García.  
> [Descargar memoria técnica completa (PDF)](/contenido-tfg/01_Documento_TFG/PROY_PABLOCALDERON-MIGUELGONZALEZ.pdf)

---

## 1. Resumen Ejecutivo

### El problema
Las PYMES del sector legal manejan información crítica (datos fiscales, contratos, información personal y bancaria), pero suelen operar con **redes planas sin segmentación**, routers domésticos, servicios expuestos sin aislamiento, ausencia de copias de seguridad y cero visibilidad ante incidentes.

### La solución
Se diseñó e implementó una infraestructura basada en el principio de **Confianza Cero (Zero Trust)** y **denegación por defecto (*Default Deny*)** utilizando íntegramente herramientas **Open Source**, eliminando costes de licenciamiento (**0 € en software**, con un ahorro estimado superior al 50 % frente a soluciones comerciales equivalentes como Fortinet, Windows Server o Splunk).

* **Aislamiento total:** Segmentación lógica mediante VLANs (IEEE 802.1Q) y DMZ física dedicada en pfSense.
* **Despliegue reproducible:** Servicios web contenerizados con Docker Compose, *Docker Secrets* y límites de recursos.
* **Detección y auditoría:** Centralización de eventos con Wazuh SIEM/XDR y detección de intrusiones en red con Suricata IDS.
* **Continuidad del negocio:** Backups automatizados en modo **Pull** sobre SSH hacia TrueNAS con sistema de archivos ZFS.

---

## 2. Stack Tecnológico

| Capa | Tecnología | Función en la infraestructura |
| :--- | :--- | :--- |
| **Seguridad Perimetral** | **pfSense 2.7.2** | Firewall *Stateful*, enrutamiento inter-VLAN, NAT, Split DNS y *Egress Filtering* |
| **IDS en Red** | **Suricata** | Inspección de tráfico en interfaces LAN y DMZ con reglas ETOpen y Snort |
| **SIEM / XDR** | **Wazuh 4.14** | Recolección de eventos con agentes, detección de vulnerabilidades (CVE) y alertas |
| **Contenerización** | **Docker & Docker Compose** | Despliegue aislado de WordPress (PHP 8.3-Apache) y MySQL 8.4 en la DMZ |
| **Almacenamiento NAS** | **TrueNAS Community 25.10.3** | Repositorio de backups en ZFS con compresión LZ4, *Scrub* y *Snapshots* |
| **Sistemas Base** | **Ubuntu Server 24.04 LTS / Lubuntu** | Servidores en DMZ y SOC; clientes Linux con configuración de red Netplan |
| **Diseño y Simulación** | **Cisco Packet Tracer / VirtualBox** | Modelado previo de topología y validación completa en entorno virtualizado |

---

## 3. Arquitectura de Red y Segmentación

Todo el tráfico corporativo atraviesa el firewall **pfSense**, que dispone de tres interfaces físicas (**WAN**, **LAN** en modo *trunk* 802.1Q y **DMZ** físicamente aislada).

![Topología de red diseñada en Cisco Packet Tracer](../../../assets/tfg/diseno-final.png)

### Esquema de Direccionamiento IP y VLANs

| Segmento | Interfaz / VLAN | Subred | Propósito y Asignación |
| :--- | :--- | :--- | :--- |
| **Dirección** | VLAN 10 (`em1.10`) | `10.0.10.0/24` | Personal directivo y administración (DHCP) |
| **Empleados** | VLAN 20 (`em1.20`) | `10.0.20.0/24` | Puestos de trabajo estándar (DHCP) |
| **SOC / NAS** | VLAN 30 (`em1.30`) | `10.0.30.0/24` | Wazuh SIEM y TrueNAS (IP estática) |
| **DMZ Física** | `em2` (aislada) | `192.168.20.0/24` | Servidor web corporativo expuesto (IP estática) |
| **WAN** | `em0` (Puente) | `192.168.1.0/24` | Salida a Internet / frontera exterior |

### Políticas de Filtrado y Hardening Perimetral
* **Denegación por defecto:** Sin regla explícita, el tráfico entre VLANs y hacia sistemas internos queda bloqueado.
* **Egress Filtering en DMZ (`!RFC1918`):** El servidor web solo puede iniciar conexiones salientes hacia IPs públicas (actualizaciones), bloqueando cualquier movimiento lateral hacia `10.0.x.x` o `192.168.x.x`.
* **Split DNS:** Configurado en el *DNS Resolver* de pfSense para que los clientes internos resuelvan `www.consultoria.com` directamente hacia la IP privada de la DMZ (`192.168.20.10`), evitando la sobrecarga de *NAT Reflection*.
* **Aislamiento de Backups:** Mediante *Outbound Hybrid NAT*, se impide que TrueNAS tenga salida directa a Internet, reduciendo el riesgo de exfiltración.
* **Gestión segura:** Deshabilitada la cuenta `admin` por defecto en pfSense y bloqueado el acceso a la WebGUI desde la WAN y desde la VLAN 20.

![Configuración de interfaces VLAN en pfSense](../../../assets/tfg/config_vlan.png)

![Reglas de la interfaz DMZ en pfSense](../../../assets/tfg/reglas-dmz.png)

---

## 4. Servicios Web Contenerizados y Hardening (DMZ)

El servidor web se aloja en una máquina Ubuntu Server 24.04 LTS dentro de la DMZ física. En lugar de una instalación monolítica, la aplicación se orquesta con **Docker Compose** siguiendo buenas prácticas de seguridad y disponibilidad:

* **Gestión segura de credenciales:** Uso de **Docker Secrets** (`/run/secrets/`) para evitar contraseñas en texto plano en variables de entorno.
* **Aislamiento y tolerancia a fallos:** Red `bridge` dedicada, cuotas de CPU/RAM (`deploy.resources`) para evitar agotamiento del host y `healthcheck` con `depends_on: service_healthy`.
* **Persistencia:** Volúmenes con nombre (`wordpress-db-data` y `wordpress-site-data`) independientes del ciclo de vida del contenedor.

```yaml title="/opt/wordpress/compose.yaml"
services:
  db:
    image: mysql:8.4
    container_name: wp-mysql
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '0.9'
          memory: 512M
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp_user
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_root_password
      - db_password
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp-network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 40s

  wordpress:
    image: wordpress:php8.3-apache
    container_name: wp-site
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "80:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD_FILE: /run/secrets/db_password
      WORDPRESS_TABLE_PREFIX: rg_
    secrets:
      - db_password
    volumes:
      - wp_data:/var/www/html
    networks:
      - wp-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 20s
```

### Fortificación adicional del servidor y la aplicación
* **Acceso SSH endurecido:** Autenticación exclusiva mediante **claves RSA (4096 bits)**, `PermitRootLogin no` y `PasswordAuthentication no` en `/etc/ssh/sshd_config`.
* **Prevención de fuerza bruta:** Servicio **Fail2Ban** activo monitorizando intentos fallidos de acceso SSH.
* **Hardening de Apache y WordPress:** Bloqueo de `xmlrpc.php` y listado de directorios (`Options -Indexes`) en `.htaccess`, prefijo de tablas personalizado (`rg_`) y desactivación del editor interno de código (`define('DISALLOW_FILE_EDIT', true);` en `wp-config.php`).

![Contenedores Docker en estado healthy](../../../assets/tfg/contenedores-levantados.png)

![Servicio Fail2Ban activo en el servidor web](../../../assets/tfg/fail2ban.png)

---

## 5. Monitorización Centralizada (Wazuh SIEM + Suricata IDS)

Para garantizar la visibilidad de eventos críticos y dar soporte a los requisitos de notificación ante brechas del RGPD (72 horas), se desplegó **Wazuh 4.14** en la **VLAN 30** (`10.0.30.10`):

* **Arquitectura de almacenamiento:** Disco virtual separado de 50 GB montado en `/var` para evitar que la ingesta de logs sature la partición del sistema operativo.
* **Control de versiones:** Repositorio APT congelado en Manager y Agentes para evitar actualizaciones desatendidas incompatibles.
* **Vulnerability Detection:** Análisis automático de paquetes instalados frente a bases de datos CVE.
* **Inspección de red:** **Suricata** instalado en pfSense escuchando en **LAN** y **DMZ** con conjuntos de reglas **ETOpen** y **Snort**, detectando escaneos de puertos (`nmap`) y tráfico anómalo.

![Panel de detección de vulnerabilidades en Wazuh](../../../assets/tfg/panel-vuldetection.png)

![Alerta en Wazuh tras ejecución de sudo](../../../assets/tfg/sudo-wazuh.png)

![Alertas de Suricata en la interfaz DMZ](../../../assets/tfg/suricata-dmz.png)

---

## 6. Almacenamiento y Copias de Seguridad en Modo Pull (TrueNAS + ZFS)

Dado que las políticas de firewall prohíben que la DMZ inicie conexiones hacia la red interna, las copias de seguridad se implementaron bajo un modelo **Pull** desde **TrueNAS** (ubicado en la VLAN 30, `10.0.30.20`):

1. **Empaquetado en la DMZ (`cron` a las 19:23):** El servidor web ejecuta un script Bash que realiza un `mysqldump` en caliente leyendo la contraseña desde *Docker Secrets*, empaqueta los datos de WordPress, el `compose.yaml` y el volcado SQL con `tar -C` (rutas relativas limpias), ajusta permisos y elimina el `.sql` temporal.
2. **Recolección segura desde TrueNAS:** Una tarea **Rsync sobre SSH** (con par de claves RSA generado en TrueNAS) extrae el archivo comprimido hacia el dataset ZFS `/mnt/BACKUP-DMZ/DATA_DMZ`.
3. **Protección ZFS:** Compresión *inline* LZ4, verificación periódica de integridad (*Scrub*) y soporte para *Snapshots* inmutables frente a ransomware.

```bash title="/home/pablo/preparar_bachup.sh"
#!/bin/bash

DIR_YAML="/opt/wordpress"
DIR_DESTINO="/home/pablo/exportacion_truenas"
DB_SERVICE="db"
DB_NAME="wordpress"
ARCHIVO_FINAL="$DIR_DESTINO/wordpress_completo.tar.gz"

DB_ROOT_PASS=$(cat $DIR_YAML/secrets/db_root_password.txt)

mkdir -p $DIR_DESTINO

echo "1/3: Extrayendo base de datos..."
docker compose -f $DIR_YAML/compose.yaml exec -T $DB_SERVICE /usr/bin/mysqldump -u root -p"$DB_ROOT_PASS" $DB_NAME > $DIR_DESTINO/db_dump.sql

echo "2/3: Empaquetando volumenes y base de datos..."
sudo tar -czf $ARCHIVO_FINAL \
    -C /var/lib/docker/volumes/wordpress-site-data/ _data \
    -C $DIR_YAML compose.yaml \
    -C $DIR_DESTINO db_dump.sql

echo "3/3: Finalizando permisos..."
sudo chown pablo:pablo $ARCHIVO_FINAL
chmod 644 $ARCHIVO_FINAL
rm $DIR_DESTINO/db_dump.sql

echo "Backup completado con exito en $ARCHIVO_FINAL"
```

![Ejecución exitosa de la tarea Rsync Pull en TrueNAS](../../../assets/tfg/RSYNC-SUCCESS.png)

![Dataset DATA_DMZ en TrueNAS con el respaldo almacenado](../../../assets/tfg/dataset-truenas.png)

---

## 7. Validación, Troubleshooting y Líneas Futuras

### Matriz de Pruebas Ejecutadas

| ID | Prueba | Criterio de Éxito | Estado |
| :--- | :--- | :--- | :--- |
| **VAL-01** | Tráfico y Resolución | Entrega IP por DHCP (802.1Q) y resolución DNS efectiva | ✅ Éxito |
| **VAL-02** | Aislamiento DMZ | Tráfico entre red interna y DMZ restringido por reglas | ✅ Éxito |
| **VAL-03** | Seguridad Perimetral | Acceso WAN a WebGUI denegado, bloqueo inter-VLAN y SSH seguro | ✅ Éxito |
| **VAL-04** | Servicios DMZ (Web) | WordPress + MySQL operativos y accesibles desde WAN y LAN | ✅ Éxito |
| **VAL-05** | SIEM + IDS | Alertas en Wazuh (`sudo`) y detección de escaneo `nmap` en Suricata | ✅ Éxito |
| **VAL-06** | Backups Pull | Script automático vía `cron` y recolección Rsync SSH en TrueNAS | ✅ Éxito |
| **VAL-07** | Recuperación (RTO) | Procedimiento documentado de restauración (< 2 h teóricas) | 📝 Teórico |

![Validación de aislamiento inter-VLAN (ping bloqueado de VLAN 20 a VLAN 10)](../../../assets/tfg/verify-ping.png)

### Incidencia técnica resuelta (802.1Q en clientes Windows 11)
Durante las pruebas de segmentación en VirtualBox (sin switch físico gestionable), se detectó que los controladores genéricos de **Windows 11** descartan o bloquean el etiquetado VLAN 802.1Q a nivel de cliente (`Set-NetAdapter -VlanID`). Se documentó la limitación, se validó la segmentación mediante subinterfaces **Netplan** en **Lubuntu 24.04 LTS** y se especificó el uso de switches L2+ gestionables (puertos *Access/Trunk*) para el despliegue físico en producción.

### Evolución y mejoras propuestas
* **Alta disponibilidad perimetral:** Clúster activo/pasivo de pfSense mediante protocolo **CARP** y balanceo con **HAProxy**.
* **Prevención activa (IPS):** Evolucionar Suricata de modo alerta (IDS) a bloqueo automático (IPS) tras ajuste de falsos positivos.
* **Centralización total en Wazuh:** Desarrollar *decoders* personalizados para ingestar los logs nativos (*syslog*) de pfSense en el panel principal de Wazuh.
* **Acceso remoto seguro:** Despliegue de VPN (WireGuard / OpenVPN) en pfSense para teletrabajo.
