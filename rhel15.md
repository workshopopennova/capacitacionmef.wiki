<h1>Gestión de almacenamiento avanzado</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel023.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de LVM.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de almacenamiento de tipo LVM.

**Secciones:**
  * Configuración de almacenamiento de tipo LVM. (Teoría - Demostración)

**Laboratorio:**
  * Administrando particiones LVM.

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
[root@server ~]# parted /dev/sde mklabel gpt
```
```
[root@server ~]# parted /dev/sde mkpart lvdata01 ext4 1M 1001M
```
```
[root@server ~]# parted /dev/sde mkpart lvdata01 xfs 1001M 2002M
```
```
[root@server ~]# parted /dev/sde set 1 lvm on
```
```
[root@server ~]# parted /dev/sde set 2 lvm on
```
```
[root@server ~]# parted -l | grep -A 9 /dev/sde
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
[root@server ~]# fdisk /dev/sdb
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
[root@server ~]# gdisk /dev/sdc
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
[root@server ~]# pvcreate /dev/sde1 /dev/sde2 
  Physical volume "/dev/sde1" successfully created.
  Physical volume "/dev/sde2" successfully created.
```

Se habilitan los comandos pvs y pvdisplay para consultar información de volúmenes físicos.
```
[root@server ~]# pvs /dev/sde*
  Cannot use /dev/sde: device is not in devices file
  PV         VG Fmt  Attr PSize   PFree  
  /dev/sde1     lvm2 ---  954.00m 954.00m
  /dev/sde2     lvm2 ---  954.00m 954.00m
```
```
[root@server ~]# pvdisplay /dev/sde*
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
[root@server ~]# vgcreate vgdata /dev/sde1 /dev/sde2 -s 32M
```

Se habilitan los comandos vgs y vgdisplay para consultar información de grupo de volumenes.
```
[root@server ~]# vgs vgdata
  VG     #PV #LV #SN Attr   VSize VFree
  vgdata   2   0   0 wz--n- 1.81g 1.81g
```
```
[root@server ~]# vgdisplay vgdata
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
[root@server ~]# lvcreate -L 200M -n lvdata01 vgdata
  Rounding up size to full physical extent 224.00 MiB
  Logical volume "lvdata01" created.
```
```
[root@server ~]# lvcreate -l 7 -n lvdata02 vgdata
  Logical volume "lvdata02" created.
```

Se habilitan los comandos lvs y lvdisplay para consultar información de volúmenes logicos.
```
[root@server ~]# lvs vgdata
  LV       VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lvdata01 vgdata -wi-a----- 224.00m                                                    
  lvdata02 vgdata -wi-a----- 224.00m
```
```
[root@server ~]# lvdisplay vgdata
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
[root@server ~]# ls -l /dev/vgdata/*
lrwxrwxrwx. 1 root root 7 Feb 18 16:26 /dev/vgdata/lvdata01 -> ../dm-2
lrwxrwxrwx. 1 root root 7 Feb 18 16:27 /dev/vgdata/lvdata02 -> ../dm-3
```
```
[root@server ~]# ls -l /dev/mapper/vgdata-*
lrwxrwxrwx. 1 root root 7 Feb 18 16:26 /dev/mapper/vgdata-lvdata01 -> ../dm-2
lrwxrwxrwx. 1 root root 7 Feb 18 16:27 /dev/mapper/vgdata-lvdata02 -> ../dm-3
```

Para consultar los recursos de dm-2 y dm-3 puede utilizar:
```
[root@server ~]# dmsetup info -c | grep vgdata
vgdata-lvdata01  253   2 L--w    0    1      0 LVM-nq44OCR2obzk2Q1rFccOi71dlvEeI905M7JLyF0yBCUw4iG07YmfSiP7aphCjlLQ
vgdata-lvdata02  253   3 L--w    0    1      0 LVM-nq44OCR2obzk2Q1rFccOi71dlvEeI905RZ18xbguzjI9NnsQLY5CwCF0i61fxCSH
```

### Formatear volúmenes lógicos
Seleccionar el formato de archivo que necesite, en este caso utilizaremos ext4 para /dev/vgdata/lvdata01 y xfs para /dev/vgdata/lvdata02
```
[root@server ~]# mkfs.ext4 /dev/vgdata/lvdata01 -L lvdata01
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
[root@server ~]# mkfs.xfs /dev/vgdata/lvdata02 -L lvdata02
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
[root@server ~]# blkid | sort | grep vgdata
/dev/mapper/vgdata-lvdata01: LABEL="lvdata01" UUID="f84a9f65-62e4-44ab-a138-98c9f34bc1d3" TYPE="ext4"
/dev/mapper/vgdata-lvdata02: LABEL="lvdata02" UUID="8b96b063-0cde-42af-ad03-1c1b4503bdcc" TYPE="xfs"
```

### Crear puntos de montaje
Crear los puntos de montaje que necesite.
```
[root@server ~]# mkdir -pv /lvdata0{1..2}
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
[root@server ~]# systemctl daemon-reload 
```

```
[root@server ~]# df -h | grep vgdata
/dev/mapper/vgdata-lvdata01  204M   14K  189M   1% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   13M  206M   6% /lvdata02
```

```
[root@server ~]# cp -r /etc/ /lvdata01/
```
```
[root@server ~]# cp -r /etc/ /lvdata02/
```

### Extender volúmenes de grupo
Para extender un volumen de grupo necesitamos 1 o mas volúmenes físicos. Para eso debemos o crear nuevas particiones donde exista espacio disponible o utilizar el disco completo.
```
[root@server ~]# pvcreate /dev/sdf 
  Physical volume "/dev/sdf" successfully created.
