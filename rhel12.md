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

Lo que permite a Selinux poder mantener configuraciones encapsuladas de ecosistemas de servicios independientes dentro del sistema operativo, es decir solamente los componentes de un servicio como procesos, archivos, usuarios, puertos, etc que solo pertencen a un servicio se cononcen entre si a travez de los contextos de seguridad o etiquetas selinux.

Por ejemplo esta imagen define los recursos que conforman parte del servicio postgresql con selinux configurado.

 ![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel020-2.PNG)


# Configuración de redes desde la linea de comandos. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuracion de la red mediante el uso de la linea de comandos.

## Configuracion de  redes con NetworkManager - nmcli. (Teoria - Demostracion).
En Red Hat Enterprise Linux 7 y posteriores, el servicio de red predeterminado lo proporciona NetworkManager, que es un demonio de configuración y control de red dinámico para mantener las conexiones y los dispositivos de red activos cuando están disponibles. 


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
