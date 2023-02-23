<h1>Gestión de Seguridad de Redes</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel021.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de redes con Firewalld y SELinux.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de red con Firewalld y SELinux.

**Secciones:**
  * Configuración Servicios y Puertos con Firewalld. (Teoría - Demostración)
  * Configuración Servicios y Puertos con SELinux. (Teoría - Demostración)

**Laboratorio:**
  * Controlando servicios y Puertos con Firewalld y SELinux.


# Configuración Servicios y Puertos con Firewalld. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de firewalld mediante el uso de la linea de comandos y web.

## El servicio Firewalld (Teoría)
Nftables es el framework de clasificación de paquetes, este se basa en el marco netfilter para aplicar reglas de firewall al tráfico de red. En Red Hat Enterprise Linux 9, nftables es el núcleo del firewall del sistema y reemplaza al framework obsoleto iptables.

Firewalld es un demonio de servicio de firewall que proporciona un firewall dinámico personalizable basado en host con una interfaz D-Bus. Al ser dinámico, permite crear, modificar y eliminar las reglas sin necesidad de reiniciar el demonio del cortafuegos cada vez que se modifican las reglas.

Firewalld utiliza los conceptos de zonas y servicios, que simplifican la gestión del tráfico. Las zonas son conjuntos predefinidos de reglas. Las interfaces de red y las fuentes se pueden asignar a una zona. El tráfico permitido depende de la red a la que esté conectada su computadora y del nivel de seguridad que se le asigne a esta red. Los servicios de firewall son reglas predefinidas que cubren todas las configuraciones necesarias para permitir el tráfico entrante para un servicio específico y se aplican dentro de una zona.

Los servicios utilizan uno o más puertos o direcciones para la comunicación de red. Los cortafuegos filtran la comunicación en función de los puertos. Para permitir el tráfico de red para un servicio, sus puertos deben estar abiertos. Firewalld bloquea todo el tráfico en los puertos que no están configurados explícitamente como abiertos. Algunas zonas, como las de confianza, permiten todo el tráfico de forma predeterminada.

### Zonas predefinidas
El servicio firewalld usa zonas predefinidas, que puede personalizar.

**Configuración predeterminada de zonas firewalld**
| Zona | Configuracion predeterminada |
| --- | --- |
| trusted | Permite todo el tráfico entrante.|
| home | Rechaza el tráfico entrante, a menos que esté relacionado con tráfico saliente o que relacione los servicios predefinidos ssh, mdns, ipp- client, samba-client o dhcpv6-client.|
| internal | Rechaza el tráfico entrante, a menos que esté relacionado con tráfico saliente o que relacione los servicios predefinidos ssh, mdns, ipp- client, samba-client o dhcpv6-client (lo mismo que la zona home para empezar).|
| work | Rechaza el tráfico entrante, a menos que esté relacionado con tráfico saliente o que relacione los servicios predefinidos ssh, ipp-client o dhcpv6-client.|
| public | Rechaza el tráfico entrante, a menos que esté relacionado con tráfico saliente o que relacione los servicios predefinidos ssh o dhcpv6- client. La zona predeterminada para las interfaces de red recién agregadas.|
| external | Rechaza el tráfico entrante a menos que esté relacionado con tráfico saliente o que relacione el servicio predefinido ssh. El tráfico IPv4 saliente reenviado a través de esta zona es enmascarado para que luzca como si se hubiera originado desde la dirección IPv4 de la interfaz de red saliente.|
| dmz | Rechaza el tráfico entrante a menos que esté relacionado con tráfico saliente o que relacione el servicio predefinido ssh.|
| block | Rechaza todo el tráfico entrante, a menos que esté relacionado con tráfico saliente.|
| drop| Deja caer todo el tráfico entrante, a menos que esté relacionado con tráfico saliente (ni siquiera responde con errores ICMP).|

En el manual **man 5 firewalld.zones**, encontrara información de las zonas predefinidas.

En **/usr/lib/firewalld/zones**, podrá encontrar la lista de zonas configuradas por defecto. También existe una ruta en /etc/firewalld/services, en la cual podrá poner configuraciones que tengan un mayor nivel de precedencia y persistencia.