```

Consultar la información antes de adicionar un nuevo volumen físico.
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sde2  vgdata lvm2 a--  928.00m 928.00m
```

Adicionar el nuevo volumen físico al volumen de grupo
```
[root@server ~]# vgextend vgdata /dev/sdf 
  Volume group "vgdata" successfully extended
```

Volver a consultar el volumen de grupo
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sde2  vgdata lvm2 a--  928.00m 928.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g  <4.97gvgs
```
```
[root@server ~]# vgs vgdata
  VG     #PV #LV #SN Attr   VSize VFree
  vgdata   3   2   0 wz--n- 6.78g 6.34g
```

### Reducir volúmenes de grupo
Para reducir volúmenes de grupo deberá liberar cualquier volumen físico que este sin información. En caso que el volumen físico se encuentre con información puede utilizar pvmove para mover esta información de un disco a otro, sin afectar el servicio. 

En este caso retiraremos tanto /dev/sde1 y /dev/sde2 del volumen de grupo vgdata. El disco nuevo /dev/sdf quedara como unido volumen físico.
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sde2  vgdata lvm2 a--  928.00m 928.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g  <4.97g
```

```
[root@server ~]# vgreduce vgdata /dev/sde2 
  Removed "/dev/sde2" from volume group "vgdata"
```

En el caso de /dev/sde1 cuenta con data, por lo que movemos esa información a /dev/sdf con pvmove.
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g  <4.97g
```
```
[root@server ~]# pvmove /dev/sde1 /dev/sdf 
  /dev/sde1: Moved: 7.14%
  /dev/sde1: Moved: 50.00%
  /dev/sde1: Moved: 100.00%
```

Ahora podemos retirar /dev/sde1

```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 928.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g   4.53g
```
```
[root@server ~]# vgreduce vgdata /dev/sde1 
  Removed "/dev/sde1" from volume group "vgdata"
```

### Extender volúmenes lógicos
Para extender volúmenes lógicos el procedimiento puede variar según el formato de archivos utilizado.

**Para EXT4 el procedimiento sobre lvdata01 es:**

Verificar el espacio utilizado y el espacio disponible
```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  204M   20M  169M  11% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   35M  185M  16% /lvdata02
```

```
[root@server ~]# vgs vgdata
  VG     #PV #LV #SN Attr   VSize  VFree
  vgdata   1   2   0 wz--n- <4.97g 4.53g
```

Extender el volumen logico lvdata01 formato ext4
```
[root@server ~]# lvextend -L 500M /dev/vgdata/lvdata01 
  Rounding size to boundary between physical extents: 512.00 MiB.
  Size of logical volume vgdata/lvdata01 changed from 224.00 MiB (7 extents) to 512.00 MiB (16 extents).
  Logical volume vgdata/lvdata01 successfully resized.
```

```
[root@server ~]# resize2fs -p /dev/vgdata/lvdata01 
resize2fs 1.46.5 (30-Dec-2021)
Filesystem at /dev/vgdata/lvdata01 is mounted on /lvdata01; on-line resizing required
old_desc_blocks = 2, new_desc_blocks = 4
The filesystem on /dev/vgdata/lvdata01 is now 524288 (1k) blocks long.
```

```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  474M   20M  427M   5% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   35M  185M  16% /lvdata02
```

**Para XFS el procedimiento sobre lvdata02 es:**
Verificar el espacio utilizado y el espacio disponible
```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  474M   20M  427M   5% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   35M  185M  16% /lvdata02
```

```
[root@server ~]# vgs vgdata
  VG     #PV #LV #SN Attr   VSize  VFree
  vgdata   1   2   0 wz--n- <4.97g 4.25g
