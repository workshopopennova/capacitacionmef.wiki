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
[root@server ~]# systemctl -t help
```

Para listar las unidades de servicios, ejecutar:
```
[root@server ~]# systemctl list-units
```

Para filtrar por tipo de unidad podemos utilizar la opción **--type=**
```
[root@server ~]# systemctl list-units --type=service
```

La información que se muestra esta ordenada de la siguiente manera:

| Datos | Descripción |
| --- | --- |
| UNIT| El nombre de la unidad de servicio.|
|LOAD| Indica si el demonio systemd cargo y analizo la configuración de la unidad en la memoria.|
|ACTIVE| Indica si se inició de manera satisfactoria.|
|SUB| Indica información mas detallada sobre la unidad.|
|DESCRIPTION| Descripción breve de la unidad.|

El comando systemctl sin ningún argumento nos lista las unidades que están cargadas y activas en la sesión.

```
[root@server ~]# systemctl
```

Para visualizar el estado de los archivos de unidad instalados, ejecutar:
```
[root@server ~]# systemctl list-unit-files
```

También puede filtrar por tipo, por ejemplo para saber el estado de la unidad de tipo servicio:
```
[root@server ~]# systemctl list-unit-files --type=service
```

Estos estados pueden ser: **enabled**, **disabled**, **static** y **masked**.

Una unidad systemd consta de un nombre, un tipo y un archivo de configuración, que define la tarea de la unidad. Los archivos de configuración de la unidad se encuentran en uno de los directorios enumerados en la siguiente tabla:

**Ubicaciones de los archivos de la unidad systemd**

| Directorio | Descripción |
| --- | --- |
| /usr/lib/systemd/system/| Archivos unitarios systemd distribuidos con paquetes RPM instalados.|
| /run/systemd/system/| Archivos de unidad systemd creados en tiempo de ejecución.|
| /etc/systemd/system/| Archivos de unidad systemd creados por systemctl enable, así como archivos de unidad agregados para extender un servicio.|

El archivo de configuración principal de systemd esta ubicando en:
```
/etc/systemd/system.conf
```

### Visualizar los estados de un servicio

Para visualizar los estados de un servicio ejecutar:
```
[root@server ~]# systemctl status sshd.service 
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

Para verificar que un servicio esta activo también puede ejecutar:
```
[root@server ~]# systemctl is-active sshd.service
active
```

Para verificar que un servicio esta habilitado para iniciar automáticamente ejecutar:
```
[root@server ~]# systemctl is-enabled sshd.service
enabled
```

Para verificar si la unidad fallo durante el inicio ejecutar:
```
[root@server ~]# systemctl is-failed sshd.service
active
```

Nota: Si la salida de este comando es **active** el servicio esta ejecutándose correctamente, por el contrario si la salida es **failed** se ha producido un error en el arranque del sistema.

# Administración de demonios y servicios. (Teoría - Demostración)
Puede iniciar, detener o recargar servicios manualmente para actualizar el servicio, actualizar el archivo de configuración, desinstalar el servicio o administrar manualmente un servicio que se usa con poca frecuencia.

Para iniciar una unidad de servicio seleccionada correspondiente a un servicio del sistema, ejecutar:

```
[root@server ~]# systemctl start <name>.service
```

Para ver el estado del servicio, ejecutar:
```
[root@server ~]# systemctl status <name>.service
```

Si desea detener un servicio del sistema en la sesión actual, ejecutar:

```
[root@server ~]# systemctl stop <name>.service
```

Si desea reiniciar un servicio del sistema en la sesion actual , ejecutar:

```
[root@server ~]# systemctl restart <name>.service
```

**Nota:** Si el servicio no esta corriendo, este comando lo inicia.

Alternativamente, reinicie una unidad de servicio solo si el servicio correspondiente ya se está ejecutando:

```
[root@server ~]# systemctl try-restart <name>.service
```

Como alternativa, vuelva a cargar la configuración sin interrumpir la ejecución del servicio:

```
[root@server ~]# systemctl reload <name>.service
```

**Nota:** Los servicios del sistema que no admitan esta característica, ignoren este comando. Para reiniciar dichos servicios, use los comandos reload-or-restart y reload-or-try-restart en su lugar.

```
[root@server ~]# systemctl reload-or-restart <name>.service
```

```
[root@server ~]# systemctl reload-or-try-restart <name>.service
```

Para listar las dependencias de una unidad ejecutar
```
[root@server ~]# systemctl list-dependencies <name>.service
```