### Servicios predefinidos
El servicio firewalld incluye una serie de configuraciones predefinidas para servicios comunes, para simplificar la configuración de reglas de firewall. En **/usr/lib/firewalld/services** podrá encontrar la lista de servicios disponibles.

**Servicios firewalld predefinidos seleccionados**
| Servicio | Configuración |
| --- | --- |
| ssh | Servidor SSH local. Tráfico a 22/tcp.|
| dhcpv6-client | Cliente DHCPv6 local. Tráfico a 546/udp en la red fe80::/64 IPv6.|
| ipp-client | Impresión IPP local. Tráfico a 631/udp.|
| samba-client | Archivo Windows local y cliente de intercambio de impresión. Tráfico a 137/udp y 138/udp.|
| mdns | Resolución del nombre del enlace local DNS (mDNS) multidifusión (multicast). Tráfico a 5353/udp a las direcciones de multidifusión (multicast) 224.0.0.251 (IPv4) o ff02::fb (IPv6).|

Para ver la lista de servicios configurados, ejecutar:
```
[root@server ~]# firewall-cmd --get-services 
RH-Satellite-6 RH-Satellite-6-capsule afp amanda-client amanda-k5-client amqp amqps apcupsd audit bacula bacula-client bb bgp bitcoin bitcoin-rpc bitcoin-testnet bitcoin-testnet-rpc bittorrent-lsd ceph ceph-mon cfengine cockpit collectd condor-collector ctdb dhcp dhcpv6 dhcpv6-client distcc dns dns-over-tls docker-registry docker-swarm dropbox-lansync elasticsearch etcd-client etcd-server finger foreman foreman-proxy freeipa-4 freeipa-ldap freeipa-ldaps freeipa-replication freeipa-trust ftp galera ganglia-client ganglia-master git grafana gre high-availability http http3 https imap imaps ipp ipp-client ipsec irc ircs iscsi-target isns jellyfin jenkins kadmin kdeconnect kerberos kibana klogin kpasswd kprop kshell kube-api kube-apiserver kube-control-plane kube-controller-manager kube-scheduler kubelet-worker ldap ldaps libvirt libvirt-tls lightning-network llmnr llmnr-tcp llmnr-udp managesieve matrix mdns memcache minidlna mongodb mosh mountd mqtt mqtt-tls ms-wbt mssql murmur mysql nbd netbios-ns nfs nfs3 nmea-0183 nrpe ntp nut openvpn ovirt-imageio ovirt-storageconsole ovirt-vmconsole plex pmcd pmproxy pmwebapi pmwebapis pop3 pop3s postgresql privoxy prometheus proxy-dhcp ptp pulseaudio puppetmaster quassel radius rdp redis redis-sentinel rpc-bind rquotad rsh rsyncd rtsp salt-master samba samba-client samba-dc sane sip sips slp smtp smtp-submission smtps snmp snmptrap spideroak-lansync spotify-sync squid ssdp ssh steam-streaming svdrp svn syncthing syncthing-gui synergy syslog syslog-tls telnet tentacle tftp tile38 tinc tor-socks transmission-client upnp-client vdsm vnc-server wbem-http wbem-https wireguard ws-discovery ws-discovery-client ws-discovery-tcp ws-discovery-udp wsman wsmans xdmcp xmpp-bosh xmpp-client xmpp-local xmpp-server zabbix-agent zabbix-server zerotier
```

### Firewalld desde la linea de comandos

**Comandos para Iniciar y Habilitar**

Para inciar firewalld, ejecutar:
```
[root@server ~]# systemctl unmask firewalld
```
```
[root@server ~]# systemctl start firewalld
```

Para habilitar firewalld, ejecutar:
```
[root@server ~]# systemctl enable firewalld
```

También puede ejecutar el domando para inicar y habilitar firewalld
```
[root@server ~]# systemctl enable --now firewalld
```

**Comandos para detener y deshabilitar**

Para detener firewalld, ejecutar:
```
[root@server ~]# systemctl stop firewalld
```