```

Extender el volumen logico lvdata02 formato xfs
```
[root@server ~]# lvextend -l 16 /dev/vgdata/lvdata02
  Size of logical volume vgdata/lvdata02 changed from 224.00 MiB (7 extents) to 512.00 MiB (16 extents).
  Logical volume vgdata/lvdata02 successfully resized.
```

```
[root@server ~]# xfs_growfs /dev/vgdata/lvdata02 
meta-data=/dev/mapper/vgdata-lvdata02 isize=512    agcount=4, agsize=14336 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=57344, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=1368, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 57344 to 131072
```

```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  474M   20M  427M   5% /lvdata01
/dev/mapper/vgdata-lvdata02  507M   37M  470M   8% /lvdata02
```

### Reducir volúmenes lógicos
Solo es posible reducir volúmenes lógicos que hayan utilizado el formato de archivos ext4 o extN. Volumenes logicos que hayan sido particionados con xfs no pueden ser reducidos por lvm, ya que xfs esta pensado como formato de archivos para particiones grandes.

**Para EXT4 el procedimiento sobre lvdata01 es:**

Verificar el espacio utilizado y el espacio disponible
```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  204M   20M  169M  11% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   35M  185M  16% /lvdata02
```

Reducir el volumen logico lvdata01 formato ext4, ejecutar estos pasos en orden, ya que es un proceso muy sensible y de ejecutarlo mal puede corromper la data.
```
[root@server ~]# umount /lvdata01
```
```
[root@server ~]# fsck -f /dev/vgdata/lvdata01 
fsck from util-linux 2.37.4
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
lvdata01: 928/131072 files (0.2% non-contiguous), 59709/524288 blocks
```

```
[root@server ~]# resize2fs -p /dev/vgdata/lvdata01 320M
resize2fs 1.46.5 (30-Dec-2021)
Resizing the filesystem on /dev/vgdata/lvdata01 to 327680 (1k) blocks.
Begin pass 3 (max = 64)
Scanning inode table          XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
The filesystem on /dev/vgdata/lvdata01 is now 327680 (1k) blocks long.
```

```
[root@server ~]# lvreduce -L 320M /dev/vgdata/lvdata01 
  WARNING: Reducing active logical volume to 320.00 MiB.
  THIS MAY DESTROY YOUR DATA (filesystem etc.)
Do you really want to reduce vgdata/lvdata01? [y/n]: y
  Size of logical volume vgdata/lvdata01 changed from 512.00 MiB (16 extents) to 320.00 MiB (10 extents).
  Logical volume vgdata/lvdata01 successfully resized.
