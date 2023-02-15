<h1>Gestión de Selinux</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel020.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de Selinux.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de sistema con Selinux.

**Secciones:**
  * Introducción y Verificación de Selinux en el sistema operativo . (Teoría - Demostración)
  * Configuración de contextos de seguridad Selinux. (Teoría - Demostración)
  * Configuración de Selinux Booleans. (Teoría - Demostración)

**Laboratorio:**
  * Controlando servicios con Selinux.


# Introduccion y Verificación de Selinux en el sistema operativo . (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Entender y Verificar la configuración de Selinux en el sistema.

## Introducción a Selinux (Teoría)
Security Enhanced Linux (SELinux) proporciona una capa adicional de seguridad del sistema.

La política de acceso estándar basada en el usuario, el grupo y otros permisos, conocida como Control de Acceso Discrecional (DAC), no permite a los administradores del sistema crear políticas de seguridad completas y granulares, como restringir aplicaciones específicas para que sólo vean los archivos de registro, mientras que se permite a otras aplicaciones añadir nuevos datos a los archivos de registro.

SELinux implementa el Control de Acceso Obligatorio (MAC). Cada proceso y recurso del sistema tiene una etiqueta de seguridad especial llamada SELinux context. Un contexto de SELinux, a veces denominado SELinux label, es un identificador que abstrae los detalles a nivel de sistema y se centra en las propiedades de seguridad de la entidad. Esto no sólo proporciona una forma consistente de referenciar objetos en la política de SELinux, sino que también elimina cualquier ambigüedad que pueda encontrarse en otros métodos de identificación.

<br>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel020-0.png?raw=true"width="800" height="400"></p>
<br>

La política de SELinux utiliza estos contextos en una serie de reglas que definen cómo los procesos pueden interactuar entre sí y con los distintos recursos del sistema. Por defecto, la política no permite ninguna interacción a menos que una regla conceda explícitamente el acceso.

Los contextos de SELinux tienen varios campos: usuario, rol, tipo y nivel de seguridad.
```
system_u:object_r:passwd_file_t:s0
```

Lo que permite a Selinux poder mantener configuraciones encapsuladas de ecosistemas de servicios independientes dentro del sistema operativo, es decir solamente los componentes de un servicio como procesos, archivos, usuarios, puertos, etc que solo pertenecen a un servicio se conocen entre si a través de los contextos de seguridad o etiquetas Selinux.

Por ejemplo esta imagen define los recursos que conforman parte del servicio postgresql con SELinux configurado.

 ![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel020-2.PNG)

<br>

### Modos operativos de SELinux
SELinux tiene los siguientes modos operativos:
* **Enforcing:** SELinux hace cumplir las políticas cargadas. Este modo es el predeterminado en
Red Hat Enterprise Linux.
* **Permissive:** SELinux carga las políticas y está activo, pero en lugar de aplicar (enforcing) las
reglas de control de acceso, registra las infracciones de acceso. Este modo es útil para probar y
solucionar problemas de aplicaciones y reglas.
* **Disabled:** SELinux está desactivado. Las infracciones de SELinux no se rechazan ni se
registran. Se desaconseja deshabilitar SELinux.