Para desabilitar firewalld, ejecutar:
```
[root@server ~]# systemctl disable firewalld
```

Para asegurarse que firewalld no pueda iniciarse, ejecutar:
```
[root@server ~]# systemctl mask firewalld
```

**Comandos para ver estado**

Para ver el estado del servicio podemos ejecutar:
```
[root@server ~]# firewall-cmd --check-config
success
```
```
[root@server ~]# firewall-cmd --state 
running
```
```
[root@server ~]# systemctl status firewalld
● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2023-02-15 22:12:12 -05; 24h ago
       Docs: man:firewalld(1)
   Main PID: 840 (firewalld)
      Tasks: 4 (limit: 23116)
     Memory: 49.9M
        CPU: 1.066s
     CGroup: /system.slice/firewalld.service
             └─840 /usr/bin/python3 -s /usr/sbin/firewalld --nofork --nopid

Feb 15 22:10:54 server09.opennova.pe systemd[1]: Starting firewalld - dynamic firewall daemon...
```

**Comandos de administración firewalld**

Para listar todas las zonas, ejecutar:
```
[root@server ~]# firewall-cmd --get-zones
block dmz drop external home internal nm-shared public trusted work
```

Para listar información relevante de la zona por defecto, ejecutar:
```
[root@server ~]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens161 ens256
  sources: 
  services: dhcpv6-client ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules:
```

Para listar información de todas las zonas, ejecutar:
```
[root@server ~]# firewall-cmd --list-all-zones
```

Para listar información de una zona especifica, ejecutar:
```
[root@server ~]# firewall-cmd --list-all --zone=internal
internal
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: dhcpv6-client mdns samba-client ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules:
```

Para ver cual es la zona por defecto, ejecutar:
```
[root@server ~]# firewall-cmd --get-default-zone 
public
```

Para cambiar la zona por defecto, ejecutar:
```
[root@server ~]# firewall-cmd --set-default-zone=internal 
success
```

Para listar las zonas y sus interfaces asignadas ejecutar:
```
[root@server ~]# firewall-cmd --get-active-zones 
public
  interfaces: ens161 ens256 ens224 ens192
```

Para asignar una interfaz a una zona especifica, ejecutar:
```
[root@server ~]# firewall-cmd --permanent --change-interface=ens192 --zone=internal
The interface is under control of NetworkManager, setting zone to 'internal'.
success
```

También puede hacer esta configuración utilizando nmcli:
```
# nmcli connection modify profile connection.zone zone_name
```
```
# nmcli connection up profile
```

Para crear una nueva zona, ejecutar:
```
[root@server ~]# firewall-cmd --permanent --new-zone=secured
```
```
[root@server ~]# firewall-cmd --reload
```
```
[root@server ~]# firewall-cmd --get-zones
```

Para borrar una nueva zona, ejecutar:
```
[root@server ~]# firewall-cmd --permanent --delete-zone=secured
```
```
[root@server ~]# firewall-cmd --reload
```
```
[root@server ~]# firewall-cmd --get-zones
```

**Comandos para gestionar servicios**

Para listar los servicios de la zona por defecto, ejecutar:
```
[root@server ~]# firewall-cmd --list-services 
```

Para permitir un servicio en la zona por defecto, ejecutar:
```
# firewall-cmd --add-service=<service-name>
```

Para permitir un mas de un servicio en la zona por defecto, ejecutar:
```
# firewall-cmd --add-service={service-name1,server-name2}
```

Para hacer las configuraciones persistentes, ejecutar:
```
# firewall-cmd --runtime-to-permanent
```

También puede ejecutar la opción de permanent y la opción de reload para recargar la configuración
```
# firewall-cmd --permanent --add-service=<service-name>
```

```
# firewall-cmd --reload
```

Para remover el permiso de un servicio en la zona por defecto, ejecutar:
```
# firewall-cmd --remove-service=<service-name>
```

Para hacer las configuraciones persistentes, ejecutar:
```
# firewall-cmd --runtime-to-permanent
```

También puede ejecutar la opción de permanent y la opción de reload para recargar la configuración
```
# firewall-cmd --permanent --remove-service=<service-name>
```

