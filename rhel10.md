<h1>Gestión de Servicios y Demonios</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel018.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de servicios con Systemd.

**Objetivos:** 
  * Entender el procedimiento para administrar recursos con Systemd.

**Secciones:**
  * Identificación de procesos de sistema en Systemd . (Teoría - Demostración)
  * Administración de demonios y servicios. (Teoría - Demostración)

**Laboratorio:**
  * Controlando servicios del sistema.


# Identificación de procesos de sistema en Systemd . (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Identificar servicios de sistema con el comando systemctl.

## Introducción al demonio del sistema Systemd (Teoría - Demostración)
Systemd es un administrador de sistemas y servicios para sistemas operativos Linux. Está diseñado para ser compatible con versiones anteriores de los scripts de inicio de SysV y proporciona una serie de funciones como:

* Inicio paralelo de los servicios del sistema en el momento del arranque.
* Activación de demonios bajo demanda.
* Lógica de control de servicios basada en dependencias. 

Desde Red Hat Enterprise Linux 7, systemd reemplaza a Upstart como el sistema de inicio predeterminado.

Como representación de los recursos y servicios del sistema, systemd introduce el concepto de unidades systemd. Una unidad systemd es un objeto que maneja y/o controla una tarea en particular.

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

Para visualizar las unidades de sistema disponibles, ejecutar:
```
# systemctl -t help
```

Para listar las unidades de servicios, ejecutar:
```
# systemctl list-units
```

Para filtrar por tipo de unidad podemos utilizar la opción **--type=**
```
# systemctl list-units --type=service
```

La información que se muestra esta ordenada de la siguiente manera:

| Datos | Descripción |
| --- | --- |
| UNIT| El nombre de la unidad de servicio.|
|LOAD| Indica si el demonio systemd cargo y analizo la configuración de la unidad en la memoria.|
|ACTIVE| Indica si se inició de manera satisfactoria.|
|SUB| Indica información mas detallada sobre la unidad.|
|DESCRIPTION| Descripción breve de la unidad.|

El comando systemctl sin ningun argumentonos lista las unidades que estan cargadas y activas en la sesion.

```
# systemctl
```

Para visualizar el estado de los archivos de unidad instalados, ejecutar:
```
# systemctl list-unit-files
```

Tambien puede filtrar por tipo, por ejemplo para saber el estado de la unidad de tipo servicio:
```
# systemctl list-unit-files --type=service
```

Estos estados pueden ser: **enabled**, **disabled**, **static** y **masked**.

Una unidad systemd consta de un nombre, un tipo y un archivo de configuración, que define la tarea de la unidad. Los archivos de configuración de la unidad se encuentran en uno de los directorios enumerados en la siguiente tabla:

**Ubicaciones de los archivos de la unidad systemd**

| Directorio | Descripción |
| --- | --- |
| /usr/lib/systemd/system/| Archivos unitarios systemd distribuidos con paquetes RPM instalados.|
| /run/systemd/system/| Archivos de unidad systemd creados en tiempo de ejecución.|
| /etc/systemd/system/| Archivos de unidad systemd creados por systemctl enable, así como archivos de unidad agregados para extender un servicio.|

El archivo de configuracion principal de systemd esta ubicando en:
```
/etc/systemd/system.conf
```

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

Para verificar que un servicio esta activo tambien puede ejecutar:
```
# systemctl is-active sshd.service
active
```

Para verificar que un servicio esta habilitado para iniciar automaticamente ejecutar:
```
# systemctl is-enabled sshd.service
enabled
```

Para verificar si la unidad fallo durante el inicio ejecutar:
```
# systemctl is-failed sshd.service
active
```

Nota: Si la salida de este comando es **active** el servicio esta ejecutándose correctamente, por el contrario si la salida es **failed** se ha producido un error en el arranque del sistema.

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



# Laboratorio: Configurando parametros de afinamiento con sysctl y tuned.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Modificar el sistema operativo de tal forma que se habilite temporalmente la creacion de hardlinks para usuarios regulares. Modificar en memoria el parametro fs.protected_hardlinks=0. Verificar con un usuario regular que es posible crear hardlinks. Utilce el comando **ln /etc/passwd /home/<user>/passwd** para verificar la creacion del enlace. Al final de este ejercicio borrar el hardlink con **rm -rf /home/<user>/passwd**. Nota: cambiar <user> por cualquier usuario regular creado en el entrenamiento.
2. Modificar el parametro fs.protected_hardlinks=1 y verificar que el usuario regular en esta oportunidad no puede crear el hardlink con el comando /etc/passwd /home/<user>/passwd.
3. Verificar con un usuario regular que al ejecutar el comando dmesg nos devuelve informacion de mensajes del sistema. Luego configurar el parametro kernel.dmesg_restrict=1 al final del archivo **/etc/sysctl.conf**, grabar, aplicar los cambios y validar que en esta oportunidad el usuario no puede utilizar el comando dmesg.
4. Crear el archivo de configuracion 60-netipv4_sysctl.conf en el directorio **/etc/sysctl.d** el cual debera contener los siguientes parametros aplicados:
```
net.ipv4.ip_forward = 0
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
```
5. Instale y habilite el servicio de tuned en su sistema.
6. Configure su sistema para utilizar el perfil de tuned **throughput-performance**
7. Cree un perfil personalizado de nombre my_custom_profile_<su_nombre> el cual tenga la siguiente informacion:
```
[main]
summary=Custom profile <su_nombre> for testing purpose
description=Testing Profile
include=balanced

[cpu]
force_latency=1

[vm]
transparent_hugepages=never

[sysctl]
kernel.panic=30
vm.nr_hugepages=4100
kernel.numa_balancing=0 
```

Una vez creado valide que pueda listarlo en los perfiles de tuned.
8. Configure su sistema para utilizar su perfil personalizado. Antes de comenzar ejecutar **sysctl -a | grep kernel.panic** el valor por defecto es 0. Luego de aplicar su perfil tuned personlizado el valor debe ser 30. 

<br>
**Solución:**


<p><br><a href="rhel">volver</a></p>