Enmascarar un servicio evita que un administrador inicie accidentalmente un servicio que se encuentra en conflicto con otros.
```
[root@server ~]# systemctl mask <name>.service
```

Por ejemplo:
```
[root@server ~]# systemctl mask sendmail.service
Created symlink /etc/systemd/system/sendmail.service → /dev/null.
```

Podemos validar su estado con:
```
[root@server ~]# systemctl list-unit-files --type=service
UNIT FILE STATE
...output omitted...
sendmail.service masked
...output omitted...
```

Si intentamos iniciar nos debe salir un mensaje como el siguiente:
```
[root@server ~]# systemctl start sendmail.service
Failed to start sendmail.service: Unit sendmail.service is masked.
```

Para quitar la mascara al servicio podemos ejecutar:
```
[root@server ~]# systemctl unmask <name>.service
```

Por ejemplo:
```
[root@server ~]# systemctl unmask sendmail
Removed /etc/systemd/system/sendmail.service.
```

**Nota:** Recuerde que usted puede iniciar un servicio deshabilitado a voluntad, mas un servicio enmascarado no se inicia de forma manual ni automatica, hay que expresamente indicar la opción de unmask.

Para habilitar un servicio en de forma persistente, ejecutar
```
[root@server ~]# systemctl enable <name>.service
```

Alternativamente, si desea asegurarse de que los enlaces simbólicos se vuelvan a crear, vuelva a habilitar la unidad del sistema:
```
[root@server ~]# systemctl reenable <name>.service
```

Para iniciar y habilitar un servicio puede simplificar la opción de start y enable con el siguiente comando:
```
[root@server ~]# systemctl enable --now <name>.service
```

Para parar y desabilitar un servicio puede simplificar la opción de stop y disable con el siguiente comando:
```
[root@server ~]# systemctl disable --now sshd.service
```

**Resumen de comandos principales systemctl**
| Comando | Tarea |
| --- | --- |
|systemctl status UNIT| Muestra información detallada del estado de la unidad.|
|systemctl stop UNIT | Detiene un servicio en un sistema en funcionamiento.|
|systemctl start UNIT | Inicia un servicio en un sistema en funcionamiento.|
|systemctl restart UNIT | Reinicia un servicio en un sistema en funcionamiento.|
|systemctl reload UNIT| Recarga un archivo de configuración en un servicio en ejecución.|
|systemctl mask UNIT| Deshabilita el inicio de un servicio.|
|systemctl unmask UNIT| Remueve el enmascaramiento de un servicio para hacerlo disponible.|
|systemctl enable UNIT| Configura un servicio para que inicie de forma persistente.|
|systemctl disable UNIT| Deshabilita un servicio de forma persistente.|

### Install, Startup, Enable and Test (ISET)
Para manejar cualquier  servicio de la distribución Red Hat Enterprise Linux en la mayoría de los casos debemos seguir una secuencia de pasos para poder acceder a ellos. Por eso el concepto de ISET nos ayudara a recordar una secuencia de comandos básicos para habilitar un servicio por defecto.

El primer paso es realizar la instalación de un servicio (Install), para este ejemplo trabajaremos con el servicio apache httpd.
```
[root@server ~]# dnf install httpd -y
```

Luego procedemos a iniciar y habilitar (Startup and Enable). 
```
[root@server ~]# systemctl enable --now httpd.service
Created symlink /etc/systemd/system/multi-user.target.wants/httpd.service → /usr/lib/systemd/system/httpd.service.
```

Podemos consultar el estado con los siguientes comandos.
```
[root@server ~]# systemctl status httpd
```

```
[root@server ~]# systemctl list-unit-files | grep httpd.service
httpd.service                              enabled         disabled
```

Finalmente hacemos las pruebas (Test). Para esto podemos utilizar el comando curl de manera local.

Creamos un index.html con el siguiente comando:
```
[root@server ~]# echo "HTTPD SERVER TEST INDEX.HTML" > /var/www/html/index.html
```

Luego probamos el acceso al servicio con el comando curl:
```
[root@server ~]# curl -siw "\n" http://192.168.0.91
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

El script tendra el nombre de **myprogram.sh** y deberá depositarse en **/usr/sbin/** como se muestra en la siguiente salida
```
[root@server ~]# cat /usr/sbin/myprogram.sh 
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

