<h1>Gestión de Servicios y Demonios</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel019.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de redes en linux.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos de red con NetworkManager y comandos Linux.

**Secciones:**
  * Verificacion de la configuracion de Red . (Teoría - Demostración)
  * Administración de demonios y servicios. (Teoría - Demostración)

**Laboratorio:**
  * Controlando servicios del sistema.


# Verificación de la configuración de Red . (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Verificar su configuración de red mediante el uso de la linea de comandos.

## Descripción  de los nombres de las interfaces de red (Teoría)
Cada puerto de red en un sistema operativo tiene un nombre, el cual es utilizado para realizar las configuraciones de red deseadas.

En versiones de Red Hat Enterprise Linux 6 y anteriores se utilizaban nombres como eth0, eth1, ethX para cada interfaz de red que el kernel detectaba en los sistemas tanto físicos como virtuales. Estos nombres tenían una correlación eth0 se refería al primer puerto detectado, eth1 al segundo puerto detectado y así sucesivamente hasta identificar todos los puertos de red disponibles. A medida que se agregaban o eliminaban estos dispositivos, el mecanismo que los detectaba y nombraba podía cambiar el nombre que recibía cada interfaz. A demás por si solo el estándar PCIe no garantiza el orden de detección de los dispositivos durante el inicio, los cuales podrían cambiar la  denominación del dispositivo inesperadamente.

A partir de Red Hat Enterprise Linux 7 y versiones posteriores, el sistema operativo genera nombres predeterminados que son consistentes en los reinicios. En lugar de solo basarse en el orden de detección, los nombres de las interfaces de red se asignan en función de la información del **firmware**, **la topologia del bus PCI** y **el tipo de dispositivo de red**.

Los nombres de las interfaces de red comienzan con el tipo de interfaz:

* Las interfaces de tipo Ethernet comienzan con **en**.

* Las interfaces WLAN comienzan con **wl**.

* Las interfaces WWAN comienzan con **ww**.

El resto del nombre de la interfaz despues del tipo se basa en la información que proporciona el firmware del servidor o determinada por la ubicación del dispositivo en la topología PCI.

* oN indica un dispositivo integrado con un indice N unico proporcionado por el firmaware del servidor. Por ejemplo el nombre eno1 es el dispositivo Ethernet integrado 1.

* sN indica un dispositivo en la ranura PCI hotplug N. Por ejemplo, ens3 es una tarjeta Ethernet en la ranura PCI hotplug 3.

* pMsN indica un dispositivo PCI en bus M en la ranura N. Por ejemplo la interfaz wlp4s0 es una tarjeta WLAN en bus PCI 4 en la ranura 0. Si la ranura es un dispositivo multifuncion como tarjetas Ethernet con varios puertos o con alguna funcionalidad, puede ver que se agrega fN al nombre del dispositivo. Por ejemplo en esos casos enp0s1f0 es la funcion 0 de la tarjeta Ethernet en el bus 0 en la ranura 1. Tambien podria haber una segunda interfaz llamada enp0s1f1 que es la funcion 1 de ese mismo dispositivo.

La asignacion de nombres persistentes significa que cuando se establece el nombre para una interfaz de red este no cambia incluso si se agrega o elimina el hardware.

## Inspeccionar la configuración de red mediante la linea de comandos (Teoría - Demostración)

El comando ip, es una comando que nos permite mostrar y manipular enrutamiento, dispositivos de red, interfaces y tuneles.

El comando **ip link** o **ip link show** enumera todas las interfaces de red disponibles en su sistema.

```
# ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:23:f5:e9 brd ff:ff:ff:ff:ff:ff
    altname enp3s0
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:23:f5:f3 brd ff:ff:ff:ff:ff:ff
    altname enp11s0
4: ens224: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:23:f5:fd brd ff:ff:ff:ff:ff:ff
    altname enp19s0
5: ens256: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:23:f5:07 brd ff:ff:ff:ff:ff:ff
    altname enp27s0
```

El comando **ip addr show ens160** muestra información de red de la interfaz.
```
# ip addr show ens160
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:0c:29:23:f5:e9 brd ff:ff:ff:ff:ff:ff
    altname enp3s0
    inet 192.168.0.91/24 brd 192.168.0.255 scope global noprefixroute ens160
       valid_lft forever preferred_lft forever
    inet6 fe80::20c:29ff:fe23:f5e9/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

El comando **ip -s link show ens160**, muestra información deestadísticas de rendimiento de la red.

```
# ip -s link show ens160
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:23:f5:e9 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast           
        241187    1540      0       0       0       0 
    TX:  bytes packets errors dropped carrier collsns           
        229245    1352      0       0       0       0 
    altname enp3s0
```

El comando **ip route** muestra informacion de enrutamiento.
```
# ip route 
default via 192.168.0.254 dev ens160 proto static metric 100 
default via 192.168.18.1 dev ens192 proto dhcp src 192.168.18.53 metric 101 
default via 192.168.18.1 dev ens224 proto dhcp src 192.168.18.54 metric 102 
default via 192.168.18.1 dev ens256 proto dhcp src 192.168.18.55 metric 103 
192.168.0.0/24 dev ens160 proto kernel scope link src 192.168.0.91 metric 100 
192.168.18.0/24 dev ens192 proto kernel scope link src 192.168.18.53 metric 101 
192.168.18.0/24 dev ens224 proto kernel scope link src 192.168.18.54 metric 102 
192.168.18.0/24 dev ens256 proto kernel scope link src 192.168.18.55 metric 103
```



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
