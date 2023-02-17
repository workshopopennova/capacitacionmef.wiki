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

### Firewalld desde la linea de comandos

Para inciar firewalld, ejecutar:
```
# systemctl unmask firewalld
```
```
# systemctl start firewalld
```

Para habilitar firewalld, ejecutar:
```
# systemctl enable firewalld
```

También puede ejecutar el domando para inicar y habilitar firewalld
```
# systemctl enable --now firewalld
```

Para detener firewalld, ejecutar:
```
# systemctl stop firewalld
```

Para desabilitar firewalld, ejecutar:
```
# systemctl disable firewalld
```

Para asegurarse que firewalld no pueda iniciarse, ejecutar:
```
# systemctl mask firewalld
```

# Configuración Servicios y Puertos con SELinux. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar y Realizar configuraciones de SELinux port mediante el uso de la linea de comandos.

## Configuración de  redes con NetworkManager - nmcli. (Teoría - Demostración).

# Laboratorio: Controlando servicios y Puertos con Firewalld y SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 

<br>

**Solución:**


<p><br><a href="rhel">volver</a></p>