Para editar deberá utilizar algún editor de texto como vi o vim, para fines demostrativos se muestra la salida del programa.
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
[root@server ~]# systemctl daemon-reload
```

Luego procedemos a iniciar y habilitar el servicio que ahora lo podremos ubicar como **myprogram.service**
```
[root@server ~]# systemctl enable --now myprogram.service
```

Para validar el funcionamiento vereficiar que en el directorio /tmp se han creado los archivo myprogram del 1 al 9.
```
[root@server ~]# ls -l /tmp/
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

### Habilitar el copiloto
Para habilitar el copiloto debemos seguir los siguientes pasos:

1. Instalar el paquete de cockpit
```
[root@server ~]# dnf install cockpit -y
```

2. Habilitar el socket de conexión para cockpit
```
[root@server ~]# systemctl enable --now cockpit.socket
```

3. Habilitar en el firewall el servicio cockpit
```
[root@server ~]# firewall-cmd --permanent --add-service=cockpit
```
```
[root@server ~]# firewall-cmd --reload
```

4. Abrir un navegador e ingresar a su ip por ejemplo https://192.168.100.19:9090. Aceptar el certificado inseguro y logearse con las credenciales de sus usuarios como root.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel018-0.png)


# Laboratorio: Controlando servicios del sistema.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Listar las unidades de systemd de tipo servicio que están cargadas y activas en el sistema operativo y redirigirlas con (>) al archivo /root/units.service.
2. Listar el estado de las unidades de sytemd de tipo servicio que están en estado enabled y redirigirlas con (>) al archivo /root/enabled.services.
3. Instalar el servicio httpd configurarlos de tal forma que estén habilitados e iniciados tanto en la sesión actual como persistentes al reinicio. Una vez instalado evidenciar que la unidad de sistema esta carga y habilitada en el sistema, redireccionar (>>) la salida a /root/httpd.service.Crear un archivo index.html con el comando **echo "HTTPD SERVER TEST INDEX.HTML" > /var/www/html/index.html**.Para validar el acceso http utilizar el comando **curl -siw "\n" http://<ip_address>**.
4. Instalar el servicio vsftpd. Habilitar el logeo por usuario Anónimo modificar el archivo /etc/vsftpd/vsftpd.conf parámetro anonymous_enable=YES iniciar y habilitar el servicio vsftpd tanto en sesión como persistente al reinicio.Para validar el servicio ftp instalar el cliente ftp, utilizar el comando **ftp <ip_address>**.
5. Cambiar la configuración del servicio vsftpd, de tal forma que el servicio este apagado y deshabilitado de forma persistente. A su vez colocarle una mascara de tal forma que cuando alguien intente prenderlo no pueda y le salga mensaje referencial.
6. Crear un servicio basado en un custom script que contenga lo siguiente:
* El script deberá estar en la ruta /usr/sbin/program_review.sh
* El contenido sera:
```
#!/bin/bash
touch /tmp/program_review{0..9}
```
* Crear una unidad de systemd de tipo servicio en /etc/systemd/system/myprogram.service
* El contenido de la unidad de servicio sera:
```
[Unit]
Description=My program review service unit file.

[Service]
ExecStart=/bin/bash /usr/sbin/program_review.sh

[Install]
WantedBy=multi-user.target
```
* El servicio debe estar cargado, iniciado y habilitado de forma persistente.
* Al iniciar el servicio validar que cree los archivo respectivos en el directorio tmp.
7. Habilitar el copiloto en su sistema. Una vez instalado logearse con el usuario root y explorar.


<br>

**Solución:**

1. Listar las unidades de systemd de tipo servicio que están cargadas y activas en el sistema operativo y redirigirlas con (>) al archivo /root/units.service.
```
# systemctl list-units --type=service > /root/units.service
```

2. Listar el estado de las unidades de sytemd de tipo servicio que están en estado enabled y redirigirlas con (>) al archivo /root/enabled.services.
```
# systemctl list-unit-files --type=service | grep enabled > /root/enabled.services
```

3. Instalar el servicio httpd configurarlos de tal forma que estén habilitados e iniciados tanto en la sesión actual como persistentes al reinicio. Una vez instalado evidenciar que la unidad de sistema esta carga y habilitada en el sistema, redireccionar (>>) la salida a /root/httpd.service.Crear un archivo index.html con el comando **echo "HTTPD SERVER TEST INDEX.HTML" > /var/www/html/index.html**.Para validar el acceso http utilizar el comando **curl -siw "\n" http://<ip_address>**.

Instalar httpd
```
# dnf install httpd -y
```

Prender y Habilitar el servicio
```
# systemctl enable --now httpd.service
```

Verificar el estado del servicio
```
# systemctl status httpd.service
```