```
# firewall-cmd --reload
```

Nota: Puede también crear reglas para permitir o denegar un servicio en una zona especifica

```
firewall-cmd --add-service=<service-name> --zone=<zone>
``` 

```
firewall-cmd --remove-service=<service-name> --zone=<zone>
```

**Comandos para gestionar puertos**

Para listar los puertos de la zona por defecto, ejecutar:
```
# firewall-cmd --list-ports
```

Para permitir un puerto en la zona por defecto, ejecutar:
```
# firewall-cmd --add-port=port-number/port-type
```

Nota: El tipo de puerto puede ser **tcp, udp, sctp, dccp**

Para permitir un mas de un servicio en la zona por defecto, ejecutar:
```
# firewall-cmd --add-port={port-number1/port-type,port-number2/port-type}
```

Para hacer las configuraciones persistentes, ejecutar:
```
# firewall-cmd --runtime-to-permanent
```

También puede ejecutar la opción de permanent y la opción de reload para recargar la configuración
```
# firewall-cmd --permanent --add-port=port-number/port-type
```

```
# firewall-cmd --reload
```

Para remover el permiso de un puerto en la zona por defecto, ejecutar:
```
# firewall-cmd --remove-port=port-number/port-type
```

Para hacer las configuraciones persistentes, ejecutar:
```
# firewall-cmd --runtime-to-permanent
```

También puede ejecutar la opción de permanent y la opción de reload para recargar la configuración
```
# firewall-cmd --permanent --remove-port=port-number/port-type
```

```
# firewall-cmd --reload
```

Nota: Puede también crear reglas para permitir o denegar un puerto en una zona especifica

```
firewall-cmd --add-port=port-number/port-type --zone=<zone>
``` 

```
firewall-cmd --remove-port=port-number/port-type --zone=<zone>
```

### Agregando nuevos servicios
Para agregar un nuevo servicio puede copiar un ejemplo de /usr/lib/firewalld/services a /etc/firewalld/services y personalizar el archivo con los datos de su preferencia.

Ejemplo:
Para crear un nuevo servicio de nombre CustomWeb que abra los puertos 8080/tcp, 80801/tcp, 8082/tcp debera seguir los siguientes pasos:

```
# cp /usr/lib/firewalld/services/http.xml /etc/firewalld/services/CustomWeb.xml
```

La información modificada en el archivo deberá ser similar a:
```
# cat /etc/firewalld/services/CustomWeb.xml 
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>CustomWeb</short>
  <description>CustomWeb service open ports 8080/tcp, 8081/tcp, 8082/tcp. </description>
  <port protocol="tcp" port="8080"/>
  <port protocol="tcp" port="8081"/>
  <port protocol="tcp" port="8082"/>
</service>
```

Recargar el firewall para visualizar el nuevo servicio.
```
[root@server ~]# firewall-cmd --reload
```

Validar si se puede visualizar el servicio.
```
[root@server ~]# firewall-cmd --get-services
```

Permitir el servicio en la zona por defecto.
```
[root@server ~]# firewall-cmd --permanent --add-service=CustomWeb 
success
```

Recargar firewalld
```
[root@server ~]# firewall-cmd --reload
```

Listar información de la zona por defecto:
```
[root@server ~]# firewall-cmd --list-all
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens161 ens224 ens256
  sources: 
  services: CustomWeb dhcpv6-client http ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

# Configuración Servicios y Puertos con SELinux. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de SELinux port mediante el uso de la linea de comandos.

## Administración de puertos con SELinux. (Teoría - Demostración).
SELinux también puede controlar los puertos de red mediante el uso de contextos de seguridad que están asociados a los puertos de los servicios. De esta manera puede permitir o denegar el uso de algún puerto de servicio particular.

### Listado de etiquetas de puertos
El archivo /etc/services nos brinda información de los puertos que usan diferentes servicios
```
[root@server ~]# cat /etc/services
...
ftp-data        20/tcp
ftp-data        20/udp
# 21 is registered to ftp, but also used by fsp
ftp             21/tcp
ftp             21/udp          fsp fspd
ssh             22/tcp                          # The Secure Shell (SSH) Protocol
ssh             22/udp                          # The Secure Shell (SSH) Protocol
telnet          23/tcp
telnet          23/udp
...
``` 

El comando **semanage port -l** nos listara los contextos de seguridad asociados a los puertos.
```
[root@server ~]# semanage port -l | head
SELinux Port Type              Proto    Port Number