```

```
[root@server ~]# mount -a
```

```
[root@server ~]# df -h | sort | grep lvdata
/dev/mapper/vgdata-lvdata01  294M   20M  256M   8% /lvdata01
/dev/mapper/vgdata-lvdata02  507M   37M  470M   8% /lvdata02
```

# Laboratorio: Administrando particiones LVM.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Crear **2 particiones primarias** en el disco **/dev/sde**, utilizar la herramienta parted como sugerencia o en su defecto la que le sea mas familiar.
2. Crear un **volumen de grupo** llamado **vgdata** que tendrá los volúmenes físicos /dev/sde1 y /dev/sde2**, el tamaño debe ser de **32M**.
3. Crear **2 volúmenes lógicos** con las siguientes consideraciones:
* Los nombres de los volúmenes lógicos serán **lvdata01** y **lvdata02**
* El tamaño de los **volúmenes lógicos** sera de **224M** cada uno
* El **volumen de grupo** a utilizar es **vgdata**
* El formato de archivos del volumen **lvdata01** es de tipo **ext4**
* El formato de archivos del volumen **lvdata02** es de tipo **xfs**
* Los puntos de montaje son **/lvdata01** y **/lvdata02** respectivamente
* Configurar de manera persistente en el archivo **/etc/fstab** y montar los volúmenes en el sistema
* Hacer una copia de **/etc/** hacia **/lvdata01** y **/lvdata02** respectivamente.
4. Extender el volumen de grupo **vgdata** adicionando el volumen físico con el disco **/dev/sdf**
5. Reducir el volumen de grupo **vgdata** de tal forma que los volúmenes físicos **/dev/sde1** y **/dev/sde2** sean removidos y solamente quede **/dev/sdf**
6. Extender el volumen lógico **lvdata01** de tipo **ext4** de **224M** a **512M**
7. Extender el volumen lógico **lvdata02** de tipo **xfs** de **224M** a **512M**
8. Reducir el volumen lógico **lvdata01** de tipo **ext4** de **512** a **320M**

**Nota:**
* Para este laboratorio puede utilizar como referencia la sección de demostraciones de la sesión.
* El solucionario estará en un formato simplificado.
* Solo si formateado las particiones durante las explicacion para reutilizarlas ejecutar wipefs -a

<br>

**Solución:**

1. Crear **2 particiones primarias** en el disco **/dev/sde**, utilizar la herramienta parted como sugerencia o en su defecto la que le sea mas familiar.

Creando las particiones con parted
```
[root@server ~]# parted /dev/sde mklabel gpt mkpart lvdata01 ext4 1M 1001M
```
```
[root@server ~]# parted /dev/sde mkpart lvdata02 xfs 1001M 2002M
```
```
[root@server ~]# parted /dev/sde set 1 lvm on
```
```
[root@server ~]# parted /dev/sde set 2 lvm on
```

Verificar que las particiones se han creado de manera satisfactoria
```
[root@server ~]# parted -l | grep -A 9 /dev/sde
Error: /dev/sdf: unrecognised disk label
Disk /dev/sde: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name      Flags
 1      1049kB  1001MB  1000MB               lvdata01  lvm
 2      1001MB  2002MB  1000MB               lvdata02  lvm
```

2. Crear un **volumen de grupo** llamado **vgdata** que tendrá los volúmenes físicos /dev/sde1 y /dev/sde2**, el tamaño debe ser de **32M**.

```
[root@server ~]# pvcreate /dev/sde1 /dev/sde2 
  Physical volume "/dev/sde1" successfully created.
  Physical volume "/dev/sde2" successfully created.
```
```
[root@server ~]# vgcreate vgdata /dev/sde1 /dev/sde2 -s 32M
  Volume group "vgdata" successfully created
```

3. Crear **2 volúmenes lógicos** con las siguientes consideraciones:

Crear volúmenes lógicos
```
[root@server ~]# lvcreate -L 224M -n lvdata01 vgdata
```
```
[root@server ~]# lvcreate -L 224M -n lvdata02 vgdata
```

Formatear volúmenes logicos
```
[root@server ~]# mkfs.ext4 /dev/vgdata/lvdata01 -L lvdata01
```
```
[root@server ~]# mkfs.xfs /dev/vgdata/lvdata02 -L lvdata02
```

Crear puntos de montaje
```
[root@server ~]# mkdir -pv /lvdata0{1..2}
mkdir: created directory '/lvdata01'
mkdir: created directory '/lvdata02'
```

Registrar las particiones en /etc/fstab
```
[root@server ~]# blkid | sort | grep lvdata
/dev/mapper/vgdata-lvdata01: LABEL="lvdata01" UUID="360c2f62-cee4-4283-a085-5e4503f4bdd7" TYPE="ext4"
/dev/mapper/vgdata-lvdata02: LABEL="lvdata02" UUID="481549dc-26ce-498c-ad32-077ff1bfdc69" TYPE="xfs"
```

Al final del archivo agregar
```
...
# PARTICIONES LVM
UUID=360c2f62-cee4-4283-a085-5e4503f4bdd7 /lvdata01 ext4 defaults 0 0
UUID=481549dc-26ce-498c-ad32-077ff1bfdc69 /lvdata02 xfs defaults 0 0
```

```
[root@server ~]# mount -a
```

```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  204M   14K  189M   1% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   13M  206M   6% /lvdata02
```

```
[root@server ~]# cp -r /etc/ /lvdata01
```
```
[root@server ~]# cp -r /etc/ /lvdata02
```

4. Extender el volumen de grupo **vgdata** adicionando el volumen físico con el disco **/dev/sdf**

```
[root@server ~]# pvcreate /dev/sdf 
  Physical volume "/dev/sdf" successfully created.
```
```
[root@server ~]# vgextend vgdata /dev/sdf 
  Volume group "vgdata" successfully extended
