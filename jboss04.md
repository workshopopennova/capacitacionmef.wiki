<h1>Subsistemas basicos</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de despliegue de aplicaciones sobre JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar el subsistema lpgging
<br>- Implementar el subsistema datasource
<br>- Implementar el subsistema datasource con opciones avanzadas
<br>- Implementar el subsistema mail
<br>- Implementar el subsistema web
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>


<strong><h3>## Subsistema Logging</h3></strong>

Antes de realizar cualquier operación, hacemos un respaldo temporal de nuestra instancia de jboss
```
[jboss-eap@server02 ~]$ tar -czvf standalone_bk01.tar.gz standalone/
```

De forma predeterminada, todas las entradas de registro de JBoss EAP se escriben en el server.log. La ubicación de este archivo depende de su modo operativo.

STANDALONE :EAP_HOME/standalone/log/server.log

DOMAIN :EAP_HOME/domain/servers/SERVER_NAME/log/server.log


Se pueden ver los logs del sistema usando el CLI con el comando /subsystem=logging/log-file=LOG_FILE_NAME:read-log-file

Por ejemplo, para el caso de nuestro servidor jbossX2
```
[jboss-eap@server02 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.10.142
[standalone@192.168.10.142:9990 /] /subsystem=logging/log-file=server.log:read-log-file
```

De igual manera, los logs pueden explorarse desde la GUI en la sección RUNTIME > SERVER > LOG FILES > server.log

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss28.png?raw=true"></p>

Se pueden aplicar filtros, como por ejemplo, si deseamos ver las primeras 4 lineas del server.log
/subsystem=logging/log-file=server.log:read-log-file(lines=5,tail=false)

El registro de recolección de basura registra toda la actividad de recolección de basura en archivos de registro de texto sin formato. Estos archivos de registro pueden ser útiles para fines de diagnóstico. El registro de recolección de elementos no utilizados está habilitado de forma predeterminada para un servidor independiente JBoss EAP en todas las configuraciones admitidas, excepto el kit de desarrollo IBM Java.

La ubicación del registro de recolección de elementos no utilizados es EAP_HOME/standalone/log/gc.log.DIGIT.current. Los registros de recolección de basura están limitados a 3 MB cada uno y se rotan hasta cinco archivos.


<br><strong>Log Handlers</strong>
<br>Los controladores de registro (Log Handlers) definen cómo se registran los mensajes de registro capturados. Los tipos de controladores de registro disponibles son consola, archivo, periódico, tamaño, tamaño periódico, syslog, personalizado y asíncrono.

<br><strong>Console</strong>
<br>Un controlador de registro de la consola escribe mensajes de registro en el flujo de salida estándar o error estándar del sistema operativo. Estos mensajes se muestran cuando JBoss EAP se ejecuta desde una línea de comandos. Los mensajes de un controlador de registro de la consola no se guardan a menos que el sistema operativo esté configurado para capturar la salida estándar o el flujo de error estándar.

<br><strong>File</strong>
<br>Un controlador de registro de archivos escribe mensajes de registro en un archivo especificado.

<br><strong>Periodic</strong>
<br>Un controlador de registro periódico escribe mensajes de registro en un archivo con nombre hasta que transcurre un período de tiempo específico. Una vez que ha transcurrido el período de tiempo, se cambia el nombre del archivo agregando la marca de tiempo especificada y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original.

<br><strong>Size</strong>
<br>Un controlador de registro de tamaño escribe mensajes de registro en un archivo con nombre hasta que el archivo alcanza un tamaño especificado. Cuando el archivo alcanza un tamaño específico, se le cambia el nombre con un sufijo numérico y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original. Cada controlador de registro de tamaño debe especificar el número máximo de archivos que se mantendrán de esta manera.

<br><strong>Periodic Size</strong>
<br>Un controlador de registro de tamaño periódico escribe mensajes de registro en un archivo con nombre hasta que el archivo alcanza el tamaño especificado o ha transcurrido el período de tiempo especificado. Luego, se cambia el nombre del archivo y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original.

Esta es una combinación de los controladores de registro periódicos y de tamaño y admite sus atributos combinados.

<br><strong>Syslog</strong>
<br>Se puede usar un controlador de syslog para enviar mensajes a un servidor de registro remoto. Esto permite que múltiples aplicaciones envíen sus mensajes de registro al mismo servidor, donde todos pueden analizarse juntos.

<br><strong>Custom</strong>
<br>Un controlador de registro personalizado le permite configurar nuevos tipos de controladores de registro que se han implementado. Un controlador personalizado debe implementarse como una clase de Java que se extiende java.util.logging.Handlery está contenida en un módulo. También puede usar un agregador Log4J como controlador de registro personalizado.

<br><strong>Async</strong>
<br>Un controlador de registro asíncrono es un controlador de registro contenedor que proporciona un comportamiento asíncrono para uno o más controladores de registro. Esto es útil para los controladores de registro que pueden tener una latencia alta u otros problemas de rendimiento, como escribir un archivo de registro en un sistema de archivos de red.


Podemos revisar los handlers disponibles en la sección CONFIGURATION > SUBSYSTEMS > LOGGING > CONFIGURATION > VIEW

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss29.png?raw=true"></p>

