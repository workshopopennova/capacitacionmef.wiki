<h1>Entendimiento y visualización del proceso de instalación</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entender el proceso de instalación de la solución Red Hat Satellite así como el diseño sugerido para una correcta implementación.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Instalación de Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Validación de pre-requisitos para la instalación de Red Hat Satellite.(Teórico)
<br>- Instalación de Red Hat Satellite. (Demostración)
</p>
<p>
<strong>Laboratorios:</strong>
<br>- Instalación de Red Hat Satellite
</p>

# Validación de pre-requisitos para la instalación de Red Hat Satellite

Los siguientes requisitos se aplican al sistema operativo base:
* arquitectura x86_64
* La última versión de Red Hat Enterprise Linux 7 Server
* CPU de 4 núcleos a 2,0 GHz como mínimo
* Se requiere un mínimo de 20 GB de RAM para que el servidor satélite funcione. Además, también se recomienda un mínimo de 4 GB de RAM para SWAP. Es posible que el satélite que se ejecuta con menos RAM que el valor mínimo no funcione correctamente
* Un nombre de host único, que puede contener letras minúsculas, números, puntos (.) Y guiones (-)
* Una suscripción actual a Red Hat Satellite
* Acceso de usuario administrativo (root)
* Una máscara de sistema de 0022 (umask 0022)
* Resolución DNS completa registro A y PTR usando un nombre de dominio completamente calificado

NOTA: El servidor en el cual se instalara satellite deberá ser dedicado para este servicio.

**Requerimientos de almacenamiento**

| Directorio | Tamaño en instalacion | Tamaño en ejecucion|
| --- | --- | --- |
|/var/log/ |10 MB | 10 GB |
|/var/opt/rh/rh-postgresql12 | 100 MB | 20 GB |
| /usr | 3 GB | Not Applicable |
| /opt | 3 GB | Not Applicable |
| /opt/puppetlabs | 500 MB | Not Applicable |
| /var/lib/pulp/ | 1 MB | 300 GB |
|/var/lib/qpidd/ | 25 MB | Not Applicable|

**Directrices para sistema de archivos**
* Utilice el sistema de archivos XFS para Red Hat Satellite 6 porque no tiene las limitaciones de inodo que tiene ext4. Debido a que Satellite Server usa muchos enlaces simbólicos, es probable que su sistema se quede sin inodos si usa ext4 con su configuracion por defecto.
* No use NFS con MongoDB porque MongoDB no usa I/O convencional para acceder a archivos de datos y ocurren problemas de rendimiento cuando tanto los archivos de datos como los archivos de diario están alojados en NFS. Si es necesario para usar NFS, monte el volumen con las siguientes opciones en el archivo /etc/fstab: bg, nolock y noatime.
* No utilice NFS para el almacenamiento de datos de Pulp. El uso de NFS para Pulp tiene un impacto negativo en el rendimiento de la sincronización de contenido.
* Do not use the GFS2 file system as the input-output latency is too high.

**Almacenamiento de archivos de log**
* Los archivos de log son escritos en `/var/log/messages/`, `/var/log/httpd/`, and `/var/lib/foreman-proxy/openscap/content/`

NOTA: La cantidad exacta de almacenamiento que necesita para los mensajes de registro depende de su instalación y configuración

**Navegadores soportados**
Satellite soporta versiones recientes de: Firefox y Google Chrome.


*El tamaño del tiempo de ejecución se midió con los repositorios de Red Hat Enterprise Linux 6, 7 y 8 sincronizados.

**Requerimientos de puertos y firewall**

Puertos para la comunicación de satélite a Red Hat CDN
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Servicios de administración de suscripción (access.redhat.com) y conexión a Red Hat CDN (cdn.redhat.com).|

Puertos para el acceso de la interfaz de usuario basada en navegador al satélite
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Acceso a la interfaz de usuario basada en navegador para Satellite.|
| 80 | TCP |HTTP|Redirección a HTTPS para acceder a la interfaz de usuario web a satélite (opcional).|

