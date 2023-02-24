<h1>Gestión de Almacenamiento Basico</h1>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel022.png?raw=true"width="800" height="400"></p>

**Meta:**
  * Entender los conceptos necesarios para la administración del almacenamiento en un sistema operativo Linux.

**Objetivos:** 
  * Entender el procedimiento para administrar particiones Linux y Swap.

**Secciones:**
  * Configuración de particionamiento Linux. (Teoría - Demostración)
  * Configuración de particionamiento Swap. (Teoría - Demostración)

**Laboratorio:**
  * Controlando particiones Linux y  Swap.


# Configuración de particionamiento Linux. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de particionamiento Linux mediante el uso de la linea de comandos.

## Particiones, Sistemas de Archivos y puntos de montaje (Teoría - Demostración)
La partición permite dividir el disco duro en varias particiones lógicas, las cuales luego podrán ser formateadas con un formato de archivos especifico dependiendo del propósito del mismo. 

Esta division proporciona numerosas ventajas como:

* Limitar espacio disponible para aplicaciones y/o usuarios y/o sistema operativo.
* Asegurar particionamientos del sistema operativo y/o aplicaciones.
* Crear recursos dedicados para  intercambio (swap) de memoria.
* Limitar el uso del espacio de disco para mejorar el rendimiento.
* Destinar recursos para copias de seguridad.

### Esquema de particiones
Existen 2 esquemas de particiones que podemos utilizar en Linux, estas son:

**Esquema de partición MBR**
* Estándar en los sistemas que ejecutan el firmware del BIOS.
* Soporta como máximo 4 particiones primarias.
* Permite extender el disco y utilizar un máximo de 15 particiones lógicas.
* Soporta hasta 2^32 x 512 = 2.19Tb utilizando 512byte sectors
* Sistemas de 32-bit y 64-bit 

**Esquema de partición GPT**
* Estándar en los sistemas que ejecutan el firmware del UEFI.
* Soporta como máximo 128 particiones primarias.
* Soporta hasta 2^64 x 512 = 9.4Zb
* Solo sistemas de 64 bits

<br>

**Cuadro comparativo MBR vs GPT**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel022-1.png?raw=true"width="800" height="600"></p>

### Comandos de almacenamiento

Para mostrar información general de los dispositivos del sistema, en potencia de 1024, ejecutar:
```
[root@server ~]# df -h
```

Para mostrar información general de los dispositivos del sistema, en potencia de 1000 (Sistema Internacional), ejecutar:
```
[root@server ~]# df -H
```

Para mostrar información general de inodos del sistema.
```
[root@server ~]# df -i
```

Para obtener información del espacio utilizado, ejecutar:
```
[root@server ~]# du -sh /recurso
```

Para enumerar los dispositivos de bloque, ejecutar:
```
[root@server ~]# lsblk
```
```
[root@server ~]# blkid
```

Para ver los recursos montados en el sistema, ejecutar:
```
[root@server ~]# mount
```

Para montar un recurso de almacenamiento en el sistema, ejecutar:
```
[root@server ~]# mount /dev/<device> /<mount_point>
```

Para desmontar un recurso de almacenamiento en el sistema, ejecutar:
```
[root@server ~]# umount /<mount_point>
```

Para listar información de un dispositivo, ejecutar:
```
[root@server ~]# fdisk -l /dev/sda
```
```
[root@server ~]# gdisk -l /dev/sda
```
```
[root@server ~]# parted -l /dev/sda
```

Para consultar la lista de particiones que el kernel reconoce, ejecutar:
```
[root@server ~]# cat /proc/partitions 
major minor  #blocks  name

   8        0   20971520 sda
   8        1     614400 sda1
   8        2    1048576 sda2
   8        3   19306496 sda3
   8       32    5242880 sdc
   8       16    5242880 sdb
   8       48    5242880 sdd
   8       64    5242880 sde
  11        0    8848384 sr0
 253        0   17207296 dm-0
 253        1    2097152 dm-1
```

### Particionando discos con fdisk y MBR (Demostración)
La herramienta fdisk en sus ultimas versiones nos permite particionar tanto tablas de particiones MBR como GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo MBR.

* Crear 2 particiones primarias de 1GB cada una en el disco /dev/sdb, con tabla de particiones MBR.
```
[root@server ~]# fdisk /dev/sdb

Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xd5037329.

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): 

Using default response p.
Partition number (1-4, default 1): 
First sector (2048-10485759, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-10485759, default 10485759): +1G

Created a new partition 1 of type 'Linux' and of size 1 GiB.

Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): 

Using default response p.
Partition number (2-4, default 2): 
First sector (2099200-10485759, default 2099200): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2099200-10485759, default 10485759): +1G

Created a new partition 2 of type 'Linux' and of size 1 GiB.
```

* Imprimir las particiones creadas con la herramienta fdisk
```
...
Command (m for help): p
Disk /dev/sdb: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Virtual disk    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd5037329

Device     Boot   Start     End Sectors Size Id Type
/dev/sdb1          2048 2099199 2097152   1G 83 Linux
/dev/sdb2       2099200 4196351 2097152   1G 83 Linux
```

* Crear una partición extendida y sobre esta crear 1 partición lógica de 1GB

Extendemos el disco para poder utilizar luego particiones logicas
```
Command (m for help): n
Partition type
   p   primary (2 primary, 0 extended, 2 free)
   e   extended (container for logical partitions)
Select (default p): e
Partition number (3,4, default 3): 
First sector (4196352-10485759, default 4196352): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (4196352-10485759, default 10485759): 

Created a new partition 3 of type 'Extended' and of size 3 GiB.
```

Creamos sobre el disco extendido nuestra partición lógica de 1GB
```
Command (m for help): n
All space for primary partitions is in use.
Adding logical partition 5
First sector (4198400-10485759, default 4198400): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (4198400-10485759, default 10485759): +1G

Created a new partition 5 of type 'Linux' and of size 1 GiB.
```

* Imprimir la tabla de particiones
```
Command (m for help): p
Disk /dev/sdb: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Virtual disk    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd5037329

Device     Boot   Start      End Sectors Size Id Type
/dev/sdb1          2048  2099199 2097152   1G 83 Linux
/dev/sdb2       2099200  4196351 2097152   1G 83 Linux
/dev/sdb3       4196352 10485759 6289408   3G  5 Extended
/dev/sdb5       4198400  6295551 2097152   1G 83 Linux
```

* Para grabar los cambios presionamos w de write, sino esta seguro de sus cambios puede presionar q de quit para salir sin guardar cambios.
```
Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

* Ejecutar el comando partprobe o udevadm settle para informar al kernel que hay una nueva partición
```
[root@server ~]# partprobe
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
[root@server ~]# cat /proc/partitions 
major minor  #blocks  name

   8        0   20971520 sda
   8        1     614400 sda1
   8        2    1048576 sda2
   8        3   19306496 sda3
   8       32    5242880 sdc
   8       16    5242880 sdb
   8       17    1048576 sdb1
   8       18    1048576 sdb2
   8       19          0 sdb3
   8       21    1048576 sdb5
   8       48    5242880 sdd
   8       64    5242880 sde
  11        0    1048575 sr0
 253        0   17207296 dm-0
 253        1    2097152 dm-1
