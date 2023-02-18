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

### Creación de un grupo de volúmenes
El comando **vgcreate** crea uno o más volúmenes físicos en un grupo de volúmenes.
```
# vgcreate vgdata /dev/sde1 /dev/sde2 -s 32M
```

Se habilitan los comandos vgs y vgdisplay para consultar información de grupo de volumenes.
```
# vgs vgdata
  VG     #PV #LV #SN Attr   VSize VFree
  vgdata   2   0   0 wz--n- 1.81g 1.81g
```
```
# vgdisplay vgdata
  --- Volume group ---
  VG Name               vgdata
  System ID             
  Format                lvm2
  Metadata Areas        2
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                2
  Act PV                2
  VG Size               1.81 GiB
  PE Size               32.00 MiB
  Total PE              58
  Alloc PE / Size       0 / 0   
  Free  PE / Size       58 / 1.81 GiB
  VG UUID               nq44OC-R2ob-zk2Q-1rFc-cOi7-1dlv-EeI905
```

### Creación de un volumen lógico
El comando **lvcreate** crea un nuevo volumen lógico desde las PE disponibles en un grupo de volúmenes
```
# lvcreate -L 200M -n lvdata01 vgdata
  Rounding up size to full physical extent 224.00 MiB
  Logical volume "lvdata01" created.
```
```
# lvcreate -l 7 -n lvdata02 vgdata
  Logical volume "lvdata02" created.
```

Se habilitan los comandos lvs y lvdisplay para consultar información de volúmenes logicos.
```
# lvs vgdata
  LV       VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lvdata01 vgdata -wi-a----- 224.00m                                                    
  lvdata02 vgdata -wi-a----- 224.00m
```
```
# lvdisplay vgdata
  --- Logical volume ---
  LV Path                /dev/vgdata/lvdata01
  LV Name                lvdata01
  VG Name                vgdata
  LV UUID                M7JLyF-0yBC-Uw4i-G07Y-mfSi-P7ap-hCjlLQ
  LV Write Access        read/write
  LV Creation host, time server09.opennova.pe, 2023-02-18 16:26:59 -0500
  LV Status              available
  # open                 0
  LV Size                224.00 MiB
  Current LE             7
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:2
   
  --- Logical volume ---
  LV Path                /dev/vgdata/lvdata02
  LV Name                lvdata02
  VG Name                vgdata
  LV UUID                RZ18xb-guzj-I9Nn-sQLY-5CwC-F0i6-1fxCSH
  LV Write Access        read/write
  LV Creation host, time server09.opennova.pe, 2023-02-18 16:27:47 -0500
  LV Status              available
  # open                 0
  LV Size                224.00 MiB
  Current LE             7
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:3
```

**NOTA:** Una vez creados los volúmenes lógicos se crean recursos en /dev/<volume_group>/<logical_volume> y en /dev/mapper/<voluime_group>-<logical_volume), para manipular estos volúmenes lógicos puede utilizar cualquier de las 2 rutas:
```
ls -l /dev/vgdata/*
lrwxrwxrwx. 1 root root 7 Feb 18 16:26 /dev/vgdata/lvdata01 -> ../dm-2
lrwxrwxrwx. 1 root root 7 Feb 18 16:27 /dev/vgdata/lvdata02 -> ../dm-3
```
```
# ls -l /dev/mapper/vgdata-*
lrwxrwxrwx. 1 root root 7 Feb 18 16:26 /dev/mapper/vgdata-lvdata01 -> ../dm-2
lrwxrwxrwx. 1 root root 7 Feb 18 16:27 /dev/mapper/vgdata-lvdata02 -> ../dm-3
```

Para consultar los recursos de dm-2 y dm-3 puede utilizar:
```
# dmsetup info -c | grep vgdata
vgdata-lvdata01  253   2 L--w    0    1      0 LVM-nq44OCR2obzk2Q1rFccOi71dlvEeI905M7JLyF0yBCUw4iG07YmfSiP7aphCjlLQ
vgdata-lvdata02  253   3 L--w    0    1      0 LVM-nq44OCR2obzk2Q1rFccOi71dlvEeI905RZ18xbguzjI9NnsQLY5CwCF0i61fxCSH
```

### Formatear volúmenes lógicos
Seleccionar el formato de archivo que necesite, en este caso utilizaremos ext4 para /dev/vgdata/lvdata01 y xfs para /dev/vgdata/lvdata02
```
# mkfs.ext4 /dev/vgdata/lvdata01 -L lvdata01
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done                            
Creating filesystem with 229376 1k blocks and 57344 inodes
Filesystem UUID: f84a9f65-62e4-44ab-a138-98c9f34bc1d3
Superblock backups stored on blocks: 
        8193, 24577, 40961, 57345, 73729, 204801, 221185

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done 
```
```
# mkfs.xfs /dev/vgdata/lvdata02 -L lvdata02
meta-data=/dev/vgdata/lvdata02   isize=512    agcount=4, agsize=14336 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=57344, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=1368, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
Discarding blocks...Done.
```

Verificar que se muestren las particiones con sus formatos de archivos respectivos
```
# blkid | sort | grep vgdata
/dev/mapper/vgdata-lvdata01: LABEL="lvdata01" UUID="f84a9f65-62e4-44ab-a138-98c9f34bc1d3" TYPE="ext4"
/dev/mapper/vgdata-lvdata02: LABEL="lvdata02" UUID="8b96b063-0cde-42af-ad03-1c1b4503bdcc" TYPE="xfs"
```

### Crear puntos de montaje
Crear los puntos de montaje que necesite.
```
# mkdir -pv /lvdata0{1..2}
mkdir: created directory '/lvdata01'
mkdir: created directory '/lvdata02'
```

### Registrarlos en /etc/fstab
Al final de archivo colocar
```
...
# PARTICIONES LVM
UUID=f84a9f65-62e4-44ab-a138-98c9f34bc1d3 /lvdata01 ext4 defaults 0 0
UUID=8b96b063-0cde-42af-ad03-1c1b4503bdcc /lvdata02 xfs defaults 0 0
```

```
# systemctl daemon-reload 
```

```
# df -h | grep vgdata
/dev/mapper/vgdata-lvdata01  204M   14K  189M   1% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   13M  206M   6% /lvdata02
```

```
# cp -r /etc/ /lvdata01/
```
```
# cp -r /etc/ /lvdata02/
```

# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 

<br>

**Solución:**


<p><br><a href="rhel">volver</a></p>
