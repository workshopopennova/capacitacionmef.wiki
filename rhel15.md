<h1>Gestión de almacenamiento avanzado</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel023.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de LVM.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de almacenamiento de tipo LVM.

**Secciones:**
  * Configuración de almacenamiento de tipo LVM. (Teoría - Demostración)

**Laboratorio:**
  * Controlando particiones LVM.

# Configuración de almacenamiento de tipo LVM. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de firewalld mediante el uso de la linea de comandos y web.

## Introducción a Logical Volume Management. (Teoría - Demostración)
La gestión de volúmenes lógicos (LVM) crea una capa de abstracción sobre el almacenamiento físico, lo que le ayuda a crear volúmenes de almacenamiento lógico. Esto proporciona una flexibilidad mucho mayor en varias formas que el uso directo del almacenamiento físico.

**Arquitectura LVM**
<br>Los componentes de LVM son los siguientes:

* **Physical volume**
<br>Un volumen físico (PV) es una partición o un disco completo designado para el uso de LVM.

* **Volume group**
<br>Un grupo de volúmenes (VG) es una colección de volúmenes físicos (PV), que crea un grupo de espacio en disco a partir del cual se pueden asignar volúmenes lógicos.

* **Logical volume**
Un volumen lógico representa un dispositivo de almacenamiento montable.

* **Physical Extent**
Cada volumen físico está dividido en fragmentos de datos, conocidos como extensiones físicas, estas extensiones tienen el mismo tamaño que las extensiones lógicas del grupo de volúmenes.

* **Logical Extent**
Cada volumen lógico se divide en fragmentos de datos, conocidos como extensiones lógicas. El tamaño de la extensión es el mismo para todos los volúmenes lógicos del grupo de volúmenes.

<br>

**Flujo de trabajo del administrador de volúmenes lógicos**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel023-0.png?raw=true"width="800" height="400"></p>

<br>

**Relación entre Physical Extent y Logical Extent**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel023-1.png?raw=true"width="800" height="400"></p>

## Creación de almacenamiento LVM (Teoría - Demostración)
La creación de un volumen lógico implica la creación de particiones de dispositivos físicos, volúmenes físicos y grupos de volúmenes. Después de crear un LV, formatee el volumen y móntelo para acceder a él como almacenamiento.

### Preparación de dispositivos físicos
La partición es opcional cuando ya está presente. Use el comando parted, fdisk o gdisk para crear una nueva partición en el dispositivo físico. Establezca el dispositivo físico en el tipo de partición Linux LVM. Este tipo de código por lo general es 8e para fdisk, 8e00 para gdisk y lvm para parted.

* Utilizan do la herramienta **parted**
```
# parted /dev/sde mklabel gpt
```
```
# parted /dev/sde mkpart lvdata01 ext4 1M 1001M
```
```
# parted /dev/sde mkpart lvdata01 xfs 1001M 2002M
```
```
# parted /dev/sde set 1 lvm on
```
```
# parted /dev/sde set 2 lvm on
```
```
# parted -l | grep -A 9 /dev/sde
Disk /dev/sde: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name      Flags
 1      1049kB  1001MB  1000MB               lvdata01  lvm
 2      1001MB  2002MB  1000MB               lvdata02  lvm
```

* Utilizan do la herramienta **fdisk**
<br>El procedimiento es como se indica en el capitulo anterior, solamente el tipo cambia
```
# fdisk /dev/sdb
Command (m for help): n
All space for primary partitions is in use.
Adding logical partition 6
First sector (6297600-10485759, default 6297600): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (6297600-10485759, default 10485759): +1G

Created a new partition 6 of type 'Linux' and of size 1 GiB.

Command (m for help): t
Partition number (1-3,5,6, default 6): 6
Hex code or alias (type L to list all): 8e

Changed type of partition 'Linux' to 'Linux LVM'.
```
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
/dev/sdb1          2048  2099199 2097152   1G  0 Empty
/dev/sdb2       2099200  4196351 2097152   1G 83 Linux
/dev/sdb3       4196352 10485759 6289408   3G  5 Extended
/dev/sdb5       4198400  6295551 2097152   1G 82 Linux swap / Solaris
/dev/sdb6       6297600  8394751 2097152   1G 8e Linux LVM
```

* Utilizan do la herramienta **gdisk**
<br>El procedimiento es como se indica en el capitulo anterior, solamente el tipo cambia
```
[root@server09 ~]# gdisk /dev/sdc
GPT fdisk (gdisk) version 1.0.7

Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present

Found valid GPT with protective MBR; using GPT.

Command (? for help): n
Partition number (4-128, default 4): 4
First sector (34-10485726, default = 6293504) or {+-}size{KMGTP}: 
Last sector (6293504-10485726, default = 10485726) or {+-}size{KMGTP}: +1G
Current type is 8300 (Linux filesystem)
Hex code or GUID (L to show codes, Enter = 8300): 8e00
Changed type of partition to 'Linux LVM'
```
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
Total free space is 2097085 sectors (1024.0 MiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048         2099199   1024.0 MiB  8300  Linux filesystem
   2         2099200         4196351   1024.0 MiB  8300  Linux filesystem
   3         4196352         6293503   1024.0 MiB  8200  Linux swap
   4         6293504         8390655   1024.0 MiB  8E00  Linux LVM
```

### Creación de volúmenes físicos
Use el comando **pvcreate** para etiquetar la partición física como volumen físico de LVM
```
# pvcreate /dev/sde1 /dev/sde2 
  Physical volume "/dev/sde1" successfully created.
  Physical volume "/dev/sde2" successfully created.
```

Se habilitan los comandos pvs y pvdisplay para consultar información de volúmenes físicos.
```
# pvs /dev/sde*
  Cannot use /dev/sde: device is not in devices file
  PV         VG Fmt  Attr PSize   PFree  
  /dev/sde1     lvm2 ---  954.00m 954.00m
  /dev/sde2     lvm2 ---  954.00m 954.00m
```
```
# pvdisplay /dev/sde*
  Cannot use /dev/sde: device is not in devices file
  "/dev/sde1" is a new physical volume of "954.00 MiB"
  --- NEW Physical volume ---
  PV Name               /dev/sde1
  VG Name               
  PV Size               954.00 MiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               uzhmcX-dfiY-2rgP-h2V1-awSU-AJWj-4VAZwS
   
  "/dev/sde2" is a new physical volume of "954.00 MiB"
  --- NEW Physical volume ---
  PV Name               /dev/sde2
  VG Name               
  PV Size               954.00 MiB
  Allocatable           NO
  PE Size               0   
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               bezU15-hdgH-4Cc3-h96r-4W6j-M3CN-EFGKn9
```






# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 

<br>

**Solución:**


<p><br><a href="rhel">volver</a></p>