```

* Formatear las  2 particiones primarias /dev/sdb1 y /dev/sdb2 con los formatos de archivos ext4 y xfs y con las etiquetas de fdata01 y fdata02 respectivamente.

Formateando /dev/sdb1
```
[root@server ~]# mkfs.ext4 /dev/sdb1 -L fdata01
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done                            
Creating filesystem with 262144 4k blocks and 65536 inodes
Filesystem UUID: 994cc94a-94f7-4a30-a1e4-c53b198b884f
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information: done
```

Formateando /dev/sdb2
```
[root@server ~]# mkfs.xfs /dev/sdb2 -L fdata02
meta-data=/dev/sdb2              isize=512    agcount=4, agsize=65536 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=262144, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

* Crear los puntos de montaje /fdata01 y /fdata02
```
[root@server ~]# mkdir -pv /fdata01 /fdata02
mkdir: created directory '/fdata01'
mkdir: created directory '/fdata02'
```

* Ejecutar el comando blkid para obtener la información de las particiones.
```
[root@server ~]# blkid | sort
/dev/mapper/rhel-root: UUID="46ca5fb2-23c6-4adf-aade-e0f87f69d928" TYPE="xfs"
/dev/mapper/rhel-swap: UUID="dba5dac1-54a0-4593-a265-2c4bff42ef09" TYPE="swap"
/dev/sda1: UUID="FD57-7445" TYPE="vfat" PARTLABEL="EFI System Partition" PARTUUID="396ae607-d899-4436-9f78-cbbd3f19ec72"
/dev/sda2: UUID="3b3be0fc-53b2-4779-afa0-970df0f5b372" TYPE="xfs" PARTUUID="6896dcff-4b80-444a-a868-e506e9a9fbb2"
/dev/sda3: UUID="vWMO69-q9BN-kPy9-v91j-eOXe-5pUK-MdBbLb" TYPE="LVM2_member" PARTUUID="b8f8e24a-72cc-4119-a5fa-fb923325e925"
/dev/sdb1: LABEL="fdata01" UUID="994cc94a-94f7-4a30-a1e4-c53b198b884f" TYPE="ext4" PARTUUID="d5037329-01"
/dev/sdb2: LABEL="fdata02" UUID="c0682719-a2ba-4222-b0cf-911685f15ae8" TYPE="xfs" PARTUUID="d5037329-02"
/dev/sdb3: PARTUUID="d5037329-03"
/dev/sdb5: PARTUUID="d5037329-05"
```

* Montar las particiones /dev/sdb1 y /dev/sdb2 en sus puntos de montaje /fdata01 y /fdata02 respectivamente.
```
[root@server ~]# mount /dev/sdb1 /fdata01/
```
```
[root@server ~]# mount /dev/sdb2 /fdata02/
```

* Validar que las particiones están montadas en el sistema
```
# df -h 
Filesystem             Size  Used Avail Use% Mounted on
devtmpfs               4.0M     0  4.0M   0% /dev
tmpfs                  1.8G     0  1.8G   0% /dev/shm
tmpfs                  731M   13M  719M   2% /run
/dev/mapper/rhel-root   17G  1.7G   15G  11% /
/dev/sda2             1014M  211M  804M  21% /boot
/dev/sda1              599M  7.0M  592M   2% /boot/efi
tmpfs                  366M  8.0K  366M   1% /run/user/0
/dev/sdb1              974M   24K  907M   1% /fdata01
/dev/sdb2             1014M   40M  975M   4% /fdata02
```

* Configurar el archivo /etc/fstab para que el montaje de estas particiones sea persistente al reinicio.

Al final del archivo agregar
```
...
# PARTICIONES CREADAS CON FDISK
UUID=994cc94a-94f7-4a30-a1e4-c53b198b884f /fdata01 ext4 defaults 0 0
UUID=c0682719-a2ba-4222-b0cf-911685f15ae8 /fdata02 xfs defaults 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
[root@server ~]# systemctl daemon-reload
```

* Validar el archivo /etc/fstab
```
[root@server ~]# grep .*fdata* /etc/fstab 
UUID=994cc94a-94f7-4a30-a1e4-c53b198b884f /fdata01 ext4 defaults 0 0
UUID=c0682719-a2ba-4222-b0cf-911685f15ae8 /fdata02 xfs defaults 0 0
```

* Desmontar los recursos /fdata01 y /fdata02 que están montados en la sesión 
```
[root@server ~]# umount /fdata01 /fdata02
```

* Validar que ya no se encuentran activos
```
[root@server ~]# df -h
Filesystem             Size  Used Avail Use% Mounted on
devtmpfs               4.0M     0  4.0M   0% /dev
tmpfs                  1.8G     0  1.8G   0% /dev/shm
tmpfs                  731M   13M  719M   2% /run
/dev/mapper/rhel-root   17G  1.7G   15G  11% /
/dev/sda2             1014M  211M  804M  21% /boot
/dev/sda1              599M  7.0M  592M   2% /boot/efi
tmpfs                  366M  8.0K  366M   1% /run/user/0
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
[root@server ~]# mount -a
```

* Validar que las particiones /dev/sdb1 y /dev/sdb2 estén montadas
```
[root@server ~]# df -h
Filesystem             Size  Used Avail Use% Mounted on
devtmpfs               4.0M     0  4.0M   0% /dev
tmpfs                  1.8G     0  1.8G   0% /dev/shm
tmpfs                  731M   13M  719M   2% /run
/dev/mapper/rhel-root   17G  1.7G   15G  11% /
/dev/sda2             1014M  211M  804M  21% /boot
/dev/sda1              599M  7.0M  592M   2% /boot/efi
tmpfs                  366M  8.0K  366M   1% /run/user/0
/dev/sdb1              974M   24K  907M   1% /fdata01
/dev/sdb2             1014M   40M  975M   4% /fdata02
```

### Particionando discos gdisk con GPT (Demostración)
La herramienta gdisk nos permite particionar tablas de particiones GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo GPT.

* Crear 3 particiones primarias de 1GB cada una en el disco /dev/sdc, con tabla de particiones GPT.
```
[root@server ~]# gdisk /dev/sdc 
GPT fdisk (gdisk) version 1.0.7

Partition table scan:
  MBR: not present
  BSD: not present
  APM: not present
  GPT: not present

Creating new GPT entries in memory.

Command (? for help): n
Partition number (1-128, default 1): 
First sector (34-10485726, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (2-128, default 2): 
First sector (34-10485726, default = 2099200) or {+-}size{KMGTP}: 
Last sector (2099200-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (3-128, default 3): 
First sector (34-10485726, default = 4196352) or {+-}size{KMGTP}: 
Last sector (4196352-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'
```

