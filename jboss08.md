<h1>Implementación del cluster de JBoss</h1>

<p>
<strong>Meta:</strong>
<br>Desplegar JBoss en modo domain
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar el cluster de jbossvia GUI
<br>- Configurar el balanceador de aplicaciones con mod_cluster
<br>- Configurar el balanceador de aplicaciones con mod_jk
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- 4 sistemas operativos RHEL</strong>
</p>

<strong><h3>## Implementar el cluster de JBoss EAP<h3></strong>

JBoss EAP viene con cuatro perfiles predefinidos que deberían satisfacer la mayoría de los casos de uso:

<br>default
<br>Incluye subsistemas de uso común, como logging, security, datasources, infinispan, webservices, ee, ejb3, transactions, etc.
<br>
<br>ha
<br>Incluye los subsistemas proporcionados en el perfil predeterminado con la adición de los subsistemas jgroupsy modclusterpara alta disponibilidad
<br>
<br>full
<br>Incluye los subsistemas proporcionados en el perfil predeterminado con la adición de los subsistemas messaging-activemqyiiop-openjdk
<br>
<br>full-ha
<br>Incluye los subsistemas proporcionados en el perfil full con la adición de los subsistemas jgroupsy modclusterpara alta disponibilidad


Con el usuario root onfigure el usuario jboss-eap en los servidores jbossX1, jbossX2 y jbossX3
```
# useradd -u 2048 -d /opt/jboss-eap jboss-eap
# echo redhat |  passwd jboss-eap --stdin
```

Instale los paquetes necesarios para la instalacion de jboss en los 3 servidores
```
# yum install -y java-1.8.0-openjdk.x86_64 wget zip unzip net-tools
# cd /tmp
# wget ftp://192.168.100.203/jboss/jboss-eap-7.4.0.zip
# cd
```

En cada servidor, cambiamos al usuario jboss-eap y descomprimimos y validamos la instalacion de jboss
```
# su - jboss-eap
$ cd /opt/jboss-eap/
$ unzip /tmp/jboss-eap-7.4.0.zip
$ mv jboss-eap-7.4/* .
$ mv jboss-eap-7.4/.installation/ .
$ mv jboss-eap-7.4/.well-known/ .
$ rmdir jboss-eap-7.4/
$ ll
```

En este punto los 3 servidores tienen lo necesario para iniciar instancias de jboss, sin embargo, solo el jbossX1 tendra la función de master y los servidores jbossX2 y jbossX3 tendrán la función de slave, primero configuramos el servidor master

Creamos el usuario admin para la gestión del cluste
```
[jboss-eap@jboss81 ~]$ bin/add-user.sh

What type of user do you wish to add?
 a) Management User (mgmt-users.properties)
 b) Application User (application-users.properties)
(a): a

Enter the details of the new user to add.
Using realm 'ManagementRealm' as discovered from the existing property files.
Username : admin
User 'admin' already exists and is disabled, would you like to...
 a) Update the existing user password and roles
 b) Enable the existing user
 c) Type a new username
(a): a
Password recommendations are listed below. To modify these restrictions edit the add-user.properties configuration file.
 - The password should be different from the username
 - The password should not be one of the following restricted values {root, admin, administrator}
 - The password should contain at least 8 characters, 1 alphabetic character(s), 1 digit(s), 1 non-alphanumeric symbol(s)
Password : Passw0rd$
Re-enter Password : Passw0rd$
What groups do you want this user to belong to? (Please enter a comma separated list, or leave blank for none)[  ]:
Updated user 'admin' to file '/opt/jboss-eap/standalone/configuration/mgmt-users.properties'
Updated user 'admin' to file '/opt/jboss-eap/domain/configuration/mgmt-users.properties'
Updated user 'admin' with groups  to file '/opt/jboss-eap/standalone/configuration/mgmt-groups.properties'
Updated user 'admin' with groups  to file '/opt/jboss-eap/domain/configuration/mgmt-groups.properties'
Is this new user going to be used for one AS process to connect to another AS process?
e.g. for a slave host controller connecting to the master or for a Remoting connection for server to server Jakarta Enterprise Beans calls.
yes/no? yes
To represent the user add the following to the server-identities definition <secret value="UGFzc3cwcmQk" />
```

