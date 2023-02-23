<h1>Gestión de Redes</h1>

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
[root@server ~]# ip link show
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

El comando **ip addr show ens161** muestra información de red de la interfaz.
```
[root@server ~]# ip addr show ens161
2: ens161: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:50:56:a7:0b:3e brd ff:ff:ff:ff:ff:ff
    altname enp4s0
    inet 192.168.100.17/24 brd 192.168.100.255 scope global noprefixroute ens161
       valid_lft forever preferred_lft forever
    inet6 fe80::250:56ff:fea7:b3e/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

El comando **ip -s link show ens161**, muestra información deestadísticas de rendimiento de la red.

```
[root@server ~]# ip -s link show ens161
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
[root@server ~]# ip route
default via 192.168.100.1 dev ens161 proto static metric 100 
192.168.100.0/24 dev ens161 proto kernel scope link src 192.168.100.17 metric 100
```

El comando **ip addr add** permite configurar una dirección de red a un dispositivo especifico.
```
[root@server ~]# ip addr add 192.168.101.17/24 dev ens192
```

El comando **ip addr del** permite quitar la dirección de red a un dispositivo especifico.
```
[root@server ~]# ip addr del 192.168.101.17/24 dev ens192
```

El comando ip link set <interface> down, baja una interfaz especifica.
```
[root@server ~]# ip link set ens192 down
```

Si probamos hacer ping de una interfaz en estado down nos saldrá el mensaje de Network is unreachable
```
[root@server ~]# ping -I ens192 192.168.101.19
ping: connect: Network is unreachable
```

El comando ip link set <interface> up, levanta una interfaz especifica.
```
[root@server ~]# ip link set ens192 up
```

Si probamos hace ping nuevamente por la interfaz ens192 en este caso volvera a responder de manera satisfactoria.
```
[root@server ~]# ping -c 4 -I ens192 192.168.101.19
PING 192.168.101.19 (192.168.101.19) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.19: icmp_seq=1 ttl=64 time=0.380 ms
64 bytes from 192.168.101.19: icmp_seq=2 ttl=64 time=0.387 ms
64 bytes from 192.168.101.19: icmp_seq=3 ttl=64 time=0.399 ms
64 bytes from 192.168.101.19: icmp_seq=4 ttl=64 time=0.415 ms

--- 192.168.101.19 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3092ms
rtt min/avg/max/mdev = 0.380/0.395/0.415/0.013 ms
```

El comando **ping** sirve para hacer pruebas de conectividad.
```
[root@server ~]# ping -c 4 192.168.100.1
PING 192.168.100.1 (192.168.100.1) 56(84) bytes of data.
64 bytes from 192.168.100.1: icmp_seq=1 ttl=64 time=0.227 ms
64 bytes from 192.168.100.1: icmp_seq=2 ttl=64 time=0.260 ms
64 bytes from 192.168.100.1: icmp_seq=3 ttl=64 time=0.349 ms
64 bytes from 192.168.100.1: icmp_seq=4 ttl=64 time=0.387 ms