* Imprimir las particiones creadas con la herramienta gdisk
```
Command (? for help): p
Disk /dev/sdc: 10485760 sectors, 5.0 GiB
Model: Virtual disk    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): BEF38075-6BA9-4A26-900A-5C14029D3AB9
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 10485726
Partitions will be aligned on 2048-sector boundaries
Total free space is 4194237 sectors (2.0 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200         4196351   1024.0 MiB  8300  Linux filesystem
   3         4196352         6293503   1024.0 MiB  8300  Linux filesystem
```

Para grabar los cambios presionamos w de write, sino esta seguro de sus cambios puede presionar q de quit para salir sin guardar cambios.
```
Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): Y
OK; writing new GUID partition table (GPT) to /dev/sdc.
The operation has completed successfully.
```

* Ejecutar el comando partprobe o udevadm settle para informar al kernel que hay una nueva partición
```
[root@server ~]# udevadm settle
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
[root@server ~]# cat /proc/partitions 
major minor  #blocks  name

   8        0   20971520 sda
   8        1     614400 sda1
   8        2    1048576 sda2
   8        3   19306496 sda3
   8       32    5242880 sdc
   8       33    1048576 sdc1
   8       34    1048576 sdc2
   8       35    1048576 sdc3
   8       16    5242880 sdb
   8       17    1048576 sdb1
   8       18    1048576 sdb2
   8       19          0 sdb3
   8       21    1048576 sdb5
   8       48    5242880 sdd
   8       64    5242880 sde
  11        0    1048575 sr0
 253        0   17207296 dm-0
 253        1    2097152 dm-1
```

* Formatear las 2 particiones primarias /dev/sdc1 y /dev/sdc2 con los formatos de archivos ext4 y xfs y con las etiquetas de gdata01 y gdata02 respectivamente.

Formateando /dev/sdc1
```
[root@server ~]# mkfs.ext4 /dev/sdc1 -L gdata01
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done                            
Creating filesystem with 262144 4k blocks and 65536 inodes
Filesystem UUID: e4c9e24c-8449-453f-a790-a88e2063dc30
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information: done
```

Formateando /dev/sdc2
```
[root@server ~]# mkfs.xfs /dev/sdc2 -L gdata02
meta-data=/dev/sdc2              isize=512    agcount=4, agsize=65536 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=262144, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=2560, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

* Ejecutar el comando blkid para obtener la información de las particiones.
```
[root@server ~]# blkid | sort | grep ^/dev/sdc
/dev/sdc1: LABEL="gdata01" UUID="e4c9e24c-8449-453f-a790-a88e2063dc30" TYPE="ext4" PARTLABEL="Linux filesystem" PARTUUID="72e4148d-0ca5-418b-a5dc-c632218015d7"
/dev/sdc2: LABEL="gdata02" UUID="7eb5f2ca-31da-4be7-a19d-67b308ad20e7" TYPE="xfs" PARTLABEL="Linux filesystem" PARTUUID="e7412174-7490-434a-b829-ce03b37b0219"
/dev/sdc3: PARTLABEL="Linux filesystem" PARTUUID="d4c507b0-1a9f-4d15-881a-f0510b189840"
```

* Crear los puntos de montaje /gdata01 y /gdata02
```
[root@server ~]# mkdir -pv /gdata01 /gdata02
mkdir: created directory '/gdata01'
mkdir: created directory '/gdata02'
```

* Configurar el archivo /etc/fstab para que el montaje de estas particiones sea persistente al reinicio.

Al final del archivo agregar
```
...
# PARTICIONES CREADAS CON GDISK
UUID=e4c9e24c-8449-453f-a790-a88e2063dc30 /gdata01 ext4 defaults 0 0 
UUID=7eb5f2ca-31da-4be7-a19d-67b308ad20e7 /gdata02 xfs defaults 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
[root@server ~]# systemctl daemon-reload
```

* Validar el archivo /etc/fstab
```
[root@server ~]# grep .*gdata* /etc/fstab 
UUID=e4c9e24c-8449-453f-a790-a88e2063dc30 /gdata01 ext4 defaults 0 0 
UUID=7eb5f2ca-31da-4be7-a19d-67b308ad20e7 /gdata02 xfs defaults 0 0
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
[root@server ~]# mount -a
```

* Validar que las particiones /dev/sdc1 y /dev/sdc2 estén montadas
```
[root@server ~]# df -h
Filesystem             Size  Used Avail Use% Mounted on
devtmpfs               4.0M     0  4.0M   0% /dev
tmpfs                  1.8G     0  1.8G   0% /dev/shm
tmpfs                  731M   13M  719M   2% /run
/dev/mapper/rhel-root   17G  1.7G   15G  11% /
/dev/sda2             1014M  211M  804M  21% /boot
/dev/sda1              599M  7.0M  592M   2% /boot/efi
tmpfs                  366M  8.0K  366M   1% /run/user/0
/dev/sdb1              974M   24K  907M   1% /fdata01
/dev/sdb2             1014M   40M  975M   4% /fdata02
/dev/sdc1              974M   24K  907M   1% /gdata01
/dev/sdc2             1014M   40M  975M   4% /gdata02
```


### Particionando discos con GPT (Demostración)
La herramienta parted nos permite particionar tablas de particiones MBR y GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo GPT.

* Indicar que el disco /dev/sdd sera tratado como GPT
```
[root@server ~]# parted /dev/sdd mklabel GPT
Information: You may need to update /etc/fstab.
```

* Crear 2 particiones primarias de 1GB cada una en el disco /dev/sdd, con tabla de particiones GPT.
```
[root@server ~]# parted /dev/sdd mkpart pdata01 ext4 2048s 1001MB
Information: You may need to update /etc/fstab.
```
```
[root@server ~]# parted /dev/sdd mkpart pdata02 xfs 1001MB 2002MB
Information: You may need to update /etc/fstab.
```

* Imprimir las particiones creadas con la herramienta gdisk
```
[root@server ~]# parted -l | grep -A9 /dev/sdd
Error: /dev/sde: unrecognised disk label
Disk /dev/sdd: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name     Flags
 1      1049kB  1001MB  1000MB               pdata01
 2      1001MB  2002MB  1000MB               pdata02
```

* Ejecutar el comando partprobe o udevadm settle para informar al kernel que hay una nueva partición
```
[root@server ~]# udevadm settle
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
[root@server ~]# cat /proc/partitions 
major minor  #blocks  name

   8        0   20971520 sda
   8        1     614400 sda1
   8        2    1048576 sda2
   8        3   19306496 sda3
   8       32    5242880 sdc
   8       33    1048576 sdc1
   8       34    1048576 sdc2
   8       35    1048576 sdc3
   8       16    5242880 sdb
   8       17    1048576 sdb1
   8       18    1048576 sdb2
   8       19          0 sdb3
   8       21    1048576 sdb5
   8       48    5242880 sdd
   8       49     976896 sdd1
   8       50     976896 sdd2
   8       64    5242880 sde
  11        0    1048575 sr0
 253        0   17207296 dm-0
 253        1    2097152 dm-1
