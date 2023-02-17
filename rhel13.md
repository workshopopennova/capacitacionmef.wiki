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
| trusted | Permite todo el tráfico entrante.|
| trusted | Permite todo el tráfico entrante.|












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
