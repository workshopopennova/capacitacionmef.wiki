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
[root@server ~]# cat /etc/selinux/config 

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
[root@server ~]# getenforce 
Enforcing
```

Para cambiar el modo actual de SELinux ejecutar:
```
[root@server ~]# setenforce 
usage:  setenforce [ Enforcing | Permissive | 1 | 0 ]
```

Para cambiar al modo Permissive ejecutar:
```
[root@server ~]# setenforce 0
[root@server ~]# getenforce 
Permissive
```

Para cambiar al modo Enforcing ejecutar:
```
[root@server ~]# setenforce 1
[root@server ~]# getenforce 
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
[root@server ~]# ls -Zd /etc/ssh/
system_u:object_r:etc_t:s0 /etc/ssh/
```

Listar contextos de seguridad de archivos
```
[root@server ~]# ls -Z /etc/ssh/sshd_config
system_u:object_r:etc_t:s0 /etc/ssh/sshd_config
```

Listar contextos de seguridad de dispositivos
```
[root@server ~]# ls -Z /dev/sda
system_u:object_r:fixed_disk_device_t:s0 /dev/sda
```

Listar contextos de seguridad de binarios
```
[root@server ~]# ls -Z /usr/bin/ssh
system_u:object_r:ssh_exec_t:s0 /usr/bin/ssh
```

**Puertos, Sockets**
El comando ss y netstat con la opcion Z nos puede dar informacion del contexto de seguridad del puerto y/o socket.
```
[root@server ~]# ss -taun4lpZ | grep sshd
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=918,proc_ctx=system_u:system_r:sshd_t:s0-s0:c0.c1023,fd=3))
```

**Procesos**
El comando ps -aux con la opcion Z nos puede dar informacion del contexto de seguridad de los procesos.
```
[root@server ~]# ps -auxZ
LABEL                           USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
system_u:system_r:init_t:s0     root           1  0.0  0.4 172640 16784 ?        Ss   Feb13   0:02 /usr/lib/systemd/systemd --switch
```

```
[root@server ~]# ps -auxZ | grep sshd
system_u:system_r:sshd_t:s0-s0:c0.c1023 root 918  0.0  0.2  16144  9468 ?        Ss   Feb13   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
```

# Configuración de contextos de seguridad Selinux. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuración de contextos de seguridad mediante el uso de la linea de comandos.

## Control y Aplicación de contextos de seguridad SELinux. (Teoría - Demostración).
Todos los recursos, como procesos, archivos y puertos, se etiquetan con un contexto de SELinux. SELinux mantiene una base de datos basada en archivos de políticas de etiquetado de archivos en el directorio /etc/selinux/targeted/contexts/files/.

Existen algunas consideraciones cuando se copian o mueven archivos con los comandos cp y mv. Cuando utilizamos un comando de copia y creacion de archivo de un origen a un destino este hereda el contexto de seguridad del destino, mas cuando movemos un archivo de una ubicacion origen a un destino este conserva los contextos de seguridad del origen.

Creamos un archivo en nuestro espacio de trabajo
```
[root@server ~]# touch SelinuxFile
```

Listamos el contexto de seguridad del archivo SelinuxFile
```
[root@server ~]# ls -lZ SelinuxFile 
-rw-r--r--. 1 root root unconfined_u:object_r:admin_home_t:s0 0 Feb 14 22:47 SelinuxFile
```

Si copiamos nuestro archivo al directorio /tmp este heredara el contexto de destino
```
[root@server ~]# cp SelinuxFile /tmp/
```
```
[root@server ~]# ls -Z /tmp/SelinuxFile 
unconfined_u:object_r:user_tmp_t:s0 /tmp/SelinuxFile
```

Mas si movemos nuestro archivo de ~/SelinuxFile a /tmp este conservara el contexto del origen
```
[root@server ~]# mv SelinuxFile /tmp/
mv: overwrite '/tmp/SelinuxFile'? yes
```
```
[root@server ~]# ls -lZ /tmp/SelinuxFile 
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
[root@server ~]# mkdir -v /virtual
mkdir: created directory '/virtual'
```

```
[root@server ~]# ls -ldZ /virtual/
drwxr-xr-x. 2 root root unconfined_u:object_r:default_t:s0 6 Feb 14 23:24 /virtual/
```

Utilizar el comando chcon para asignar un contexto de seguridad typo o **_t**
```
[root@server ~]# chcon -t httpd_sys_content_t /virtual/
```

Visualizar el cambio aplicado, ahora debe tener un nuevo contexto de tipo **httpd_sys_content_t**
```
[root@server ~]# ls -lZd /virtual/
drwxr-xr-x. 2 root root unconfined_u:object_r:httpd_sys_content_t:s0 6 Feb 14 23:24 /virtual/
```

Podemos restaurar la etiqueta por defecto aplicando el comando **restorecon -v**
```
[root@server ~]# restorecon -v /virtual
Relabeled /virtual from unconfined_u:object_r:httpd_sys_content_t:s0 to unconfined_u:object_r:default_t:s0
```

Visualizar que el contexto de seguridad vuelve a su valor por defecto
```
[root@server ~]# ls -ldZ /virtual/
drwxr-xr-x. 2 root root unconfined_u:object_r:default_t:s0 6 Feb 14 23:24 /virtual/
```

Para poder utilizar el comando **semanage** debemos instalar los paquetes:
* policycoreutils
* policycoreutils-python-utils

```
[root@server ~]# # dnf install policycoreutils policycoreutils-python-utils -y
```

Con el comando semanage fcontext -l, podemos enumerar todas las reglas de politicas de contexto
```
[root@server ~]# semanage fcontext -l | head
SELinux fcontext                                   type               Context

