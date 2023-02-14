<h1>Gestión de Servicios y Demonios</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de redes en linux.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de red con NetworkManager y comandos Linux.

**Secciones:**
  * Verificación de la configuración de Red . (Teoría - Demostración)
  * Configuración de redes desde la linea de comandos. (Teoría - Demostración)
  * Configuración de redes mediante el uso de herramienta grafica. (Teoría - Demostración)

**Laboratorio:**
  * Controlando servicios del sistema.


# Verificación de la configuración de Red . (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar la configuración de red mediante el uso de la linea de comandos.

## Descripción  de los nombres de las interfaces de red (Teoría)
Cada puerto de red en un sistema operativo tiene un nombre, el cual es utilizado para realizar las configuraciones de red deseadas.

En versiones de Red Hat Enterprise Linux 6 y anteriores se utilizaban nombres como eth0, eth1, ethX para cada interfaz de red que el kernel detectaba en los sistemas tanto físicos como virtuales. Estos nombres tenían una correlación eth0 se refería al primer puerto detectado, eth1 al segundo puerto detectado y así sucesivamente hasta identificar todos los puertos de red disponibles. A medida que se agregaban o eliminaban estos dispositivos, el mecanismo que los detectaba y nombraba podía cambiar el nombre que recibía cada interfaz. A demás por si solo el estándar PCIe no garantiza el orden de detección de los dispositivos durante el inicio, los cuales podrían cambiar la  denominación del dispositivo inesperadamente.

A partir de Red Hat Enterprise Linux 7 y versiones posteriores, el sistema operativo genera nombres predeterminados que son consistentes en los reinicios. En lugar de solo basarse en el orden de detección, los nombres de las interfaces de red se asignan en función de la información del **firmware**, **la topología del bus PCI** y **el tipo de dispositivo de red**.

Los nombres de las interfaces de red comienzan con el tipo de interfaz:

* Las interfaces de tipo Ethernet comienzan con **en**.

* Las interfaces WLAN comienzan con **wl**.

* Las interfaces WWAN comienzan con **ww**.

El resto del nombre de la interfaz después del tipo se basa en la información que proporciona el firmware del servidor o determinada por la ubicación del dispositivo en la topología PCI.

* **oN** indica un dispositivo integrado con un indice N unico proporcionado por el firmaware del servidor. Por ejemplo el nombre **eno1** es el dispositivo Ethernet integrado 1.

* **sN** indica un dispositivo en la ranura PCI hotplug N. Por ejemplo, **ens3** es una tarjeta Ethernet en la ranura PCI hotplug 3.

* **pMsN** indica un dispositivo PCI en bus M en la ranura N. Por ejemplo la interfaz **wlp4s0** es una tarjeta WLAN en bus PCI 4 en la ranura 0. Si la ranura es un dispositivo multifuncion como tarjetas Ethernet con varios puertos o con alguna funcionalidad, puede ver que se agrega fN al nombre del dispositivo. Por ejemplo en esos casos **enp0s1f0** es la función 0 de la tarjeta Ethernet en el bus 0 en la ranura 1. También podría haber una segunda interfaz llamada **enp0s1f1** que es la función 1 de ese mismo dispositivo.

La asignación de nombres persistentes significa que cuando se establece el nombre para una interfaz de red este no cambia incluso si se agrega o elimina el hardware.

## Inspeccionar la configuración de red mediante la linea de comandos (Teoría - Demostración)

El comando **ip**, es una comando que nos permite mostrar y manipular enrutamiento, dispositivos de red, interfaces y tuneles.

El comando **ip link** o **ip link show** enumera todas las interfaces de red disponibles en su sistema.

```
# ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens161: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:50:56:a7:0b:3e brd ff:ff:ff:ff:ff:ff
    altname enp4s0
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:50:56:a7:63:ca brd ff:ff:ff:ff:ff:ff
    altname enp11s0
4: ens224: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:50:56:a7:24:be brd ff:ff:ff:ff:ff:ff
    altname enp19s0
5: ens256: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:50:56:a7:a5:13 brd ff:ff:ff:ff:ff:ff
    altname enp27s0
```