Puertos para la comunicación de cliente a satélite
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 80 | TCP |HTTP|Anaconda, yum, para obtener certificados, plantillas de Katello y para descargar el firmware de iPXE.|
| 443 | TCP |HTTPS|Servicios de administración de suscripción, yum, servicios de telemetría y para la conexión al agente de Katello.|
| 5646 | TCP |AMQP|El enrutador de despacho Capsule Qpid al enrutador de despacho Qpid en Satellite.|
| 5647 | TCP |AMQP|Agente de Katello para comunicarse con el enrutador de despacho Qpid de Satellite.|
| 8000 | TCP |HTTP|Anaconda para descargar plantillas kickstart a hosts y para descargar firmware iPXE.|
| 8140 | TCP |HTTPS|Conexiones de Puppet agent a Puppet master.|
| 9090 | TCP |HTTPS|Envío de informes SCAP a la cápsula integrada, para la imagen de descubrimiento durante el aprovisionamiento para comunicarse con Satellite Server y copiar las claves SSH para la configuración de ejecución remota (Rex).|
| 7 | TCP,UDP |ICMP|DHCP externo en una red de cliente a satélite, ICMP ECHO para verificar que la dirección IP esté libre (opcional).|
| 53 | TCP,UDP |DNS| Consultas de DNS del cliente al servicio de DNS cápsula integrado de un satélite (opcional).|
| 67 | UDP |DHCP| Transmisiones de cápsula integradas de cliente a satélite, transmisiones DHCP para aprovisionamiento de clientes desde una cápsula integrada de satélite (opcional).|
| 69 | UDP |TFTP| Clientes que descargan archivos de imagen de arranque PXE desde una cápsula integrada de satélites para aprovisionamiento (opcional).|
| 5000 | TCP|HTTPS| Connection to Katello for the Docker registry (Optional).|


Puertos para comunicación satélite a cápsula
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Conexiones al servidor Pulp en la cápsula.|
| 9090 | TCP |HTTPS|Conexiones al proxy en la cápsula.|
| 80| TCP |HTTP|Descarga de un disco de arranque (opcional)

Puertos de red opcionales
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 22 | TCP |SSH|Comunicaciones basadas en satélite y cápsula, para ejecución remota (Rex) y Ansible.|
| 443 | TCP |HTTPS|Comunicaciones basadas en satélites, para recursos informáticos de vCenter.|
| 5000| TCP |HTTP|Comunicaciones por satélite, para recursos informáticos en OpenStack o para ejecutar contenedores.|
|22,16514| TCP |SSH,SSL/TLS|Comunicaciones por satélite, para recursos informáticos en libvirt.|
|389,636|TCP|LDAP,LDAPS|Comunicaciones satellite, para LDAP y fuentes de autenticación LDAP seguras.|
|5900 to 5930|TCP|SSL/TLS|Comunicaciones satellite, para la consola NoVNC en la interfaz de usuario web a los hipervisores.|

# Instalación de Red Hat Satellite. (Demostración)
**Verificando conectividad y resolución DNS**
```
[root@satellite ~]# ping -c1 localhost
```
```
[root@satellite ~]# ping -c1 $(hostname -f)
```
```
[root@satellite ~]# ping -c1 $(hostname -s)
```
```
[root@satellite ~]# nslookup satellite.opennova.pe
Server:         192.168.0.120
Address:        192.168.0.120#53

Name:   satellite.opennova.pe
Address: 192.168.0.140
```
```
[root@satellite ~]# nslookup 192.168.0.140
140.0.168.192.in-addr.arpa      name = satellite.opennova.pe
```

Es buena idea indicar en el archivo /etc/hosts
<br>**\<IP\> \<FQDN Satellite\> \<Short name Satellite\>**
```
192.168.0.140 satellite.opennova.pe satellite
```

**Particionamiento Red Hat Satellite**

Revisar el particionamiento de instalación del sistema operativo.

