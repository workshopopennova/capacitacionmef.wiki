<h1>Subsistemas avanzados</h1>

<p>
<strong>Meta:</strong>
<br>Entender el JMS
</p>
<p>
<strong>Objetivos:</strong>
<br>- Desplegar usuario, grupos y roles via GUI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>


<strong><h3>## Subsistema Messaging</h3></strong>

Antes de iniciar la configuracion del subsistema messging busquemos el subsistema en la consola de JBoss, no lo encontrara porque no esta disponible en el perfil estándar, por lo que deberemos cambiar al perfil full, primero hacemos un respaldo de ese perfil
```
[jboss-eap@server02 ~]$ cd standalone/confguration
[jboss-eap@server02 ~]$ cd cp standalone-full.zml standalone-full-xml.orirg
```

Luego cambiamos el archivo de configuracion de standalone.xml a standalone-full.xml y reiniciamos el servicio
```
[root@jboss82 ~]# vi /etc/default/jboss-eap.conf
JBOSS_CONFIG=standalone-full.xml
[root@jboss82 helloworld-jms]# systemctl stop jboss-eap-rhel
[root@jboss82 helloworld-jms]# systemctl start jboss-eap-rhel
```

Con el jboss-cli modificamos al interface de 127.0.0.1 a la IP de jbossX2
```
[jboss-eap@server02 ~]$ jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 127.0.0.1
[standalone@127.0.0.1:9990 /] /interface=public/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@127.0.0.1:9990 /] /interface=management/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@127.0.0.1:9990 /] reload
Failed to establish connection in 6011ms

[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /]
```

Volvemos a examinar los subsistemas y ya podemos visualizar el MESSAGING

Este subsistema trae un server default el cual permitirá la interconexión vía JMS
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss101.png?raw=true"></p>

En el server default podemos ver los Connecions
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss102.png?raw=true"></p>

Con el instructor examine las propiedades de esta sección, donde destacan los Connection Factory
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss103.png?raw=true"></p>

Otra seccion que debemos revisar son los Destinations
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss104.png?raw=true"></p>

Dentro de esta seccion destaca los JMS Queue los cuales son los puntos críticos al momento de derivar nuestras peticiones de aplicaciones
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss105.png?raw=true"></p>

Podemos examinar las estadísticas de consumo de las colas en la seccion de RUNTIME
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss106.png?raw=true"></p>

Con el jboss-cli podemos crear colas nuevas
```
/subsystem=messaging-activemq/server=default/jms-queue=TestQ/:add(entries=["java:/jboss/exported/jms/queue/TestQ"])
```

También podemos crear nuevos ConnectionFactory
```
/subsystem=messaging-activemq/server=default/connection-factory=MyConnectionFactory:add(entries=[java:/MyConnectionFactory],connectors=[in-vm])
/subsystem=messaging-activemq/server=default/connection-factory=MyConnectionFactory:write-attribute(name=thread-pool-max-size,value=40)
reload
```

Verificamos la creación de los recursos nuevos
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss107.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss108.png?raw=true"></p>

Vamos a desplegar la aplicación helloworld-jms para el consumo de una cola de mensajes, dicha aplicacion tiene algunos requerimientos puntuales:

Crear la cola de mensajes testQueue con el siguiente comando por el jboss-cli
```
jms-queue add --queue-address=testQueue --entries=queue/test,java:jboss/exported/jms/queue/test
```

Tambien creamos un usuario de aplicacion con el rol de guest con las credenciales indicadas
```
[jboss-eap@jboss82 ~]$ add-user.sh -a -u 'quickstartUser' -p 'quickstartPwd1!' -g 'guest'
```
Con esto los reqerimientos el el lado de jboss estaran cubiertos, ahora debemos compilar un app desde internet, por ello necesitoamos instalar y configurar git y maven
```
[root@jboss82 ~]# yum install -y java-1.8.0-openjdk-devel.x86_64
[root@jboss82 ~]# yum install -y git
```

Descargamos desde internet la fuente de maven
```
[root@jboss82 ~]# wget https://archive.apache.org/dist/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.tar.gz -P /tmp
[root@jboss82 ~]# tar xf /tmp/apache-maven-3.6.0-bin.tar.gz -C /opt
[root@jboss82 ~]# ln -s /opt/apache-maven-3.6.0 /opt/maven
```

Configuramos el maven
```
[root@jboss82 ~]# vi /etc/profile.d/maven.sh
export JAVA_HOME=/usr/lib/jvm/jre-openjdk
export M2_HOME=/opt/maven
export MAVEN_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}

[root@jboss82 ~]# chmod +x /etc/profile.d/maven.sh
[root@jboss82 ~]# source /etc/profile.d/maven.sh
```