El comando **ip addr show ens160** muestra información de red de la interfaz.
```
# ip addr show ens161
2: ens161: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:0b:3e brd ff:ff:ff:ff:ff:ff
    altname enp4s0
    inet 192.168.100.19/24 brd 192.168.100.255 scope global noprefixroute ens161
       valid_lft forever preferred_lft forever
    inet6 fe80::250:56ff:fea7:b3e/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

El comando **ip -s link show ens160**, muestra información deestadísticas de rendimiento de la red.

```
# ip -s link show ens161
2: ens161: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:50:56:a7:0b:3e brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast           
        100203     875      0       0       0       0 
    TX:  bytes packets errors dropped carrier collsns           
         50893     366      0       0       0       0 
    altname enp4s0
```

El comando **ip route** muestra información de enrutamiento.
```
# ip route
default via 192.168.100.1 dev ens161 proto static metric 100 
192.168.100.0/24 dev ens161 proto kernel scope link src 192.168.100.19 metric 100
```

El comando **ip addr add** permite configurar una dirección de red a un dispositivo especifico.
```
# ip addr add 192.168.101.19/24 dev ens192
```

El comando **ip addr del** permite quitar la dirección de red a un dispositivo especifico.
```
# ip addr del 192.168.101.19/24 dev ens192
```

El comando ip link set <interface> down, baja una interfaz especifica.
```
# ip link set ens192 down
```

Si probamos hacer ping de una interfaz en estado down nos saldrá el mensaje de Network is unreachable
```
# ping -I ens192 192.168.101.18
ping: connect: Network is unreachable
```

El comando ip link set <interface> up, levanta una interfaz especifica.
```
# ip link set ens192 up
```

Si probamos hace ping nuevamente por la interfaz ens192 en este caso volvera a responder de manera satisfactoria.
```
# ping -c 4 -I ens192 192.168.101.18
PING 192.168.101.18 (192.168.101.18) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.18: icmp_seq=1 ttl=64 time=0.380 ms
64 bytes from 192.168.101.18: icmp_seq=2 ttl=64 time=0.387 ms
64 bytes from 192.168.101.18: icmp_seq=3 ttl=64 time=0.399 ms
64 bytes from 192.168.101.18: icmp_seq=4 ttl=64 time=0.415 ms

--- 192.168.101.18 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3092ms
rtt min/avg/max/mdev = 0.380/0.395/0.415/0.013 ms
```

El comando **ping** sirve para hacer pruebas de conectividad.
```
# ping -c 4 192.168.100.1
PING 192.168.100.1 (192.168.100.1) 56(84) bytes of data.
64 bytes from 192.168.100.1: icmp_seq=1 ttl=64 time=0.227 ms
64 bytes from 192.168.100.1: icmp_seq=2 ttl=64 time=0.260 ms
64 bytes from 192.168.100.1: icmp_seq=3 ttl=64 time=0.349 ms
64 bytes from 192.168.100.1: icmp_seq=4 ttl=64 time=0.387 ms

--- 192.168.100.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3049ms
rtt min/avg/max/mdev = 0.227/0.305/0.387/0.064 ms
```

Tambien podemos utilizar en el comando ping la opcion de -I (interface)
```
# ping -I ens192 192.168.101.18
PING 192.168.101.18 (192.168.101.18) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.18: icmp_seq=1 ttl=64 time=0.417 ms
64 bytes from 192.168.101.18: icmp_seq=2 ttl=64 time=0.398 ms
64 bytes from 192.168.101.18: icmp_seq=3 ttl=64 time=0.400 ms
^C
--- 192.168.101.18 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2043ms
rtt min/avg/max/mdev = 0.398/0.405/0.417/0.008 ms
```

El comando **tracepath** sirve para rastrear una ruta especifica local o remota.
```
# tracepath access.redhat.com
 1?: [LOCALHOST]                      pmtu 1500
 1:  _gateway                                              0.223ms 
 1:  _gateway                                              0.113ms 
 2:  51.222.82.252                                         1.221ms 
 3:  10.161.84.144                                         0.941ms 
 4:  10.34.102.84                                          0.777ms 
 5:  10.74.9.164                                           0.272ms 
 6:  10.95.81.10                                           2.266ms 
 7:  ymq-mtl3-sbb1-8k.qc.ca                                3.762ms 
 8:  10.200.3.7                                            4.346ms 
 9:  no reply
