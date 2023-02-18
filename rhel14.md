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
* Tamaño de partición de 32 bits.

**Esquema de partición GPT**
* Estándar en los sistemas que ejecutan el firmware del UEFI.
* Soporta como máximo 128 particiones primarias.
* Soporta hasta 2^64 x 512 = 9.4Zb
* Tamaño de partición de 64 bits.

<br>

**Cuadro comparativo MBR vs GPT**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel022-1.png?raw=true"width="800" height="600"></p>

### Comandos de almacenamiento

Para mostrar información general de los dispositivos del sistema, en potencia de 1024, ejecutar:
```
# df -h
```

Para mostrar información general de los dispositivos del sistema, en potencia de 1000 (Sistema Internacional), ejecutar:
```
# df -H
```

Para mostrar información general de inodos del sistema.
```
# df -i
```

Para obtener información del espacio utilizado, ejecutar:
```
# du -sh /recurso
```

Para enumerar los dispositivos de bloque, ejecutar:
```
# lsblk
```
```
# blkid
```

Para ver los recursos montados en el sistema, ejecutar:
```
# mount
```

Para montar un recurso de almacenamiento en el sistema, ejecutar:
```
# mount /dev/<device> /<mount_point>
```

Para desmontar un recurso de almacenamiento en el sistema, ejecutar:
```
# umount /<mount_point>
```

Para listar información de un dispositivo, ejecutar:
```
# fdisk -l /dev/sda
```
```
# gdisk -l /dev/sda
```
```
# parted -l /dev/sda
```

Para consultar la lista de particiones que el kernel reconoce, ejecutar:
```
# cat /proc/partitions 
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

### Particionando discos con MBR (Demostración)
La herramienta fdisk en sus ultimas versiones nos permite particionar tanto tablas de particiones MBR como GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo MBR.

* Crear 2 particiones primarias de 1GB cada una en el disco /dev/sdb, con tabla de particiones MBR.
```
# fdisk /dev/sdb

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
# partprobe
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
# cat /proc/partitions 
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
# mkfs.ext4 /dev/sdb1 -L fdata01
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
# mkfs.xfs /dev/sdb2 -L fdata02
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
# mkdir -pv /fdata01 /fdata02
mkdir: created directory '/fdata01'
mkdir: created directory '/fdata02'
```

* Ejecutar el comando blkid para obtener la información de las particiones.
```
# blkid | sort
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
# mount /dev/sdb1 /fdata01/
```
```
# mount /dev/sdb2 /fdata02/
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

* Validar el archivo /etc/fstab
```
# grep .*fdata* /etc/fstab 
UUID=994cc94a-94f7-4a30-a1e4-c53b198b884f /fdata01 ext4 defaults 0 0
UUID=c0682719-a2ba-4222-b0cf-911685f15ae8 /fdata02 xfs defaults 0 0
```

* Desmontar los recursos /fdata01 y /fdata02 que están montados en la sesión 
```
# umount /fdata01 /fdata02
```

* Validar que ya no se encuentran activos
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
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
# mount -a
```

* Validar que las particiones /dev/sdb1 y /dev/sdb2 estén montadas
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

### Particionando discos con GPT (Demostración)
La herramienta gdisk nos permite particionar tablas de particiones GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo GPT.

* Crear 3 particiones primarias de 1GB cada una en el disco /dev/sdc, con tabla de particiones GPT.
```
# gdisk /dev/sdc 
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
# udevadm settle
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
# cat /proc/partitions 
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
# mkfs.ext4 /dev/sdc1 -L gdata01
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
# mkfs.xfs /dev/sdc2 -L gdata02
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

* Crear los puntos de montaje /gdata01 y /gdata02
```
# mkdir -pv /gdata01 /gdata02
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

* Validar el archivo /etc/fstab
```
# grep .*gdata* /etc/fstab 
UUID=e4c9e24c-8449-453f-a790-a88e2063dc30 /gdata01 ext4 defaults 0 0 
UUID=7eb5f2ca-31da-4be7-a19d-67b308ad20e7 /gdata02 xfs defaults 0 0
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
# mount -a
```

* Validar que las particiones /dev/sdc1 y /dev/sdc2 estén montadas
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
/dev/sdc1              974M   24K  907M   1% /gdata01
/dev/sdc2             1014M   40M  975M   4% /gdata02
```


### Particionando discos con GPT (Demostración)
La herramienta parted nos permite particionar tablas de particiones MBR y GPT, en esta demostración la utilizaremos para crear una tabla de particionamiento de tipo GPT.

* Crear 3 particiones primarias de 1GB cada una en el disco /dev/sdd, con tabla de particiones GPT.
```
# gdisk /dev/sdc 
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
# udevadm settle
```

* Consultar el archivo /proc/partitions, debemos poder ver la partición creada, en caso que los comandos mencionados no refresquen esta información, se deberá reiniciar el sistema.
```
# cat /proc/partitions 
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
# mkfs.ext4 /dev/sdc1 -L gdata01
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
# mkfs.xfs /dev/sdc2 -L gdata02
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

* Crear los puntos de montaje /gdata01 y /gdata02
```
# mkdir -pv /gdata01 /gdata02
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

* Validar el archivo /etc/fstab
```
# grep .*gdata* /etc/fstab 
UUID=e4c9e24c-8449-453f-a790-a88e2063dc30 /gdata01 ext4 defaults 0 0 
UUID=7eb5f2ca-31da-4be7-a19d-67b308ad20e7 /gdata02 xfs defaults 0 0
```

* Ejecutar el comando mount para que lea el archivo /etc/fstab, en esta oportunidad las particiones configuradas deben montarse de forma predeterminada.
```
# mount -a
```

* Validar que las particiones /dev/sdc1 y /dev/sdc2 estén montadas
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
/dev/sdc1              974M   24K  907M   1% /gdata01
/dev/sdc2             1014M   40M  975M   4% /gdata02
```














# Configuración de particionamiento Swap. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de particionamiento Swap mediante el uso de la linea de comandos.

## Configuración de  redes con NetworkManager - nmcli. (Teoría - Demostración).

# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 

<br>

**Solución:**


<p><br><a href="rhel">volver</a></p>
