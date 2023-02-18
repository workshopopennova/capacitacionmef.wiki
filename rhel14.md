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


<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel022-0.png?raw=true"width="800" height="600"></p>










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