afs3_callback_port_t           tcp      7001
afs3_callback_port_t           udp      7001
afs_bos_port_t                 udp      7007
afs_fs_port_t                  tcp      2040
afs_fs_port_t                  udp      7000, 7005
afs_ka_port_t                  udp      7004
afs_pt_port_t                  tcp      7002
afs_pt_port_t                  udp      7002
```

También puede filtar por algún servicio en particular como http, en el cual se podrá apreciar todos los puertos que están permitidos para ese servicio. Si configuramos un puerto en el servicio diferente al de la lista SELinux prevendrá que el servicio pueda iniciar hasta que no se le indique explícitamente el puerto.
```
[root@server ~]# semanage port -l | grep http
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
http_cache_port_t              udp      3130
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
pegasus_https_port_t           tcp      5989
```

Para agrear un puerto nuevo a los contextos de seguridad de puerto puede ejecutar:
```
[root@server ~]# semanage port -a -t <port_label> -p tcp|udp <port_number>
```

Por ejemplo si queremos agregar el puerto 82 al contexto de puerto http_port_t, ejecutaríamos:
```
[root@server ~]# semanage port -a -t http_port_t -p tcp 82
```

Volvemos a consultar y debemos visualizar el puerto 82 en el contexto de puerto http_port_t
```
[root@server ~]# semanage port -l | grep http
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
http_cache_port_t              udp      3130
http_port_t                    tcp      82, 80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
pegasus_https_port_t           tcp      5989
```

Para consultar por los contextos de puertos modificados, ejecutar:
```
# semanage port -l -C
SELinux Port Type              Proto    Port Number

http_port_t                    tcp      82
```

Para eliminar un puerto de un contexto de puerto, ejecutar:
```
# semanage port -d -t http_port_t -p tcp 82
```

# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar sus interfaces de tal manera que utilicen zonas independientes, como se indica a continuación:
* La interfaz ens161 usara la zona public (zona default)
* La interfaz ens192 usara la zona internal
* La interfaz ens224 usara la zona home
* La interfaz ens256 usara la zona work
* Toda configuración debe ser persistente.
2. Permitir la siguiente lista de servicios por zonas:
* En la zona public permitir los servicios http, https
* En la zona internal permitir los servicios ftp, tftp
* En la zona home permitir los puertos 9090/tcp, 9091/tcp
* En la zona work permitir los puertos 9092/udp, 9093/udp
* Toda configuración debe ser persistente.
3. Crear un servicio nuevo llamado CustomWeb, el cual tendrá los puertos 8080/tcp, 8081/tcp y 8082/tcp, este servicio debe permitirse en la zona public de forma predeterminada.
4. Configurar el servicio de apache con las siguientes consideraciones:
* Sino tiene el servicio web, instale, inicie y habilite. Caso contrario puede pasar al punto siguiente.
* Modificar la directiva LISTEN=80 a LISTEN=82 al archivo /etc/httpd/conf/httpd.conf
* Valide que SELinux este en modo Enforcing.
* Intente reiniciar el servicio httpd. (Este debe fallar)
* Inspeccione la alerta de seguridad en /var/log/messages generada.
* Configure SELinux para permitir el uso del puerto 82/tcp
* Reinicie nuevamente el servicio. (Este debe funcionar)
* En la zona public permita el puerto 82/tcp
* Utilize curl o el navegador para consultar http://192.168.100.1X:82/index.html, donde X es el numero de su servidor que va del 1 al 5, y debe poder ver el contenido del archivo index.

<br>

**Solución:**

1. Configurar sus interfaces de tal manera que utilicen zonas independientes, como se indica a continuación:

* La interfaz ens161 usara la zona public (zona default)

Por defecto todas las interfaces están en la zona public, por lo que ens161 ya esta configurada
```
[root@server ~]# firewall-cmd --get-active-zones 
public
  interfaces: ens224 ens256 ens161 ens192