10:  motl-b2-link.ip.twelve99.net                          2.133ms asymm 12 
11:  nyk-bb1-link.ip.twelve99.net                          9.520ms asymm 14 
12:  rest-bb1-link.ip.twelve99.net                        14.823ms asymm 15 
13:  ash-b2-link.ip.twelve99.net                          14.850ms asymm 12 
14:  akamai-svc068619-lag002610.ip.twelve99-cust.net      15.053ms asymm 13 
15:  ae1.r02.iad01.icn.netarch.akamai.com                 14.484ms asymm 14 
16:  ae22.r02.iad03.ien.netarch.akamai.com                14.524ms asymm 14 
17:  ae20.r02.border101.iad02.fab.netarch.akamai.com      23.644ms asymm 16 
18:  no reply
19:  no reply
20:  no reply
21:  a23-12-147-22.deploy.static.akamaitechnologies.com   15.004ms reached
     Resume: pmtu 1500 hops 21 back 19 
```

El comando **ss** sirve para mostrar estadísticas de socket.
```
# ss -taunlp
Netid    State      Recv-Q     Send-Q         Local Address:Port         Peer Address:Port    Process                              
udp      UNCONN     0          0                  127.0.0.1:323               0.0.0.0:*        users:(("chronyd",pid=852,fd=5))    
udp      UNCONN     0          0                      [::1]:323                  [::]:*        users:(("chronyd",pid=852,fd=6))    
tcp      LISTEN     0          128                  0.0.0.0:22                0.0.0.0:*        users:(("sshd",pid=1349,fd=3))      
tcp      LISTEN     0          128                     [::]:22                   [::]:*        users:(("sshd",pid=1349,fd=4))
```

**Opciones para ss y netstat**
| Opcion | Descripción |
| --- | --- |
| -n | Muestra números en lugar de nombres para las interfaces y los puertos.|
| -t | Muestra los sockets TCP.|
| -u | Muestra los sockets UDP.|
| -l | Muestra solo los sockets a los que está atento.|
| -a | Muestra todos los sockets (los que escucha y los establecidos).|
| -p | Muestra el proceso de usar los sockets.|
| -A inet | Muestra las conexiones activas (pero no los sockets que se escuchan) para la familia de direcciones inet|

El comando **ethtool <interface>** nos muestra caracteristicas e informacion de hardware de la interfaz
```
# ethtool ens161
Settings for ens161:
        Supported ports: [ TP ]
        Supported link modes:   1000baseT/Full
                                10000baseT/Full
        Supported pause frame use: No
        Supports auto-negotiation: No
        Supported FEC modes: Not reported
        Advertised link modes:  Not reported
        Advertised pause frame use: No
        Advertised auto-negotiation: No
        Advertised FEC modes: Not reported
        Speed: 10000Mb/s
        Duplex: Full
        Auto-negotiation: off
        Port: Twisted Pair
        PHYAD: 0
        Transceiver: internal
        MDI-X: Unknown
        Supports Wake-on: uag
        Wake-on: d
        Link detected: yes