/                                                  directory          system_u:object_r:root_t:s0 
/.*                                                all files          system_u:object_r:default_t:s0 
/[^/]+                                             regular file       system_u:object_r:etc_runtime_t:s0 
/\.autofsck                                        regular file       system_u:object_r:etc_runtime_t:s0 
/\.autorelabel                                     regular file       system_u:object_r:etc_runtime_t:s0 
/\.ismount-test-file                               regular file       system_u:object_r:sosreport_tmp_t:s0
...
```

Puede aplicar un filtro para reducir la vista al servicio requerido, por ejemplo si queremos acortar la vista de contextos para sshd, ejecutar:
```
[root@server ~]# semanage fcontext -l | grep sshd
/etc/rc\.d/init\.d/sshd                            regular file       system_u:object_r:sshd_initrc_exec_t:s0 
/etc/ssh/primes                                    regular file       system_u:object_r:sshd_key_t:s0 
/etc/ssh/ssh_host.*_key                            regular file       system_u:object_r:sshd_key_t:s0 
/etc/ssh/ssh_host.*_key\.pub                       regular file       system_u:object_r:sshd_key_t:s0 
/usr/lib/systemd/system/sshd-keygen.*              regular file       system_u:object_r:sshd_keygen_unit_file_t:s0 
/usr/lib/systemd/system/sshd.*                     regular file       system_u:object_r:sshd_unit_file_t:s0 
/usr/libexec/openssh/sshd-keygen                   regular file       system_u:object_r:sshd_keygen_exec_t:s0 
/usr/sbin/gsisshd                                  regular file       system_u:object_r:sshd_exec_t:s0 
/usr/sbin/sshd                                     regular file       system_u:object_r:sshd_exec_t:s0 
/usr/sbin/sshd-keygen                              regular file       system_u:object_r:sshd_keygen_exec_t:s0 
/var/empty/sshd/etc/localtime                      regular file       system_u:object_r:locale_t:s0 
/var/run/sshd\.init\.pid                           regular file       system_u:object_r:sshd_var_run_t:s0 
/var/run/sshd\.pid                                 regular file       system_u:object_r:sshd_var_run_t:s0 
```

Para filtrar los contextos del servicio httpd, ejecutar:
```
[root@server ~]# semanage fcontext -l | grep httpd
/etc/WebCalendar(/.*)?                             all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/apache(2)?(/.*)?                              all files          system_u:object_r:httpd_config_t:s0 
/etc/apache-ssl(2)?(/.*)?                          all files          system_u:object_r:httpd_config_t:s0 
/etc/cherokee(/.*)?                                all files          system_u:object_r:httpd_config_t:s0 
/etc/drupal.*                                      all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/glpi(/.*)?                                    all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/horde(/.*)?                                   all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/htdig(/.*)?                                   all files          system_u:object_r:httpd_sys_content_t:s0 
/etc/httpd(/.*)?                                   all files          system_u:object_r:httpd_config_t:s0 
```

Si queremos aplicar un contexto de seguridad al ejemplo anterior en el  directorio /virtual podemos hacer lo siguiente:

```
[root@server ~]# touch /virtual/index.html
```

```
[root@server ~]# ls -ldZ /virtual/
drwxr-xr-x. 2 root root unconfined_u:object_r:default_t:s0 24 Feb 14 23:43 /virtual/
```

```
[root@server ~]# ls -lZ /virtual/*
-rw-r--r--. 1 root root unconfined_u:object_r:default_t:s0 0 Feb 14 23:43 /virtual/index.html
```

Configurar contexto de seguridad con el comando **semanage fcontext**, que setea el contexto.
```
[root@server ~]# semanage fcontext -a -t httpd_sys_content_t '/virtual(/.*)?'
```

Utilizar el comando restorecon que aplica el cambio
```
[root@server ~]# restorecon -RFvv /virtual/
Relabeled /virtual from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
Relabeled /virtual/index.html from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
```

Verificar que los contextos esten modificados con el nuevo valor **httpd_sys_content_t**
```
[root@server ~]# ls -ldZ /virtual/
drwxr-xr-x. 2 root root system_u:object_r:httpd_sys_content_t:s0 24 Feb 14 23:43 /virtual/
```

```
[root@server ~]# ls -lZ /virtual/index.html 
-rw-r--r--. 1 root root system_u:object_r:httpd_sys_content_t:s0 0 Feb 14 23:43 /virtual/index.html
```

### Demostracion de configuracion de etiquetas en un servicio httpd en ejecucion

Instalar el servicio httpd
```
[root@server ~]# dnf install httpd -y
```

Iniciar y habilitar el servicio httpd
```
[root@server ~]# systemctl enable --now httpd
```

Configurar el servicio httpd para acceder desde la red local
```
[root@server ~]# firewall-cmd --permanent --add-service=http
```

Recargar el firewall
```
[root@server ~]# firewall-cmd --reload
```

Validar que SELinux este en modo enfocing
```
[root@server ~]# getenforce 
Enforcing
```

Probar del navegador que podemos accesar al servicio
pegar foto

En nuestro home directory crear un archivo **index.html** con el contenido "SELinux httpd test"
```
[root@server ~]# echo "SELinux httpd test" > ~/index.html
```

Inspeccionar su contexto por defecto
```
[root@server ~]# ls -lZ ~/index.html 
-rw-r--r--. 1 root root unconfined_u:object_r:admin_home_t:s0 19 Feb 14 23:57 /root/index.html
```

Moverlo a /var/www/html
```
[root@server ~]# mv -v index.html /var/www/html/
renamed 'index.html' -> '/var/www/html/index.html'
```

Inspeccionar el contexto por defecto de **/var/www/html**
```
[root@server ~]# ls -Zd /var/www/html/
system_u:object_r:httpd_sys_content_t:s0 /var/www/html/
```

Inspeccionar el contexto por defecto del archivo **/var/www/html/index.html**, este debe tener su contexto de origen **admin_home_t**
```
[root@server ~]# ls -lZ /var/www/html/
total 4
-rw-r--r--. 1 root root unconfined_u:object_r:admin_home_t:s0 19 Feb 14 23:57 index.html
```

Intente acceder a la siguiente ruta http://192.168.100.17/index.html

ingresar foto

```
[root@server ~]# curl http://192.168.100.17/index.html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>
```

Muevase a la ruta **/var/www/html** e intente asignarle permisos **777** al archivo **index.html**
```
[root@server ~]# cd /var/www/html
```
```
[root@server ~]# chmod 777 index.html
```
```
[root@server ~]# ls -l
total 4
-rwxrwxrwx. 1 root root 19 Feb 14 23:57 index.html
```

Intente acceder nuvamente a la siguiente ruta http://192.168.100.17/index.html
pegar foto
```
[root@server ~]# curl http://192.168.100.17/index.html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>
```

Asigne los permisos 7777 al archivo index.html u vuelva a probar la conexion a httpd://192.168.100.17/index.html
```
[root@server ~]# chmod 7777 index.html
```
```
[root@server ~]# ls -l
total 4
-rwsrwsrwt. 1 root root 19 Feb 14 23:57 index.html
```
```
[root@server ~]# curl http://192.168.100.17/index.html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>
```

Intente cambiar el propietario del archivo apache:apache y asignar permisos totales de tipo ACL al usuario apache. Vuelva a probar.
```
[root@server ~]# chown apache.apache index.html
```
```
[root@server ~]# setfacl -m u:apache:rwx index.html
```
```
[root@server ~]# getfacl index.html 
# file: index.html
# owner: apache
# group: apache
# flags: --t
user::rwx
user:apache:rwx
group::rwx
mask::rwx
other::rwx
```
```
[root@server ~]# curl http://192.168.100.17/index.html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>
```

Por mas que haya agotado los permisos de tipo DAC basados en  usuario, grupo y otros, aun no logra acceder al archivo index.html y esto es por que al estar habilitado el modulo de seguridad de SELinux el esta previniendo que acceda a un recurso de tipo archivo del servicio httpd ya que este no tiene el contexto httpd_sys_content_t, en su defecto tiene le contexto admin_home_t.

Esta vez probamos configurando un contexto de seguridad con el comando semanage fcontext de tal forma que el archivo **index.html** tenga el contexto **httpd_sys_content_t**. Y volvemos a probar esta vez deberiamos poder acceder al archivo index.html de manera satisfactoria.
```
[root@server ~]# semanage fcontext -a -t httpd_sys_content_t '/var/www/html/index.html'
```

```
[root@server ~]# restorecon -RFvv /var/www/html/index.html 
Relabeled /var/www/html/index.html from unconfined_u:object_r:admin_home_t:s0 to system_u:object_r:httpd_sys_content_t:s0
```

```
[root@server ~]# ls -Z index.html 
system_u:object_r:httpd_sys_content_t:s0 index.html
```

```
[root@server ~]# curl -siw "\n" http://192.168.100.17/index.html
HTTP/1.1 200 OK
Date: Wed, 15 Feb 2023 05:15:10 GMT
Server: Apache/2.4.53 (Red Hat Enterprise Linux)
Last-Modified: Wed, 15 Feb 2023 04:57:03 GMT
ETag: "13-5f4b5e946f424"
Accept-Ranges: bytes
Content-Length: 19
Content-Type: text/html; charset=UTF-8