```

* Formatear las 2 particiones primarias /dev/sdd1 y /dev/sdd2 con los formatos de archivos ext4 y xfs y con las etiquetas de pdata01 y pdata02 respectivamente.

Formateando /dev/sdd1
```
[root@server ~]# mkfs.ext4 /dev/sdd1 -L pdata01
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done                            
Creating filesystem with 244224 4k blocks and 61056 inodes
Filesystem UUID: 9dbd73c7-5297-46ef-88f4-3e23ac7107b9
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done
```

Formateando /dev/sdd2
```
[root@server ~]# mkfs.xfs /dev/sdd2 -L pdata02
meta-data=/dev/sdd2              isize=512    agcount=4, agsize=61056 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=244224, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=1566, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

* Ejecutar el comando blkid para obtener la información de las particiones.
```
[root@server ~]# blkid | sort | grep ^/dev/sdd
/dev/sdd1: LABEL="pdata01" UUID="9dbd73c7-5297-46ef-88f4-3e23ac7107b9" TYPE="ext4" PARTLABEL="pdata01" PARTUUID="d89ff14a-b78e-47c5-b668-0869adab668f"
/dev/sdd2: LABEL="pdata02" UUID="f9c63b15-b527-4cb4-8379-7df39cefb6d1" TYPE="xfs" PARTLABEL="pdata02" PARTUUID="0f7f9892-3620-4033-b598-aa4002cb0ef4"
```

* Crear los puntos de montaje /pdata01 y /pdata02
```
[root@server ~]# mkdir -pv /pdata01 /pdata02
mkdir: created directory '/pdata01'
mkdir: created directory '/pdata02'
```

* Configurar el archivo /etc/fstab para que el montaje de estas particiones sea persistente al reinicio.

Al final del archivo agregar
```
...
# PARTICIONES CREADAS CON PARTED
UUID=9dbd73c7-5297-46ef-88f4-3e23ac7107b9 /pdata01 ext4 defaults 0 0
UUID=f9c63b15-b527-4cb4-8379-7df39cefb6d1 /pdata02 xfs defaults 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
[root@server ~]# systemctl daemon-reload
```

* Validar el archivo /etc/fstab
```
[root@server ~]# grep .*pdata /etc/fstab 
UUID=9dbd73c7-5297-46ef-88f4-3e23ac7107b9 /pdata01 ext4 defaults 0 0
UUID=f9c63b15-b527-4cb4-8379-7df39cefb6d1 /pdata02 xfs defaults 0 0
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
[root@server ~]# mount -a
```

* Validar que las particiones /dev/sdc1 y /dev/sdc2 estén montadas
```
[root@server ~]# df -h
Filesystem             Size  Used Avail Use% Mounted on
devtmpfs               4.0M     0  4.0M   0% /dev
tmpfs                  1.8G     0  1.8G   0% /dev/shm
tmpfs                  731M   13M  719M   2% /run
/dev/mapper/rhel-root   17G  1.7G   15G  11% /
/dev/sda2             1014M  211M  804M  21% /boot
/dev/sda1              599M  7.0M  592M   2% /boot/efi
tmpfs                  366M  8.0K  366M   1% /run/user/0
/dev/sdb1              974M   24K  907M   1% /fdata01
/dev/sdb2             1014M   40M  975M   4% /fdata02
/dev/sdc1              974M   24K  907M   1% /gdata01
/dev/sdc2             1014M   40M  975M   4% /gdata02
/dev/sdd1              921M   24K  857M   1% /pdata01
/dev/sdd2              948M   39M  909M   5% /pdata02
```

Al final de todas estas operaciones reiniciar el servidor para validar que inicie correctamente.
```
[root@server ~]# reboot
```

# Configuración de particionamiento Swap. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de particionamiento Swap mediante el uso de la linea de comandos.

## Administración de memoria swap. (Teoría - Demostración).
La memoria swap es un área del disco bajo el control del subsistema de administración de memoria del kernel Linux. El kernel usa espacio de intercambio (swap) para complementar la memoria RAM del sistema al contener páginas inactivas en la memoria. La memoria virtual de un sistema abarca la memoria RAM del sistema y el espacio de intercambio (swap) combinados.

Dado que las áreas de intercambio (swap) residen en el disco, el intercambio es lento cuando se lo compara con la memoria RAM. Si bien el espacio de intercambio (swap) aumenta la memoria RAM del sistema, no debe considerar el espacio de intercambio como una solución sostenible para una RAM insuficiente para su carga de trabajo.

**Recomendaciones de memoria RAM y espacio de intercambio (swap)**
| Memoria RAM | SWAP |
| --- | --- |
| 2 GB o menos | Dos veces la memoria RAM|
| Entre 2 GB y 8 GB| Igual que la memoria RAM |
| Entre 8 GB y 64 GB| Al menos 4 GB|
| Más de 64 GB| Al menos 4 GB|

### Comandos para ver memoria
Puede consultar la memoria del sistema con los siguientes comandos:
```
[root@server ~]# free -m
               total        used        free      shared  buff/cache   available
Mem:            3654         523        3130          12         233        3130
Swap:           2047           0        2047
```

```
[root@server ~]# cat /proc/meminfo 
MemTotal:        3742216 kB
MemFree:         3205344 kB
MemAvailable:    3205424 kB
Buffers:           13788 kB
Cached:           181608 kB
SwapCached:            0 kB
...
```

Para activar la memoria swap utilizar
```
[root@server ~]# swapon -a 
```
```
[root@server ~]# swapon <device>
```

Para desactivar la memoria swap utilizar
```
[root@server ~]# swapoff <device>
```

Para listar la memoria swap utilizar
```
[root@server ~]# swapon -s
```

### Configurando memoria Swap con fdisk y MBR (Demostración)
Para adicionar memoria swap a su sistema debe primero tener una partición creada, para esta demostración utilizaremos la partición lógica creada en la sección anterior.

Nota: Si reinicio su sistema verifique cual es su disco particionado con fdisk, los discos pueden cambiar de orden al reinicio por lo que tiene que inspeccionar como lo ha reconocido el sistema. En el caso de esta demostración el disco /dev/sdb paso a ser /dev/sdc, por eso es muy importante utilizar los identificadores únicos de disco al momento de registrarlos en el archivo /etc/fstab.

* Verificar cual es el disco que fue particionado con fdisk
```
[root@server ~]# blkid | grep fdata*
/dev/sdc2: LABEL="fdata02" UUID="c0682719-a2ba-4222-b0cf-911685f15ae8" TYPE="xfs" PARTUUID="d5037329-02"
/dev/sdc1: LABEL="fdata01" UUID="994cc94a-94f7-4a30-a1e4-c53b198b884f" TYPE="ext4" PARTUUID="d5037329-01"
```

* Verificar que este disco tenga la partición lógica  configurada en la sección anterior
```
[root@server ~]# fdisk /dev/sdc

Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

This disk is currently in use - repartitioning is probably a bad idea.
It's recommended to umount all file systems, and swapoff all swap
partitions on this disk.


Command (m for help): p

Disk /dev/sdc: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Virtual disk    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd5037329

Device     Boot   Start      End Sectors Size Id Type
/dev/sdc1          2048  2099199 2097152   1G 83 Linux
/dev/sdc2       2099200  4196351 2097152   1G 83 Linux
/dev/sdc3       4196352 10485759 6289408   3G  5 Extended
/dev/sdc5       4198400  6295551 2097152   1G 83 Linux
```