```

Solo por tema didáctico configurar la zona public como la zona default.
```
[root@server ~]# firewall-cmd --set-default-zone=public
Warning: ZONE_ALREADY_SET: public
success
```

* La interfaz ens192 usara la zona internal
```
[root@server ~]# firewall-cmd --permanent --change-interface=ens192 --zone=internal
The interface is under control of NetworkManager, setting zone to 'internal'.
success
```

Recargar las reglas de firewalld
```
[root@server ~]# firewall-cmd --reload
success
```

Verificar la configuración de zonas:
```
[root@server ~]# firewall-cmd --get-active-zones 
internal
  interfaces: ens192
public
  interfaces: ens224 ens256 ens161
```

* La interfaz ens224 usara la zona home
```
[root@server ~]# firewall-cmd --permanent --change-interface=ens224 --zone=home 
The interface is under control of NetworkManager, setting zone to 'home'.
success
```

Recargar las reglas de firewalld
```
[root@server ~]# firewall-cmd --reload
success
```

Verificar la configuración de zonas:
```
[root@server ~]# firewall-cmd --get-active-zones 
home
  interfaces: ens224
internal
  interfaces: ens192
public
  interfaces: ens256 ens161
```

* La interfaz ens256 usara la zona work
```
[root@server ~]# firewall-cmd --permanent --change-interface=ens256 --zone=work
The interface is under control of NetworkManager, setting zone to 'work'.
success
```

Recargar las reglas de firewalld
```
[root@server ~]# firewall-cmd --reload
success
```

Verificar la configuración de zonas:
```
[root@server ~]# firewall-cmd --get-active-zones 
home
  interfaces: ens224
internal
  interfaces: ens192
public
  interfaces: ens161
work
  interfaces: ens256
```

* Toda configuración debe ser persistente.
Toda la configuración es persistente.

2. Permitir la siguiente lista de servicios por zonas:

En la zona public permitir los servicios http, https
```
[root@server ~]# firewall-cmd --add-service={http,https} --zone=public 
success
```

Recargar las reglas del firewall de forma persistente
```
[root@server ~]# firewall-cmd --runtime-to-permanent
success
```

Verificar que los servicios se listen en la zona correcta
```
[root@server ~]# firewall-cmd --list-all --zone=public 
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: CustomWeb dhcpv6-client http https ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

En la zona internal permitir los servicios ftp, tftp
```
[root@server ~]# firewall-cmd --add-service={ftp,tftp} --zone=internal 
success
```

Recargar las reglas del firewall de forma persistente
```
[root@server ~]# firewall-cmd --runtime-to-permanent
success
```

Verificar que los servicios se listen en la zona correcta
```
[root@server ~]# firewall-cmd --list-all --zone=internal
internal
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client ftp mdns samba-client ssh tftp
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

En la zona home permitir los puertos 9092/tcp, 9093/tcp
```
[root@server ~]# firewall-cmd --add-port={9092/tcp,9093/tcp} --zone=home 
success
```

Recargar las reglas del firewall de forma persistente
```
[root@server ~]# firewall-cmd --runtime-to-permanent
success
```

Verificar que los puertos se listen en la zona correcta
```
[root@server ~]# firewall-cmd --list-all --zone=home 
home
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client mdns samba-client ssh
  ports: 9092/tcp 9093/tcp
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

En la zona work permitir los puertos 9092/udp, 9093/udp
```
[root@server ~]# firewall-cmd --add-port={9092/udp,9093/udp} --zone=work 
success
```

Recargar las reglas del firewall de forma persistente
```
[root@server ~]# firewall-cmd --runtime-to-permanent
success
```