Luego ingresar a la sección de HANDLER

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss30.png?raw=true"></p>

Vemos los detalles del console-handler que es un handler activado por default en el sistema

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss31.png?raw=true"></p>

```
[standalone@192.168.10.142:9990 /] /subsystem=logging/console-handler=CONSOLE:read-resource
{
    "outcome" => "success",
    "result" => {
        "autoflush" => true,
        "enabled" => true,
        "encoding" => undefined,
        "filter" => undefined,
        "filter-spec" => undefined,
        "formatter" => "%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n",
        "level" => "INFO",
        "name" => "CONSOLE",
        "named-formatter" => "COLOR-PATTERN",
        "target" => "System.out"
    }
}
```

Vamos a crear un SIZE HANDLER ingresando a la seccion CONFIGURATION > SUBSYSTEMS > LOGGING > CONFIGURATION > VIEW --> HANDLER > SIZE HANDLER

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss32.png?raw=true"></p>

Agregamos un nuevo handler

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss33.png?raw=true"></p>

Ingresamos los siguientes datos

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss34.png?raw=true"></p>

Verificamos la creación del log en el sistema operativo
```
[jboss-eap@server02 ~]$ ll /opt/jboss-eap/standalone/log/
total 240
-rw-r--r--. 1 jboss-eap jboss-eap      0 Apr 10 14:41 audit.log
-rw-r--r--. 1 jboss-eap jboss-eap   3131 Apr 11 18:22 backupgc.log.current
-rw-r--r--. 1 jboss-eap jboss-eap   2103 Apr 21 21:25 gc.log.0.current
-rw-r--r--. 1 jboss-eap jboss-eap      0 Apr 21 22:12 production-server.log
-rw-r--r--. 1 jboss-eap jboss-eap  49033 Apr 21 21:02 server.log
-rw-r--r--. 1 jboss-eap jboss-eap 166445 Apr 10 23:08 server.log.2023-04-10
-rw-r--r--. 1 jboss-eap jboss-eap  18028 Apr 11 18:22 server.log.2023-04-11
```

Verificamos los detalles del handler con
```
[standalone@192.168.10.142:9990 /] /subsystem=logging/size-rotating-file-handler=FILE_BY_SIZE:read-resource
{
    "outcome" => "success",
    "result" => {
        "append" => true,
        "autoflush" => true,
        "enabled" => true,
        "encoding" => undefined,
        "file" => {
            "relative-to" => "jboss.server.log.dir",
            "path" => "production-server.log"
        },
        "filter" => undefined,
        "filter-spec" => undefined,
        "formatter" => "%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n",
        "level" => "INFO",
        "max-backup-index" => 1,
        "name" => "FILE_BY_SIZE",
        "named-formatter" => undefined,
        "rotate-on-boot" => false,
        "rotate-size" => "2m",
        "suffix" => undefined
    }
}
```

Desde el CLI creamos un ASYNC HANDLER como sub-handler del FILE_BY_SIZE
```
/subsystem=logging/async-handler=ASYNC:add(level=INFO,queue-length=1024,overflow-action=BLOCK,subhandlers=[FILE_BY_SIZE])
/subsystem=logging/root-logger=ROOT:add-handler(name=ASYNC)
```

Ahora abrimos un terminal para ver el log nuevo en tiempo real
```
[jboss-eap@server02 ~]$ tail -f /opt/jboss-eap/standalone/log/production-server.log
```

Al mismo tiempo, desde el CLI hacemos un reload a la instancia y vemos como el nuevo log obtiene eventos
```
[jboss-eap@server02 ~]$ tail -f /opt/jboss-eap/standalone/log/production-server.log
[standalone@192.168.10.142:9990 /] reload
```

Cambiamos el nivel de logging del handler, el detalle de los niveles se pueden ver en https://access.redhat.com/documentation/es-es/red_hat_jboss_enterprise_application_platform/7.0/html/configuration_guide/logging_with_jboss_eap

Verificamos la disponibilidad y configuración del root-logger
```
[standalone@192.168.10.142:9990 /] /subsystem=logging/root-logger=ROOT:read-resource
{
    "outcome" => "success",
    "result" => {
        "filter" => undefined,
        "filter-spec" => undefined,
        "handlers" => [
            "CONSOLE",
            "FILE",
            "ASYNC"
        ],
        "level" => "INFO"
    }
}
```


Observamos que se encuentra en level=INFO, abrimos en paralelo un terminal para ver el production-server.log en vivo y descargamos un WAR de prueba
```
[jboss-eap@server02 ~]$ cd /tmp
[jboss-eap@server02 tmp]$ wget ftp://192.168.100.203/jboss/testDS.war
[jboss-eap@server02 ~]$ cd
[jboss-eap@server02 ~]$ tail -f /opt/jboss-eap/standalone/log/production-server.log
```

Antes de cambiar el nivel, con el CLI hacemos un despliegue de prueba solo para ver el log del terminal anterior
```
[standalone@192.168.10.142:9990 /] deploy /tmp/testDS.war
[standalone@192.168.10.142:9990 /] undeploy testDS.war
```