```
[root@satellite ~]# df -h
Filesystem                       Size  Used Avail Use% Mounted on
devtmpfs                         5.8G     0  5.8G   0% /dev
tmpfs                            5.8G     0  5.8G   0% /dev/shm
tmpfs                            5.8G  8.9M  5.8G   1% /run
tmpfs                            5.8G     0  5.8G   0% /sys/fs/cgroup
/dev/mapper/vg_00-root            30G  1.2G   29G   4% /
/dev/mapper/vg_00-var             10G   92M   10G   1% /var
/dev/mapper/vg_00-home           5.0G   33M  5.0G   1% /home
/dev/mapper/vg_00-opt             10G   33M   10G   1% /opt
/dev/mapper/vg_00-tmp            5.0G   33M  5.0G   1% /tmp
/dev/mapper/vg_00-var_log         10G   37M   10G   1% /var/log
/dev/mapper/vg_00-var_log_audit  5.0G   33M  5.0G   1% /var/log/audit
/dev/mapper/vg_00-var_tmp        5.0G   33M  5.0G   1% /var/tmp
/dev/sda1                       1014M  150M  865M  15% /boot
tmpfs                            1.2G     0  1.2G   0% /run/user/0

```

```
[root@satellite ~]# fdisk -l /dev/sda

Disk /dev/sda: 107.4 GB, 107374182400 bytes, 209715200 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x000d6e2f

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *        2048     2099199     1048576   83  Linux
/dev/sda2         2099200   186664959    92282880   8e  Linux LVM
```

```
[root@satellite ~]# pvs;vgs;lvs
  PV         VG    Fmt  Attr PSize  PFree
  /dev/sda2  vg_00 lvm2 a--  88.00g 4.00m
  VG    #PV #LV #SN Attr   VSize  VFree
  vg_00   1   9   0 wz--n- 88.00g 4.00m
  LV            VG    Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  home          vg_00 -wi-ao----  5.00g
  opt           vg_00 -wi-ao---- 10.00g
  root          vg_00 -wi-ao---- 30.00g
  swap          vg_00 -wi-ao----  8.00g
  tmp           vg_00 -wi-ao----  5.00g
  var           vg_00 -wi-ao---- 10.00g
  var_log       vg_00 -wi-ao---- 10.00g
  var_log_audit vg_00 -wi-ao----  5.00g
  var_tmp       vg_00 -wi-ao----  5.00g
```

Revisar si tenemos disco disponible para el particionamiento de Red Hat Satellite
```
[root@satellite ~]# fdisk -l /dev/sdb

Disk /dev/sdb: 274.9 GB, 274877906944 bytes, 536870912 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

Crear particionamiento para Red Hat Satellite
* Crear una particion sobre el disco /dev/sdb que tome toda la capacidad, este disco será /dev/sdb1

```
[root@satellite ~]# fdisk /dev/sdb
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0x9aa07097.

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p):
Using default response p
Partition number (1-4, default 1):
First sector (2048-536870911, default 2048):
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-536870911, default 536870911):
Using default value 536870911
Partition 1 of type Linux and of size 256 GiB is set

Command (m for help): p

Disk /dev/sdb: 274.9 GB, 274877906944 bytes, 536870912 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x9aa07097

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1            2048   536870911   268434432   83  Linux

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
```
```
[root@satellite ~]# partprobe
```
```
[root@satellite ~]# cat /proc/partitions
major minor  #blocks  name

   8        0  104857600 sda
   8        1    1048576 sda1
   8        2   92282880 sda2
   8       16  268435456 sdb
   8       17  268434432 sdb1
  11        0    1048575 sr0
 253        0   31457280 dm-0
 253        1    8388608 dm-1
 253        2    5242880 dm-2
 253        3   10485760 dm-3
 253        4   10485760 dm-4
 253        5   10485760 dm-5
 253        6    5242880 dm-6
 253        7    5242880 dm-7
 253        8    5242880 dm-8
```
* Crear un volumen físico utilizando la particion /dev/sdb1

```
[root@satellite ~]# pvcreate /dev/sdb1
  Physical volume "/dev/sdb1" successfully created.
```
* Crear un volumen de grupo vg_01 que utilice el volumen físico /dev/sdb1
```
[root@satellite ~]# vgcreate vg_01 /dev/sdb1
  Volume group "vg_01" successfully created
```
* Crear los volúmenes lógicos **var_lib_qpidd**, **var_lib_pulp**, **var_opt_rh_rh_postgresql12**
```
[root@satellite ~]# lvcreate -L 5G -n var_lib_qpidd vg_01
  Logical volume "var_lib_qpidd" created.
```
```
[root@satellite ~]# lvcreate -L 20G -n var_opt_rh_rh_postgresql12 vg_01
  Logical volume "var_opt_rh_rh_postgresql12" created.