La configuración de estos modos lo puede modificar de forma persistente editando el archivo **/etc/selinux/config** con la directiva **SELINUX=**
```
# cat /etc/selinux/config 

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
# See also:
# https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-selinux/#getting-started-with-selinux-selinux-states-and-modes
#
# NOTE: In earlier Fedora kernel builds, SELINUX=disabled would also
# fully disable SELinux during boot. If you need a system with SELinux
# fully disabled instead of SELinux running with no policy loaded, you
# need to pass selinux=0 to the kernel command line. You can use grubby
# to persistently set the bootloader to boot with selinux=0:
#
#    grubby --update-kernel ALL --args selinux=0
#
# To revert back to SELinux enabled:
#
#    grubby --update-kernel ALL --remove-args selinux
#
SELINUX=enforcing
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

Para cambiar de modo en la sesión podemos ejecutar el comando getenforce para ver y setenforce para cambiar de modo.

Para ver el modo actual de SELinux ejecutar:
```
# getenforce 
Enforcing
```

Para cambiar el modo actual de SELinux ejecutar:
```
# setenforce 
usage:  setenforce [ Enforcing | Permissive | 1 | 0 ]
```

Para cambiar al modo Permissive ejecutar:
```
# setenforce 0
# getenforce 
Permissive
```

Para cambiar al modo Enforcing ejecutar:
```
# setenforce 1
# getenforce 
Enforcing
```

**Notas:**

* En Red Hat Enterprise Linux 9, SELinux solo se puede deshabilitar por completo usando el parámetro de kernel selinux=0. Ya no se soporta  la opción de SELINUX=disabled en el archivo de configuración /etc/selinux/config.

* A partir de RHEL 9, si se deshabilita SELinux en el archivo /etc/selinux/config, SELinux se inicia y ejecuta la aplicación activa (enforcing), pero sin cargar ninguna política. Debido a que las reglas de política definen acciones permitidas, si no se carga ninguna política, se rechazan todas las acciones. Este comportamiento es intencional y está diseñado para bloquear los intentos maliciosos de eludir la protección de SELinux

### Inspeccionar contextos de seguridad en los recursos del sistema

**Archivos, Directorios y Recursos**
<br>
<br>El comando **ls -Z** nos permite inspeccionar contextos de seguridad Selinux en archivos, directorios y recursos.

Listar contextos de seguridad de directorios
```
# ls -Zd /etc/ssh/
system_u:object_r:etc_t:s0 /etc/ssh/
```

Listar contextos de seguridad de archivos
```
# ls -Z /etc/ssh/sshd_config
system_u:object_r:etc_t:s0 /etc/ssh/sshd_config
```

Listar contextos de seguridad de dispositivos
```
# ls -Z /dev/sda
system_u:object_r:fixed_disk_device_t:s0 /dev/sda
```

Listar contextos de seguridad de binarios
```
# ls -Z /usr/bin/ssh
system_u:object_r:ssh_exec_t:s0 /usr/bin/ssh
```

**Puertos, Sockets**
El comando ss y netstat con la opcion Z nos puede dar informacion del contexto de seguridad del puerto y/o socket.
```
# ss -taun4lpZ | grep sshd
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=918,proc_ctx=system_u:system_r:sshd_t:s0-s0:c0.c1023,fd=3))
```

**Procesos**
El comando ps -aux con la opcion Z nos puede dar informacion del contexto de seguridad de los procesos.
```
# ps -auxZ
LABEL                           USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
system_u:system_r:init_t:s0     root           1  0.0  0.4 172640 16784 ?        Ss   Feb13   0:02 /usr/lib/systemd/systemd --switch
```

```
# ps -auxZ | grep sshd
system_u:system_r:sshd_t:s0-s0:c0.c1023 root 918  0.0  0.2  16144  9468 ?        Ss   Feb13   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
```

# Configuración de contextos de seguridad Selinux. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuración de contextos de seguridad mediante el uso de la linea de comandos.

## Control y Aplicacion de contextos de seguridad SELinux. (Teoría - Demostración).
Todos los recursos, como procesos, archivos y puertos, se etiquetan con un contexto de SELinux. SELinux mantiene una base de datos basada en archivos de políticas de etiquetado de archivos en el directorio /etc/selinux/targeted/contexts/files/.

Existen algunas consideraciones cuando se copian o mueven archivos con los comandos cp y mv. Cuando utilizamos un comando de copia y creacion de archivo de un origen a un destino este hereda el contexto de seguridad del destino, mas cuando movemos un archivo de una ubicacion origen a un destino este conserva los contextos de seguridad del origen.

Creamos un archivo en nuestro espacio de trabajo
```
# touch SelinuxFile
```

Listamos el contexto de seguridad del archivo SelinuxFile
```
# ls -lZ SelinuxFile 
-rw-r--r--. 1 root root unconfined_u:object_r:admin_home_t:s0 0 Feb 14 22:47 SelinuxFile
```

Si copiamos nuestro archivo al directorio /tmp este heredara el contexto de destino
```
# cp SelinuxFile /tmp/
```
```
# ls -Z /tmp/SelinuxFile 
unconfined_u:object_r:user_tmp_t:s0 /tmp/SelinuxFile
```

Mas si movemos nuestro archivo de ~/SelinuxFile a /tmp este conservara el contexto del origen
```
# mv SelinuxFile /tmp/
mv: overwrite '/tmp/SelinuxFile'? yes
```
```
# ls -lZ /tmp/SelinuxFile 
-rw-r--r--. 1 root root unconfined_u:object_r:admin_home_t:s0 0 Feb 14 22:47 /tmp/SelinuxFile
```

### Cambio del contexto de SELinux
Puede cambiar los contextos de SELinux en los archivos con los comandos semanage **fcontext**, **restorecon** y **chcon**.

El comando recomendado para utilizar en el etiquetado del contexto de seguridad tipo es **semanage fcontext**, ya que las configuraciones son persistentes al retiquetado. El sistema linux ante cualquier evento puede retiquetarse sin previo aviso, y solo las etiquetas definidas con semanage fcontext sobreviven al retiquetado.

El comando chcon tambien permite configurar el contexto de seguridad tipo, pero su configuracion no sobrevive a un retiquetado, por lo que se sugiere su uso para pruebas y depuracion.

El comando restorecon restaura contexto de seguridad pre-definidos. Se suele utilizar en conjunto con el comando semanage fcontext con la finalidad de aplicar un contexto de seguridad.

Por ejemplo si queremos definir un directorio para un nuevo webserver en una ruta personalizada podemos ejecutar las siguientes opciones:

Crear un recurso en /virtual e inspeccionar su contexto por defecto
```
```



# Configuración de redes mediante el uso de herramienta grafica. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuracion de la red mediante el uso de la herramienta grafica.

## Configuracion de  redes con NetworkManager - nmtui. (Teoria - Demostracion).

# Laboratorio: Controlando servicios del sistema.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar una ip temporal con el comando ip en la segunda interfaz (ens192) de su servidor, la direccion de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.
2. Configurar una direccion de red utilizando nmcli en la tercera interfaz (ens224) de su servidor, el nombre del perfil debe ser ens224, la direccion de red sera 192.168.102.1X/24, el modo  debe ser estatico, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.
3. Modificar parametros de red utilizando nmcli, agregar al perfil ens224 creado con interfaz (ens224) el parametro connection.autoconnect true. Para aplicar los cambios reiniciar la interfaz.
4. Crear archivo de configuracion personalizado en /etc/NetworkManager/system-connections/ el nombre del archivo debe ser ens256.nmconnection la cual utilizara la cuarta interfaz (ens256), con los siguiente parametros de configuracion. Donde X es el numero de su servidor que puede ser del 1 al 5.
```
[connection]
id=ens256
type=ethernet
interface-name=ens256