```

Tambien podra habilitar el paquete net-tools el cual contiene herramientas como ifconfig, netstat, route, arp que si bien estan deprecadas aun son utiles y disponibles para la administracion de red.

Para instalar las herramientas de net-tools ejecutar:
```
# dnf install net-tools -y
```

Luego de instalar se habilitaran comandos como:

ifconfig
```
# ifconfig ens192
ens192: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.101.19  netmask 255.255.255.0  broadcast 0.0.0.0
        ether 00:50:56:a7:63:ca  txqueuelen 1000  (Ethernet)
        RX packets 264  bytes 32486 (31.7 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 11  bytes 854 (854.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

arp
```
# arp -v
Address                  HWtype  HWaddress           Flags Mask            Iface
192.168.100.58           ether   00:50:56:a7:e4:a5   C                     ens161
server08.opennova.pe     ether   00:50:56:a7:e4:a5   C                     ens161
192.168.100.69                   (incomplete)                              ens161
192.168.100.48           ether   00:50:56:a7:e4:a5   C                     ens161
192.168.100.68           ether   00:50:56:a7:e4:a5   C                     ens161
192.168.101.18           ether   00:50:56:a7:08:75   C                     ens192
idm.opennova.pe          ether   00:0c:29:26:02:42   C                     ens161
_gateway                 ether   00:0c:29:14:9e:be   C                     ens161
Entries: 8      Skipped: 0      Found: 8
```

netstat
```
# netstat -taunlp
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      918/sshd: /usr/sbin 
tcp        0    464 192.168.100.19:22       192.168.100.1:18349     ESTABLISHED 1519/sshd: root [pr 
tcp        0      0 192.168.100.19:22       192.168.100.1:24671     ESTABLISHED 1020/sshd: root [pr 
tcp6       0      0 :::22                   :::*                    LISTEN      918/sshd: /usr/sbin 
udp        0      0 127.0.0.1:323           0.0.0.0:*                           850/chronyd         
udp6       0      0 ::1:323                 :::*                                850/chronyd         
```

route
```
# route -v
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         _gateway        0.0.0.0         UG    100    0        0 ens161
192.168.100.0   0.0.0.0         255.255.255.0   U     100    0        0 ens161
192.168.101.0   0.0.0.0         255.255.255.0   U     0      0        0 ens192
```

# Configuración de redes desde la linea de comandos. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuracion de la red mediante el uso de la linea de comandos.

## Configuracion de  redes con NetworkManager - nmcli. (Teoria - Demostracion).
En Red Hat Enterprise Linux 7 y posteriores, el servicio de red predeterminado lo proporciona NetworkManager, que es un demonio de configuración y control de red dinámico para mantener las conexiones y los dispositivos de red activos cuando están disponibles. 

A partir de Red Hat Enterprise Linux 8, los archivos de configuración de formato ifcfg y el directorio /etc/sysconfig/network-scripts/ están obsoletos. NetworkManager ahora usa un formato de archivo de clave de estilo INI, que es una estructura de par de clave-valor para organizar las propiedades. NetworkManager
almacena perfiles de red en el directorio /etc/NetworkManager/system-connections/. Para compatibilidad con versiones anteriores, las conexiones de formato ifcfg en el directorio /etc/sysconfig/network-scripts/ aún se reconocen y cargan.

### Comandos para administracion de redes via nmcli

Nota: Para habilitar el **autocompletado** de la herramienta **nmcli** instalar el paquete **bash-completion** y reiniciar sesion.


El comando **nmcli device status**, muestra los dispositivos de red.
```
# nmcli device status
DEVICE  TYPE      STATE         CONNECTION 
ens161  ethernet  connected     ens161     
ens192  ethernet  disconnected  --         
ens224  ethernet  disconnected  --         
ens256  ethernet  disconnected  --         
lo      loopback  unmanaged     -- 
```

El comando **nmcli device show**, muestra informacion detallada del dispositivo de red.
```
# nmcli device show ens161 
GENERAL.DEVICE:                         ens161
GENERAL.TYPE:                           ethernet
GENERAL.HWADDR:                         00:50:56:A7:0B:3E
GENERAL.MTU:                            1500
GENERAL.STATE:                          100 (connected)
GENERAL.CONNECTION:                     ens161
GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnec>WIRED-PROPERTIES.CARRIER:               on
IP4.ADDRESS[1]:                         192.168.100.19/24
IP4.GATEWAY:                            192.168.100.1
IP4.ROUTE[1]:                           dst = 192.168.100.0/24, nh = 0.0.0.0, mt = 1>IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 192.168.100.1, mt = 100IP4.DNS[1]:                             192.168.100.200
IP6.ADDRESS[1]:                         fe80::250:56ff:fea7:b3e/64
IP6.GATEWAY:                            --
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 1024
lines 1-16/16 (END)
```

El comando **nmcli connection show**, muestra todas las conexiones disponibles. 

```
# nmcli connection show
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161 
ens192  3042c65b-1afd-3af0-afd6-c7acae5d1a3a  ethernet  --     
ens224  ee1e3eae-4843-3c56-8f57-f6dd193a2dbd  ethernet  --     
ens256  f0b91d5c-b48c-399a-ac0d-762ba8ff53ca  ethernet  --
```

Tambien puedes mostrar las conexiones activas con la opcion **--active** en el comando anterior
```
# nmcli connection show --active
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161
```

El comando **nmcli connection show <interface>**, muestra informacion dellata de la conexion.
```
# nmcli connection show ens161
connection.id:                          ens161
connection.uuid:                        b832255f-7b4f-3d1d-b890-053a09feb805
connection.stable-id:                   --
connection.type:                        802-3-ethernet
connection.interface-name:              ens161
connection.autoconnect:                 yes
connection.autoconnect-priority:        -999
connection.autoconnect-retries:         -1 (default)
connection.multi-connect:               0 (default)
connection.auth-retries:                -1
connection.timestamp:                   1676347452
connection.read-only:                   no
...
```

### Adicion de una conexion de red

El comando **nmcli connection add**, se utiliza para realizar la configuracion de red de una nueva interfaz.
```
# nmcli connection add con-name ens224 type ethernet ifname ens224 ipv4.method manual ipv4.addresses 192.168.102.19/24
```

El comando **nmcli connection down**, se utiliza para bajar una conexion de red.
```
# nmcli connection down ens224
```

El comando **nmcli connection up**, se utiliza para levantar una conexion de red.

```
# nmcli connection up ens224 
```

El comando nmcli connection show ens224 | grep ipv4.address, filtra la direccion ip configurada.
```
# nmcli connection show ens224 | grep ipv4.address
ipv4.addresses:                         192.168.102.19/24
```

Probamos la conectividad utilizando la interfaz configurada.
```
# ping -c 2 -I ens224 192.168.102.18
PING 192.168.102.18 (192.168.102.18) from 192.168.102.19 ens224: 56(84) bytes of data.
64 bytes from 192.168.102.18: icmp_seq=1 ttl=64 time=0.732 ms
64 bytes from 192.168.102.18: icmp_seq=2 ttl=64 time=0.281 ms

--- 192.168.102.18 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1021ms
rtt min/avg/max/mdev = 0.281/0.506/0.732/0.225 ms
```

El comando nmcli connnection modify <profile>, nos permitira agregar o modificar configuracion a nuestro perfil de coneccion.
```
# nmcli connection modify ens224 connection.autoconnect yes
```

```
# nmcli connection down ens224
```

```
# nmcli connection up ens224
```

### Adicion de una conexion de red editando archivos de configuracion

En la ruta /etc/NetworkManager/system-connections/ podremos encontrar informacion del perfil de red configurado en el formato INI
```
# ls -l /etc/NetworkManager/system-connections/
total 12
-rw-------. 1 root root 293 Feb 13 22:30 ens161.nmconnection
-rw-------. 1 root root 229 Feb 13 22:30 ens192.nmconnection
-rw-------. 1 root root 234 Feb 14 00:38 ens224.nmconnection
```

```
# cat /etc/NetworkManager/system-connections/ens224.nmconnection 
[connection]
id=ens224
uuid=fbf24c7f-ff84-4f46-bf19-020ccfecb889
type=ethernet
interface-name=ens224
timestamp=1676352719

[ethernet]

[ipv4]
address1=192.168.102.19/24
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```

Para crear un perfil de conexion de red mediante la creacion de un archivo de configuracion en formato INI debemos ejecutar los siguientes pasos.

Crear un archivo de configuracion personalizado en /etc/NetworkManager/system-connections/ens256.nmconnection, por convencion debe tener la extension .nmconnection.

```
# touch /etc/NetworkManager/system-connections/ens256.nmconnection
```

Y agregar el siguiente contenido
```
[connection]
id=ens256
type=ethernet
interface-name=ens256

[ethernet]

[ipv4]
address1=192.168.103.19/24
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```

El comando nmcli connection reload, recargara la configuracion leyendo este nuevo archivo y procedera a crear el nuevo perfil de conexion.

```
# nmcli connection show
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161 
ens224  fbf24c7f-ff84-4f46-bf19-020ccfecb889  ethernet  ens224 
ens256  68cdc11a-8e64-3404-af52-e0aae50928e2  ethernet  ens256 
```

Validar conectividad
```
# ping -c 2 -I ens256 192.168.103.18
PING 192.168.103.18 (192.168.103.18) from 192.168.103.19 ens256: 56(84) bytes of data.
64 bytes from 192.168.103.18: icmp_seq=1 ttl=64 time=0.678 ms
64 bytes from 192.168.103.18: icmp_seq=2 ttl=64 time=0.444 ms

--- 192.168.103.18 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1031ms
rtt min/avg/max/mdev = 0.444/0.561/0.678/0.117 ms
```

# Configuración de redes mediante el uso de herramienta grafica. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuracion de la red mediante el uso de la herramienta grafica.

## Configuracion de  redes con NetworkManager - nmtui. (Teoria - Demostracion).
Es una herramienta de administracion de redes NetworkManager usada en ventanas de terminal, la cual permite configurar una interfaz de red de manera grafica e interactiva.

El paquete de software que instala esta herramienta es **NetworkManager-tui**
```
# dnf install NetworkManager-tui
```

El comando **nmtui** permite iniciar la herramienta grafica por terminal
```
# nmtui
```

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-1.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-2.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-3.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-4.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-5.PNG)














**Tipos de unidades systemd disponibles**
| Tipo de Unidad | Extension| Descripción |
| --- | --- | --- |
| Service unit| .service| Un servicio del sistema.|
| Target unit| .target| Un grupo de unidades systemd.|
| Automount unit| .automount| Un punto de montaje automático del sistema de archivos.|
| Device unit| .device| Un archivo de dispositivo reconocido por el kernel.|
| Mount unit| .mount| Un punto de montaje del sistema de archivos.|
| Path unit| .path| Un archivo o directorio en un sistema de archivos.|
| Scope unit| .scope| An externally created process.|
| Slice unit| .slice| Un grupo de unidades organizadas jerárquicamente que gestionan los procesos del sistema.|
| Snapshot unit| .snapshot| Un estado guardado del administrador systemd.|
| Socket unit| .socket| Un socket de comunicación entre procesos.|
| Swap unit| .swap| Un dispositivo de intercambio o un archivo de intercambio.|
| Timer unit| .timer| A systemd timer.|


### Visualizar los estados de un servicio

Para visualizar los estados de un servicio ejecutar:
```
# systemctl status sshd.service 
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2023-02-09 16:52:14 -05; 2h 33min ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 913 (sshd)
      Tasks: 1 (limit: 48716)
     Memory: 5.0M
        CPU: 232ms
     CGroup: /system.slice/sshd.service
             └─913 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Feb 09 16:52:14 server9.opennova.pe systemd[1]: Starting OpenSSH server daemon...
Feb 09 16:52:14 server9.opennova.pe sshd[913]: Server listening on 0.0.0.0 port 22.
Feb 09 16:52:14 server9.opennova.pe sshd[913]: Server listening on :: port 22.
Feb 09 16:52:14 server9.opennova.pe systemd[1]: Started OpenSSH server daemon.
Feb 09 16:54:21 server9.opennova.pe sshd[1411]: Accepted password for root from 192.168.0.1 port 27797 ssh2
Feb 09 16:54:21 server9.opennova.pe sshd[1411]: pam_unix(sshd:session): session opened for user root(uid=0) by (uid=0)
```

# Administración de demonios y servicios. (Teoría - Demostración)
Puede iniciar, detener o recargar servicios manualmente para actualizar el servicio, actualizar el archivo de configuración, desinstalar el servicio o administrar manualmente un servicio que se usa con poca frecuencia.

Para iniciar una unidad de servicio seleccionada correspondiente a un servicio del sistema, ejecutar:

```
# systemctl start <name>.service
```

Para ver el estado del servicio, ejecutar:
```
# systemctl status <name>.service
```

Si desea detener un servicio del sistema en la sesión actual, ejecutar:

```
# systemctl stop <name>.service
```

Si desea reiniciar un servicio del sistema en la sesion actual , ejecutar:

```
# systemctl restart <name>.service
```

**Nota:** Si el servicio no esta corriendo, este comando lo inicia.

Alternativamente, reinicie una unidad de servicio solo si el servicio correspondiente ya se está ejecutando:

```
# systemctl try-restart <name>.service
```

Como alternativa, vuelva a cargar la configuración sin interrumpir la ejecución del servicio:

```
# systemctl reload <name>.service
```

**Nota:** Los servicios del sistema que no admitan esta característica, ignoren este comando. Para reiniciar dichos servicios, use los comandos reload-or-restart y reload-or-try-restart en su lugar.

```
# systemctl reload-or-restart <name>.service
```

```
# systemctl reload-or-try-restart <name>.service
```

Para listar las dependencias de una unidad ejecutar
```
# systemctl list-dependencies <name>.service
```

Enmascarar un servicio evita que un administrador inicie accidentalmente un servicio que se encuentra en conflicto con otros.
```
# systemctl mask <name>.service
```

Por ejemplo:
```
# systemctl mask sendmail.service
Created symlink /etc/systemd/system/sendmail.service → /dev/null.
```

Podemos validar su estado con:
```
# systemctl list-unit-files --type=service
UNIT FILE STATE
...output omitted...
sendmail.service masked
...output omitted...
```

Si intentamos iniciar nos debe salir un mensaje como el siguiente:
```
# systemctl start sendmail.service
Failed to start sendmail.service: Unit sendmail.service is masked.
```

Para quitar la mascara al servicio podemos ejecutar:
```
# systemctl unmask <name>.service
```

Por ejemplo:
```
# systemctl unmask sendmail
Removed /etc/systemd/system/sendmail.service.
```

**Nota:** Recuerde que usted puede iniciar un servicio deshabilitado a voluntad, mas un servicio enmascarado no se inicia de forma manual ni automatica, hay que expresamente indicar la opción de unmask.

Para habilitar un servicio en de forma persistente, ejecutar
```
# systemctl enable <name>.service
```

Alternativamente, si desea asegurarse de que los enlaces simbólicos se vuelvan a crear, vuelva a habilitar la unidad del sistema:
```
# systemctl reenable <name>.service
```

Para iniciar y habilitar un servicio puede simplificar la opcion de start y enable con el siguiente comando:
```
# systemctl enable --now <name>.service
```

Para parar y desabilitar un servicio puede simplificar la opcion de stop y disable con el siguiente comando:
```
# systemctl disable --now sshd.service
```

**Resumen de comandos principales systemctl**
| Comando | Tarea |
| --- | --- |
|systemctl status UNIT| Muestra informacion detallada del estado de la unidad.|
|systemctl stop UNIT | Detiene un servicio en un sistema en funcionamiento.|
|systemctl start UNIT | Inicia un servicio en un sistema en funcionamiento.|
|systemctl restart UNIT | Reinicia un servicio en un sistema en funcionamiento.|
|systemctl reload UNIT| Recarga un archivo de configuracion en un servicio en ejecucion.|
|systemctl mask UNIT| Deshabilita el inicio de un servicio.|
|systemctl unmask UNIT| Remueve el enmascaramiento de un servicio para hacerlo disponible.|
|systemctl enable UNIT| Configura un servicio para que inicie de forma persistente.|
|systemctl disable UNIT| Deshabilita un servicio de forma persistente.|

### Install, Startup, Enable and Test (ISET)
Para manejar cualquier  servicio de la distribucion Red Hat Enterprise Linux en la mayoria de los casos debemos seguir una secuencia de pasos para poder acceder a ellos. Por eso el concepto de ISET nos ayudara a recordar una secuencia de comandos basicos para habilitar un servicio por defecto.

El primer paso es realizar la instalacion de un servicio (Install), para este ejemplo trabajaremos con el servicio apache httpd.
```
# dnf install httpd -y
```

Luego procedemos a iniciar y habilitar (Startup and Enable). 
```
# systemctl enable --now httpd.service
Created symlink /etc/systemd/system/multi-user.target.wants/httpd.service → /usr/lib/systemd/system/httpd.service.
```

Podemos consultar el estado con los siguientes comandos.
```
# systemctl status httpd
```

```
# systemctl list-unit-files | grep httpd.service
httpd.service                              enabled         disabled
```

Finalmente hacemos las pruebas (Test). Para esto podemos utilizar el comando curl de manera local.

Creamos un index.html con el siguiente comando:
```
# echo "HTTPD SERVER TEST INDEX.HTML" > /var/www/html/index.html
```

Luego probamos el acceso al servicio con el comando curl:
```
# curl -siw "\n" http://192.168.0.91
HTTP/1.1 200 OK
Date: Fri, 10 Feb 2023 02:35:36 GMT
Server: Apache/2.4.53 (Red Hat Enterprise Linux)
Last-Modified: Fri, 10 Feb 2023 02:35:28 GMT
ETag: "1d-5f44f59b780f9"
Accept-Ranges: bytes
Content-Length: 29
Content-Type: text/html; charset=UTF-8

HTTPD SERVER TEST INDEX.HTML
```

**Nota:** La dirección de red puede ser diferente en su estación, ya que alguna información se utilizo con el propósito de documentación.

### Crear un servicio personalizado basado en un custom script

Como parte demostrativa vamos a crear un programa personalizado y cargarlo dentro de las unidades de systemd de tipo servicio.

Crear un script en bash shell scripting que tenga lo siguiente:

```
#!/bin/bash
touch /tmp/myprogram{0..9}
```

El script tendra el nombre de **myprogram.sh** y debera depositarse en **/usr/sbin/** como se muestra en la siguiente salida
```
# cat /usr/sbin/myprogram.sh 
#!/bin/bash
touch /tmp/myprogram{0..9}
```

Luego proceder a crear una unidad de systemd de tipo servicio en **/etc/systemd/system/myprogram.service** con el siguiente contenido
```
[Unit]
Description=Example systemd service unit file.

[Service]
ExecStart=/bin/bash /usr/sbin/myprogram.sh

[Install]
WantedBy=multi-user.target
```

Para editar debera utilizar algun editor de texto como vi o vim, para fines demostrativos se muestra la salida del programa.
```
# cat /etc/systemd/system/myprogram.service
[Unit]
Description=Example systemd service unit file.

[Service]
ExecStart=/bin/bash /usr/sbin/myprogram.sh

[Install]
WantedBy=multi-user.target
```

Luego procedemos a recargar systemd para que tome el cambio como persistente.
```
# systemctl daemon-reload
```

Luego procedemos a iniciar y habilitar el servicio que ahora lo podremos ubicar como **myprogram.service**
```
# systemctl enable --now myprogram.service
```

Para validar el funcionamiento vereficiar que en el directorio /tmp se han creado los archivo myprogram del 1 al 9.
```
# ls -l /tmp/
total 0
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram0
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram1
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram2
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram3
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram4
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram5
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram6
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram7
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram8
-rw-r--r--. 1 root root  0 Feb  9 22:42 myprogram9
```



# Laboratorio: Controlando servicios del sistema.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Listar las unidades de systemd de tipo servicio que estan cargadas y activas en el sistema operativo y redirigirlas con (>) al archivo /root/units.service.

<br>

**Solución:**





<p><br><a href="rhel">volver</a></p>