Verificamos la disponibilidad del maven
```
[root@jboss82 ~]# mvn -version
Apache Maven 3.6.0 (97c98ec64a1fdfee7767ce5ffb20918da4f719f3; 2018-10-24T13:41:47-05:00)
Maven home: /opt/maven
Java version: 1.8.0_262, vendor: Oracle Corporation, runtime: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.262.b10-1.el7.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.10.0-1160.el7.x86_64", arch: "amd64", family: "unix"
```

Desde la pagina de github podemos obtenemos la fuente del proyecto
```
[root@jboss82 ~]# git clone https://github.com/jboss-developer/jboss-eap-quickstarts.git
Cloning into 'jboss-eap-quickstarts'...
remote: Enumerating objects: 162787, done.
remote: Counting objects: 100% (22/22), done.
remote: Compressing objects: 100% (22/22), done.
remote: Total 162787 (delta 13), reused 0 (delta 0), pack-reused 162765
Receiving objects: 100% (162787/162787), 62.99 MiB | 12.97 MiB/s, done.
Resolving deltas: 100% (74426/74426), done.
```

Ingresamos a la carpeta hellowwrld-jms
```
[root@jboss82 ~]# cd jboss-eap-quickstarts/helloworld-jms/
```

Modificamos la sección de variables para que coincida con la IP de nuestro servidor
```
[root@jboss82 helloworld-jms]# vi src/main/java/org/jboss/as/quickstarts/jms/HelloWorldJMSClient.java

    // Set up all the default values
    private static final String DEFAULT_MESSAGE = "Hola JBoss82";
    private static final String DEFAULT_CONNECTION_FACTORY = "jms/RemoteConnectionFactory";
    private static final String DEFAULT_DESTINATION = "jms/queue/test";
    private static final String DEFAULT_MESSAGE_COUNT = "5";
    private static final String DEFAULT_USERNAME = "quickstartUser";
    private static final String DEFAULT_PASSWORD = "quickstartPwd1!";
    private static final String INITIAL_CONTEXT_FACTORY = "org.wildfly.naming.client.WildFlyInitialContextFactory";
    private static final String PROVIDER_URL = "http-remoting://192.168.100.182:8080";
```
Verificamos la cola de mensajes de testQueue
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss109.png?raw=true"></p>

Compilamos y ejecutamos con 
```
[root@jboss82 helloworld-jms]# mvn clean compile exec:java
INFO: Found destination "jms/queue/test" in JNDI
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Sending 5 messages with content: Hola JBoss82
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Received message with content Hola JBoss82
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Received message with content Hola JBoss82
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Received message with content Hola JBoss82
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Received message with content Hola JBoss82
Apr 28, 2023 7:39:51 PM org.jboss.as.quickstarts.jms.HelloWorldJMSClient main
INFO: Received message with content Hola JBoss82
```

Volvemos a verificar la cola
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss110.png?raw=true"></p>


<strong><h3>## Subsistema JMX</h3></strong>

Analizamos el subsistema JMX en su servidor jbossX2
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss111.png?raw=true"></p>

Veerificamos que permite el monitoreo remoto
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss112.png?raw=true"></p>

Usando su sistema con entorno grafico anydesk, inicie un terminal y cambiaelo a root
```
[student@rhel08 ~]$ su - root
[root@rhel08 ~]#
```

Habilitie un nuevo repositorio para instalar paquetes de rhel
```
[root@server08 ~]# vi /etc/yum.repos.d/rhel.repo
[baseos]
name=baseos
baseurl=ftp://192.168.100.203/rhel87/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[appstream]
name=appstream
baseurl=ftp://192.168.100.203/rhel87/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Instale jdk 1.8 y sus complementos
```
[root@rhel08 ~]# yum install -y java-1.8.0-openjdk.x86_64 java-1.8.0-openjdk-devel.x86_64 zip unzip wget
```

Descarge desde el ftp del salon el instalador de jboss 7.4 y lo descomprimimos
```
[root@rhel08 ~]# wget ftp://192.168.100.203/jboss/jboss-eap-7.4.0.zip
[root@rhel08 ~]# unzip jboss-eap-7.4.0.zip
```

Ingrese a la carpeta donde esta el script de jconsole
```
[root@rhel08 ~]# cd jboss-eap-7.4/bin/
[root@rhel08 bin]# sh jconsole.sh
```
En el entorno grafico se abrira una consola donde seleccionamos la opcion remotta e ingresamos service:jmx:remote+http://<IP del jbossX2>:9990 y las credenciales del jbossX2
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss113.png?raw=true"></p>

La consola monstrara el monitoreo en tiempo real de la plataforma, podemos generar carga en el servidor para visualizar las estadisticas de diferentes aspectos del proceso java del servidor
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss114.png?raw=true"></p>

<h3><strong>Laboratorio</strong></h3>
<br>- Acorde a lo aprendido en la demostracion, habilite y configure el subsistema de Messaging con la aplicacion disponible para su validacion
<br>- Valide el subsistema JMX con la aplicacion jconsole desde su equipo anydesk


<p><br><a href="jboss">volver</a></p>