Ahora cambiamos el level=ALL a level=DEBUG y volvamos a ejecutar acciones en el CLI
```
/subsystem=logging/size-rotating-file-handler=FILE_BY_SIZE:write-attribute(name=level,value=DEBUG)
/subsystem=logging/async-handler=ASYNC:write-attribute(name=level,value=DEBUG)
```

Como el nivel de INFO del root logger tiene prioridad sobre el hanlder FILE y ASYNC; tambien cambiamos su nivel
```
/subsystem=logging/root-logger=ROOT:write-attribute(name=level,value=DEBUG)
```

Volvemos a hacer un deploy y undeploy para verificar el log
```
[standalone@192.168.10.142:9990 /] deploy /tmp/testDS.war
[standalone@192.168.10.142:9990 /] undeploy testDS.war
```

Compare los resultados de los logs


A fin de crear aplicaciones eficientes, cuyos eventos especificos sean monitoreados por reglas, categorias, filtros, etc, se utilizan logging-profiles, los cuales seran invocados por los programadores para su uso, por el lado del administrador creamos un nuevo profile

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss35.png?raw=true"></p>

Nombramos al profile como test-profile

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss36.png?raw=true"></p>

Creamos un nuevo file handler
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss37.png?raw=true"></p>

Ingresamos los datos del file handler
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss38.png?raw=true"></p>

Agregamos un nuevo category
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss39.png?raw=true"></p>

Configuramos el category indicando que apunte al handler anterior test-profile
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss40.png?raw=true"></p>

Agregamos un nuevo root-logger
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss41.png?raw=true"></p>

Configuramos el root-logger apuntando tambien al hanlder test-profile
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss42.png?raw=true"></p>

Como parte de la documentacion de redhat, se sugiere que a nivel de programacion la aplicacion registre el logging profile en el archivo MANIFEST.MF
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss43.png?raw=true"></p>

Tambien se debe incluir el codigo en los elementos java que haga la llamada al logging
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss44.png?raw=true"></p>

El instrucotor exporto el ejemplo anterior en un test.war disponible en ftp://192.168.100.203/jboss/test.war el cual debera desplegar

Desde el JBOSS-CLI relea la instancia para que actualice los cambios
```
[standalone@192.168.10.142:9990 /] reload
```

Luego de desplegar el app test.war desde un terminal vea el log en tiempo real
```
[jboss-eap@server02 log]$ tail -f test-profile.log
```

Actualice la pagina test en su navegador y revise su log
```
[jboss-eap@server02 log]$ tail -f test-profile.log
14:36:52,551 DEBUG [org.apache.jsp.index_jsp] (default task-1) Log generado para la aplicacion test
14:36:53,188 DEBUG [org.apache.jsp.index_jsp] (default task-1) Log generado para la aplicacion test
14:36:53,690 DEBUG [org.apache.jsp.index_jsp] (default task-1) Log generado para la aplicacion test
```

<strong><h3>## Subsistema Datasource</h3></strong>

El susbsistema datasource nos permite gestionar las conexiones a la base de datos via el servidor JBoss EAP, por lo tanto, podremos gestionar parámetros de conexión a la base de datos y monitorizar comportamientos que permitan obtener información sobre como afinar las aplicaciones.

Como primer paso para la implementación del datasource, implementamos un servidor postgresql en el server jbossX1
Primero habilitamos un repositorio para obtener la base de datos postgres en version 9.12
```
[root@jboss81 ~]# vi /etc/yum.repos.d/pgsql.repo
[pgsql]
name=pgsql
enabled=1
baseurl=ftp://192.168.100.203/pgsql
gpgcheck=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Instalamos y configuramos el servidor
```
[root@jboss81 ~]# yum install postgresql12 postgresql12-server postgresql12-contrib postgresql12-libs -y
[root@jboss81 ~]# /usr/pgsql-12/bin/postgresql-12-setup initdb
[root@jboss81 ~]# systemctl enable postgresql-12.service
[root@jboss81 ~]# systemctl start postgresql-12.service
```

Con el servidor instalado, creamos un usuario y base de datos nueva, se recomienda usar su usuario personal
```
[root@jboss81 ~]# su - postgres
-bash-4.2$ psql
psql (12.14)
Type "help" for help.

postgres=# create user andy with password 'redhat';
CREATE ROLE
postgres=# create database dvdrental owner=andy;
CREATE DATABASE
postgres=# alter user andy with superuser;
ALTER ROLE
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 andy      | Superuser                                                  | {}
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}