SELinux httpd test
```

Si queremos visualizar nuestros cambios con respecto a los contextos de seguridad, ejecutamos:
```
[root@server ~]# semanage fcontext -l -C
SELinux fcontext                                   type               Context

/var/www/html/index.html                           all files          system_u:object_r:httpd_sys_content_t:s0 
/virtual(/.*)?                                     all files          system_u:object_r:httpd_sys_content_t:s0 
```

# Configuración de Selinux Booleans. (Teoría - Demostración)
**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar la configuración de booleans selinux mediante el uso de la linea de comandos.

## Control y Aplicación de SELinux booleans. (Teoría - Demostración).
Los booleanos de SELinux habilitan o deshabilitan el comportamiento opcional de la política de SELinux. Con los booleanos, puede ajustar selectivamente el comportamiento de una aplicación.

Para listar los booleanos SELinux ejecutar:
```
[root@server ~]# getsebool -a 
abrt_anon_write --> off
abrt_handle_event --> off
abrt_upload_watch_anon_write --> on
antivirus_can_scan_system --> off
antivirus_use_jit --> off
auditadm_exec_content --> on
authlogin_nsswitch_use_ldap --> off
authlogin_radius --> off
authlogin_yubikey --> off
awstats_purge_apache_log_files --> off
...
```

Para listar los booleanos de un servicio por ejemplo ssh, ejecutar:
```
[root@server ~]# getsebool -a | grep ssh
fenced_can_ssh --> off
selinuxuser_use_ssh_chroot --> off
ssh_chroot_rw_homedirs --> off
ssh_keysign --> off
ssh_sysadm_login --> off
ssh_use_tcpd --> off
```

Para listar los booleanos de un servicio por ejemplo httpd, ejecutar:
```
[root@server ~]# getsebool -a | grep httpd | head
httpd_anon_write --> off
httpd_builtin_scripting --> on
httpd_can_check_spam --> off
httpd_can_connect_ftp --> off
httpd_can_connect_ldap --> off
httpd_can_connect_mythtv --> off
httpd_can_connect_zabbix --> off
httpd_can_manage_courier_spool --> off
httpd_can_network_connect --> off
httpd_can_network_connect_cobbler --> off
...
```

También puede listar los SELinux booleans con el comando semanage boolean -l, el cual nos mostrara su estado por defecto y su estado actual de activacion o desactivación.
```
[root@server ~]# semanage boolean -l
SELinux boolean                State  Default Description