* Configurar el id 82 a la partición /dev/sdc5
```
Command (m for help): t
Partition number (1-3,5, default 5): 5
Hex code or alias (type L to list all): L

00 Empty            24 NEC DOS          81 Minix / old Lin  bf Solaris        
01 FAT12            27 Hidden NTFS Win  82 Linux swap / So  c1 DRDOS/sec (FAT-
02 XENIX root       39 Plan 9           83 Linux            c4 DRDOS/sec (FAT-
03 XENIX usr        3c PartitionMagic   84 OS/2 hidden or   c6 DRDOS/sec (FAT-
04 FAT16 <32M       40 Venix 80286      85 Linux extended   c7 Syrinx         
05 Extended         41 PPC PReP Boot    86 NTFS volume set  da Non-FS data    
06 FAT16            42 SFS              87 NTFS volume set  db CP/M / CTOS / .
07 HPFS/NTFS/exFAT  4d QNX4.x           88 Linux plaintext  de Dell Utility   
08 AIX              4e QNX4.x 2nd part  8e Linux LVM        df BootIt         
09 AIX bootable     4f QNX4.x 3rd part  93 Amoeba           e1 DOS access     
0a OS/2 Boot Manag  50 OnTrack DM       94 Amoeba BBT       e3 DOS R/O        
0b W95 FAT32        51 OnTrack DM6 Aux  9f BSD/OS           e4 SpeedStor      
0c W95 FAT32 (LBA)  52 CP/M             a0 IBM Thinkpad hi  ea Linux extended 
0e W95 FAT16 (LBA)  53 OnTrack DM6 Aux  a5 FreeBSD          eb BeOS fs        
0f W95 Ext'd (LBA)  54 OnTrackDM6       a6 OpenBSD          ee GPT            
10 OPUS             55 EZ-Drive         a7 NeXTSTEP         ef EFI (FAT-12/16/
11 Hidden FAT12     56 Golden Bow       a8 Darwin UFS       f0 Linux/PA-RISC b
12 Compaq diagnost  5c Priam Edisk      a9 NetBSD           f1 SpeedStor      
14 Hidden FAT16 <3  61 SpeedStor        ab Darwin boot      f4 SpeedStor      
16 Hidden FAT16     63 GNU HURD or Sys  af HFS / HFS+       f2 DOS secondary  
17 Hidden HPFS/NTF  64 Novell Netware   b7 BSDI fs          fb VMware VMFS    
18 AST SmartSleep   65 Novell Netware   b8 BSDI swap        fc VMware VMKCORE 
1b Hidden W95 FAT3  70 DiskSecure Mult  bb Boot Wizard hid  fd Linux raid auto
1c Hidden W95 FAT3  75 PC/IX            bc Acronis FAT32 L  fe LANstep        
1e Hidden W95 FAT1  80 Old Minix        be Solaris boot     ff BBT            

Aliases:
   linux          - 83
   swap           - 82
   extended       - 05
   uefi           - EF
   raid           - FD
   lvm            - 8E
   linuxex        - 85
Hex code or alias (type L to list all): 82

Changed type of partition 'Linux' to 'Linux swap / Solaris'.
```

* Verificar que la partición lógica /dev/sdc5 tenga el id 82
```
Command (m for help): p
Disk /dev/sdc: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Virtual disk    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd5037329

Device     Boot   Start      End Sectors Size Id Type
/dev/sdc1          2048  2099199 2097152   1G 83 Linux
/dev/sdc2       2099200  4196351 2097152   1G 83 Linux
/dev/sdc3       4196352 10485759 6289408   3G  5 Extended
/dev/sdc5       4198400  6295551 2097152   1G 82 Linux swap / Solaris
```

**Nota: Esta configuración es netamente administrativa para mantener un orden como buenas practicas.**

* Grabar los cambios
```
Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

* Formatear la partición lógica /dev/sdc5 y darle formato para swap. Adicionalmente dele una etiqueta de fswap01.
```
[root@server ~]# mkswap /dev/sdc5 -L fswap01
Setting up swapspace version 1, size = 1024 MiB (1073737728 bytes)
LABEL=fswap01, UUID=61f790bb-b3f8-4ca4-b606-6f8882e5be11
```

* Configurar el archivo /etc/fstab para que el montaje de esta partición sea persistente al reinicio.

Al final del archivo agregar
```
# SWAP CREADA CON FDISK
UUID=61f790bb-b3f8-4ca4-b606-6f8882e5be11 swap swap defaults 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
# systemctl daemon-reload
```

* Inspeccione el estado de la swap de su sistema
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
```

* Active la swap configurada
```
[root@server ~]# swapon -a
```

* Verifique que pueda visualizar la swap configurada en /dev/sdc5
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdc5                               partition       1048572         0               -3
```


### Configurando memoria Swap con gdisk y GPT (Demostración)
Para adicionar memoria swap a su sistema debe primero tener una partición creada, para esta demostración utilizaremos la partición primaria creada en la sección anterior.

Nota: Si reinicio su sistema verifique cual es su disco particionado con gdisk, los discos pueden cambiar de orden al reinicio por lo que tiene que inspeccionar como lo ha reconocido el sistema. En el caso de esta demostración el disco /dev/sdc paso a ser /dev/sdb, por eso es muy importante utilizar los identificadores únicos de disco al momento de registrarlos en el archivo /etc/fstab.

* Verificar cual es el disco que fue particionado con fdisk
```
[root@server ~]# blkid | grep gdata
/dev/sdb2: LABEL="gdata02" UUID="7eb5f2ca-31da-4be7-a19d-67b308ad20e7" TYPE="xfs" PARTLABEL="Linux filesystem" PARTUUID="e7412174-7490-434a-b829-ce03b37b0219"
/dev/sdb1: LABEL="gdata01" UUID="e4c9e24c-8449-453f-a790-a88e2063dc30" TYPE="ext4" PARTLABEL="Linux filesystem" PARTUUID="72e4148d-0ca5-418b-a5dc-c632218015d7"
```

* Verificar que este disco tenga la partición primaria configurada en la sección anterior
```
[root@server ~]# gdisk /dev/sdb
GPT fdisk (gdisk) version 1.0.7

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): p
Disk /dev/sdb: 10485760 sectors, 5.0 GiB
Model: Virtual disk    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): BEF38075-6BA9-4A26-900A-5C14029D3AB9
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 10485726
Partitions will be aligned on 2048-sector boundaries
Total free space is 4194237 sectors (2.0 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200         4196351   1024.0 MiB  8300  Linux filesystem
   3         4196352         6293503   1024.0 MiB  8300  Linux filesystem
```

* Configurar el id 82 a la partición /dev/sdb3
```
Command (? for help): t
Partition number (1-3): 3
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): L 
Type search string, or <Enter> to show all codes: swap
8200 Linux swap                          a502 FreeBSD swap                      
a582 Midnight BSD swap                   a901 NetBSD swap                       
bf02 Solaris swap                        
Hex code or GUID (L to show codes, Enter = 8300): 8200
Changed type of partition to 'Linux swap'
```

* Verificar que la partición lógica /dev/sdc5 tenga el id 82
```
Command (? for help): p
Disk /dev/sdb: 10485760 sectors, 5.0 GiB
Model: Virtual disk    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): BEF38075-6BA9-4A26-900A-5C14029D3AB9
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 10485726
Partitions will be aligned on 2048-sector boundaries
Total free space is 4194237 sectors (2.0 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200         4196351   1024.0 MiB  8300  Linux filesystem
   3         4196352         6293503   1024.0 MiB  8200  Linux swap
```

**Nota: Esta configuración es netamente administrativa para mantener un orden como buenas practicas.**

* Grabar los cambios
```
Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): Y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```

* Formatear la partición lógica /dev/sdb3 y darle formato para swap. Adicionalmente dele una etiqueta de gswap01.
```
[root@server ~]# mkswap /dev/sdb3 -L gswap01
Setting up swapspace version 1, size = 1024 MiB (1073737728 bytes)
LABEL=gswap01, UUID=0c367ef1-9840-4141-a978-4dd9f8123b7a
```

* Configurar el archivo /etc/fstab para que el montaje de esta partición sea persistente al reinicio.

Al final del archivo agregar
```
# SWAP CREADA CON GDISK
UUID=0c367ef1-9840-4141-a978-4dd9f8123b7a swap swap defaults 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
[root@server ~]# systemctl daemon-reload
```

* Active la swap configurada
```
[root@server ~]# swapon -a
```

* Verifique que pueda visualizar la swap configurada en /dev/sdc5
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdc5                               partition       1048572         0               -3
/dev/sdb3                               partition       1048572         0               -4
```