Verificar que los puertos se listen en la zona correcta
```
[root@server ~]# firewall-cmd --list-all --zone=work
work
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 9092/udp 9093/udp
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

* Toda configuración debe ser persistente.
Toda la configuración es persistente.

3. Crear un servicio nuevo llamado CustomWeb, el cual tendrá los puertos 8080/tcp, 8081/tcp y 8082/tcp, este servicio debe permitirse en la zona public de forma predeterminada.

Copiar una plantilla de configuración por defecto a /etc/firewalld/services/CustomWeb.xml
```
[root@server ~]# cp /usr/lib/firewalld/services/http.xml /etc/firewalld/services/CustomWeb.xml
```

Deberá ajustar el contenido como se muestra:
```
[root@server ~]# cat CustomWeb.xml 
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>CustomWeb</short>
  <description>CustomWeb service open ports 8080/tcp, 8081/tcp, 8082/tcp. </description>
  <port protocol="tcp" port="8080"/>
  <port protocol="tcp" port="8081"/>
  <port protocol="tcp" port="8082"/>
</service>
```

Recargar el firewall para que reconozca el nuevo servicio.
```
[root@server ~]# firewall-cmd --reload
success
```

Verificar
```
[root@server ~]# firewall-cmd --get-services | grep CustomWeb
CustomWeb RH-Satellite-6 RH-Satellite-6-capsule afp amanda-client amanda-k5-client amqp amqps apcupsd audit bacula bacula-client bb bgp bitcoin bitcoin-rpc bitcoin-testnet bitcoin-testnet-rpc bittorrent-lsd ceph ceph-mon cfengine cockpit collectd condor-collector ctdb dhcp dhcpv6 dhcpv6-client distcc dns dns-over-tls docker-registry docker-swarm dropbox-lansync elasticsearch etcd-client etcd-server finger foreman foreman-proxy freeipa-4 freeipa-ldap freeipa-ldaps freeipa-replication freeipa-trust ftp galera ganglia-client ganglia-master git grafana gre high-availability http http3 https imap imaps ipp ipp-client ipsec irc ircs iscsi-target isns jellyfin jenkins kadmin kdeconnect kerberos kibana klogin kpasswd kprop kshell kube-api kube-apiserver kube-control-plane kube-controller-manager kube-scheduler kubelet-worker ldap ldaps libvirt libvirt-tls lightning-network llmnr llmnr-tcp llmnr-udp managesieve matrix mdns memcache minidlna mongodb mosh mountd mqtt mqtt-tls ms-wbt mssql murmur mysql nbd netbios-ns nfs nfs3 nmea-0183 nrpe ntp nut openvpn ovirt-imageio ovirt-storageconsole ovirt-vmconsole plex pmcd pmproxy pmwebapi pmwebapis pop3 pop3s postgresql privoxy prometheus proxy-dhcp ptp pulseaudio puppetmaster quassel radius rdp redis redis-sentinel rpc-bind rquotad rsh rsyncd rtsp salt-master samba samba-client samba-dc sane sip sips slp smtp smtp-submission smtps snmp snmptrap spideroak-lansync spotify-sync squid ssdp ssh steam-streaming svdrp svn syncthing syncthing-gui synergy syslog syslog-tls telnet tentacle tftp tile38 tinc tor-socks transmission-client upnp-client vdsm vnc-server wbem-http wbem-https wireguard ws-discovery ws-discovery-client ws-discovery-tcp ws-discovery-udp wsman wsmans xdmcp xmpp-bosh xmpp-client xmpp-local xmpp-server zabbix-agent zabbix-server zerotier
```

Agregar el servicio a la zona public
```
[root@server ~]# firewall-cmd --add-service=CustomWeb --zone=public 
success
```

Recargar las reglas del firewalld de forma persitente
```
[root@server ~]# firewall-cmd --runtime-to-permanent
success
```

Verificar
```
[root@server ~]# firewall-cmd --list-all --zone=public 
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: CustomWeb dhcpv6-client http https ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

4. Configurar el servicio de apache con las siguientes consideraciones:
Sino tiene el servicio web, instale, inicie y habilite. Caso contrario puede pasar al punto siguiente.
```
[root@server ~]# dnf install httpd -y ; systemctl enable --now httpd.service ; systemctl status httpd.service 
```
* Modificar la directiva LISTEN=80 a LISTEN=82 al archivo /etc/httpd/conf/httpd.conf
```
[root@server ~]# vi /etc/httpd/conf/httpd.conf
```