abrt_anon_write                (off  ,  off)  Allow abrt to anon write
abrt_handle_event              (off  ,  off)  Allow abrt to handle event
abrt_upload_watch_anon_write   (on   ,   on)  Allow abrt to upload watch anon write
antivirus_can_scan_system      (off  ,  off)  Allow antivirus to can scan system
antivirus_use_jit              (off  ,  off)  Allow antivirus to use jit
auditadm_exec_content          (on   ,   on)  Allow auditadm to exec content
authlogin_nsswitch_use_ldap    (off  ,  off)  Allow authlogin to nsswitch use ldap
authlogin_radius               (off  ,  off)  Allow authlogin to radius
...
```

Tambien podremos filtrar esta vista por servicio como ssh y httpd por ejemplo:
```
[root@server ~]# semanage boolean -l | grep ssh
fenced_can_ssh                 (off  ,  off)  Allow fenced to can ssh
selinuxuser_use_ssh_chroot     (off  ,  off)  Allow selinuxuser to use ssh chroot
ssh_chroot_rw_homedirs         (off  ,  off)  Allow ssh to chroot rw homedirs
ssh_keysign                    (off  ,  off)  Allow ssh to keysign
ssh_sysadm_login               (off  ,  off)  Allow ssh to sysadm login
ssh_use_tcpd                   (off  ,  off)  Allow ssh to use tcpd
```

```
[root@server ~]# semanage boolean -l | grep httpd
httpd_anon_write               (off  ,  off)  Allow httpd to anon write
httpd_builtin_scripting        (on   ,   on)  Allow httpd to builtin scripting
httpd_can_check_spam           (off  ,  off)  Allow httpd to can check spam
httpd_can_connect_ftp          (off  ,  off)  Allow httpd to can connect ftp
httpd_can_connect_ldap         (off  ,  off)  Allow httpd to can connect ldap
httpd_can_connect_mythtv       (off  ,  off)  Allow httpd to can connect mythtv
httpd_can_connect_zabbix       (off  ,  off)  Allow httpd to can connect zabbix
httpd_can_manage_courier_spool (off  ,  off)  Allow httpd to can manage courier spool
httpd_can_network_connect      (off  ,  off)  Allow httpd to can network connect
```

Si queremos modificar un valor del booleano httpd_enable_homedirs en la sesion podemos ejecutar:

Primero listamos los parametros por defecto
```
[root@server ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (off  ,  off)  Allow httpd to enable homedirs
```

Aplicamos un cambio solo en la sesion con:
```
[root@server ~]# setsebool httpd_enable_homedirs on
```

Validamos que el cambio se aplico:
```
[root@server ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (on   ,  off)  Allow httpd to enable homedirs
```

Si queremos que el cambio sea persistente debemos utilizar el comando semanage boolean -P, por ejemplo:
```
[root@server ~]# setsebool -P httpd_enable_homedirs on
```

Validamos que ahora ambos parametros estan en on, lo que quiere decir que por defecto estara habilitada esta caracteristica en el servicio.
```
[root@server ~]# semanage boolean -l | grep httpd_enable_homedirs
httpd_enable_homedirs          (on   ,   on)  Allow httpd to enable homedirs
```

Si queremos ver nuestros cambios con respecto a los booleans modificados, ejecutar:
```
[root@server ~]# semanage boolean -l -C
SELinux boolean                State  Default Description

httpd_enable_homedirs          (on   ,   on)  Allow httpd to enable homedirs
```

### Resolucion de problemas con setroubleshoot
Para poder recolectar informacion de los incidentes de seguridad de SELinux en el sistema operativo debemos tener instalado el paquete setroubleshoot. Esto nos permitira que las alertas de seguridad de SELinux se disparen a /var/log/messages. Adicionalmente podremos traducir las alertas de seguridad que se redireccionan a los logs de auditoria en /var/log/audit/audit.log.

Para instalar setroubleshoot, ejecutar:

```
[root@server ~]# dnf install setroubleshoot
```

Si se crea un archivo index2.html similar al mostrado en la seccion de demostracion de contextos de seguridad y forzamos un mensaje de forbiden podremos encontrarlo en /var/log/messages de esta forma
```
[root@server ~]# cat /var/log/messages | grep -i .*sealert
Feb 15 00:37:49 server9 setroubleshoot[24338]: SELinux is preventing /usr/sbin/httpd from getattr access on the file /var/www/html/index2.html. For complete SELinux messages run: sealert -l 771d3493-0c69-4513-b4dc-93d13e7719fd
Feb 15 00:37:49 server9 setroubleshoot[24338]: SELinux is preventing /usr/sbin/httpd from getattr access on the file /var/www/html/index2.html. For complete SELinux messages run: sealert -l 771d3493-0c69-4513-b4dc-93d13e7719fd
```

Podremos consultar mas detalle accediendo al comando **sealert**
```
[root@server ~]# sealert -l 771d3493-0c69-4513-b4dc-93d13e7719fd
SELinux is preventing /usr/sbin/httpd from getattr access on the file /var/www/html/index2.html.

*****  Plugin restorecon (99.5 confidence) suggests   ************************

If you want to fix the label. 
/var/www/html/index2.html default label should be httpd_sys_content_t.
Then you can run restorecon. The access attempt may have been stopped due to insufficient permissions to access a parent directory in which case try to change the following command accordingly.
Do
# /sbin/restorecon -v /var/www/html/index2.html

*****  Plugin catchall (1.49 confidence) suggests   **************************

If you believe that httpd should be allowed getattr access on the index2.html file by default.
Then you should report this as a bug.
You can generate a local policy module to allow this access.
Do
allow this access for now by executing:
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp


Additional Information:
Source Context                system_u:system_r:httpd_t:s0
Target Context                unconfined_u:object_r:admin_home_t:s0
Target Objects                /var/www/html/index2.html [ file ]
Source                        httpd
Source Path                   /usr/sbin/httpd
Port                          <Unknown>
Host                          server09.opennova.pe
Source RPM Packages           httpd-core-2.4.53-7.el9.x86_64
Target RPM Packages           
SELinux Policy RPM            selinux-policy-targeted-34.1.43-1.el9.noarch
Local Policy RPM              selinux-policy-targeted-34.1.43-1.el9.noarch
Selinux Enabled               True
Policy Type                   targeted
Enforcing Mode                Enforcing
Host Name                     server09.opennova.pe
Platform                      Linux server09.opennova.pe
                              5.14.0-162.6.1.el9_1.x86_64 #1 SMP PREEMPT_DYNAMIC
                              Fri Sep 30 07:36:03 EDT 2022 x86_64 x86_64
Alert Count                   2
First Seen                    2023-02-15 00:37:48 -05
Last Seen                     2023-02-15 00:37:48 -05
Local ID                      771d3493-0c69-4513-b4dc-93d13e7719fd

Raw Audit Messages
type=AVC msg=audit(1676439468.567:1147): avc:  denied  { getattr } for  pid=21270 comm="httpd" path="/var/www/html/index2.html" dev="dm-0" ino=16829889 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:admin_home_t:s0 tclass=file permissive=0


type=SYSCALL msg=audit(1676439468.567:1147): arch=x86_64 syscall=newfstatat success=no exit=EACCES a0=ffffff9c a1=7f814c043928 a2=7f8146ff48b0 a3=100 items=0 ppid=21266 pid=21270 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm=httpd exe=/usr/sbin/httpd subj=system_u:system_r:httpd_t:s0 key=(null)

Hash: httpd,httpd_t,admin_home_t,file,getattr
```

Tambien puede generar el informe de incidentes de seguridad con selinux con el comando **sealert -a**
```
[root@server ~]# sealert -a /var/log/audit/audit.log > /root/selinux_alerts.txt
```

```
[root@server ~]# cat /root/selinux_alerts.txt 

found 1 alerts in /var/log/audit/audit.log
--------------------------------------------------------------------------------

SELinux is preventing /usr/sbin/httpd from getattr access on the file /var/www/html/index2.html.

*****  Plugin restorecon (99.5 confidence) suggests   ************************

If you want to fix the label. 
/var/www/html/index2.html default label should be httpd_sys_content_t.
Then you can run restorecon. The access attempt may have been stopped due to insufficient permissions to access a parent directory in which case try to change the following command accordingly.
Do
# /sbin/restorecon -v /var/www/html/index2.html

*****  Plugin catchall (1.49 confidence) suggests   **************************

If you believe that httpd should be allowed getattr access on the index2.html file by default.
Then you should report this as a bug.
You can generate a local policy module to allow this access.
Do
allow this access for now by executing:
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp


Additional Information:
Source Context                system_u:system_r:httpd_t:s0
Target Context                unconfined_u:object_r:admin_home_t:s0
Target Objects                /var/www/html/index2.html [ file ]
Source                        httpd
Source Path                   /usr/sbin/httpd
Port                          <Unknown>
Host                          <Unknown>
Source RPM Packages           httpd-core-2.4.53-7.el9.x86_64
Target RPM Packages           
SELinux Policy RPM            selinux-policy-targeted-34.1.43-1.el9.noarch
Local Policy RPM              selinux-policy-targeted-34.1.43-1.el9.noarch
Selinux Enabled               True
Policy Type                   targeted
Enforcing Mode                Enforcing
Host Name                     server09.opennova.pe
Platform                      Linux server09.opennova.pe
                              5.14.0-162.6.1.el9_1.x86_64 #1 SMP PREEMPT_DYNAMIC
                              Fri Sep 30 07:36:03 EDT 2022 x86_64 x86_64
Alert Count                   16
First Seen                    2023-02-15 00:02:00 -05
Last Seen                     2023-02-15 00:37:48 -05
Local ID                      6fbc16b6-fea7-49b9-ab79-b87782ea973d

Raw Audit Messages
type=AVC msg=audit(1676439468.567:1147): avc:  denied  { getattr } for  pid=21270 comm="httpd" path="/var/www/html/index2.html" dev="dm-0" ino=16829889 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:admin_home_t:s0 tclass=file permissive=0


type=SYSCALL msg=audit(1676439468.567:1147): arch=x86_64 syscall=newfstatat success=no exit=EACCES a0=ffffff9c a1=7f814c043928 a2=7f8146ff48b0 a3=100 items=0 ppid=21266 pid=21270 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm=httpd exe=/usr/sbin/httpd subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=newfstatat AUID=unset UID=apache GID=apache EUID=apache SUID=apache FSUID=apache EGID=apache SGID=apache FSGID=apache

Hash: httpd,httpd_t,admin_home_t,file,getattr
```

En la mayoria de los casos la alerta de SELinux nos da sugerencias de como solucionar los problemas de seguridad reportados. 

# Laboratorio: Controlando servicios con SELinux.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar su sistema para que SElinux inicie en modo enforcing de manera persistente. Edite el archivo /etc/selinux/config y modifique la directiva SELINUX=enforcing, luego de esto grabar y reiniciar el sistema. Al iniciar validar que el modo de ejecucion de SELinux es Enforcing.
2. Instale el servicio httpd y configurelo para utilizar SELinux, esta configuracion tendra los siguientes pasos:
* Instalar el servicio httpd y los paquetes setroubleshoot policycoreutils policycoreutils-python-utils.
* Configurar el servicio de http en el firewall local de manera persistente.
* Crear el directorio /webapp, el cual debera tener los permisos 755.
* Crear el archivo /webapp/index.html con el contenido "SELinux Web Access".
* Modificar las directivas DocumentRoot y Directory del archivo /etc/httpd/conf/httpd.conf.
* Iniciar y habilitar el servicio httpd de manera persistente.
* Con el comando curl o via web intente acceder a http://192.168.100.1X/index.html donde X es el numero de su servidor que va del 1 al 5. La conexion debe fallar con el mensaje de Forbidden.
* Revise los contextos de seguridad de /webapp y /webapp/index.html
* Revise los logs en /var/log/messages para identificar la alerta y ejecutela para inspeccionar.
* Configure los contextos de seguridad para que /webapp  y /webapp/index.html tengan el contexto httpd_sys_content_t
* Con el comando curl o via web intente acceder a https://192.168.100.1X/index.html donde X es el numero de su servidor que va del 1 al 5. Debe funcionar. 
3. Identifique los contextos de seguridad tipo (_t) correspondientes al servicio httpd y guarde una copia de ellos en /root/SelinuxContextHttpd.txt.
4. Identifique los SELinux booleans que corresponden al servicio httpd y guarde una copia de ellos en /root/SelinuxBooleansHttpd.txt. Esta informacion debe contener el estado por defecto y el estado actual de los booleans.
5. Habilitar los booleans httpd_enable_homedirs y httpd_enable_ftp_server de manera persistente.

**Solucion:**

1. Configurar su sistema para que SElinux inicie en modo enforcing de manera persistente. Edite el archivo /etc/selinux/config y modifique la directiva SELINUX=enforcing, luego de esto grabar y reiniciar el sistema. Al iniciar validar que el modo de ejecucion de SELinux es Enforcing.

Inspeccionar el modo de SELinux en la sesion:
```
[root@server ~]# getenforce 
Permissive
```

Inspeccionar el archivo /etc/selinux/config para ver el modo de funcionamiento por defecto.
```
[root@server ~]# grep ^SELINUX= /etc/selinux/config 
SELINUX=permissive
```

Modifique el parametro del archivo de configuacion /etc/selinux/config a SELINUX=enforcing
```
[root@server ~]# vi /etc/selinux/config
...
SELINUX=enforcing
...
```

Verifique que ahora el archivo tiene el parametro SELINUX=encforcing
```
[root@server ~]# grep ^SELINUX= /etc/selinux/config 
SELINUX=enforcing
```

Para aplicar los cambios reinicie el sistema
```
[root@server ~]# reboot
```

Reconectar la sesion despues del reinicio y validar el modo de SELinux
```
[root@server ~]# getenforce 
Enforcing
```

2. Instale el servicio httpd y configurelo para utilizar SELinux, esta configuracion tendra los siguientes pasos:

Instalar el servicio httpd y los paquetes setroubleshoot policycoreutils policycoreutils-python-utils.
```
[root@server ~]# dnf install httpd setroubleshoot policycoreutils policycoreutils-python-utils -y
```

Configurar el servicio de http en el firewall local de manera persistente.
```
[root@server ~]# firewall-cmd --permanent --add-service=http
```
```
[root@server ~]# firewall-cmd --reload
success
```

Crear el directorio /webapp, el cual debera tener los permisos 755
```
[root@server ~]# mkdir -pv --mode 755 /webapp
mkdir: created directory '/webapp'
```

Crear el archivo /webapp/index.html con el contenido "SELinux Web Access"
```
[root@server ~]# echo "SELinux Web Access" > /webapp/index.html
```

Modificar las directivas DocumentRoot y Directory del archivo /etc/httpd/conf/httpd.conf. Lineas a modificar 124 y 136 como referencia.
```
[root@server ~]# vi /etc/httpd/conf/httpd.conf
...
124 DocumentRoot "/webapp"
...
136 <Directory "/webapp">
```

Iniciar y habilitar el servicio httpd de manera persistente.
```
[root@server ~]# systemctl enable --now httpd.service
```
```
[root@server ~]# systemctl status httpd.service
```

Con el comando curl o via web intente acceder a http://192.168.100.1X/index.html donde X es el numero de su servidor que va del 1 al 5. La conexion debe fallar con el mensaje de Forbidden.
```
[root@server ~]# curl -siw "\n" http://192.168.100.17/index.html
HTTP/1.1 403 Forbidden
Date: Thu, 16 Feb 2023 04:14:17 GMT
Server: Apache/2.4.53 (Red Hat Enterprise Linux)
Content-Length: 199
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>
</head><body>
<h1>Forbidden</h1>
<p>You don't have permission to access this resource.</p>
</body></html>
```

Revise los contextos de seguridad de /webapp y /webapp/index.html
```
[root@server ~]# ls -Zd /webapp/
unconfined_u:object_r:default_t:s0 /webapp/
```

```
[root@server ~]# ls -Z /webapp/index.html 
unconfined_u:object_r:default_t:s0 /webapp/index.html
```

Revise los logs en /var/log/messages para identificar la alerta y ejecutela para inspeccionar.
```
[root@server ~]# grep -i .*sealer /var/log/messages
...
Feb 15 23:14:21 server09 setroubleshoot[3457]: SELinux is preventing /usr/sbin/httpd from getattr access on the file /webapp/index.html. For complete SELinux messages run: sealert -l aa3843d3-3b4e-4490-9203-29e5eb1e319b
```
```
[root@server ~]# sealert -l aa3843d3-3b4e-4490-9203-29e5eb1e319b
```

**Nota: Aqui debera utilizar la alerta que le reporta su sistema.**


Configure los contextos de seguridad para que /webapp  y /webapp/index.html tengan el contexto httpd_sys_content_t
```
[root@server ~]# semanage fcontext -a -t httpd_sys_content_t '/webapp(/.*)?'
```
```
[root@server ~]# restorecon -RFvv /webapp/
Relabeled /webapp from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
Relabeled /webapp/index.html from unconfined_u:object_r:default_t:s0 to system_u:object_r:httpd_sys_content_t:s0
```

Con el comando curl o via web intente acceder a https://192.168.100.1X/index.html donde X es el numero de su servidor que va del 1 al 5. Debe funcionar. 
```
[root@server ~]# curl -siw "\n" http://192.168.100.17/index.html
HTTP/1.1 200 OK
Date: Thu, 16 Feb 2023 04:19:34 GMT
Server: Apache/2.4.53 (Red Hat Enterprise Linux)
Last-Modified: Thu, 16 Feb 2023 03:55:25 GMT
ETag: "13-5f4c92ab4fd3f"
Accept-Ranges: bytes
Content-Length: 19
Content-Type: text/html; charset=UTF-8

SELinux Web Access
```

3. Identifique los contextos de seguridad tipo (_t) correspondientes al servicio httpd y guarde una copia de ellos en /root/SelinuxContextHttpd.txt.

Con el comando semanage fcontext podremos listar y filtrar el servicio httpd
```
[root@server ~]# semanage fcontext -l | grep httpd > /root/SelinuxContextHttpd.txt
```

Validar que en el archivo solo existan contextos de httpd
```
[root@server ~]# cat /root/SelinuxContextHttpd.txt
/etc/WebCalendar(/.*)?                             all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/apache(2)?(/.*)?                              all files          system_u:object_r:httpd_config_t:s0 
/etc/apache-ssl(2)?(/.*)?                          all files          system_u:object_r:httpd_config_t:s0 
/etc/cherokee(/.*)?                                all files          system_u:object_r:httpd_config_t:s0 
/etc/drupal.*                                      all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/glpi(/.*)?                                    all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/horde(/.*)?                                   all files          system_u:object_r:httpd_sys_rw_content_t:s0 
/etc/htdig(/.*)?                                   all files          system_u:object_r:httpd_sys_content_t:s0 
/etc/httpd(/.*)?                                   all files          system_u:object_r:httpd_config_t:s0 
/etc/httpd/.*                                      symbolic link      system_u:object_r:etc_t:s0
...
```

4. Identifique los SELinux booleans que corresponden al servicio httpd y guarde una copia de ellos en /root/SelinuxBooleansHttpd.txt. Esta informacion debe contener el estado por defecto y el estado actual de los booleans.

Con el comando semanage bollean podremos listar y filtrar el servicio httpd
```
[root@server ~]# semanage boolean -l | grep httpd > /root/SelinuxBooleanHttp.txt
```

Validar que en el archivo solo existan boolens de httpd
```
[root@server ~]# cat /root/SelinuxBooleanHttp.txt | head
httpd_anon_write               (off  ,  off)  Allow httpd to anon write
httpd_builtin_scripting        (on   ,   on)  Allow httpd to builtin scripting
httpd_can_check_spam           (off  ,  off)  Allow httpd to can check spam
httpd_can_connect_ftp          (off  ,  off)  Allow httpd to can connect ftp
httpd_can_connect_ldap         (off  ,  off)  Allow httpd to can connect ldap
httpd_can_connect_mythtv       (off  ,  off)  Allow httpd to can connect mythtv
httpd_can_connect_zabbix       (off  ,  off)  Allow httpd to can connect zabbix
httpd_can_manage_courier_spool (off  ,  off)  Allow httpd to can manage courier spool
httpd_can_network_connect      (off  ,  off)  Allow httpd to can network connect
httpd_can_network_connect_cobbler (off  ,  off)  Allow httpd to can network connect cobbler
...
```

5. Habilitar los booleans httpd_enable_homedirs y httpd_enable_ftp_server de manera persistente.

Verificar el estado por defecto
```
[root@server ~]# getsebool -a | grep -E 'httpd_enable_homedirs|httpd_enable_ftp_server'
httpd_enable_ftp_server --> off
httpd_enable_homedirs --> off
```

Habilitar el SELinux boolean httpd_enable_homedirs
```
[root@server ~]# setsebool -P httpd_enable_homedirs on
```

Habilitar el SELinux boolean httpd_enable_ftp_server
```
[root@server ~]# setsebool -P httpd_enable_ftp_server on
```

Verificar el cambio de estado
```
[root@server ~]# getsebool -a | grep -E 'httpd_enable_homedirs|httpd_enable_ftp_server'
httpd_enable_ftp_server --> on
httpd_enable_homedirs --> on
```

<p><br><a href="rhel">Volver al Indice</a></p>