[ethernet]

[ipv4]
address1=192.168.103.1X/24
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```
Una vez configurada la interfaz cargar con nmcli. Probar conectividad utilizando la interfaz configurada. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones.

5. Configurar una direccion de red utilizando nmtui, reutilizar la segunda interfaz (ens192), la direccion de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada. 

**NOTA: Para pruebas de conectividad las direcciones disponibles son:**
* 192.168.101.18 - Para la ip configurada en la interfaz ens192
* 192.168.102.18 - Para la ip configurada en la interfaz ens224
* 192.168.103.18 - Para la ip configurada en la interfaz ens256

<br>

**Solución:**

1. Configurar una ip temporal con el comando ip en la segunda interfaz (ens192) de su servidor, la direccion de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.

Verificar la configuracion inicial de la interfaz
```
# ip addr show ens192
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:63:ca brd ff:ff:ff:ff:ff:ff
    altname enp11s0
```

Configurar la ip temporal
```
# ip addr add  192.168.101.19/24 dev ens192
```

Verificar la configuracion de la interfaz
```
# ip addr show ens192
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:63:ca brd ff:ff:ff:ff:ff:ff
    altname enp11s0
    inet 192.168.101.19/24 scope global ens192
       valid_lft forever preferred_lft forever
```

Prueba de conectividad por la interfaz configurada
```
# ping -c 2 -I ens192 192.168.101.18
PING 192.168.101.18 (192.168.101.18) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.18: icmp_seq=1 ttl=64 time=0.341 ms
64 bytes from 192.168.101.18: icmp_seq=2 ttl=64 time=0.299 ms

--- 192.168.101.18 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.299/0.320/0.341/0.021 ms
```

2. Configurar una direccion de red utilizando nmcli en la tercera interfaz (ens224) de su servidor, el nombre del perfil debe ser ens224, la direccion de red sera 192.168.102.1X/24, el modo  debe ser estatico, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.

Utilizar nmcli para configurar la direccion de red
```
# nmcli connection add con-name ens224 type ethernet ifname ens224 ipv4.addresses 192.168.102.19/24 ipv4.method manual
```

Verificar los datos de red configurados en el perfil ens224
```
# nmcli connection show ens224
```

```
# nmcli connection show ens224 | grep ipv4.addresses
ipv4.addresses:                         192.168.102.19/24
```

```
# ip addr show ens224
4: ens224: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:24:be brd ff:ff:ff:ff:ff:ff
    altname enp19s0
    inet 192.168.102.19/24 brd 192.168.102.255 scope global noprefixroute ens224
       valid_lft forever preferred_lft forever
    inet6 fe80::5652:486f:363f:ebca/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

Prueba de conectividad por la interfaz configurada
```
# ping -c 2 -I ens224 192.168.102.18
PING 192.168.102.18 (192.168.102.18) from 192.168.102.19 ens224: 56(84) bytes of data.
64 bytes from 192.168.102.18: icmp_seq=1 ttl=64 time=0.698 ms
64 bytes from 192.168.102.18: icmp_seq=2 ttl=64 time=0.474 ms

--- 192.168.102.18 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1061ms
rtt min/avg/max/mdev = 0.474/0.586/0.698/0.112 ms
```