Copiamos la ultima linea, ya que la necesitamos para la configuración de los slave
<secret value="UGFzc3cwcmQk" />

Vamos a editar algunas lineas especificas del archivo host.xml, es recomendable hacer un respaldo de ese archivo.
```
[jboss-eap@jboss81 ~]$ vi domain/configuration/host.xml
```

Cambiamos
```
<host xmlns="urn:jboss:domain:16.0" name="master">
```
Por
```
<host xmlns="urn:jboss:domain:16.0" name="jboss81">
```

Cambiamos
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
    </interfaces>
```

Por
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:192.168.100.181}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:192.168.100.181}"/>
        </interface>
    </interfaces>
```

Cambiamos
```
    <servers>
        <server name="server-one" group="main-server-group"/>
        <server name="server-two" group="main-server-group" auto-start="true">
            <jvm name="default"/>
            <socket-bindings port-offset="150"/>
        </server>
        <server name="server-three" group="other-server-group" auto-start="false">
            <jvm name="default"/>
            <socket-bindings port-offset="250"/>
        </server>
    </servers>
```

Por
```
    <servers>
    </servers>
```

Regresamos al terminal root y configuramos jboss como servicio del sistema operativo
```
[root@jboss81 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap.conf /etc/default/
[root@jboss81 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap-rhel.sh /etc/init.d/
[root@jboss81 ~]# vi /etc/default/jboss-eap.conf
JBOSS_HOME="/opt/jboss-eap"
JBOSS_USER=jboss-eap
JBOSS_MODE=domain
JBOSS_DOMAIN_CONFIG=domain.xml
STARTUP_WAIT=60
SHUTDOWN_WAIT=60

[root@jboss81 ~]# chmod +x /etc/init.d/jboss-eap-rhel.sh
[root@jboss81 ~]# chkconfig --add jboss-eap-rhel.sh
[root@jboss81 ~]# systemctl daemon-reload
[root@jboss81 ~]# systemctl enable jboss-eap-rhel.sh
jboss-eap-rhel.sh.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig jboss-eap-rhel.sh on
[root@jboss81 ~]# chkconfig jboss-eap-rhel.sh on
[root@jboss81 ~]# systemctl start jboss-eap-rhel
[root@jboss81 ~]# systemctl status jboss-eap-rhel
```

Abrimos los puertos del firewall
```
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9990/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9999/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=8080/tcp
success
```

Ademas de los puertos de firewall, podemos crear acceso completo entre los servidores de la infraestructura
```
[root@jboss81 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.181" accept'
success
[root@jboss81 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.182" accept'
success
[root@jboss81 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.183" accept'
success
[root@jboss81 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.184" accept'
success
[root@jboss81 ~]# firewall-cmd --reload
success
```

Reiniciamos el sistema operativo y validamos que el servicio de jboss inicie automaticamente
```
[root@jboss81 ~]# init 6
```

Ahora podemos configurar los 2 servidores que funcionaran como slave, primero el servidor jbossX2
```
[jboss-eap@jboss82 ~]$ cd domain/configuration/
[jboss-eap@jboss82 configuration]$ cat host-slave.xml > host.xml
[jboss-eap@jboss82 configuration]$ vi host.xml
```

Cambiamos
```
<host xmlns="urn:jboss:domain:16.0">
```

Por
``` 
<host xmlns="urn:jboss:domain:16.0" name="jboss82">
```

Cambiamos
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
    </interfaces>
```

Por
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:192.168.100.182}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:192.168.100.182}"/>
        </interface>
    </interfaces>
```