Buscar la linea 47 referencial y cambiar la directiva Listen por 82
```
...
45 #
46 #Listen 12.34.56.78:80
47 Listen 82
...
```

Verificar que el Listen este en el puerto 82
```
[root@server ~]# grep ^Listen /etc/httpd/conf/httpd.conf
Listen 82
```

* Valide que SELinux este en modo Enforcing.
```
[root@server ~]# getenforce 
Enforcing
```

* Intente reiniciar el servicio httpd. (Este debe fallar)
```
[root@server ~]# systemctl restart httpd.service
Job for httpd.service failed because the control process exited with error code.
See "systemctl status httpd.service" and "journalctl -xeu httpd.service" for details
```
* Inspeccione la alerta de seguridad en /var/log/messages generada.
Feb 17 15:58:17 server09 setroubleshoot[10643]: SELinux is preventing /usr/sbin/httpd from name_bind access on the tcp_socket port 82. For complete SELinux messages run: sealert -l d45f94cb-766d-47e9-b454-f381c4219842
```
[root@server ~]# grep .*sealer /var/log/messages
```

La alerta nos dara sugerencias sobre como corregir el problema
```
[root@server ~]# sealert -l d45f94cb-766d-47e9-b454-f381c4219842
SELinux is preventing /usr/sbin/httpd from name_bind access on the tcp_socket port 82.

*****  Plugin bind_ports (99.5 confidence) suggests   ************************

If you want to allow /usr/sbin/httpd to bind to network port 82
Then you need to modify the port type.
Do
# semanage port -a -t PORT_TYPE -p tcp 82
    where PORT_TYPE is one of the following: certmaster_port_t, cluster_port_t, ephemeral_port_t, ftp_port_t, hadoop_datanode_port_t, hplip_port_t, http_cache_port_t, http_port_t, isns_port_t, jboss_management_port_t, jboss_messaging_port_t, ntop_port_t, postgrey_port_t, puppet_port_t.
...
```

* Configure SELinux para permitir el uso del puerto 82/tcp

Consultar las etiquetas de los puertos del servicio, e identificar la etiqueta httpd_port_t que se utiliza para publicar.
```
[root@server ~]# semanage port -l | grep http
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
http_cache_port_t              udp      3130
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
pegasus_https_port_t           tcp      5989
```

Configurar el puerto 82
```
[root@server ~]# semanage port -a -t http_port_t -p tcp 82
```

* Reinicie nuevamente el servicio. (Este debe funcionar)
```
[root@server ~]# systemctl restart httpd.service
```

* En la zona public permita el puerto 82/tcp
```
[root@server ~]# firewall-cmd --permanent --add-port=82/tcp --zone=public
```

Recargar las reglas de firewalld
```
[root@server ~]# firewall-cmd --reload
```

Verificar que el puerto 82/tcp este listado
```
[root@server ~]# firewall-cmd --list-all --zone=public 
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens161
  sources: 
  services: CustomWeb dhcpv6-client http https ssh
  ports: 82/tcp
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

* Utilize curl o el navegador para consultar http://192.168.100.1X:82/index.html, donde X es el numero de su servidor que va del 1 al 5, y debe poder ver el contenido del archivo index.

```
[root@server ~]# curl -siw "\n" http://192.168.100.19:82
HTTP/1.1 200 OK
Date: Sat, 18 Feb 2023 02:37:40 GMT
Server: Apache/2.4.53 (Red Hat Enterprise Linux)
Last-Modified: Wed, 15 Feb 2023 04:57:03 GMT
ETag: "13-5f4b5e946f424"
Accept-Ranges: bytes
Content-Length: 19
Content-Type: text/html; charset=UTF-8

SELinux httpd test
```

**Nota: Si realizo el ejercicio de la seccion de SELinux le saldra este mensaje, caso contrario le cargara la pagina de bienvenida de Red Hat Enterprise Linux.**

<p><br><a href="rhel">Volver al Indice</a></p>
