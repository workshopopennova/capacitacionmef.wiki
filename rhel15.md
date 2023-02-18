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

**Preparación de dispositivos físicos**
<br>La partición es opcional cuando ya está presente. Use el comando parted, fdisk o gdisk para crear una nueva partición en el dispositivo físico. Establezca el dispositivo físico en el tipo de partición Linux LVM. Este tipo de código por lo general es 8e para fdisk, 8e00 para gdisk y lvm para parted.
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

# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 

<br>

**Solución:**


<p><br><a href="rhel">volver</a></p>