Cambiamos
```
    <domain-controller>
        <remote security-realm="ManagementRealm">
            <discovery-options>
                <static-discovery name="primary" protocol="${jboss.domain.master.protocol:remote+http}" host="${jboss.domain.master.address}" port="${jboss.domain.master.port:9990}"/>
            </discovery-options>
        </remote>
    </domain-controller>
```

Por
```
    <domain-controller>
        <remote security-realm="ManagementRealm" protocol="${jboss.domain.master.protocol:remote+http}" host="192.168.100.181" port="${jboss.domain.master.port:9990}" username="admin" />
    </domain-controller>
```

Cambiamos
```
        <security-realms>
            <security-realm name="ManagementRealm">
                <server-identities>
                    <secret value="c2xhdmVfdXMzcl9wYXNzd29yZA=="/>
                </server-identities>
```

Por la clave generada en el jbossX1
```
        <security-realms>
            <security-realm name="ManagementRealm">
                <server-identities>
                    <secret value="UGFzc3cwcmQk"/>
                </server-identities>
```

Cambiamos el terminal a root y creamos el servicio de jboss
```
[root@jboss82 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap.conf /etc/default/
[root@jboss82 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap-rhel.sh /etc/init.d/
[root@jboss82 ~]# vi /etc/default/jboss-eap.conf
JBOSS_HOME="/opt/jboss-eap"
JBOSS_USER=jboss-eap
JBOSS_MODE=domain
JBOSS_DOMAIN_CONFIG=domain.xml
STARTUP_WAIT=60
SHUTDOWN_WAIT=60
JBOSS_CONSOLE_LOG="/var/log/jboss-eap/console.log"

[root@jboss82 ~]# chmod +x /etc/init.d/jboss-eap-rhel.sh
[root@jboss82 ~]# chkconfig --add jboss-eap-rhel.sh
[root@jboss82 ~]# systemctl daemon-reload
[root@jboss82 ~]# systemctl enable jboss-eap-rhel.sh
jboss-eap-rhel.sh.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig jboss-eap-rhel.sh on
[root@jboss82 ~]# chkconfig jboss-eap-rhel.sh on
[root@jboss82 ~]# systemctl start jboss-eap-rhel
[root@jboss82 ~]# systemctl status jboss-eap-rhel
```

Como la administrabilidad del nodo slave se hace a traves del master, no es necesario abrir los puertos de gestion, solo abrir la conexion entre los demas nodos
```
[root@jboss82 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.181" accept'
success
[root@jboss82 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.182" accept'
success
[root@jboss82 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.183" accept'
success
[root@jboss82 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.184" accept'
success
[root@jboss82 ~]# firewall-cmd --reload
success
```

Podemos reiniciar el sistema y verificar el inicio automatico de servicios, verificamos en la consola del master la disponibilidad del nuevo servidor en la seccion RUNTIME > HOSTS
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss115.png?raw=true"></p>

Repetimos el proceso anterior ahora con el server jbossX3
```
[jboss-eap@jboss83 ~]$ cd domain/configuration/
[jboss-eap@jboss83 configuration]$ cat host-slave.xml > host.xml
[jboss-eap@jboss83 configuration]$ vi host.xml
```

Cambiamos
```
<host xmlns="urn:jboss:domain:16.0">
```

Por
``` 
<host xmlns="urn:jboss:domain:16.0" name="jboss83">
```

Cambiamos
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
        </interface>
    </interfaces>
```

Por
```
    <interfaces>
        <interface name="management">
            <inet-address value="${jboss.bind.address.management:192.168.100.183"/>
        </interface>
        <interface name="public">
            <inet-address value="${jboss.bind.address:192.168.10.183}"/>
        </interface>
    </interfaces>