postgres=# \q
-bash-4.2$ exit
logout
```

Obtenemos la data de dvdrental desde el ftp del salon
```
[root@jboss81 ~]# cd /tmp
[root@jboss81 tmp]# wget ftp://192.168.100.203/jboss/dvdrental.tar
100%[===========================================>] 2,835,456   --.-K/s   in 
[root@jboss81 tmp]# cd
```

Ahora restauramos la información en la base de datos creada
```
[root@jboss81 ~]# su - postgres
-bash-4.2$ pg_restore -U postgres -d dvdrental < /tmp/dvdrental.tar
-bash-4.2$ exit
logout
```

Finalmente le damos acceso remoto al usuario personal en la base de datos dvdrental a la red del salón
```
[root@jboss81 ~]# vi /var/lib/pgsql/12/data/postgresql.conf
listen_addresses = '*' 
[root@jboss81 ~]# vi /var/lib/pgsql/12/data/pg_hba.conf
host dvdrental andy 192.168.100.0/24 md5
[root@jboss81 ~]# systemctl restart postgresql-12.service
[root@jboss81 ~]# firewall-cmd --permanent --add-port=5432/tcp
success
[root@jboss81 ~]# firewall-cmd --reload
success
```

Para validar el acceso a la base de datos de forma remota, usamos el equipo jbossX2 para iniciar una sesión remota a jbossx1
```
[root@jboss82 ~]# yum install -y postgresql 
[root@jboss82 ~]# psql -h 192.168.100.181 -U andy -d dvdrental
Password for user andy:
psql (9.2.24, server 12.14)

dvdrental=# select * from actor;
 actor_id | first_name  |  last_name   |      last_update
----------+-------------+--------------+------------------------
        1 | Penelope    | Guiness      | 2013-05-26 14:47:57.62
        2 | Nick        | Wahlberg     | 2013-05-26 14:47:57.62
        3 | Ed          | Chase        | 2013-05-26 14:47:57.62
        4 | Jennifer    | Davis        | 2013-05-26 14:47:57.62
        5 | Johnny      | Lollobrigida | 2013-05-26 14:47:57.62

dvdrental=# \q
```

Con la base de datos implementada y lista para las pruebas, procedemos a cargar el driver de postgresql para jboss en nuestra instancia en el server jbossX2
```
[root@jboss82 ~]# cd /tmp
[root@jboss82 tmp]# wget ftp://192.168.100.203/jboss/postgresql-42.5.4.jar
100%[===========================================>] 1,049,651   --.-K/s   in [root@jboss82 tmp]# cd
[root@jboss82 ~]# su - jboss-eap
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] module add --name=org.postgresql --resources=/tmp/postgresql-42.5.4.jar --dependencies=javax.api,javax.transaction.api
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] /subsystem=datasources/jdbc-driver=postgresql:add(driver-name=postgresql,driver-module-name=org.postgresql,driver-xa-datasource-class-name=org.postgresql.xa.PGXADataSource)
{"outcome" => "success"}
```

Podemos verificar la disponibilidad del driver en la sección CONFIGURATION > SUBSYSTEMS > DATASOURCES & DRIVERS > JDBC DRIVERS en algunos casos es necesario hacer un RELOAD a la instancia en la seccion RUNTIME

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss13.png?raw=true"></p>

Con el driver de postgres habilitado, creamos un nuevo datasource en la sección CONFIGURATION > SUBSYSTEMS > DATASOURCES & DRIVERS > DATASOURCES  > ADD DATASOURCE
 
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss14.png?raw=true"></p>

Seleccionamos postgresql

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss15.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss16.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss17.png?raw=true"></p>

Cambiamos los datos por nuestra base de datos personal en jbossX1
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss18.png?raw=true"></p>

Hacemos una prueba a la conexión
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss19.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss20.png?raw=true"></p>

Finalizamos la creación del datasource, de ser necesario haga reload a su instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss21.png?raw=true"></p>

Con la implementación del datasource de postgresql, nos apoyamos en la documentación de Red Hat para incluir la llamada al datasource como parte del código de programación de aplicaciones, se muestra un ejemplo del proyecto testDS que usa esta programación
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss22.png?raw=true"></p>

Desde la ruta ftp://192.168.100.203/jboss/testDS.war descargamos el aplicativo y lo desplegamos en el jbossX2
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss23.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss24.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss25.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss26.png?raw=true"></p>

Validamos el app testDS ingresando al url http://192.168.100.1X2:8080/testDS y validamos la consulta de base de datos vía datasource
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss27.png?raw=true"></p>

<strong><h3>## Subsistema Datasource avanzado</h3></strong>

Ademas de la conexion a la base de datos, el subsistema datasource permite gestionar esta conexion ofreciendo validaciones, restricciones, monitoreo, entre otros funciones, para demostrar esta configuracion avanzada implementamos una base de datos en el servidor jbossX1

Instalamos el mariadb-server
```
[root@jboss81 ~]# yum install -y mariadb-server
[root@jboss81 ~]# systemctl start mariadb
[root@jboss81 ~]# systemctl enable mariadb
```

Como parte de las buenas practicas de instalacion, ejecutamos el script recomendado por mariadb
```
[root@jboss81 ~]# mysql_secure_installation

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none):
OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

Set root password? [Y/n] Y
New password: redhat
Re-enter new password: redhat
Password updated successfully!
Reloading privilege tables..
 ... Success!