### Configurando memoria Swap con parted y GPT (Demostración)
Para adicionar memoria swap a su sistema debe primero tener una partición creada, para esta demostración crearemos una tercera particion con parted para luego darle formato de swap y utilizarla en el sistema.

Nota: En esta demo la particion /dev/sdd se ha mantenido por lo que es la misma de las demostraciones anteriores.

* Verificar cual es el disco que fue particionado con fdisk
```
[root@server ~]# blkid | grep pdata
/dev/sdd2: LABEL="pdata02" UUID="f9c63b15-b527-4cb4-8379-7df39cefb6d1" TYPE="xfs" PARTLABEL="pdata02" PARTUUID="0f7f9892-3620-4033-b598-aa4002cb0ef4"
/dev/sdd1: LABEL="pdata01" UUID="9dbd73c7-5297-46ef-88f4-3e23ac7107b9" TYPE="ext4" PARTLABEL="pdata01" PARTUUID="d89ff14a-b78e-47c5-b668-0869adab668f"
```

* Crear una particion /dev/sdd3 con 1GB de almacenamiento para Linux swap
```
[root@server ~]# parted /dev/sdd mkpart pswap01 linux-swap 2002MB 3002MB
Information: You may need to update /etc/fstab.
```

* Verificar que este disco /dev/sdd3 se haya creado de manera correcta.
```
[root@server ~]# parted -l | grep -A9 /dev/sdd
Disk /dev/sdd: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name     Flags
 1      1049kB  1001MB  1000MB  ext4         pdata01
 2      1001MB  2002MB  1000MB  xfs          pdata02
 3      2002MB  3002MB  1000MB               pswap01  swap
```

**Nota: Indicar el file system linux-swap es netamente de caracter administrativo**

* Ejecutar el comando partprobe o udevadm settle para informar al kernel que hay una nueva partición
```
[root@server ~]# udevadm settle
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
[root@server ~]# cat /proc/partitions 
major minor  #blocks  name

   8        0   20971520 sda
   8        1     614400 sda1
   8        2    1048576 sda2
   8        3   19306496 sda3
   8       16    5242880 sdb
   8       17    1048576 sdb1
   8       18    1048576 sdb2
   8       19    1048576 sdb3
   8       32    5242880 sdc
   8       33    1048576 sdc1
   8       34    1048576 sdc2
   8       35          0 sdc3
   8       37    1048576 sdc5
   8       48    5242880 sdd
   8       49     976896 sdd1
   8       50     976896 sdd2
   8       51     976896 sdd3
   8       64    5242880 sde
  11        0    1048575 sr0
 253        0   17207296 dm-0
 253        1    2097152 dm-1
```

* Formatear la partición lógica /dev/sdd3 y darle formato para swap. Adicionalmente dele una etiqueta de pswap01.
```
[root@server ~]# mkswap /dev/sdd3 -L pswap01
Setting up swapspace version 1, size = 954 MiB (1000337408 bytes)
LABEL=pswap01, UUID=33d2aa98-04ae-4912-b6ac-f5e5f10d607f
```

* Configurar el archivo /etc/fstab para que el montaje de esta partición sea persistente al reinicio.

Al final del archivo agregar
```
# SWAP CREADA CON PARTED
UUID=33d2aa98-04ae-4912-b6ac-f5e5f10d607f swap swap pri=10 0 0
```

* Refresque systemd para que registre la nueva configuracion.
```
[root@server ~]# systemctl daemon-reload
```

* Active la swap configurada
```
[root@server ~]# swapon -a
```

* Verifique que pueda visualizar la swap configurada en /dev/sdc5
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdc5                               partition       1048572         0               -3
/dev/sdb3                               partition       1048572         0               -4
/dev/sdd3                               partition       976892          0               10
```

Puede configurar prioridades al momento de asignar memoria swap al sistema, el nivel de prioridad se respeta de mayor a menor.


# Controlando particiones Linux y Swap.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Utilizando **fdisk** y **MBR** crear particiones en el disco **/dev/sdb** conforme a lo siguiente:
* Crear la **particion primaria /dev/sdb1** con **1G** de espacio
* El formato de archivos sera **ext4**
* El punto de montaje  sera **fdata01**
* Debe iniciar de forma persistente
* Crear la **particion primaria /dev/sdb2** con **1G** de espacio
* El formato de archivos sera **xfs**
* El punto de montaje  sera **fdata02**
* Debe iniciar de forma persistente
* Crear la **particion logica /dev/sdb5** con **1G** de espacio
* El formato de archivos sera **swap** , label fswap01
* La **prioridad** sera **2**
* Debe iniciar de forma persistente
2. Utilizando **gdisk** y **GPT** crear particiones en el disco **/dev/sdc** conforme a lo siguiente:
* Crear la particion primaria **/dev/sdc1** con **1G** de espacio
* El formato de archivos sera **ext4**
* El punto de montaje  sera **gdata01**
* Debe iniciar de forma persistente
* Crear la **particion primaria /dev/sdc2** con **1G** de espacio
* El formato de archivos sera **xfs**
* El punto de montaje  sera **gdata02**
* Debe iniciar de forma persistente
* Crear la **particion primaria /dev/sdc3** con **1G** de espacio
* El formato de archivos sera **swap** , label gswap01
* La **prioridad** sera **4**
* Debe iniciar de forma persistente
3. Utilizando **parted** y **GPT** crear particiones en el disco **/dev/sdd** conforme a lo siguiente:
* Crear la **particion primaria /dev/sdd1** con **1G** de espacio
* El formato de archivos sera **ext4**
* El punto de montaje  sera **pdata01**
* Debe iniciar de forma persistente
* Crear la **particion primaria /dev/sdd2** con **1G** de espacio
* El formato de archivos sera **xfs**
* El punto de montaje  sera **pdata02**
* Debe iniciar de forma persistente
* Crear la **particion primaria /dev/sdd3** con **1G** de espacio
* El formato de archivos sera **swap** , label pswap01
* La prioridad sera **8**
* Debe iniciar de forma persistente

**Nota:**
* Para este laboratorio puede utilizar como referencia la seccion de demostraciones de la sesion.
* El solucionario estara en un formato simplificado.
* Solo si formateado las particiones durante las explicacion para reutilizarlas ejecutar wipefs -a <device>

<br>

**Solución:**

1. Utilizando **fdisk** y **MBR** crear particiones en el disco **/dev/sdb** conforme a lo siguiente:

* Crear 2 particiones primarias (/dev/sdb1, /dev/sdb2) y 1 logica (/dev/sdb5)
```
[root@server ~]# fdisk /dev/sdb