```

Cambiamos
```
    <domain-controller>
        <remote security-realm="ManagementRealm">
            <discovery-options>
                <static-discovery name="primary" protocol="${jboss.domain.master.protocol:remote+http}" host="${jboss.domain.master.address}" port="${jboss.domain.master.port:9990}"/>
            </discovery-options>
        </remote>
    </domain-controller>
```

Por
```
    <domain-controller>
        <remote security-realm="ManagementRealm" protocol="${jboss.domain.master.protocol:remote+http}" host="192.168.100.181" port="${jboss.domain.master.port:9990}" username="admin" />
    </domain-controller>
```

Cambiamos
```
        <security-realms>
            <security-realm name="ManagementRealm">
                <server-identities>
                    <secret value="c2xhdmVfdXMzcl9wYXNzd29yZA=="/>
                </server-identities>
```


Por la clave generada en el jbossX1
```
        <security-realms>
            <security-realm name="ManagementRealm">
                <server-identities>
                    <secret value="UGFzc3cwcmQk"/>
                </server-identities>
```

Cambiamos el terminal a root y creamos el servicio de jboss
```
[root@jboss83 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap.conf /etc/default/
[root@jboss83 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap-rhel.sh /etc/init.d/
[root@jboss83 ~]# vi /etc/default/jboss-eap.conf
JBOSS_HOME="/opt/jboss-eap"
JBOSS_USER=jboss-eap
JBOSS_MODE=domain
JBOSS_DOMAIN_CONFIG=domain.xml
STARTUP_WAIT=60
SHUTDOWN_WAIT=60
JBOSS_CONSOLE_LOG="/var/log/jboss-eap/console.log"

[root@jboss83 ~]# chmod +x /etc/init.d/jboss-eap-rhel.sh
[root@jboss83 ~]# chkconfig --add jboss-eap-rhel.sh
[root@jboss83 ~]# systemctl daemon-reload
[root@jboss83 ~]# systemctl enable jboss-eap-rhel.sh
jboss-eap-rhel.sh.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig jboss-eap-rhel.sh on
[root@jboss83 ~]# chkconfig jboss-eap-rhel.sh on
[root@jboss83 ~]# systemctl start jboss-eap-rhel
[root@jboss83 ~]# systemctl status jboss-eap-rhel
```

Como la administrabilidad del nodo slave se hace a traves del master, no es necesario abrir los puertos de gestion, solo abrir la conexion entre los demas nodos
```
[root@jboss83 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.181" accept'
success
[root@jboss83 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.182" accept'
success
[root@jboss83 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.183" accept'
success
[root@jboss83 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.184" accept'
success
[root@jboss83 ~]# firewall-cmd --reload
success
```

Reiniciamos el servidor y verificamos el cluster
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss116.png?raw=true"></p>

Tenemos un cluster funcional sin embargo podemos actualizarlo aplicando parches sucesivos para corregir errores en el sistema, empesamos realizando un respaldo de toda la instalacion
Como root en los 3 servidores ejecutamos
```
# cd /opt
# tar -czvf jboss-eap-bk001.tar.gz jboss-eap/
```

Empesando con el master, obtenemos desde el servidor del salon los parches de jboss 7.4 en la ruta ftp://192.168.100.203/jboss/parches_74, vamos a la seccion de PATCHING, seleccionamos el domain controller y aplicamos un nuevo parche
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss117.png?raw=true"></p>

Seleccionamos el parche de 7.4.1
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss118.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss119.png?raw=true"></p>

Esperamos el parche y le damos restart a la instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss120.png?raw=true"></p>

Repetimos el proceso hasta completar los 6 parches disponibles
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss121.png?raw=true"></p>

Repetimos ese mismo proceso pero ahora con los slaves, recuerde realizar un respaldo. Al ser instancias slave que tienen carga de aplicaciones, nos advierte sobre el reinicio
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss122.png?raw=true"></p>

Finalmente debera tener toda la infraestructura con un nivel de parche soportado por Red Hat para mantener el soporte vigente.

Vamos a crear 2 cluster de jboss, para DESA y PROD, con una correspondencia de puertos +100 +200, siendo ambos del perfil HA de alta disponibilidad

Creamos primero el Server-Group de desarrollo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss123.png?raw=true"></p>

Nombramos el grupo y asignamos el perfil HA
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss124.png?raw=true"></p>

Repetimos el proceso con el grupo de produccion
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss125.png?raw=true"></p>

Agregmos una instancia al grupo de DESA
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss126.png?raw=true"></p>

Nombramos a la primera instancia desa01 con el primer servidor slave y el conteo de puertos +100
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss127.png?raw=true"></p>

Tambien nombramos a la segunda instancia desa02 con el segundo servidor slave y el conteo de puertos +100
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss128.png?raw=true"></p>

Repetimos el proceso con el grupo de produccion
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss129.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss130.png?raw=true"></p>

De ser necesario iniciamos las instancias
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss131.png?raw=true"></p>

Revisamos la topologia final del cluster
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss132.png?raw=true"></p>

Podemos realizar customizaciones a nivel de grupo para propiedades del JVM, por ejemplo para desa podemos definir 1024M y para prod 2048
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss133.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss134.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss135.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss136.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss137.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss138.png?raw=true"></p>

Cuando customizamos un grupo, los integrantes del grupo heredan las propiedades

En la seccion de deployments desplegamos un nuevo proyecto WAR, asignamos el sample.war a DESA y calendar.war a PROD
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss139.png?raw=true"></p>

Si desea validar el acceso al proyecto web directamente desde su navegador, debera agregar la regla de firewall especifica, recuerde que desa +100 y prod +200
```
firewall-cmd --add-port=8180/tcp
firewall-cmd --add-port=8280/tcp
```

Tambien puede usar el navegador elinks desde el jbossX1 sin modificar sus reglas de firewall
```
yum install -y elinks
elinks http://NODO:PUERTO/PROYECTO
```

En este punto cuenta con 2 cluster de jboss funcionales, sin embargo, solo se clusteriza a nivel de jboss, faltaria agregar un balanceador inteligente a nivel de navegador, para ello usamos el servidor jbossX4 para esta funcion.

Respaldemos la plataforma de jboss en cada nodo(obligatorio en este punto)
```
systemctl stop jboss-eap-rhel
cd /opt
tar -czvf jboss-eap-domain.tar.gz jboss-eap/
systemctl start jboss-eap-rhel
```

Configuramos el cluster de jboss para trabajar con balanceador con el mod_cluster, usando el jboss-cli aplicamos la configuracion, recuerde customizar valores como la IP del balanceador y los nodos
```
[root@jboss81 ~]# su - jboss-eap
Last login: Wed May  3 23:38:04 -05 2023
[jboss-eap@jboss81 ~]$ jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.181
[domain@192.168.100.181:9990 /] /profile=ha/subsystem=undertow:write-attribute(name=instance-id,value="${jboss.server.name}")
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {
        "DESA" => {"host" => {
            "jboss82" => {"desa01" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}},
            "jboss83" => {"desa02" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}}
        }},
        "PROD" => {"host" => {
            "jboss82" => {"prod01" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}},
            "jboss83" => {"prod02" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}}
        }}
    }
}

/profile=ha/subsystem=modcluster/mod-cluster-config=configuration:write-attribute(name=proxy-list,value="192.168.100.184:6666")

[domain@192.168.100.181:9990 /] reload --host=jboss81
[domain@192.168.100.181:9990 /] reload --host=jboss82
[domain@192.168.100.181:9990 /] reload --host=jboss83
```

Verificamos la configuracion del mod_cluster
```
[domain@192.168.100.181:9990 /] ls /profile=ha/subsystem=modcluster/mod-cluster-config=configuration
load-provider
ssl
advertise=true
advertise-security-key=undefined
advertise-socket=modcluster
auto-enable-contexts=true
balancer=undefined
connector=ajp
excluded-contexts=undefined
flush-packets=false
flush-wait=-1
listener=ajp
load-balancing-group=undefined
max-attempts=1
node-timeout=-1
ping=10
proxies=undefined
proxy-list=192.168.100.184:6666
proxy-url=/
session-draining-strategy=DEFAULT
simple-load-provider=undefined
smax=-1
socket-timeout=20
ssl-context=undefined
status-interval=10
sticky-session=true
sticky-session-force=false
sticky-session-remove=false
stop-context-timeout=10
ttl=-1
worker-timeout=-1
dynamic-load-provider={"configuration" => undefined}
```


Con esto terminamos de configurar los jboss y procedemos a configurar el balanceador jbossX4 usando el terminal como root

Primero editamos el archivo de repositorio para incluir al nuevo repositorio de JBoss Core Services
```
[root@jboss84 ~]# vi /etc/yum.repos.d/rhel.repo
[jbcs]
name=baseos
baseurl=ftp://192.168.100.203/jboss/jbcs
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Instalamos el producto jbcs
```
[root@jboss84 ~]# yum install -y jbcs-*
```

Configuramos el servicio para que incluya los nodos slave
```
[root@jboss84 ~]# vi /opt/rh/jbcs-httpd24/root/etc/httpd/conf/httpd.conf
Listen 192.168.100.184:80

[root@jboss84 ~]# vi /opt/rh/jbcs-httpd24/root/etc/httpd/conf.d/ssl.conf
Listen 192.168.10.144:443
```



Modificamos la directiva Require IP a los nodos slave
```
[root@jboss84 ~]# vi /opt/rh/jbcs-httpd24/root/etc/httpd/conf.d/mod_cluster.conf
      Require ip 192.168.100.182
      Require ip 192.168.100.183
```

Iniciamos el servicio
```
[root@jboss84 ~]# systemctl start jbcs-httpd24-httpd.service
[root@jboss84 ~]# systemctl enable jbcs-httpd24-httpd.service
```

Abrimos el puerto de firewall
```
[root@jboss84 ~]# firewall-cmd --permanent --add-service=http
success
[root@jboss84 ~]# firewall-cmd --permanent --add-service=https
success
[root@jboss84 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.181" accept'
success
[root@jboss84 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.182" accept'
success
[root@jboss84 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.183" accept'
success
[root@jboss84 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.100.184" accept'
success
[root@jboss84 ~]# firewall-cmd --reload
success
```

Por default tenemos un app que valida la disponibilidad del cluster, accedemos a el a traves del elinks
```
[root@jboss84 ~]# yum install -y elinks
[root@jboss84~]# elinks http://127.0.0.1:6666/mod_cluster_manager
```

Podemos abrir un navegador y ver directamente las aplicaciones sample y calendar sin especificar puertos de nodos

Para un mejor testeo del cluster de jboss, use el app cluster-test.war disponible en el ftp del salon

Abra el aplicativo cluster-test y valide en cual nodo esta funcionando, reinicie ese nodo y verifique el comportamiento

Con el cluster verificado con mod_cluster, respaldamos la plataforma completa y restauramos al modo anterior con el usuario root
```
# cd /opt/
# systemctl stop jboss-eap-rhel
# tar -czvf jboss-eap-mod-cluster.tar.gz jboss-eap/
```

Borramos la carpeta activa y descomprimimos el respaldo del modo domain sin configuraciones adicionales
```
# rm -rf jboss-eap
# tar -xzvf jboss-eap-domain.tar.gz
# systemctl start jboss-eap-rhel
```

En el balanceador, movemos el archivo mod_cluster a otra ruta para excluirlo del servicio jbcs
```
[root@jboss84 ~]# mv /opt/rh/jbcs-httpd24/root/etc/httpd/conf.d/mod_cluster.conf /opt/
[root@jboss84~]# systemctl restart jbcs-httpd24-httpd.service
```

En las instancias de jboss llamadas desa01 desa02 prod01 prod02 realizamos customizaciones, seleccionamos una instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss140.png?raw=true"></p>

En ystem Properties agregamos una nueva variable
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss141.png?raw=true"></p>

Esta variable llamada jvmRoute debe coincidir con el nombre de la instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss142.png?raw=true"></p>

Repetimos el proceso en todas las instancias

De la misma manera usamos el jboss-cli en el master para actualizar el nombre de instancias
```
[jboss-eap@jboss81 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.181
[domain@192.168.100.181:9990 /] /profile=ha/subsystem=undertow:write-attribute(name=instance-id,value="${jboss.server.name}")
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {
        "DESA" => {"host" => {
            "server02" => {"desa01" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}},
            "server03" => {"desa02" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}}
        }},
        "PROD" => {"host" => {
            "server02" => {"prod01" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}},
            "server03" => {"prod02" => {"response" => {
                "outcome" => "success",
                "result" => undefined,
                "response-headers" => {
                    "operation-requires-reload" => true,
                    "process-state" => "reload-required"
                }
            }}}
        }}
    }
}

[domain@192.168.100.181:9990 /] reload --host=jboss81
[domain@192.168.100.181:9990 /] reload --host=jboss82
[domain@192.168.100.181:9990 /] reload --host=jboss83
```


Con el servidor depurado, configuramos el modulo mod_jk en lugar del mod_cluster

En el balanceador jbossX4 configuramos
```
[root@jboss84 ~]# cd /opt/rh/jbcs-httpd24/root/etc/httpd/conf.d
[root@jboss84conf.d]# mv workers.properties.sample workers.properties
[root@jboss84 conf.d]# vi workers.properties
worker.list=sample,calendar,status

# desa01
worker.desa01.port=8109
worker.desa01.host=192.168.100.182
worker.desa01.type=ajp13
worker.desa01.ping_mode=A
worker.desa01.lbfactor=1

# desa02
worker.desa02.port=8109
worker.desa02.host=192.168.100.183
worker.desa02.type=ajp13
worker.desa02.ping_mode=A
worker.desa02.lbfactor=1

# prod01
worker.prod01.port=8209
worker.prod01.host=192.168.100.182
worker.prod01.type=ajp13
worker.prod01.ping_mode=A
worker.prod01.lbfactor=1

# prod02
worker.prod02.port=8209
worker.prod02.host=192.168.100.183
worker.prod02.type=ajp13
worker.prod02.ping_mode=A
worker.prod02.lbfactor=1

# sample
worker.sample.type=lb
worker.sample.balance_workers=desa01,desa02
worker.sample.sticky_session=1

# calendar
worker.calendar.type=lb
worker.calendar.balance_workers=prod01,prod02
worker.calendar.sticky_session=1

# Status worker for managing load balancer
worker.status.type=status
```


Agregar las aplicaciones
```
[root@jboss84conf.d]# mv mod_jk.conf.sample mod_jk.conf
[root@jboss84conf.d]# vi mod_jk.conf
JkMount /sample* sample
JkMount /calendar* calendar
```

Comentar la linea 
```
#JkMountFile conf.d/uriworkermap.properties
```

Reiniciar el servicio
```
[root@jboss84conf.d]# systemctl restart jbcs-httpd24-httpd.service
```

Verificar la disponibilidad de las aplicaciones en alta disponibilidad

<h3><strong>Laboratorio</strong></h3>
<br>Despliegue el jboss en modo cluster acorde a lo revisado en clase, despliegue aplicaciones
<br>- Respalde su plataforma
<br>- Implemente el balanceador con mod_cluster
<br>- Restaure su plataforma
<br>- Implemente el balanceador con mod_jk


<p><br><a href="jboss">volver</a></p>