By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] Y
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] Y
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] Y
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] Y
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
```

Finalmente reiniciamos el mariadb y abrimos el puerto del firewall
```
[root@jboss81 ~]# systemctl restart mariadb
[root@jboss81 ~]# firewall-cmd --permanent --add-port=3306/tcp
[root@jboss81 ~]# firewall-cmd --reload
```

Con la base de datos implementada, podemos crear una base de datos, un usuario perosnal y una conexion remota segura especificando la IP de origen, en este ejemplo le estamos dando permiso al usuario remoto andy desde la IP 192.168.100.182 que coincide con el jbossX2, debera customizar estos parametros a su estacion propia
```
[root@jboss81 ~]# mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 2
Server version: 5.5.68-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE USER 'andy'@'192.168.100.182' IDENTIFIED BY 'redhat';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'andy'@'192.168.100.182' WITH GRANT OPTION;
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> FLUSH PRIVILEGES;
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> CREATE DATABASE alumnos;

MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| alumnos            |
| mysql              |
| performance_schema |
+--------------------+
4 rows in set (0.00 sec)

MariaDB [(none)]> USE alumnos;
Database changed
MariaDB [alumnos]> CREATE TABLE mef (id INT NOT NULL, nombre CHAR(64));
Query OK, 0 rows affected (0.00 sec)

MariaDB [alumnos]> INSERT INTO mef (id, nombre) VALUES (1, 'Andy'),(2, 'Jaime'),(3, 'Alvaro');
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

MariaDB [alumnos]> select * from mef;
+----+--------+
| id | nombre |
+----+--------+
|  1 | Andy   |
|  2 | Jaime  |
|  3 | Alvaro |
+----+--------+
3 rows in set (0.00 sec)

MariaDB [alumnos]> exit
```

Con los recursos creados, debemos validar la conexion desde el servidor jbossX2 hacia el jbossX1, para ello instalamos el cliente mariadb y realizamos querys de prueba
```
[root@jboss82 ~]# yum install -y mariadb
[root@jboss82 ~]# mysql -u andy -h 192.168.100.181 -D alumnos -p
Enter password:
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 3
Server version: 5.5.68-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [alumnos]> select * from mef;
+----+--------+
| id | nombre |
+----+--------+
|  1 | Andy   |
|  2 | Jaime  |
|  3 | Alvaro |
+----+--------+
3 rows in set (0.00 sec)

MariaDB [alumnos]> exit
```

Despues de la validacion, podemos regresar al jbossX2 y con el usuario jboss-eap procedemos a cargar el modulo y driver de mysql, podra descargarlo del ftp del salon
```
[jboss-eap@jboss82 ~]$ cd /tmp
[jboss-eap@jboss82 tmp]$ wget ftp://192.168.100.203/jboss/mysql-connector-j-8.0.32.jar
[jboss-eap@jboss82 tmp]$ cd
```

Agregamos el modulo y el driver
```
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] module add --name=com.mysql --resources=/tmp/mysql-connector-j-8.0.32.jar
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] /subsystem=datasources/jdbc-driver=mysql:add(driver-name=mysql,driver-module-name=com.mysql,driver-class-name=com.mysql.jdbc.Driver)
{"outcome" => "success"}
```

Verificamos la disponibilidad del driver, de ser necesario hacemos reload a la instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss45.png?raw=true"></p>

Agregamos el nuevo datasoruce
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss46.png?raw=true"></p>

Seleccionamos el MySQL
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss47.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss48.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss49.png?raw=true"></p>

Ingresamos los datos de la base de datos remota
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss50.png?raw=true"></p>

Verificamos la conexion
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss51.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss52.png?raw=true"></p>

Finalizamos la creacion del datasource
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss53.png?raw=true"></p>

En este punto, el datasource permite la conexion remota a la base de datos y su funcionamiento puede sar validado con el siguiente codigo que hace un query a la tabla mef

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss54.png?raw=true"></p>

Para testear la conexion a la bae de datos a traves del datasource, despliegue la app mysqlDS disponible en ftp://192.168.100.203/jboss/mysqlDS.war

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss55.png?raw=true"></p>

Con el datasource de mysql y una aplicacion consumiendo ese datasource, podemos realizar la configuracion avanzada del susbsistema

Se puede definir cualquier número de entradas ```<datasource>``` dentro del subsistema ```<datasources>```. Cada origen de datos requiere un nombre JNDI exclusivo, asignado mediante el atributo jndi-name. Los componentes que necesitan obtener una conexión de base de datos desde un grupo utilizan el valor jndi-name para busque el grupo en el servicio de nombres JNDI. Un nombre JNDI válido para una fuente de datos debe comenzar con ```"java:"``` o ```"java:/jboss"```, por ejemplo, ```java:/jboss/datasources/bookstore```.

Dentro de la sección ```<pool>``` hay varios ajustes de configuración para el grupo de conexiones. Alguno de la configuración del grupo incluyen ```<min-pool-size>```, ```<max-pool-size>``` y ```<prefill>```, que intenta llenar el grupo de conexiones cuando se crea inicialmente el grupo.

La sección ```<validation>``` permite varias configuraciones para verificar la validez de una base de datos conexión en el pool. Por ejemplo podemos definir un query de validacion y cada cuanto tiempo ejecutar esta validacion en milisegundos.

La sección ```<statement>``` es para configurar el comportamiento de las declaraciones preparadas. Use las opciones de ```<prepared-statement-cache-size>``` para especificar el número de statements para almacenar en caché por conexión, y ```<share-prepared-statements>``` para especificar si las declaraciones preparadas no cerradas se pueden reutilizar.

Los datos de customizacion deberan ser aplicados despues de colaborar con el DBA de la institucion, ya que estos valores estan mas orientados a la especialidad de base de datos, por ejemplo, podemos aplicar el siguient perfil de afinamiento del datasource MySQLDS

```
Respecto al pool:
Tamaño incial: 50
Tamaño minimo: 50
Tamaño maximo: 250

