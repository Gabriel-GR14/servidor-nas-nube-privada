# Servidor NAS Nube Privada / Homelab Personal

## Descripción

Este proyecto documenta la creación y administración de un servidor NAS doméstico usando el sistema Ubuntu Server, orientado a la infraestructura, redes y administración de sistemas Linux para desplegar una nube privada usando NextCloud. El Servidor fue configurado desde cero, priorizando estabilidad y simplicidad, teniendo en cuenta los tres pilares de la seguridad de la información (Confidencialidad, Integridad y Disponibilidad).

## Hardware utilizado

- Motherboard: Asus Prime B460M-A R2.0
- CPU: Intel Celeron G5925
- RAM: 4 X 4 ADATA DDR4 (16GB)
- SSD: 240GB
- HDD: 2TB
- Fuente: CORSAIR CV450

## Objetivos del proyecto

- Armar Servidor físico entendiendo el funcionamiento del Hardware
- Implementar un Servidor NAS funcional sobre Linux Server
- Configurar acceso remoto seguro (SSH)
- Desarrollar criterio en diseño de infraestructura de redes
- Entender TCP/IP y DHCP
- Aplicar Modelo OSI
- Desplegar una Nube Privada (NextCloud)

---

## Configuración

## Instalación de Software

Iniciamos la BIOS del Servidor para colocar un Pendrive USB Booteable con la ISO de Ubuntu Server LTS, luego hacemos la instalación permanente del sistema operativo y finalmente quitamos el Booteable para iniciar con Linux Server.

## Acceso Remoto (SSH)

Pondremos en preparación el servicio SSH, se habilita el servicio SSH para la administración "headless" del servidor.

En consola verificamos el estado del servicio SSH:

```bash
sudo systemctl status ssh
```

![estadossh](img/estado_ssh_01.png)


Instalamos SSH:

```bash
sudo apt update
sudo apt install openssh-server -y
```

![instalarshh](img/instalar_ssh_02.png)


Habilitamos y activamos el servicio SSH:

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

![habilitarssh](img/habilitar_ssh_03.png)


Para conocer tu IP usa:

```bash
ip a
```

![verificarip](img/verificar_IP_04.png)


Ahora nos podremos conectar desde cualquier dispositivo de forma remota, en este caso usaremos PowerShell

```bash
ssh tu_user@tu_IP
```

![conectarssh](img/conectar_ssh_05.png)


Instalacion de herramientas necesarias

- Curl: Realiza solicitudes http/https
- Net-Tools: Incluyen comandos clásicos como (ifconfig, netstat, route, arp) permite configurar y administrar la red, permitiendo ver interfaces, tablas de enrutamiento, conexiones y estadísticas
- Htop: Es el monitor interactivo de los recursos de la CPU
- Git: Copia y Clona repositorios de código fuente

```bash
sudo apt install curl net-tools htop git -y
```

## Gestión de red (IP estática)

El protocolo de red DHCP asigna automáticamente direcciones IP dinámicas y de duración limitada a dispositivos que se conectan a una red. Para evitar que cambie la IP del Servidor haremos uso de IP estática

Primero identificamos nuestra interfaz de red con:

```bash
ip link show
```

![idred](img/identificar_interfazde_red_06.png)


Antes de pasar a la siguiente configuración debemos saber nuestro "gateway" que es la dirección IP de nuestro router, es decir, la puerta de enlace que actúa como punto de salida para el tráfico de datos.

```bash
ip route
```

Ingresamos al archivo de configuración netplan 
Una vez colocada la ruta "/etc/netplan/" hacer uso de TAB para autocompletar

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Dentro del archivo colocar:
 
ADVERTENCIA: Respetar tal cual los espacios en la configuración de este archivo

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - tu_ip_de_red/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
      routes:
        - to: 0.0.0.0/0
          via: tu_gateway