Evidenciar que la unidad de servicio esta cargada y habilitada
```
# systemctl list-units --type=service | grep httpd >> /root/httpd.service
```
```
# systemctl list-unit-files --type=service | grep httpd >> /root/httpd.service
```

Crear archivo index.html
```
echo "HTTPD SERVER TEST INDEX.HTML" > /var/www/html/index.html
```

Validar funcionamiento local
```
curl -siw "\n" http://localhost
```
4. Instalar el servicio vsftpd. Habilitar el logeo por usuario Anónimo modificar el archivo /etc/vsftpd/vsftpd.conf parametro anonymous_enable=YES iniciar y habilitar el servicio vsftpd tanto en sesión como persistente al reinicio.Para validar el servicio ftp instalar el cliente ftp, utilizar el comando **ftp <ip_address>**.

Instalar vsftpd
```
# dnf install vsftpd -y
```

Configurar el archivo /etc/vsftpd/vsftpd.conf parámetro anonymous_enable=YES
```
# vim /etc/vsftpd/vsftpd.conf
...
11 # Allow anonymous FTP? (Beware - allowed by default if you comment this out).
12 anonymous_enable=YES
...
```
Prender y Habilitar el servicio
```
# systemctl enable --now vsftpd.service
```

Verificar el estado del servicio
```
# systemctl status vsftpd.service
```

Instalar cliente ftp
```
# dnf install ftp -y
```

Validar con cliente ftp
```
# ftp localhost
Trying ::1...
Connected to localhost (::1).
220 (vsFTPd 3.0.3)
Name (localhost:root): anonymous
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> dir
229 Entering Extended Passive Mode (|||12031|)
150 Here comes the directory listing.
drwxr-xr-x    2 0        0               6 Nov 16  2021 pub
226 Directory send OK.
```

5. Cambiar la configuración del servicio vsftpd, de tal forma que el servicio este apagado y deshabilitado de forma persistente. A su vez colocarle una mascara de tal forma que cuando alguien intente prenderlo no pueda y le salga mensaje referencial.

Detener y deshabilitar el servicio vsftpd
```
# systemctl disable --now vsftpd
```

Validar el estado
```
# systemctl status vsftpd
```

Enmascarar el servicio vsftpd
```
# systemctl mask vsftpd
```

Probar que no se pueda inciar el servicio vsftpd
```
# systemctl start vsftpd
Failed to start vsftpd.service: Unit vsftpd.service is masked.
```

6. Crear un servicio basado en un custom script que contenga lo siguiente:
* El script debera estar en la ruta /usr/sbin/program_review.sh
```
# vim /usr/sbin/program_review.sh
```

* El contenido sera:
```
# cat /usr/sbin/program_review.sh 
#!/bin/bash
touch /tmp/program_review{0..9}
```

* Crear una unidad de systemd de tipo servicio en /etc/systemd/system/program_review.service
```
# vim /etc/systemd/system/program_review.service
```
* El contenido de la unidad de servicio sera:
```
# cat /etc/systemd/system/program_review.service 
[Unit]
Description=My program review service unit file.

[Service]
ExecStart=/bin/bash /usr/sbin/program_review.sh

[Install]
WantedBy=multi-user.target
```

* El servicio debe estar cargado, iniciado y habilitado de forma persistente.

Recargar los demonios del sistema
```
# systemctl daemon-reload
```

Iniciar y habilitar el servicio program_review.service
```
# systemctl enable --now program_review.service 
Created symlink /etc/systemd/system/multi-user.target.wants/program_review.service → /etc/systemd/system/program_review.service.
```

* Al iniciar el servicio validar que cree los archivo respectivos en el directorio tmp.
```
# ls -l /tmp/program*
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review0
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review1
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review2
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review3
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review4
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review5
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review6
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review7
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review8
-rw-r--r--. 1 root root 0 Feb 13 15:04 /tmp/program_review9
```

7. Habilitar el copiloto en su sistema. Una vez instalado logearse con el usuario root y explorar.

Instalar el copiloto
```
[root@server ~]# dnf install cockpit -y
```

Habilitar el socket de conexión para cockpit
```
[root@server ~]# systemctl enable --now cockpit.socket
```

Posiblemente en su sistema ya este configurado el firewall por defecto. Intente acceder desde el navegador firefox que tiene en su desktop a https://192.168.100.1X:9090, donde X es el usuario asignado que va del 1 al 6.

<p><br><a href="rhel">Volver al Indice</a></p>