```

5. Reducir el volumen de grupo **vgdata** de tal forma que los volúmenes físicos **/dev/sde1** y **/dev/sde2** sean removidos y solamente quede **/dev/sdf**

Revisar si los volumenes fisicos estan libre o si tiene que mover informacion
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sde2  vgdata lvm2 a--  928.00m 928.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g  <4.97g
```

```
[root@server ~]# vgreduce vgdata /dev/sde2 
  Removed "/dev/sde2" from volume group "vgdata"
```
```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 480.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g  <4.97g
```

```
[root@server ~]# pvmove /dev/sde1 /dev/sdf 
  /dev/sde1: Moved: 21.43%
  /dev/sde1: Moved: 50.00%
  /dev/sde1: Moved: 100.00%
```

```
[root@server ~]# pvs | grep vgdata
  /dev/sde1  vgdata lvm2 a--  928.00m 928.00m
  /dev/sdf   vgdata lvm2 a--   <4.97g   4.53g
```

```
[root@server ~]# vgreduce vgdata /dev/sde1 
  Removed "/dev/sde1" from volume group "vgdata"
```

6. Extender el volumen lógico **lvdata01** de tipo **ext4** de **224M** a **512M**
```
[root@server ~]# lvextend -L 512M /dev/vgdata/lvdata01 
  Size of logical volume vgdata/lvdata01 changed from 224.00 MiB (7 extents) to 512.00 MiB (16 extents).
  Logical volume vgdata/lvdata01 successfully resized.
```

```
[root@server ~]# resize2fs -p /dev/vgdata/lvdata01 
resize2fs 1.46.5 (30-Dec-2021)
Filesystem at /dev/vgdata/lvdata01 is mounted on /lvdata01; on-line resizing required
old_desc_blocks = 2, new_desc_blocks = 4
The filesystem on /dev/vgdata/lvdata01 is now 524288 (1k) blocks long.
```

```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  474M   20M  427M   5% /lvdata01
/dev/mapper/vgdata-lvdata02  219M   35M  185M  16% /lvdata02
```

7. Extender el volumen lógico **lvdata02** de tipo **xfs** de **224M** a **512M**

```
[root@server ~]# lvextend -L 512M /dev/vgdata/lvdata02 
  Size of logical volume vgdata/lvdata02 changed from 224.00 MiB (7 extents) to 512.00 MiB (16 extents).
  Logical volume vgdata/lvdata02 successfully resized.
```

```
[root@server ~]# xfs_growfs /dev/vgdata/lvdata02 
meta-data=/dev/mapper/vgdata-lvdata02 isize=512    agcount=4, agsize=14336 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1
data     =                       bsize=4096   blocks=57344, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=1368, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 57344 to 131072
```

```
[root@server ~]# df -h | grep lvdata
/dev/mapper/vgdata-lvdata01  474M   20M  427M   5% /lvdata01
/dev/mapper/vgdata-lvdata02  507M   37M  470M   8% /lvdata02
```

8. Reducir el volumen lógico **lvdata01** de tipo **ext4** de **512** a **320M**

```
[root@server ~]# umount /lvdata01
```

```
[root@server ~]# fsck -f /dev/vgdata/lvdata01 
fsck from util-linux 2.37.4
e2fsck 1.46.5 (30-Dec-2021)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
lvdata01: 942/131072 files (0.2% non-contiguous), 59741/524288 blocks
```

```
[root@server ~]# resize2fs -p /dev/vgdata/lvdata01 320M
resize2fs 1.46.5 (30-Dec-2021)
Resizing the filesystem on /dev/vgdata/lvdata01 to 327680 (1k) blocks.
Begin pass 3 (max = 64)
Scanning inode table          XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
The filesystem on /dev/vgdata/lvdata01 is now 327680 (1k) blocks long.
```

```
[root@server ~]# lvreduce -L 320M /dev/vgdata/lvdata01 
  WARNING: Reducing active logical volume to 320.00 MiB.
  THIS MAY DESTROY YOUR DATA (filesystem etc.)
Do you really want to reduce vgdata/lvdata01? [y/n]: y
  Size of logical volume vgdata/lvdata01 changed from 512.00 MiB (16 extents) to 320.00 MiB (10 extents).
  Logical volume vgdata/lvdata01 successfully resized.
```

```
[root@server ~]# mount -a
```

```
[root@server ~]# df -h | sort | grep lvdata
/dev/mapper/vgdata-lvdata01  294M   20M  256M   8% /lvdata01
/dev/mapper/vgdata-lvdata02  507M   37M  470M   8% /lvdata02
```



<p><br><a href="rhel">Volver al Indice</a></p>