Welcome to fdisk (util-linux 2.37.4).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-10485759, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-10485759, default 10485759): +1G

Created a new partition 1 of type 'Linux' and of size 1 GiB.

Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (2-4, default 2): 2
First sector (2099200-10485759, default 2099200): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2099200-10485759, default 10485759): +1G

Created a new partition 2 of type 'Linux' and of size 1 GiB.

Command (m for help): n
Partition type
   p   primary (2 primary, 0 extended, 2 free)
   e   extended (container for logical partitions)
Select (default p): e
Partition number (3,4, default 3): 3
First sector (4196352-10485759, default 4196352): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (4196352-10485759, default 10485759): 

Created a new partition 3 of type 'Extended' and of size 3 GiB.

Command (m for help): n
All space for primary partitions is in use.
Adding logical partition 5
First sector (4198400-10485759, default 4198400): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (4198400-10485759, default 10485759): +1G

Created a new partition 5 of type 'Linux' and of size 1 GiB.
```

Cambiar el tipo a 82 a la particion /dev/sdb5
```
Command (m for help): t
Partition number (1-3,5, default 5): 5
Hex code or alias (type L to list all): 82

Changed type of partition 'Linux' to 'Linux swap / Solaris'.
```

* Revisar la tabla de parciones y validar
```
Command (m for help): p
Disk /dev/sdb: 5 GiB, 5368709120 bytes, 10485760 sectors
Disk model: Virtual disk    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xd47933dc

Device     Boot   Start      End Sectors Size Id Type
/dev/sdb1          2048  2099199 2097152   1G 83 Linux
/dev/sdb2       2099200  4196351 2097152   1G 83 Linux
/dev/sdb3       4196352 10485759 6289408   3G  5 Extended
/dev/sdb5       4198400  6295551 2097152   1G 82 Linux swap / Solaris
```

* Grabar, actualizar informacion al kernel y consultar particiones
```
Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```
```
[root@server ~]# udevadm settle
```
```
# cat /proc/partitions | grep sdb
   8       16    5242880 sdb
   8       17    1048576 sdb1
   8       18    1048576 sdb2
   8       19          1 sdb3
   8       21    1048576 sdb5
```

* Particionar particones primarias con ext4 y xfs. La logica sera para swap.
```
[root@server ~]# mkfs.ext4 /dev/sdb1 -L fdata01
```
```
[root@server ~]# mkfs.xfs /dev/sdb2 -L fdata02
```
```
[root@server ~]# mkswap /dev/sdb5 -L fswap01
```

* Crear los puntos de montaje
```
[root@server ~]# mkdir -pv /fdata0{1..2}
mkdir: created directory '/fdata01'
mkdir: created directory '/fdata02'
```

* Configurar el archivo /etc/fstab

Consultar particiones
```
[root@server ~]# blkid | sort | grep sdb
/dev/sdb1: LABEL="fdata01" UUID="38d3f81d-5f6f-434e-be75-fdcfa7bfd569" TYPE="ext4" PARTUUID="d47933dc-01"
/dev/sdb2: LABEL="fdata02" UUID="6c6cdce3-c195-4500-860b-e8431974e4f2" TYPE="xfs" PARTUUID="d47933dc-02"
/dev/sdb5: LABEL="fswap01" UUID="5515c83f-2ffa-4c0b-b96d-8781d5fa530e" TYPE="swap" PARTUUID="d47933dc-05"
```

Al final del archivo /etc/fstab colocar:
```
...
# PARTICIONES CREADAS CON FDISK
UUID=38d3f81d-5f6f-434e-be75-fdcfa7bfd569 /fdata01 ext4 defaults 0 0
UUID=6c6cdce3-c195-4500-860b-e8431974e4f2 /fdata02 xfs defaults 0 0
UUID=5515c83f-2ffa-4c0b-b96d-8781d5fa530e swap swap pri=2 0 0 
```

* Recargar los daemons de systemd
```
[root@server ~]# systemctl daemon-reload
```

* Habilitar particones y swap

Para las particiones Linux, ejecutar:
```
[root@server ~]# mount -a
```
```
[root@server ~]# df -h | grep fdata*
/dev/sdb1              974M   24K  907M   1% /fdata01
/dev/sdb2             1014M   40M  975M   4% /fdata02
```

Para las particiones swap, ejecutar:
```
[root@server ~]# swapon -a
```
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdb5                               partition       1048572         0               2
```

2. Utilizando **gdisk** y **GPT** crear particiones en el disco **/dev/sdc** conforme a lo siguiente:

* Crear 2 particiones primarias (/dev/sdc1, /dev/sdc2, /dev/sdc3)
```
[root@server ~]# gdisk /dev/sdc 
GPT fdisk (gdisk) version 1.0.7

Partition table scan:
  MBR: not present
  BSD: not present
  APM: not present
  GPT: not present

Creating new GPT entries in memory.

Command (? for help): n
Partition number (1-128, default 1): 1
First sector (34-10485726, default = 2048) or {+-}size{KMGTP}: 
Last sector (2048-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (2-128, default 2): 2
First sector (34-10485726, default = 2099200) or {+-}size{KMGTP}: 
Last sector (2099200-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 
Changed type of partition to 'Linux filesystem'

Command (? for help): n
Partition number (3-128, default 3): 3
First sector (34-10485726, default = 4196352) or {+-}size{KMGTP}: 
Last sector (4196352-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 8200
Changed type of partition to 'Linux swap'
```

* Revisar la tabla de parciones y validar
```
Command (? for help): p
Disk /dev/sdc: 10485760 sectors, 5.0 GiB
Model: Virtual disk    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): 1E3924B3-2FEE-48F9-A59C-814C9163A983
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 10485726
Partitions will be aligned on 2048-sector boundaries
Total free space is 4194237 sectors (2.0 GiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200         4196351   1024.0 MiB  8300  Linux filesystem
   3         4196352         6293503   1024.0 MiB  8200  Linux swap
```