```
```
[root@satellite ~]# lvcreate -L 230G -n var_lib_pulp vg_01
  Logical volume "var_lib_pulp" created.
```

* Formatear particiones lógicas con XFS y crear puntos de montaje
```
[root@satellite ~]# mkfs.xfs /dev/vg_01/var_lib_qpidd
Discarding blocks...Done.
meta-data=/dev/vg_01/var_lib_qpidd isize=512    agcount=4, agsize=327680 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0, sparse=0
data     =                       bsize=4096   blocks=1310720, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
```
```
[root@satellite ~]# mkfs.xfs /dev/vg_01/var_opt_rh_rh_postgresql12
Discarding blocks...Done.
meta-data=/dev/vg_01/var_opt_rh_rh_postgresql12 isize=512    agcount=4, agsize=1310720 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0, sparse=0
data     =                       bsize=4096   blocks=5242880, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0

```
```
[root@satellite ~]# mkfs.xfs /dev/vg_01/var_lib_pulp
Discarding blocks...Done.
meta-data=/dev/vg_01/var_lib_pulp isize=512    agcount=4, agsize=15073280 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0, sparse=0
data     =                       bsize=4096   blocks=60293120, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal log           bsize=4096   blocks=29440, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
```
```
[root@satellite ~]# mkdir -p /var/lib/qpidd /var/lib/pulp /var/opt/rh/rh-postgresql12
```
```
[root@satellite ~]# blkid
/dev/sda1: UUID="461edb3f-bc85-4cd4-a85d-17038d909d87" TYPE="xfs"
/dev/sda2: UUID="RKbFEL-triL-iFu7-4rpg-SfYJ-jNkx-Ij87NL" TYPE="LVM2_member"
/dev/sdb1: UUID="JuMgww-CVmo-CidJ-5kD3-lKDY-NVHN-Jl179Y" TYPE="LVM2_member"
/dev/mapper/vg_00-root: UUID="ec0cbe9f-4ad1-4c9a-818f-a128c513e588" TYPE="xfs"
/dev/mapper/vg_00-swap: UUID="f446f732-e170-4d24-80be-15061fd23003" TYPE="swap"
/dev/mapper/vg_00-home: UUID="78b306a0-d024-4300-8a2d-dd9836652c57" TYPE="xfs"
/dev/mapper/vg_00-opt: UUID="8d16bb25-aef6-4b18-86d1-871ab8cb1cc9" TYPE="xfs"
/dev/mapper/vg_00-var: UUID="ff771305-613c-4a40-be4a-a14388bd2b2d" TYPE="xfs"
/dev/mapper/vg_00-var_log: UUID="3fb5868c-0962-4433-aab3-4ac34e4e20ef" TYPE="xfs"
/dev/mapper/vg_00-var_log_audit: UUID="2118df01-eb3b-41f3-aaf4-0ada5740867d" TYPE="xfs"
/dev/mapper/vg_00-tmp: UUID="1b20dc3b-54dc-48b1-bcb6-1dd09336104c" TYPE="xfs"
/dev/mapper/vg_00-var_tmp: UUID="17c2998e-0d8b-446f-885c-9f4113617e11" TYPE="xfs"
/dev/mapper/vg_01-var_lib_qpidd: UUID="d0a1b9d6-9ef0-4486-b97f-ae84978a71aa" TYPE="xfs"
/dev/mapper/vg_01-var_opt_rh_rh_postgresql12: UUID="a16e1880-1704-4456-9349-fc8769137a5c" TYPE="xfs"
/dev/mapper/vg_01-var_lib_pulp: UUID="ce7bec40-ab61-4356-b7f6-5b3980bf7026" TYPE="xfs"
```
* Edite finalmente el archivo /etc/fstab y monte persistentemente los nuevos archivos de sistema

Utilizando el editor vi en linux agregar las siguientes líneas al final del archivo
```
[root@satellite ~]# vi /etc/fstab
...
###RED HAT SATELLITE
/dev/mapper/vg_01-var_lib_qpidd /var/lib/qpidd xfs defaults 0 0
/dev/mapper/vg_01-var_opt_rh_rh_postgresql12 /var/opt/rh/rh-postgresql12 xfs defaults 0 0
/dev/mapper/vg_01-var_lib_pulp /var/lib/pulp xfs defaults 0 0
```

Para grabar presionar 2 veces la tecla de escape, seguido de :wq
```
[root@satellite ~]# mount -a
```
```
[root@satellite ~]#  df -h
Filesystem                                    Size  Used Avail Use% Mounted on
devtmpfs                                      5.8G     0  5.8G   0% /dev
tmpfs                                         5.8G     0  5.8G   0% /dev/shm
tmpfs                                         5.8G  8.9M  5.8G   1% /run
tmpfs                                         5.8G     0  5.8G   0% /sys/fs/cgroup
/dev/mapper/vg_00-root                         30G  1.2G   29G   4% /
/dev/mapper/vg_00-var                          10G   92M   10G   1% /var
/dev/mapper/vg_00-home                        5.0G   33M  5.0G   1% /home
/dev/mapper/vg_00-opt                          10G   33M   10G   1% /opt
/dev/mapper/vg_00-tmp                         5.0G   33M  5.0G   1% /tmp
/dev/mapper/vg_00-var_log                      10G   37M   10G   1% /var/log
/dev/mapper/vg_00-var_log_audit               5.0G   33M  5.0G   1% /var/log/audit
/dev/mapper/vg_00-var_tmp                     5.0G   33M  5.0G   1% /var/tmp
/dev/sda1                                    1014M  150M  865M  15% /boot
tmpfs                                         1.2G     0  1.2G   0% /run/user/0
/dev/mapper/vg_01-var_lib_qpidd               5.0G   33M  5.0G   1% /var/lib/qpidd
/dev/mapper/vg_01-var_opt_rh_rh_postgresql12   20G   33M   20G   1% /var/opt/rh/rh-postgresql12
/dev/mapper/vg_01-var_lib_pulp                230G   33M  230G   1% /var/lib/pulp
```


**Habilitación de conexiones de un cliente a un servidor satélite**
```
[root@satellite ~]# firewall-cmd \
--add-port="80/tcp" --add-port="443/tcp" \
--add-port="5647/tcp" --add-port="8000/tcp" \
--add-port="8140/tcp" --add-port="9090/tcp" \
--add-port="53/udp" --add-port="53/tcp" \
--add-port="67/udp" --add-port="69/udp" \
--add-port="5000/tcp"
```
```
[root@satellite ~]# firewall-cmd --runtime-to-permanent
```
```
[root@satellite ~]# firewall-cmd --list-all
```
<br>**Instalacion Online**

**Registrarse y asociarse una suscripcion valida
```
[root@satellite ~]# subscription-manager register
Registering to: subscription.rhsm.redhat.com:443/subscription
Username:
Password:
```
```
[root@satellite ~]# subscription-manager attach --auto
```
**Habilitación de los siguientes repositorios:**
```
[root@satellite ~]# subscription-manager repos --enable=rhel-7-server-rpms \
--enable=rhel-7-server-satellite-6.10-rpms \
--enable=rhel-7-server-satellite-maintenance-6-rpms \
--enable=rhel-server-rhscl-7-rpms \
--enable=rhel-7-server-ansible-2.9-rpms
```
**Borrar metadata yum**
```
[root@satellite ~]# yum clean all
```
**Verificar repositorios configurados**
``` 
[root@satellite ~]# yum repolist enabled
```

**Realizar una lista de paquetes necesarios para la administración de la maquina virtual.**
```
[root@satellite ~]# yum install sos git net-tools bind-utils vim mlocate chrony
```

**NOTA: Si necesita instalar algún paquete adicional como bash-completion, dig, net-tools, git, vim, entre otros necesarios para su administración realizarlo antes de la instalación y configuración del producto**

**Actualizar el sistema en conjunto y reiniciar**
```
[root@satellite ~]# yum update
```
```
[root@satellite ~]# reboot
```
**Instalar paquetes de instalación para Red Hat Satellite**
``` 
[root@satellite ~]# yum install satellite
```
**Instalar Red Hat Satellite**
```
[root@satellite ~]# satellite-installer --scenario satellite \
--foreman-initial-organization "initial_organization_name" \
--foreman-initial-location "initial_location_name" \
--foreman-initial-admin-username admin_user_name \
--foreman-initial-admin-password admin_password
```
```
satellite-installer --scenario satellite \
--foreman-initial-admin-username admin \
--foreman-initial-admin-password redhat
```

**Nota: Para evitar problemas de perdida de conectividad hacia la terminar virtual se recomienda ejecutar el procedimiento de instalación por screen**
<br>**Instalar screen**
```
[root@satellite ~]# yum install -y screen
```
**Generar un alias de conexión screen**
```
[root@satellite ~]# screen -S jaime 
```
**Listar conexión screen, identificar el id ejemplo: 3081**
```
[root@satellite ~]# screen -ls
There is a screen on:
        3081.jaime      (Attached)