3. Modificar parametros de red utilizando nmcli, agregar al perfil ens224 creado con interfaz (ens224) el parametro connection.autoconnect true. Para aplicar los cambios reiniciar la interfaz.

Utilizar nmcli para modificar el perfil ens224
```
# nmcli connection modify ens224 connection.autoconnect true
```

Verificar el parametro de red configurado en el perfil ens224
```
# nmcli connection show ens224 | grep connection.autoconnect
connection.autoconnect:                 yes
```

4. Crear archivo de configuracion personalizado en /etc/NetworkManager/system-connections/ el nombre del archivo debe ser ens256.nmconnection la cual utilizara la cuarta interfaz (ens256), con los siguiente parametros de configuracion. Donde X es el numero de su servidor que puede ser del 1 al 5.

Con el siguiente comando podemos enviar una estructura larga de configuracion a la creacion de un archivo

```
# cat << EOF > /etc/NetworkManager/system-connections/ens256.nmconnection 
[connection]
id=ens256
type=ethernet
interface-name=ens256

[ethernet]

[ipv4]
address1=192.168.103.19/24
method=manual
> EOF
```

Verificar que el archivo se haya creado con los parametros correctos.
```
# cat /etc/NetworkManager/system-connections/ens256.nmconnection
```

**Nota: Tambien puede simplemente utilizar el editor vi o vim para crear el archivo con sus parametros correspondientes.**

Colocar los permisos 600
```
chmod 600 /etc/NetworkManager/system-connections/ens256.nmconnection
```

Recargar las conexiones de NetworkManager
```
# nmcli connection reload
```

Activar la coneccion ens256
```
# nmcli connection up ens256
```

Verificar que la interfaz este activa y configurada
```
# ip addr show ens256
5: ens256: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:a5:13 brd ff:ff:ff:ff:ff:ff
    altname enp27s0
    inet 192.168.103.19/24 brd 192.168.103.255 scope global noprefixroute ens256
       valid_lft forever preferred_lft forever
    inet6 fe80::addf:a3d6:2ece:a839/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

Prueba de conectividad por la interfaz configurada
```
# ping -c 2 -I ens256 192.168.103.19
PING 192.168.103.19 (192.168.103.19) from 192.168.103.19 ens256: 56(84) bytes of data.
64 bytes from 192.168.103.19: icmp_seq=1 ttl=64 time=0.036 ms
64 bytes from 192.168.103.19: icmp_seq=2 ttl=64 time=0.072 ms

--- 192.168.103.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1006ms
rtt min/avg/max/mdev = 0.036/0.054/0.072/0.018 ms
```

5. Configurar una direccion de red utilizando nmtui, reutilizar la segunda interfaz (ens192), la direccion de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada. 

Antes de comenzar remover la ip configurado con el comando ip addr
```
# ip addr delete 192.168.101.19/24 dev ens192
```

Verificar que no exista una ip configurada
```
# ip addr show ens192
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:63:ca brd ff:ff:ff:ff:ff:ff
    altname enp11s0
```

Abrir la herramienta nmtui por terminal
```
# nmtui
```

En **NetworkManager TUI**
Seleccionar **Edit a connection** y dar **OK**

De la lista de interfaces **Ethernet**
Seleccionar **ens192** y darle **Edit**

En la pantalla de **Edit Connection** poner los siguientes valores:
* **IPV4 CONFIGURATION Manual**
* **Address 192.168.101.19/24**
* **Marcar la casilla de Automatically connect**

Luego dar en **OK**, **Back** y **Quit**

Activar la coneccion configurada
```
# nmcli connection up ens192 
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/118)
```

Verificar la configuracion de red
```
# ip addr show ens192
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:63:ca brd ff:ff:ff:ff:ff:ff
    altname enp11s0
    inet 192.168.101.19/24 brd 192.168.101.255 scope global noprefixroute ens192
       valid_lft forever preferred_lft forever
```

Prueba de conectividad por la interfaz configurada
```
# ping -c 2 -I ens192 192.168.101.19
PING 192.168.101.19 (192.168.101.19) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.19: icmp_seq=1 ttl=64 time=0.092 ms
64 bytes from 192.168.101.19: icmp_seq=2 ttl=64 time=0.088 ms

--- 192.168.101.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1029ms
rtt min/avg/max/mdev = 0.088/0.090/0.092/0.002 ms
```

**Nota: Para apoyo visual refierase a la seccion de Configuracion de redes con NetworkManager - nmtui. (Teoria - Demostracion).**


<p><br><a href="rhel">volver</a></p>
