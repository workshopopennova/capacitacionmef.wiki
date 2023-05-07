<h3><strong>## Ejercicio de final de taller</strong></h3>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss147.png?raw=true"></p>

<h3><strong>## JBoss EAP Standalone</strong></h3>
<br>- Instalar el servidor jboss-eap en el servidor jbossX1 en modo standalone con el perfil FULL
y con el java jdk 1.8
<br>- Customise el tamaña de la pila de memoria de java de su instancia standalone para direccionar entre 2048m y 3072m (Xms y Xmx)
<br>- Implementar el logging-profile con el nombre test-profile en nivel DEBUG que su propio log test-profile.log, despliegue el app test.war para validar el funcionamiento del test-profile
<br>- Implementar el subsistema datasource para la base de datos mysql alumnos en el servidor jbossX2, usar el aplicativo mysqlDS.war para validar la conectividad.
<br>- Una vez implementado y validado el datasource MySqlDS aplique los siguiente parametros de customizacion

```
Respecto al pool:
Tamaño incial: 60
Tamaño minimo: 60
Tamaño maximo: 240

Respecto a la validacion:
Query de validacion: select 1
Validacion por coincidencia: true
Validacion en segundo plano: true
Frecuencia de validacion en segundo plano: 18000

Respecto a statements
Share Prepared Statements: true
Prepared Statements Cache Size: 45
```

<br>- Implemente el subsistema mail para el envio de correos desde la aplicacion jboss-as-mail.war
<br>- Configure su aplicacion default del subisistma web de ROOT.war al app hola.war
<br>- Configure el subsistema web para que tenga los 3 listeners(http, https y ajp) con el parametro de max-connections a 45
<br>- Ademas del usuario local admin(superuser), cree 2 usuarios adicionales, uno con el rol de superuser y otro con el rol de auditor
<br>- Utilizando el servidor de base de datos jbossX2, cree una nueva base de datos InnoDB y la tabla usuario para que sea el factor de autenticacion de un dominio de seguridad llamado  ejemplo-autenticacion-security-domain que use el datasource ejemplo_autenticacion y el jndi  java:jboss/datasources/ejemplo_autenticacion, use el app web-1.0-SNAPSHOT.war para validar el dominio de seguridad con autenticacion de base de datos.
<br>- Finalmente, implemente una cola de mensahes llamada jms/queue/test con ConnectionFactory jms/RemoteConnectionFactory para el uso de la aplicacion helloworld-jms que debera construir con los comandos maven.
<br>- Finalmente, implemente una cola de mensahes llamada jms/queue/test que se conectara a traves del jms/RemoteConnectionFactory para el uso de la aplicacion helloworld-jms que debera construir con los comandos maven(valide los requerimientos de la apliacion, como nombres de colas, factories, usuario de aplicacion, url del servidor de colas, etc, antes de compilar el app)


<h3><strong>## JBoss EAP Domain</strong></h3>

Implemente el cluster de jboss-eap en modo domain, bajo los siguientes requerimientos
- Modo domain
- 1 master con jbossX3
- 1 slave con jbossX4
- Toda la infrestructura debera contar con la version 7.4.6
- Un grupo llamado DESA con port-offset +100 y perfil ha
- Instancias desa01 y desa02 en los servers jbossX3 y jbossX4 respectivamente
- Un grupo llamado PROD con port-offset +200 y perfil ha
- Instancias prod01 y prod02 en los servers jbossX3 y jbossX4 respectivamente
- Implementar el balanceador del cluster en el servidor jbossX2
- El balanceador podra ser configurado con mod_cluster o mod_jk segun su preferencia, sin embargo, debera contar con la session persistente en el nodo que inicio la sesion (sticky session activo)
- Despliegue la aplicacion cluster-test en el grupo PROD para sus pruebas de alta disponibilidad