Respecto a la validacion:
Query de validacion: select 1
Validacion por coincidencia: true
Validacion en segundo plano: true
Frecuencia de validacion en segundo plano: 15000

Respecto a statements
Share Prepared Statements: true
Prepared Statements Cache Size: 30
```

Aplicamos el perfil en la instancia de jboss en el datasource MySqlDS, de ser necesario se hara reload a la instancia


<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss56.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss57.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss58.png?raw=true"></p>

<strong><h3>## Subsistema Mail</h3></strong>

El subsistema Mail le permite configurar sesiones de correo en JBoss EAP y luego inyectar esas sesiones en aplicaciones que usan JNDI. También admite la configuración mediante Java EE 7 @MailSessionDefinitiony @MailSessionDefinitions.

En su sistema jbossX2 ya existe un Mail Session llamado default
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss59.png?raw=true"></p>

Usando el jboss-cli, creamos un nuevo Mail Session
```
/subsystem=mail/mail-session=MiCorreo:add(jndi-name=java:jboss/mail/MiCorreo,debug=true)
```

Ahora debemos configurar un custom SMTP, POP3, and IMAP socket binding groups
```
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=my-smtp-binding:add(host=localhost,port=25)
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=my-pop3-binding:add(host=localhost,port=110)
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=my-imap-binding:add(host=localhost,port=143)
```

Ahora asignamos el custom socket binding groups al mail session localhost
```
/subsystem=mail/mail-session=MiCorreo/server=smtp:add(outbound-socket-binding-ref=my-smtp-binding,username=nobody,password=pass,tls=true)
/subsystem=mail/mail-session=MiCorreo/server=pop3:add(outbound-socket-binding-ref=my-pop3-binding)
/subsystem=mail/mail-session=MiCorreo/server=imap:add(outbound-socket-binding-ref=my-imap-binding,username=nobody,password=pass)
```
Hacemos reload a la instancia
```
reload
```

Varificamos la creacion del Mail Session
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss60.png?raw=true"></p>

Desde un terminal root en el servidor jbssX2, implementamos un mail server con un usuario test
```
[root@server02 ~]# yum install -y postfix
[root@server02 ~]# systemctl enable postfix
[root@server02 ~]# systemctl start postfix
[root@server02 ~]# useradd test
[root@jboss82 ~]# echo redhat | passwd test --stdin
Changing password for user test.
passwd: all authentication tokens updated successfully.
```

Con el usuario creado y el Mail Session listo, podemos desplegar al app de prueba disponible en ftp://192.168.100.203/jboss/jboss-as-mail.war

El app fue construido con el siguiente codigo de java donde se referencia el JNDI del Mail Session
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss62.png?raw=true"></p>

Monitoreamos el archivo de correo de test desde el server jbossX2
```
[root@server02 ~]# tail -f /var/spool/mail/test
```

Abrimos el app de prueba jboss-as-mail y enviamos un correo a test@jbossX2.opennova.pe
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss61.png?raw=true"></p>

Verificamos el archivo de correo
```
[root@jboss82 ~]# tail -f /var/spool/mail/test
From test@jboss82.opennova.pe  Tue Apr 25 20:57:58 2023
Return-Path: <test@jboss82.opennova.pe>
X-Original-To: test@jboss82.opennova.pe
Delivered-To: test@jboss82.opennova.pe
Received: from jboss82.opennova.pe (localhost [127.0.0.1])
        by jboss82.opennova.pe (Postfix) with ESMTP id C3D2B100505F
        for <test@jboss82.opennova.pe>; Tue, 25 Apr 2023 20:57:58 -0500 (-05)
Date: Tue, 25 Apr 2023 20:57:58 -0500 (PET)
From: test@jboss82.opennova.pe
To: test@jboss82.opennova.pe
Message-ID: <1544170124.0.1682474278727@jboss82.opennova.pe>
Subject: correo de prueba
MIME-Version: 1.0
Content-Type: text/plain; charset=us-ascii
Content-Transfer-Encoding: 7bit