--- 192.168.100.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3049ms
rtt min/avg/max/mdev = 0.227/0.305/0.387/0.064 ms
```

También podemos utilizar en el comando ping la opcion de -I (interface)
```
[root@server ~]# ping -I ens192 192.168.101.19
PING 192.168.101.19 (192.168.101.19) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.19: icmp_seq=1 ttl=64 time=0.417 ms
64 bytes from 192.168.101.19: icmp_seq=2 ttl=64 time=0.398 ms
64 bytes from 192.168.101.19: icmp_seq=3 ttl=64 time=0.400 ms
^C
--- 192.168.101.19 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2043ms
rtt min/avg/max/mdev = 0.398/0.405/0.417/0.008 ms
```

El comando **tracepath** sirve para rastrear una ruta especifica local o remota.
```
[root@server ~]# tracepath access.redhat.com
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
[root@server ~]# ss -taunlp
Netid    State      Recv-Q     Send-Q         Local Address:Port         Peer Address:Port    Process                              
udp      UNCONN     0          0                  127.0.0.1:323               0.0.0.0:*        users:(("chronyd",pid=852,fd=5))    
udp      UNCONN     0          0                      [::1]:323                  [::]:*        users:(("chronyd",pid=852,fd=6))    
tcp      LISTEN     0          128                  0.0.0.0:22                0.0.0.0:*        users:(("sshd",pid=1349,fd=3))      
tcp      LISTEN     0          128                     [::]:22                   [::]:*        users:(("sshd",pid=1349,fd=4))
```

**Opciones para ss y netstat**
| Opción | Descripción |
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
[root@server ~]# ethtool ens161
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

También podrá habilitar el paquete net-tools el cual contiene herramientas como ifconfig, netstat, route, arp que si bien están deprecadas aun son útiles y disponibles para la administración de red.

Para instalar las herramientas de net-tools ejecutar:
```
[root@server ~]# dnf install net-tools -y
```

Luego de instalar se habilitaran comandos como:

ifconfig
```
[root@server ~]# ifconfig ens192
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
[root@server ~]# arp -v
Address                  HWtype  HWaddress           Flags Mask            Iface
192.168.100.58           ether   00:50:56:a7:e4:a5   C                     ens161
server08.opennova.pe     ether   00:50:56:a7:e4:a5   C                     ens161
192.168.100.69                   (incomplete)                              ens161
192.168.100.48           ether   00:50:56:a7:e4:a5   C                     ens161
192.168.100.68           ether   00:50:56:a7:e4:a5   C                     ens161
192.168.101.19           ether   00:50:56:a7:08:75   C                     ens192
idm.opennova.pe          ether   00:0c:29:26:02:42   C                     ens161
_gateway                 ether   00:0c:29:14:9e:be   C                     ens161
Entries: 8      Skipped: 0      Found: 8
```

netstat
```
[root@server ~]# netstat -taunlp
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      918/sshd: /usr/sbin 
tcp        0    464 192.168.100.17:22       192.168.100.1:18349     ESTABLISHED 1519/sshd: root [pr 
tcp        0      0 192.168.100.17:22       192.168.100.1:24671     ESTABLISHED 1020/sshd: root [pr 
tcp6       0      0 :::22                   :::*                    LISTEN      918/sshd: /usr/sbin 
udp        0      0 127.0.0.1:323           0.0.0.0:*                           850/chronyd         
udp6       0      0 ::1:323                 :::*                                850/chronyd         
```

route
```
[root@server ~]# route -v
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         _gateway        0.0.0.0         UG    100    0        0 ens161
192.168.100.0   0.0.0.0         255.255.255.0   U     100    0        0 ens161
192.168.101.0   0.0.0.0         255.255.255.0   U     0      0        0 ens192
```

# Configuración de redes desde la linea de comandos. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuración de la red mediante el uso de la linea de comandos.

## Configuración de  redes con NetworkManager - nmcli. (Teoría - Demostración).
En Red Hat Enterprise Linux 7 y posteriores, el servicio de red predeterminado lo proporciona NetworkManager, que es un demonio de configuración y control de red dinámico para mantener las conexiones y los dispositivos de red activos cuando están disponibles. 

A partir de Red Hat Enterprise Linux 8, los archivos de configuración de formato ifcfg y el directorio /etc/sysconfig/network-scripts/ están obsoletos. NetworkManager ahora usa un formato de archivo de clave de estilo INI, que es una estructura de par de clave-valor para organizar las propiedades. NetworkManager
almacena perfiles de red en el directorio /etc/NetworkManager/system-connections/. Para compatibilidad con versiones anteriores, las conexiones de formato ifcfg en el directorio /etc/sysconfig/network-scripts/ aún se reconocen y cargan.

### Comandos para administración de redes via nmcli

Nota: Para habilitar el **autocompletado** de la herramienta **nmcli** instalar el paquete **bash-completion** y reiniciar sesion.


El comando **nmcli device status**, muestra los dispositivos de red.
```
[root@server ~]# nmcli device status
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
IP4.ADDRESS[1]:                         192.168.100.17/24
IP4.GATEWAY:                            192.168.100.1
IP4.ROUTE[1]:                           dst = 192.168.100.0/24, nh = 0.0.0.0, mt = 1>IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 192.168.100.1, mt = 100IP4.DNS[1]:                             192.168.100.200
IP6.ADDRESS[1]:                         fe80::250:56ff:fea7:b3e/64
IP6.GATEWAY:                            --
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 1024
lines 1-16/16 (END)
```

El comando **nmcli connection show**, muestra todas las conexiones disponibles. 

```
[root@server ~]# nmcli connection show
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161 
ens192  3042c65b-1afd-3af0-afd6-c7acae5d1a3a  ethernet  --     
ens224  ee1e3eae-4843-3c56-8f57-f6dd193a2dbd  ethernet  --     
ens256  f0b91d5c-b48c-399a-ac0d-762ba8ff53ca  ethernet  --
```

También puedes mostrar las conexiones activas con la opción **--active** en el comando anterior
```
[root@server ~]# nmcli connection show --active
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161
```

El comando **nmcli connection show <interface>**, muestra información de la conexión.
```
[root@server ~]# nmcli connection show ens161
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

### Adición de una conexión de red

El comando **nmcli connection add**, se utiliza para realizar la configuración de red de una nueva interfaz.
```
[root@server ~]# nmcli connection add con-name ens224 type ethernet ifname ens224 ipv4.method manual ipv4.addresses 192.168.102.17/24
```

El comando **nmcli connection down**, se utiliza para bajar una conexión de red.
```
[root@server ~]# nmcli connection down ens224
```

El comando **nmcli connection up**, se utiliza para levantar una conexión de red.

```
[root@server ~]# nmcli connection up ens224 
```

El comando nmcli connection show ens224 | grep ipv4.address, filtra la direccion ip configurada.
```
[root@server ~]# nmcli connection show ens224 | grep ipv4.address
ipv4.addresses:                         192.168.102.19/24
```

Probamos la conectividad utilizando la interfaz configurada.
```
[root@server ~]# ping -c 2 -I ens224 192.168.102.19
PING 192.168.102.19 (192.168.102.19) from 192.168.102.19 ens224: 56(84) bytes of data.
64 bytes from 192.168.102.19: icmp_seq=1 ttl=64 time=0.732 ms
64 bytes from 192.168.102.19: icmp_seq=2 ttl=64 time=0.281 ms

--- 192.168.102.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1021ms
rtt min/avg/max/mdev = 0.281/0.506/0.732/0.225 ms
```

El comando nmcli connnection modify <profile>, nos permitira agregar o modificar configuracion a nuestro perfil de coneccion.
```
[root@server ~]# nmcli connection modify ens224 connection.autoconnect yes
```

```
[root@server ~]# nmcli connection down ens224
```

```
[root@server ~]# nmcli connection up ens224
```

### Adición de una conexión de red editando archivos de configuración

En la ruta /etc/NetworkManager/system-connections/ podremos encontrar información del perfil de red configurado en el formato INI
```
[root@server ~]# ls -l /etc/NetworkManager/system-connections/
total 12
-rw-------. 1 root root 293 Feb 13 22:30 ens161.nmconnection
-rw-------. 1 root root 229 Feb 13 22:30 ens192.nmconnection
-rw-------. 1 root root 234 Feb 14 00:38 ens224.nmconnection
```

```
[root@server ~]# cat /etc/NetworkManager/system-connections/ens224.nmconnection 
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
<br>

**Comparación configuración con NetworkManager y el archivo nmconnection**

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-0.PNG)


Para crear un perfil de conexión de red mediante la creación de un archivo de configuración en formato INI debemos ejecutar los siguientes pasos.

Crear un archivo de configuración personalizado en /etc/NetworkManager/system-connections/ens256.nmconnection, por convención debe tener la extension .nmconnection.

```
[root@server ~]# touch /etc/NetworkManager/system-connections/ens256.nmconnection
```

Y agregar el siguiente contenido
```
[connection]
id=ens256
type=ethernet
interface-name=ens256

[ethernet]

[ipv4]
address1=192.168.103.17/24
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```

Configurar permisos 600
```
[root@server ~]# chmod 600 /etc/NetworkManager/system-connections/ens256.nmconnection
```

El comando nmcli connection reload, recargara la configuracion leyendo este nuevo archivo y procedera a crear el nuevo perfil de conexion.
```
[root@server ~]# nmcli connection reload
```

```
[root@server ~]# nmcli connection up ens256
```

```
[root@server ~]# nmcli connection show
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161 
ens224  fbf24c7f-ff84-4f46-bf19-020ccfecb889  ethernet  ens224 
ens256  68cdc11a-8e64-3404-af52-e0aae50928e2  ethernet  ens256 
```

Validar conectividad
```
[root@server ~]# ping -c 2 -I ens256 192.168.103.19
PING 192.168.103.19 (192.168.103.19) from 192.168.103.19 ens256: 56(84) bytes of data.
64 bytes from 192.168.103.19: icmp_seq=1 ttl=64 time=0.678 ms
64 bytes from 192.168.103.19: icmp_seq=2 ttl=64 time=0.444 ms

--- 192.168.103.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1031ms
rtt min/avg/max/mdev = 0.444/0.561/0.678/0.117 ms
```

Adicional a nmcli con el comando hostnamectl permite visualizar y configurar el nombre de host
```
[root@server ~]# hostnamectl 
 Static hostname: server09.opennova.pe
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: b3a1eb201b7a411686adff2b162df24e
         Boot ID: fbc2c55a99a4444a9b8e735cee675df1
  Virtualization: vmware
Operating System: Red Hat Enterprise Linux 9.1 (Plow)     
     CPE OS Name: cpe:/o:redhat:enterprise_linux:9::baseos
          Kernel: Linux 5.14.0-162.6.1.el9_1.x86_64
    Architecture: x86-64
 Hardware Vendor: VMware, Inc.
  Hardware Model: VMware7,1
```

Para configurar un nombre de host
```
[root@server ~]# hostnamectl set-hostname server09.opennova.pe
```

Toda información de dns se guardara en /etc/resolv.conf
```
# cat /etc/resolv.conf 
# Generated by NetworkManager
search opennova.pe
nameserver 192.168.100.200
```

# Configuración de redes mediante el uso de herramienta gráfica. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuración de la red mediante el uso de la herramienta gráfica.

## Configuración de  redes con NetworkManager - nmtui. (Teoría - Demostración).
Es una herramienta de administración de redes NetworkManager usada en ventanas de terminal, la cual permite configurar una interfaz de red de manera gráfica e interactiva.

El paquete de software que instala esta herramienta es **NetworkManager-tui**
```
[root@server ~]# dnf install NetworkManager-tui
```

El comando **nmtui** permite iniciar la herramienta grafica por terminal
```
[root@server ~]# nmtui
```

La siguiente herramienta nos indicara que interfaz deseamos seleccionar y que configuración de red deseamos ingresar. Al finalizar salimos de la herramienta y validamos la configuración.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-1.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-2.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-3.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-4.PNG)
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019-5.PNG)

Desde el terminal ejecutamos nmcli connection up ens192
```
# nmcli connection up ens192
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/111)
```

Verificamos que este como perfil NetowrkManager
```
# nmcli connection show 
NAME    UUID                                  TYPE      DEVICE 
ens161  b832255f-7b4f-3d1d-b890-053a09feb805  ethernet  ens161 
ens192  3042c65b-1afd-3af0-afd6-c7acae5d1a3a  ethernet  ens192 
ens224  fbf24c7f-ff84-4f46-bf19-020ccfecb889  ethernet  ens224 
ens256  68cdc11a-8e64-3404-af52-e0aae50928e2  ethernet  ens256 
```

Hacemos prueba de conectividad con la interfaz configurada
```
# ping -c 2 -I ens192 192.168.101.19
PING 192.168.101.19 (192.168.101.19) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.19: icmp_seq=1 ttl=64 time=1.11 ms
64 bytes from 192.168.101.19: icmp_seq=2 ttl=64 time=0.326 ms

--- 192.168.101.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.326/0.717/1.109/0.391 ms
```

# Laboratorio: Controlando servicios del sistema.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar una ip temporal con el comando ip en la segunda interfaz (ens192) de su servidor, la dirección de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.
2. Configurar una dirección de red utilizando nmcli en la tercera interfaz (ens224) de su servidor, el nombre del perfil debe ser ens224, la dirección de red sera 192.168.102.1X/24, el modo  debe ser estático, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.
3. Modificar parámetros de red utilizando nmcli, agregar al perfil ens224 creado con interfaz (ens224) el parámetro connection.autoconnect true. Para aplicar los cambios reiniciar la interfaz.
4. Crear archivo de configuración personalizado en /etc/NetworkManager/system-connections/ el nombre del archivo debe ser ens256.nmconnection la cual utilizara la cuarta interfaz (ens256), con los siguiente parámetros de configuración. Donde X es el numero de su servidor que puede ser del 1 al 5.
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
* 192.168.101.19 - Para la ip configurada en la interfaz ens192
* 192.168.102.19 - Para la ip configurada en la interfaz ens224
* 192.168.103.19 - Para la ip configurada en la interfaz ens256

<br>

**Solución:**

1. Configurar una ip temporal con el comando ip en la segunda interfaz (ens192) de su servidor, la dirección de red sera 192.168.101.1X/24, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.

Verificar la configuración inicial de la interfaz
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

Verificar la configuración de la interfaz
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
# ping -c 2 -I ens192 192.168.101.19
PING 192.168.101.19 (192.168.101.19) from 192.168.101.19 ens192: 56(84) bytes of data.
64 bytes from 192.168.101.19: icmp_seq=1 ttl=64 time=0.341 ms
64 bytes from 192.168.101.19: icmp_seq=2 ttl=64 time=0.299 ms

--- 192.168.101.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.299/0.320/0.341/0.021 ms
```

2. Configurar una dirección de red utilizando nmcli en la tercera interfaz (ens224) de su servidor, el nombre del perfil debe ser ens224, la dirección de red sera 192.168.102.1X/24, el modo  debe ser estático, donde X es el numero de su servidor que puede ser del 1 al 5. Si tiene alguna interfaz diferente consultar con el instructor, para indicaciones. Probar conectividad utilizando la interfaz configurada.

Utilizar nmcli para configurar la dirección de red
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
# ping -c 2 -I ens224 192.168.102.19
PING 192.168.102.19 (192.168.102.19) from 192.168.102.19 ens224: 56(84) bytes of data.
64 bytes from 192.168.102.19: icmp_seq=1 ttl=64 time=0.698 ms
64 bytes from 192.168.102.19: icmp_seq=2 ttl=64 time=0.474 ms

--- 192.168.102.19 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1061ms
rtt min/avg/max/mdev = 0.474/0.586/0.698/0.112 ms
```

3. Modificar parámetros de red utilizando nmcli, agregar al perfil ens224 creado con interfaz (ens224) el parametro connection.autoconnect true. Para aplicar los cambios reiniciar la interfaz.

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


<p><br><a href="rhel">Volver al Indice</a></p>