```

![configipestatica](img/config_ip_estatica_07.png)


Luego aplicamos los cambios con: 

Es posible que se cierre la conexión SSH, al volver abrir la conexión SSH colocar la IP estática

```bash
sudo netplan apply
```

Verificamos que haya conexión estable:

```bash
ping google.com
```

![comprobacionconexion](img/comprobacion_conexion_08.png)

---

## Configurar NextCloud

Instalación de Apache, PHP y MariaDB

- Apache: Es un Servidor Web que entrega paginas web y contenido a los navegadores a través de internet, gestionando las peticiones HTTP
- PHP: Se encarga de autenticación, permisos, subida y descarga de archivos, Apps, encriptación, etc
- MariaDB: Guarda todo lo importante en la base de datos, usuarios, contraseñas (hasheadas), metadatos, actividad, etc

### Instalar Apache

```bash
sudo apt install apache2 -y
```

luego verificamos su estado con:

```bash
sudo systemctl status apache2
```

![verificarapache](img/verificar_apache2_09.png)


### Instalar PHP

```bash
sudo apt install php php-gd php-mysql php-curl php-mbstring php-intl php-gmp php-bcmath php-xml php-imagick php-zip php-apcu php-json -y
```

Para verificar que PHP esta activo correctamente, creamos un archivo "info.php"

```bash
sudo nano /var/www/html/info.php
```

y luego dentro colocar:

```php
<?php
phpinfo();
?>
```

Visitamos la IP en el navegador "http://tu_ip/info.php" y veremos esto:

![verificarphp](img/verificacion_php_10.png)


### Instalar MariaDB

```bash
sudo apt install mariadb-server -y
```

Iniciar el asistente de MariaDB para asegurar su configuración

```bash
sudo mysql_secure_installation
```

![configmariadb](img/config_mariadb_11.png)


Marcar la primera opción como "no" y el resto "si"

Abrimos el editor de "mysql"

```bash
sudo mysql
```

Crear base de datos:

```sql
CREATE DATABASE nextcloud
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;

CREATE USER 'nextclouduser'@'localhost'
  IDENTIFIED BY 'tu_contraseña';

GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

### Descargar e instalar NextCloud en el Servidor

```bash
wget https://download.nextcloud.com/server/releases/latest.tar.bz2
```

Instalar bzip2 para la descompresión:

```bash
sudo apt install bzip2
```

Descomprimir el archivo

```bash
tar -xfj latest.tar.bz2
```

Mover el archivo "nextcloud" al Servidor Apache:

```bash
sudo mv nextcloud/ /var/www/
```

Luego vamos al directorio:

```bash
cd /var/www
```

![descomarchivo](img/descomprimir_archivo_y_mover_12.png)


NextCloud requiere que los archivos sean propiedad de Apache:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

Ajustamos permisos:

```bash
sudo chmod -R 775 /var/www/nextcloud
```

![permisos](img/comprobacion_permisos_13.png)


Creamos un archivo para configurar Nextcloud:

```bash
sudo nano /etc/apache2/sites-available/nextcloud.conf
```

Luego le colocamos el código:

```apache
<VirtualHost *:80>
    ServerName IP_DEL_SERVIDOR
    DocumentRoot /var/www/nextcloud

    <Directory /var/www/nextcloud>
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/nextcloud_error.log
    CustomLog ${APACHE_LOG_DIR}/nextcloud_access.log combined
</VirtualHost>
```

Habilitamos el sitio de NextCloud:

```bash
sudo a2ensite nextcloud.conf
```

Deshabilitamos el sitio por defecto:

```bash
sudo a2dissite 000-default.conf
```

Recargamos Apache:

```bash
sudo systemctl reload apache2
```

Luego hacemos un reseteo del servicio Apache para mostrar cambios:

```bash
sudo systemctl restart apache2
```

![habilitacionnextcloud](img/habilitacion_nextcloud_14.png)


### Visualización de NextCloud

Colocamos la IP de nuestro Servidor en el navegador "http://tu_ip" 

Visualizamos NextCloud:

![nextcloud](img/nextcloud_final.png)



## Nota Final

La implementación de este Servidor NAS demuestra que con hardware de consumo (ASUS/Intel) y software de código abierto (Ubuntu/Nextcloud), es posible alcanzar niveles de rendimiento y flexibilidad que superan a las soluciones comerciales cerradas. La modularidad de este sistema me permite escalar el almacenamiento hasta los 6 puertos SATA disponibles y seguir desplegando microservicios mediante contenedores, manteniendo siempre el control total sobre el flujo de información.