1 Socket in /var/run/screen/S-root.
```
**En caso de des-conexión abrir otro terminal y ejecutar el comando indicado para restablecer la conexión, recordar poner el id que se genere en su terminal**
```
[root@satellite ~]# screen -r 3081
```

### **Instalacion offline**

Validar que el cliente tenga el repositorio local para Red Hat Enteprise Linux 7.9
```
[root@satellite ~]# cat /etc/yum.repos.d/rhel.repo
[rhel]
name=rhel
enabled=1
baseurl=ftp://classroom.opennova.pe/rhel7
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[selinux]
name=selinux
enabled=1
baseurl=ftp://classroom.opennova.pe/selinux
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```
```
[root@satellite ~]# yum repolist
```
Es buena idea indicar el el archivo /etc/hosts
<br>**\<IP\> \<FQDN Satellite\> \<Short name Satellite\>**
<br>**NOTA: Utilizar las ips y nombres dns asignados**
```
192.168.100.11 server01.opennova.pe server01
```

Instalar paquetes necesarios para su administracion
```
[root@satellite ~]# yum install sos wget git bind-utils net-tools vim mlocate chrony screen bash-completion selinux-policy -y
[root@satellite ~]# vi /etc/chrony.conf
server 192.168.100.200 iburst
[root@satellite ~]# systemctl restart chronyd
[root@satellite ~]# systemctl enable chronyd
[root@satellite ~]# chronyc sources