Contenido del correo de prueba
```

<strong><h3>## Subsistema Web</h3></strong>

El undertow subsistema web le permite configurar el servidor web y los ajustes del contenedor de servlet. Implementa la [especificación Java Servlet, así como websockets y admite la actualización HTTP y el uso de controladores sin bloqueo de alto rendimiento en implementaciones de servlet. El subsistema web también tiene la capacidad de actuar como un proxy inverso de alto rendimiento compatible con mod_cluster.

Podemos examinar el subsistema web y vemos que tenemos un server-default
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss63.png?raw=true"></p>

Ingresamos al server-default y en el host, vemos las propiedades, el app default es ROOT.war
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss64.png?raw=true"></p>

El app ROOT corresponde a http://192.168.100.1X2;8080
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss65.png?raw=true"></p>

Desplegamos desde el servidor ftp del salon el app ftp://192.168.100.203/jboss/hola.war
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss66.png?raw=true"></p>

Regresamos a las propiedades del server-default y cambiamos el ROOT.war por hola.war, de ser necesario se hace reload a la instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss67.png?raw=true"></p>

Volvemos a explorar la ruta http://192.168.100.1X2;8080
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss68.png?raw=true"></p>

Como parte de la configuracion avanzada del subsistema web podemos configurar 3 listeners, http, https y ajp donde podemos configurar los siguientes parametros comunes

| Attribute | Description | 
| --- | --- |
| socket-binding | The socket binding to use. This determines the address and port the listener listens on. |
| worker | A reference to an XNIO worker, as defined in the IO subsystem. The worker that is in use controls the IO and blocking thread pool. |
| buffer-pool | A reference to a buffer pool as defined in the IO subsystem. These buffers are used internally to read and write requests. In general these should be at least 8k, unless you are in a memory constrained environment. |
| enabled | If the connector is enabled. |
| max-post-size | The maximum size of incoming post requests that is allowed. |
| buffer-pipelined-data | If responses to HTTP pipelined requests should be buffered, and send out in a single write. This can improve performance if HTTP pipe lining is in use and responses are small. |
| max-header-size | The maximum size of a HTTP header block that is allowed. Responses with to much data in their header block will have the request terminated and a bad request response send. |
| max-parameters | The maximum number of query or path parameters that are allowed. This limit exists to prevent hash collision based DOS attacks. |
| max-headers | The maximum number of headers that are allowed. This limit exists to prevent hash collision based DOS attacks. |
| max-cookies | The maximum number of cookies that are allowed. This limit exists to prevent hash collision based DOS attacks. |
| allow-encoded-slash | Set this to true if you want the server to decode percent encoded slash characters. This is probably a bad idea, as it can have security implications, due to different servers interpreting the slash differently. Only enable this if you have a legacy application that requires it. |
| decode-url | If the URL should be decoded. If this is not set to true then percent encoded characters in the URL will be left as is. |
| url-charset | The charset to decode the URL to. |
| always-set-keep-alive | If the 'Connection: keep-alive' header should be added to all responses, even if not required by spec. |

Por default el sistema y cuenta con una listener http y https
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss69.png?raw=true"></p>

Agregamos uno nuevo del tipo ajp
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss70.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss71.png?raw=true"></p>

Podemos examinar los parametros default de los listeners con el CLI, en el caso del http
```
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/http-listener=default:read-resource
{
    "outcome" => "success",
    "result" => {
        "allow-encoded-slash" => false,
        "allow-equals-in-cookie-value" => false,
        "allow-unescaped-characters-in-url" => false,
        "always-set-keep-alive" => true,
        "buffer-pipelined-data" => false,
        "buffer-pool" => "default",
        "certificate-forwarding" => false,
        "decode-url" => true,
        "disallowed-methods" => ["TRACE"],
        "enable-http2" => true,
        "enabled" => true,
        "http2-enable-push" => true,
        "http2-header-table-size" => 4096,
        "http2-initial-window-size" => 65535,
        "http2-max-concurrent-streams" => undefined,
        "http2-max-frame-size" => 16384,
        "http2-max-header-list-size" => undefined,
        "max-buffered-request-size" => 16384,
        "max-connections" => undefined,
        "max-cookies" => 200,
        "max-header-size" => 1048576,
        "max-headers" => 200,
        "max-parameters" => 1000,
        "max-post-size" => 10485760L,
        "no-request-timeout" => 60000,
        "proxy-address-forwarding" => false,
        "proxy-protocol" => false,
        "read-timeout" => undefined,
        "receive-buffer" => undefined,
        "record-request-start-time" => false,
        "redirect-socket" => "https",
        "request-parse-timeout" => undefined,
        "require-host-http11" => false,
        "resolve-peer-address" => false,
        "rfc6265-cookie-validation" => false,
        "secure" => false,
        "send-buffer" => undefined,
        "socket-binding" => "http",
        "tcp-backlog" => 10000,
        "tcp-keep-alive" => undefined,
        "url-charset" => "UTF-8",
        "worker" => "default",
        "write-timeout" => undefined
    }
}
```

En el caso del https
```
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/https-listener=https:read-resource
{
    "outcome" => "success",
    "result" => {
        "allow-encoded-slash" => false,
        "allow-equals-in-cookie-value" => false,
        "allow-unescaped-characters-in-url" => false,
        "always-set-keep-alive" => true,
        "buffer-pipelined-data" => false,
        "buffer-pool" => "default",
        "certificate-forwarding" => false,
        "decode-url" => true,
        "disallowed-methods" => ["TRACE"],
        "enable-http2" => true,
        "enable-spdy" => false,
        "enabled" => true,
        "enabled-cipher-suites" => undefined,
        "enabled-protocols" => undefined,
        "http2-enable-push" => true,
        "http2-header-table-size" => 4096,
        "http2-initial-window-size" => 65535,
        "http2-max-concurrent-streams" => undefined,
        "http2-max-frame-size" => 16384,
        "http2-max-header-list-size" => undefined,
        "max-buffered-request-size" => 16384,
        "max-connections" => undefined,
        "max-cookies" => 200,
        "max-header-size" => 1048576,
        "max-headers" => 200,
        "max-parameters" => 1000,
        "max-post-size" => 10485760L,
        "no-request-timeout" => 60000,
        "proxy-address-forwarding" => false,
        "proxy-protocol" => false,
        "read-timeout" => undefined,
        "receive-buffer" => undefined,
        "record-request-start-time" => false,
        "request-parse-timeout" => undefined,
        "require-host-http11" => false,
        "resolve-peer-address" => false,
        "rfc6265-cookie-validation" => false,
        "secure" => false,
        "security-realm" => "ApplicationRealm",
        "send-buffer" => undefined,
        "socket-binding" => "https",
        "ssl-context" => undefined,
        "ssl-session-cache-size" => undefined,
        "ssl-session-timeout" => undefined,
        "tcp-backlog" => 10000,
        "tcp-keep-alive" => undefined,
        "url-charset" => "UTF-8",
        "verify-client" => "NOT_REQUESTED",
        "worker" => "default",
        "write-timeout" => undefined
    }
}
```

Para el ajp que fue creado recientemente
```
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/ajp-listener=ajp:read-resource
{
    "outcome" => "success",
    "result" => {
        "allow-encoded-slash" => false,
        "allow-equals-in-cookie-value" => false,
        "allow-unescaped-characters-in-url" => false,
        "always-set-keep-alive" => true,
        "buffer-pipelined-data" => false,
        "buffer-pool" => "default",
        "decode-url" => true,
        "disallowed-methods" => ["TRACE"],
        "enabled" => true,
        "max-ajp-packet-size" => 8192,
        "max-buffered-request-size" => 16384,
        "max-connections" => undefined,
        "max-cookies" => 200,
        "max-header-size" => 1048576,
        "max-headers" => 200,
        "max-parameters" => 1000,
        "max-post-size" => 10485760L,
        "no-request-timeout" => 60000,
        "read-timeout" => undefined,
        "receive-buffer" => undefined,
        "record-request-start-time" => false,
        "redirect-socket" => undefined,
        "request-parse-timeout" => undefined,
        "resolve-peer-address" => false,
        "rfc6265-cookie-validation" => false,
        "scheme" => undefined,
        "secure" => false,
        "send-buffer" => undefined,
        "socket-binding" => "ajp",
        "tcp-backlog" => 10000,
        "tcp-keep-alive" => undefined,
        "url-charset" => "UTF-8",
        "worker" => "default",
        "write-timeout" => undefined
    }
}
```


Si quisieramos customizar el parametro de maximas conexiones de los listeners http y https usamos el CLI
```
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/http-listener=default:write-attribute(name=max-connections,value=600)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/https-listener=https:write-attribute(name=max-connections,value=600)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.100.182:9990 /] reload
```

Pero podemos hacer el mismo procedimiento por la GUI, dependiendo de la version de JBoss no todas las opciones de la CLI estan en la GUI
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss72.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss73.png?raw=true"></p>

Grabamos el cambio y de ser necesario hacemos reload a la instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss74.png?raw=true"></p>

Puedes volver a usar los comandos de jboss-cli para validar su nueva configuracion de listeners
```
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/http-listener=default:read-resource
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/https-listener=https:read-resource
[standalone@192.168.100.182:9990 /] /subsystem=undertow/server=default-server/ajp-listener=ajp:read-resource
```
























<h3><strong>Laboratorio</strong></h3>
<br>Con lo aprendido en clase, en su sistema jbossX2 donde X es su numero de alumno:
<br>- Respalde su plataforma
<br>- Habilite el subsistema logging para contar con un nuevo log que monitoree su sistema en modo DEBUG
<br>- Cree un logging profile llamado test-profile y valide su funcionamiento con el app indicada en el capitulo
<br>- Implemente el datasource necesario para la base de datos postgresql llamada dvdrental con el app de prueba testDS.war
<br>- Implemente el datasource necesario para la base de datos mysql llamada alumnos con el app de prueba mysqlDS.war ademas deberia customizar los parametros

```
   Respecto al pool:
   -   Tamaño incial: 50
   -   Tamaño minimo: 50
   -   Tamaño maximo: 250
   Respecto a la validacion:
   -   Query de validacion: select 1
   -   Validacion por coincidencia: true
   -   Validacion en segundo plano: true
   -   Frecuencia de validacion en segundo plano: 15000
   Respecto a statements
   -   Share Prepared Statements: true
   -   Prepared Statements Cache Size: 30
```
<br>- Active el subsistema mail para que envie correos a su servidor jbossX2 acorde a las indicaciones del capitulo, valide con el app indicada
<br>- Modifique el app de inicio default del subsistema web/undertown a la app hola.war disponible en el ftp del salon
<br>- Tenga los listeners de http, https y ajp disponible en su server-default ademas que en los 3 casos se permita hasta 500 conexiones,
<br>


<p><br><a href="jboss">volver</a></p>