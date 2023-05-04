<h1>Despliegue de aplicaciones</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de despliegue de aplicaciones sobre JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar aplicaciones via GUI
<br>- Implementar aplicaciones via CLI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>

<strong><h3>## Implementar aplicaciones vía CLI</h3></strong>

Para desplegar aplicaciones aplicaciones vía cli, primero descargamos un proyecto en formato WAR a nuestro servidor jbossX2
```
[jboss-eap@jboss82 ~]$ cd /tmp
[jboss-eap@jboss82 tmp]$ wget ftp://192.168.100.203/jboss/sample.war
100%[===========================================>] 4,606       --.-K/s   in 0s
[jboss-eap@jboss82 tmp]$ cd
```

Luego nos conectamos al jboss-cli con la IP de gestión
```
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] deploy /tmp/sample.war
[standalone@192.168.100.182:9990 /] deployment-info
NAME       RUNTIME-NAME PERSISTENT ENABLED STATUS
sample.war sample.war   true       true    OK
```

Examinamos el despliegue desde un navegador con el url http://192.168.100.1X2:8080/sample

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss08.png?raw=true"></p>

<strong><h3>## Implementar aplicaciones vía GUI</h3></strong>

Al igual que el CLI podemos desplegar apps en formato war desde el GUI, en la seccion DEPLOYMENTS > ADD > UPLOAD

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss09.png?raw=true"></p>

Desde nuestro equipo anydesk, descargamos y seleccionamos el proyecto calendar.war

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss10.png?raw=true"></p>

Dejamos el proyecto en ENABLED

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss11.png?raw=true"></p>

Al igual que el proyecto anterior, lo validamos con un navegador en el url http://192.168.100.1X2:8080/calendar

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss12.png?raw=true"></p>

También podemos verificar los despliegues vía GUI
```
[standalone@192.168.100.182:9990 /] deployment-info
NAME         RUNTIME-NAME PERSISTENT ENABLED STATUS
calendar.war calendar.war true       true    OK
sample.war   sample.war   true       true    OK
```

<h3><strong>Laboratorio</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Despliegue el proyecto sample.war via CLI
<br>- Despliegue el proyecto calendar.war via GUI
<br>


<p><br><a href="jboss">volver</a></p>