```

```
[root@satellite ~]# firewall-cmd \
--add-port="80/tcp" --add-port="443/tcp" \
--add-port="5647/tcp" --add-port="8000/tcp" \
--add-port="8140/tcp" --add-port="9090/tcp" \
--add-port="53/udp" --add-port="53/tcp" \
--add-port="67/udp" --add-port="69/udp" \
--add-port="5000/tcp"
```
```
[root@satellite ~]# firewall-cmd --runtime-to-permanent
```
```
[root@satellite ~]# firewall-cmd --list-all
```
```
[root@satellite ~]# rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[root@satellite ~]# wget ftp://classroom.opennova.pe/instaladores/sat610.iso
[root@satellite ~]# mkdir /mnt/sat610
[root@satellite ~]# mount /root/sat610.iso /mnt/sat610
[root@satellite ~]# cd /mnt/sat610; ./install_packages
[root@satellite ~]# satellite-installer --scenario satellite --help
[root@satellite ~]# satellite-installer --scenario satellite \
--foreman-initial-admin-username admin \
--foreman-initial-admin-password redhat
```

Ingresar a la url `https://satellite.opennova.pe`
<br>usuario: **admin**
<br>password: **redhat**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat200-1.PNG?raw=true" width="800" height="400"></p>

Una vez indicada las credenciales podremos logearnos y accesar al dashboard de satellite
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat201-1.PNG?raw=true" width="800" height="400"></p>

**Instalar software adicional posterior a la instalacion**
```
[root@satellite ~]# foreman-maintain packages install tree
```
NOTA: Foreman bloquea la instalación post-instalación para evitar que se instalen paquetes que hagan conflicto con satellite, pero si se necesita instalar alguna herramienta para la administración y/o resolución de problemas este lo hará con el comando indicado. Tomar en cuenta que cada instalación hará que satellite valide su integridad por lo que posterior a la instalación el reiniciara los servicios y verificara sus componentes.