* Grabar, actualizar informacion al kernel y consultar particiones
```
Command (? for help): w

Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!

Do you want to proceed? (Y/N): Y
OK; writing new GUID partition table (GPT) to /dev/sdc.
The operation has completed successfully.
```
```
[root@server ~]# udevadm settle
```
```
[root@server ~]# cat /proc/partitions | grep sdc
   8       32    5242880 sdc
   8       33    1048576 sdc1
   8       34    1048576 sdc2
   8       35    1048576 sdc3
```

* Particionar particiones primarias con ext4 y xfs. La logica sera para swap.
```
[root@server ~]# mkfs.ext4 /dev/sdc1 -L gdata01
```
```
[root@server ~]# mkfs.xfs /dev/sdc2 -L gdata02
```
```
[root@server ~]# mkswap /dev/sdc3 -L gswap01
```

* Crear los puntos de montaje
```
[root@server ~]# mkdir -pv /gdata0{1..2}
mkdir: created directory '/gdata01'
mkdir: created directory '/gdata02'
```

* Configurar el archivo /etc/fstab

Consultar particiones
```
[root@server ~]# blkid | sort | grep sdc
/dev/sdc1: LABEL="gdata01" UUID="72e90a77-6fde-49cd-8bd4-54ef6b3ccc83" TYPE="ext4" PARTLABEL="Linux filesystem" PARTUUID="679682a8-caf2-436f-ba17-d98b61bafb53"
/dev/sdc2: LABEL="gdata02" UUID="15f41327-aa81-4c27-a4c5-898ceee7039a" TYPE="xfs" PARTLABEL="Linux filesystem" PARTUUID="492c9186-726e-4750-92b5-0b837f958e0a"
/dev/sdc3: LABEL="gswap01" UUID="210a141f-b545-4b42-ade0-3c750295f3f6" TYPE="swap" PARTLABEL="Linux swap" PARTUUID="c6727bdc-fda1-419e-8675-132ade056564"
```

Al final del archivo /etc/fstab colocar:
```
...
# PARTICIONES CREADAS CON GDISK
UUID=72e90a77-6fde-49cd-8bd4-54ef6b3ccc83 /gdata01 ext4 defaults 0 0
UUID=15f41327-aa81-4c27-a4c5-898ceee7039a /gdata02 xfs defaults 0 0
UUID=210a141f-b545-4b42-ade0-3c750295f3f6 swap swap pri=4 0 0
```

* Recargar los daemons de systemd
```
[root@server ~]# systemctl daemon-reload
```

* Habilitar particones y swap

Para las particiones Linux, ejecutar:
```
[root@server ~]# mount -a
```
```
[root@server ~]# df -h | grep gdata*
/dev/sdc1              974M   24K  907M   1% /gdata01
/dev/sdc2             1014M   40M  975M   4% /gdata02
```

Para las particiones swap, ejecutar:
```
[root@server ~]# swapon -a
```
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdb5                               partition       1048572         0               2
/dev/sdc3                               partition       1048572         0               4
```

3. Utilizando **parted** y **GPT** crear particiones en el disco **/dev/sdd** conforme a lo siguiente:

* Crear 3 particiones primarias (/dev/sdc1, /dev/sdc2, /dev/sdc3)
```
[root@server ~]# parted /dev/sdd mkpart pdata01 ext4 2048s 1001M
```
```
[root@server ~]# parted /dev/sdd mkpart pdata02 xfs 1001M 2002M
```
```
[root@server ~]# parted /dev/sdd mkpart pswap01 linux-swap 2002M 3002M
```

* Revisar la tabla de parciones y validar
```
[root@server ~]# parted -l | grep -A9 /dev/sdd
Disk /dev/sdd: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system     Name     Flags
 1      1049kB  1001MB  1000MB  ext4            pdata01
 2      1001MB  2002MB  1000MB  xfs             pdata02
 3      2002MB  3002MB  1000MB  linux-swap(v1)  pswap01  swap
```

* Actualizar informacion al kernel y consultar particiones

```
[root@server ~]# udevadm settle
```
```
[root@server ~]# cat /proc/partitions | grep sdd
   8       48    5242880 sdd
   8       49     976896 sdd1
   8       50     976896 sdd2
   8       51     976896 sdd3
```

* Particionar particiones primarias con ext4 y xfs. La logica sera para swap.
```
[root@server ~]# mkfs.ext4 /dev/sdd1 -L pdata01
```
```
[root@server ~]# mkfs.xfs /dev/sdd2 -L pdata02
```
```
[root@server ~]# mkswap /dev/sdd3 -L pswap01
```

* Crear los puntos de montaje
```
[root@server ~]# mkdir -pv /pdata0{1..2}
mkdir: created directory '/pdata01'
mkdir: created directory '/pdata02'
```

* Configurar el archivo /etc/fstab

Consultar particiones
```
[root@server ~]# blkid | sort | grep sdd
/dev/sdd1: LABEL="pdata01" UUID="06595ca8-d346-4b93-9e9e-87c53f2b3795" TYPE="ext4" PARTLABEL="pdata01" PARTUUID="6150bd76-19e1-4de9-b230-636df4239416"
/dev/sdd2: LABEL="pdata02" UUID="e6009e02-30c3-4a2c-9ec4-1ac2c1f37943" TYPE="xfs" PARTLABEL="pdata02" PARTUUID="0a39f307-0d50-4805-a832-80c0a736c8a1"
/dev/sdd3: LABEL="pswap01" UUID="ea67823a-fe1e-4680-8ba4-89d63e660de1" TYPE="swap" PARTLABEL="pswap01" PARTUUID="ca636986-6e5a-4015-8e86-de3f065330eb"
```

Al final del archivo /etc/fstab colocar:
```
...
# PARTICIONES CREADAS CON PARTED
UUID=06595ca8-d346-4b93-9e9e-87c53f2b3795 /pdata01 ext4 defaults 0 0
UUID=e6009e02-30c3-4a2c-9ec4-1ac2c1f37943 /pdata02 xfs defaults 0 0
UUID=ea67823a-fe1e-4680-8ba4-89d63e660de1 swap swap pri=8 0 0
```

* Recargar los daemons de systemd
```
[root@server ~]# systemctl daemon-reload
```

* Habilitar particones y swap

Para las particiones Linux, ejecutar:
```
[root@server ~]# mount -a
```
```
[root@server ~]# df -h | grep pdata*
/dev/sdd1              921M   24K  857M   1% /pdata01
/dev/sdd2              948M   39M  909M   5% /pdata02
```

Para las particiones swap, ejecutar:
```
[root@server ~]# swapon -a
```
```
[root@server ~]# swapon -s
Filename                                Type            Size            Used            Priority
/dev/dm-1                               partition       2097148         0               -2
/dev/sdb5                               partition       1048572         0               2
/dev/sdc3                               partition       1048572         0               4
/dev/sdd3                               partition       976892          0               8
```

Reiniciar y validar
```
[root@server ~]# reboot
```

<p><br><a href="rhel">Volver al Indice</a></p>