<br>**Extras**
<br>**Hammer Authentication Session**
```
[root@satellite ~]# vim /root/.hammer/cli.modules.d/foreman.yml
```
<br>Agregar el parámetro **:use_sessions:** true como se muestra en la siguiente imagen
```
[root@satellite ~]# cat /root/.hammer/cli.modules.d/foreman.yml
:foreman:
  :use_sessions: true
  # Credentials. You'll be asked for the interactively if you leave them blank here
  :username: 'admin'
  :password: 'redhat'

  # Check API documentation cache status on each request
  :refresh_cache: false

  # API request timeout in seconds, set -1 for infinity
  :request_timeout: 120
```
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
```
[root@satellite ~]# hammer auth status
Session exists, currently logged in as 'admin'.
```
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION | LABEL
---|----------------------|----------------------|-------------|---------------------
1  | Default Organization | Default Organization |             | Default_Organization
3  | Opennova             | Opennova             |             | ON
---|----------------------|----------------------|-------------|---------------------
```
```
[root@satellite ~]# hammer settings list | grep ^idle_timeout
idle_timeout                                           | Idle timeout                                                | 60                                                                               | Log out idle users after a certain number of minutes
```
**Cambiar el tiempo de sesión de 60 minutos a 30 minutos**
```
[root@satellite ~]# hammer settings set --name idle_timeout --value 30
Setting [idle_timeout] updated to [30].
```
```
[root@satellite ~]# hammer settings list | grep ^idle_timeout
idle_timeout                                           | Idle timeout                                                | 30                                                                               | Log out idle users after a certain number of minutes
```
**Revisar el estado de los servicios principales o core de Satellite**
```
[root@satellite ~]# hammer ping
database:
    Status:          ok
    Server Response: Duration: 0ms
candlepin:
    Status:          ok
    Server Response: Duration: 16ms
candlepin_auth:
    Status:          ok
    Server Response: Duration: 14ms
pulp:
    Status:          ok
    Server Response: Duration: 51ms
pulp_auth:
    Status:          ok
    Server Response: Duration: 19ms
foreman_tasks:
    Status:          ok
    Server Response: Duration: 4ms
```

**Gestionar los servicios de red hat satellite**

Listar servicios Red Hat Satellite
```
[root@satellite ~]# satellite-maintain service list
```
Listar estado Red Hat Satellite
```
[root@satellite ~]# satellite-maintain service status
```
Parar servicios Red Hat Satellite
```
[root@satellite ~]# satellite-maintain service stop
```
Reiniciar servicios Red Hat Satellite
```
[root@satellite ~]# satellite-maintain service restart
```
Hacer una revision de salud de Red Hat Satellite
```
[root@satellite ~]# satellite-maintain health check
```

**Configurar mensaje personalizado para pagina de Login**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat202-1.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat203-12.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat204-3.png?raw=true"width="800" height="400"></p>

**Resetear el password del Administrador**
Generar una contraseña aleatoria
```
[root@satellite ~]# foreman-rake permissions:reset
Reset to user: admin, password: zaJxRftxb7Gbvca
```
**Ingresar con el password y cambiar por uno nuevo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat205-1.png?raw=true"width="800" height="400"></p>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat206-1.png?raw=true"width="800" height="400"></p>

**Asignar una contraseña nueva**
```
[root@satellite ~]# foreman-rake permissions:reset password=redhat123
```

# Laboratorio: Instalando Red Hat Satellite

<br>**1. Instalar Red Hat Satellite utilizando el procedimiento INSTALACIÓN OFFLINE**
<br>- Utilizar el procedimiento indicado en la explicación.
<br>- Una vez finalizada la instalación logearse con el usuario: admin password: redhat
<br>- Post-instalación instalar el paquete bind-utils
<br>**2. Configurar el cliente hammer**
<br>- Configurar hammer para que utilice sesiones **:use_sessions:**
<br>- Logearse al satellite por la herramienta hammer utilizando **hammer auth login basic**
<br>- Setear el timeout de sesión a 30 minutos
<br>- Validar por hammer los servicios principales
<br>- Utilizar satellite-maintain service para listar, ver el estado y reiniciar los servicios de satellite.
<br>- Configurar un mensaje de inicio de sesión que diga la frase: "Red Hat Satellite MEF"
<br>- Cambiar la contraseña del usuario admin por los 2 métodos: Con el uso de clave autogeneradas luego cambiarlo por la GUI y luego cambiarla indicando el password exacto que debe tener.

<p><br><a href="sat">volver</a></p>