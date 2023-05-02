<h1>Instalación de instancias standalone</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de implementación de instancias de JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar Red Hat JBoss EAP
<br>- Configurar instancias de JBoss EAP con diferentes metodos
</p>
<p>
<strong>Secciones:</strong>
<br>- Instalación de Jboss a traves del JAR
<br>- Instalación de Red Hat IDM avanzada
</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema Operativo RHEL 7.9</strong>
</p>

<strong><h3>## Requisitos de instalación del servidor Red Hat JBoss</h3></strong>

La documentación de Red Hat sobre los productos JBoss, sugiere cumplir los siguientes requisitos alineado a las buenas practicas de implementación

<br>- Servidor RHEL con una instalación orientada a servicios
<br>- Descargar el ultimo instalador de JBoss disponible con sus respectivos parches acumulativos
<br>- Implementar la versión de Java compatible con la version de JBoss EAP disponible
<br>- Reservar un usuario no-root dedicado al servicio jboss
<br>- Mantener las buenas practicas de seguridad(no desactivar firewall o selinux, no usar chmod 777, etc)

En caso de requerir paquetes del sistema operativo, puede usar el repositorio
```
vi /etc/yum.repos.d/rhel.repo
[rhel]
name=rhel
enabled=1
baseurl=ftp://192.168.100.203/rhel79
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

<strong><h3>## Implementar JBoss EAP con el instalador en JAR</h3></strong>

Para resolver este ejercicio, vamos utilizar el servidor jbossX1 con IP 192.168.100.1X1 y cumplimos los requisitos descritos en secciones anteriores

En este caso vamos a instalar JBoss EAP 6.4 disponible en el servidor ftp://192.168.100.203/jboss/jboss-eap-6.4.0-installer.jar.

Nuestro sistema operativo ha sido implementado con un particionamiento sugerido para plataformas JBoss basicas, el primer paso es obtener el instalador de JBoss
```
[root@jboss81 ~]# yum install -y wget
[root@jboss81 ~]# cd /tmp
[root@jboss81 tmp]# wget ftp://192.168.100.203/jboss/jboss-eap-6.4.0-installer.jar
[root@jboss81 ~]# cd
```

La documentación de Red Hat Jboss indica que la versión 6.4 es compatible con java jdk 1.7, por ello buscamos e instalamos esta version
```
[root@jboss81 ~]# yum search java-1.7
[root@jboss81 ~]# yum install -y java-1.7.0-openjdk.x86_64
[root@jboss81 ~]# java -version
java version "1.7.0_261"
OpenJDK Runtime Environment (rhel-2.6.22.2.el7_8-x86_64 u261-b02)
OpenJDK 64-Bit Server VM (build 24.261-b02, mixed mode)
```

Ahora creamos un usuario jboss-eap reservado para las instancias de jboss
```
[root@jboss81 ~]# useradd -u 2048 -d /opt/jboss-eap jboss-eap
[root@jboss81 ~]# echo redhat |  passwd jboss-eap --stdin
```

Ahora podemos abrir otro terminal con el usuario jboss-eap e instalar la instancia
```
[root@jboss81 ~]# su - jboss-eap
[jboss-eap@jboss81 ~]$ java -jar /tmp/jboss-eap-6.4.0-installer.jar
```

La instalacion tendra casi todas las opciones default, excepto la clave de admin y la ruta de instalacion
```
Select language :
0: eng
1: chn
2: deu
3: fra
4: jpn
5: por
6: spa
Please choose [0] :
0
END USER LICENSE AGREEMENT
 RED HAT JBOSS(r) MIDDLEWARE(tm)
PLEASE READ THIS END USER LICENSE AGREEMENT CAREFULLY BEFORE USING SOFTWARE FROM RED HAT. BY USING RED HAT SOFTWARE, YOU SIGNIFY YOUR ASSENT TO AND ACCEPTANCE OF THIS END USER LICENSE AGREEMENT AND ACKNOWLEDGE YOU HAVE READ AND UNDERSTAND THE TERMS. AN INDIVIDUAL ACTING ON BEHALF OF AN ENTITY REPRESENTS THAT HE OR SHE HAS THE AUTHORITY TO ENTER INTO THIS END USER LICENSE AGREEMENT ON BEHALF OF THAT ENTITY. IF YOU DO NOT ACCEPT THE TERMS OF THIS AGREEMENT, THEN YOU MUST NOT USE THE RED HAT SOFTWARE. THIS END USER LICENSE AGREEMENT DOES NOT PROVIDE ANY RIGHTS TO RED HAT SERVICES SUCH AS SOFTWARE MAINTENANCE, UPGRADES OR SUPPORT. PLEASE REVIEW YOUR SERVICE OR SUBSCRIPTION AGREEMENT(S) THAT YOU MAY HAVE WITH RED HAT OR OTHER AUTHORIZED RED HAT SERVICE PROVIDERS REGARDING SERVICES AND ASSOCIATED PAYMENTS.
This end user license agreement (EULA) governs the use of the Red Hat JBoss Middleware and any related updates, source code, appearance, structure and organization (the Programs), regardless of the delivery mechanism.
1. License Grant.  Subject to the following terms, Red Hat, Inc. (Red Hat) grants to you a perpetual, worldwide license to the Programs (each of which may include multiple software components) pursuant to the GNU Lesser General Public License v. 2.1. With the exception of certain image files identified in Section 2 below, each software component is governed by a license that permits you to run, copy, modify, and redistribute (subject to certain obligations in some cases) the software component. This EULA pertains solely to the Programs and does not limit your rights under, or grant you rights that supersede, the license terms applicable to any particular component.
2. Intellectual Property Rights.  The Programs and each of their components are owned by Red Hat and other licensors and are protected under copyright law and under other laws as applicable. Title to the Programs and any component, or to any copy, modification, or merged portion shall remain with Red Hat and other licensors, subject to the applicable license. The JBoss trademark, Red Hat trademark, the individual Program trademarks, and the Shadowman logo are registered trademarks of Red Hat and its affiliates in the U.S. and other countries. This EULA does not permit you to distribute the Programs using Red Hat's trademarks, regardless of whether they have been modified. You may make a commercial redistribution of the Programs only if (a) permitted under a separate written agreement with Red Hat authorizing such commercial redistribution or (b) you remove and replaced all occurrences of Red Hat trademarks and logos. Modifications to the software may corrupt the Programs. You should read the information found at http://www.redhat.com/about/corporate/trademark/ before distributing a copy of the Programs.
3. Limited Warranty.  Except as specifically stated in this Section 3, a separate agreement with Red Hat, or a license for a particular component, to the maximum extent permitted under applicable law, the Programs and the components are provided and licensed as is without warranty of any kind, expressed or implied, including the implied warranties of merchantability, non-infringement or fitness for a particular purpose. Red Hat warrants that the media on which the Programs and the components are provided will be free from defects in materials and manufacture under normal use for a period of 30 days from the date of delivery to you. Neither Red Hat nor its affiliates warrant that the functions contained in the Programs will meet your requirements or that the operation of the Programs will be entirely error free, appear or perform precisely as described in the accompanying documentation, or comply with regulatory requirements. This warranty extends only to the party that purchases subscription services for the Programs from Red Hat and/or its affiliates or a Red Hat authorized distributor.
4. Limitation of Remedies and Liability.  To the maximum extent permitted by applicable law, your exclusive remedy under this EULA is to return any defective media within 30 days of delivery along with a copy of your payment receipt and Red Hat, at its option, will replace it or refund the money you paid for the media. To the maximum extent permitted under applicable law, under no circumstances will Red Hat, its affiliates, any Red Hat authorized distributor, or the licensor of any component provided to you under this EULA be liable to you for any incidental or consequential damages, including lost profits or lost savings arising out of the use or inability to use the Programs or any component, even if Red Hat, its affiliates, an authorized distributor, and/or licensor has been advised of the possibility of such damages. In no event shall Red Hat's or its affiliates' liability, an authorized distributor's liability or the liability of the licensor of a component provided to you under this EULA exceed the amount that you paid to Red Hat for the media under this EULA.
5. Export Control. As required by the laws of the United States and other countries, you represent and warrant that you: (a) understand that the Programs and their components may be subject to export controls under the U.S. Commerce Department's Export Administration Regulations (EAR (b) are not located in a prohibited destination country under the EAR or U.S. sanctions regulations (currently Cuba, Iran, Iraq, North Korea, Sudan and Syria, subject to change as posted by the United States government); (c) will not export, re-export, or transfer the Programs to any prohibited destination, persons or entities on the U.S. Bureau of Industry and Security Denied Parties List or Entity List, or the U.S. Office of Foreign Assets Control list of Specially Designated Nationals and Blocked Persons, or any similar lists maintained by other countries, without the necessary export license(s) or authorizations(s); (d) will not use or transfer the Programs for use in connection with any nuclear, chemical or biological weapons, missile technology, or military end-uses where prohibited by an applicable arms embargo, unless authorized by the relevant government agency by regulation or specific license; (e) understand and agree that if you are in the United States and export or transfer the Programs to eligible end users, you will, to the extent required by EAR Section 740.17(e), submit semi-annual reports to the Commerce Department's Bureau of Industry and Security, which include the name and address (including country) of each transferee; and (f) understand that countries including the United States may restrict the import, use, or export of encryption products (which may include the Programs and the components) and agree that you shall be solely responsible for compliance with any such import, use, or export restrictions.
6. Third Party Programs. Red Hat may distribute third party software programs with the Programs that are not part of the Programs. These third party software programs are not required to run the Programs, are provided as a convenience to you, and are subject to their own license terms. The license terms either accompany the third party software programs or can be viewed at http://www.redhat.com/licenses/thirdparty/eula.html. If you do not agree to abide by the applicable license terms for the third party software programs, then you may not install them. If you wish to install the third party software programs on more than one system or transfer the third party software programs to another party, then you must contact the licensor of the applicable third party software programs.
7. General. If any provision of this EULA is held to be unenforceable, the enforceability of the remaining provisions shall not be affected. Any claim, controversy or dispute arising under or relating to this EULA shall be governed by the laws of the State of New York and of the United States, without regard to any conflict of laws provisions. The rights and obligations of the parties to this EULA shall not be governed by the United Nations Convention on the International Sale of Goods.
Copyright (c) 2013 Red Hat, Inc. All rights reserved. Red Hat, JBoss and the JBoss logo are registered trademarks of Red Hat, Inc. All other trademarks are the property of their respective owners.
press 1 to continue, 2 to quit, 3 to redisplay.
1

Select the installation path:  [/opt/jboss-eap/EAP-6.4.0]
/opt/jboss-eap/eap6
press 1 to continue, 2 to quit, 3 to redisplay.
1


Select the packs you want to install:
1    [x] [Required]      [Red Hat JBoss Enterprise Application Platform] (542.89 KB)
2    [x]                 [AppClient] (34.24 KB)
3    [x] [Required]      [Bin] (10.99 MB)
4    [x] [Required]      [Bundles] (1.01 MB)
5    [x]                 [Docs] (4.75 MB)
6    [x] [Required]      [Domain] (125.56 KB)
7    [x] [Required]      [Domain Shell Scripts] (17.35 KB)
8    [x] [Required]      [Modules] (147.01 MB)
9    [x] [Required]      [Standalone] (152.77 KB)
10   [x] [Required]      [Standalone Shell Scripts] (14.16 KB)
11   [x] [Required]      [Welcome Content] (2.11 MB)
12   [x]                 [Red Hat JBoss Enterprise Application Platform Natives] (8 KB)
13   [x]                 [Native RHEL7 x86_64] (76 KB)
14   [x]                 [Native Utils RHEL7 x86_64] (53.04 KB)
15   [x]                 [Native Webserver RHEL7 x86_64] (254.97 KB)
Total Size Required: 167.11 MB
Press 0 to confirm your selections
Please select which packs you want to install
0
Pack Selection Done
press 1 to continue, 2 to quit, 3 to redisplay.
1

Create an administrative user
This user will be added to the host container's management realm for administrative purposes. It can be used to access the management console, the management CLI or other applications secured in this realm.

The password must be at least eight characters long, with one alphabetic character, one digit, and one non-alphanumeric character not including &.

Admin username: [admin]
admin

Admin password: []
Passw0rd$
Confirm admin password: [*********]
Passw0rd$
press 1 to continue, 2 to quit, 3 to redisplay.
1

Quickstarts
Red Hat JBoss Enterprise Application Platform comes with a series of quickstart examples designed to help users begin writing applications using the Java EE 6 technologies. Would you like to install quickstarts?
0  [x] No
1  [ ] Yes
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

Socket Bindings
Configure the socket bindings for Red Hat JBoss Enterprise Application Platform.

Select Port Configuration:
0  [x] Use the default port bindings for standalone and domain modes.
1  [ ] Configure an offset for all default port bindings.
2  [ ] Configure custom port bindings.
Input Selection:
0



If this computer is using a pure IPv6 configuration, please check the box below.
  [ ] Enable pure IPv6 configuration
Input 1 to select, 0 to deselect:
0
press 1 to continue, 2 to quit, 3 to redisplay.
1

Server Launch
Choose server startup mode:
0  [x] Don't start the server
1  [ ] Standalone Mode
2  [ ] Domain Mode
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

Logging Options

Configure the logging levels for Red Hat JBoss Enterprise Application Platform?
0  [x] No
1  [ ] Yes
Input Selection:
0


press 1 to continue, 2 to quit, 3 to redisplay.
1

Configure runtime environment
There are several additional options for configuring Red Hat JBoss Enterprise Application Platform now that the server has been installed. Each option can be individually chosen, and will be configured in the order displayed upon pressing next. Would you like to do this now?
0  [x] Perform default configuration
1  [ ] Perform advanced configuration
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

[ Starting to unpack ]
[ Processing package: Red Hat JBoss Enterprise Application Platform (1/15) ]
[ Processing package: AppClient (2/15) ]
[ Processing package: Bin (3/15) ]
[ Processing package: Bundles (4/15) ]
[ Processing package: Docs (5/15) ]
[ Processing package: Domain (6/15) ]
[ Processing package: Domain Shell Scripts (7/15) ]
[ Processing package: Modules (8/15) ]
[ Processing package: Standalone (9/15) ]
[ Processing package: Standalone Shell Scripts (10/15) ]
[ Processing package: Welcome Content (11/15) ]
[ Processing package: Red Hat JBoss Enterprise Application Platform Natives (12/15) ]
[ Processing package: Native RHEL7 x86_64 (13/15) ]
[ Processing package: Native Utils RHEL7 x86_64 (14/15) ]
[ Processing package: Native Webserver RHEL7 x86_64 (15/15) ]
[ Unpacking finished ]
[ Starting processing ]
Starting process Logging installation information (1/4)
IzPack variable state written to /opt/jboss-eap/eap6/installation/InstallationLog.txt
Starting process Adding temporary admin user (2/4)
Exit code: 0
Command completed successfully.
Starting process Adding admin user (3/4)
Exit code: 0
Command completed successfully.
Starting process Unpacking natives (4/4)
Command success: cp -rP /opt/jboss-eap/eap6/jboss-eap-6.4/modules /opt/jboss-eap/eap6
Command success: cp /opt/jboss-eap/eap6/jboss-eap-6.4/SHA256SUM /opt/jboss-eap/eap6
Unpacking complete.
Create shortcuts in the Start-Menu (y/n) [y]:n
Installation has completed successfully.
Application installed on /opt/jboss-eap/eap6
Would you like to generate an automatic installation script and properties file? (y/n) [n]:
[ Console installation done ]
```

Verificamos el despliegue de la instalcion examinando el folder
```
[jboss-eap@jboss81 ~]$ ll /opt/jboss-eap/eap6/
total 404
drwxrwxr-x. 3 jboss-eap jboss-eap     27 Apr  6 22:38 appclient
drwxrwxr-x. 4 jboss-eap jboss-eap   4096 Apr  6 22:38 bin
drwxrwxr-x. 3 jboss-eap jboss-eap     20 Apr  6 22:38 bundles
drwxrwxr-x. 5 jboss-eap jboss-eap     52 Apr  6 22:38 docs
drwxrwxr-x. 5 jboss-eap jboss-eap     50 Apr  6 22:38 domain
drwxrwxr-x. 2 jboss-eap jboss-eap   4096 Apr  6 22:38 icons
drwxrwxr-x. 2 jboss-eap jboss-eap     60 Apr  6 22:38 installation
-rw-rw-r--. 1 jboss-eap jboss-eap    419 Mar 27  2015 JBossEULA.txt
-rw-rw-r--. 1 jboss-eap jboss-eap 363815 Mar 27  2015 jboss-modules.jar
-rw-rw-r--. 1 jboss-eap jboss-eap  26530 Mar 27  2015 LICENSE.txt
drwxrwxr-x. 3 jboss-eap jboss-eap     20 Apr  6 22:38 modules
-rw-rw-r--. 1 jboss-eap jboss-eap   1193 Apr  6 22:38 SHA256SUM
drwxrwxr-x. 6 jboss-eap jboss-eap     68 Apr  6 22:38 standalone
drwxrwxr-x. 2 jboss-eap jboss-eap     29 Apr  6 22:38 Uninstaller
-rw-rw-r--. 1 jboss-eap jboss-eap     66 Mar 27  2015 version.txt
drwxrwxr-x. 4 jboss-eap jboss-eap    158 Apr  6 22:38 welcome-content
```

Desde ese mismo terminal, podemos iniciar la instancia (recuerde cambiar la IP a su instancia personal)

```
[jboss-eap@jboss81 ~]$ /opt/jboss-eap/eap6/bin/standalone.sh -b 192.168.100.181 -bmanagement 192.168.100.181
```

En otro terminal, como root, verificamos los puertos abiertos por el proceso java, no cierre el primer terminal porque este ejecuta la instancia en vivo
```
[root@jboss81 ~]# yum install -y net-tools  ^C
[root@jboss81 ~]# netstat -antup | grep LISTEN | grep java
tcp        0      0 192.168.100.181:9990    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:9999    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:8080    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:4447    0.0.0.0:*               LISTEN      3515/java
```

Por lo tanto debemos abrir permanente los puertos del firewall
```
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9990/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9999/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=8080/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=4447/tcp
success
[root@jboss81 ~]# firewall-cmd --reload
success
```

Ahora podemos abrir un navegador e intentar conectarnos a la plataforma http://192.168.100.1X1:9990 con el usuario y contraseña de instalacion admin/Passw0rd$

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss01.png?raw=true"></p>

Tambien podemos ver la aplicacion defualt de jboss en la urlhttp://192.168.100.1X1:8080

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss02.png?raw=true"></p>

Recuerde que la instancia permanecera activa mientras el terminal de linux con el usuario jboss-eap este activo, para efectos de reemplazo de instancia a una version superior, detendremos ese proceso con CONTROL+C
```

^C
16:07:55,958 INFO  [org.apache.coyote.http11.Http11Protocol] (MSC service thread 1-2) JBWEB003075: Coyote HTTP/1.1 pausing on: http-/192.168.100.181:8080
16:07:55,958 INFO  [org.apache.coyote.http11.Http11Protocol] (MSC service thread 1-2) JBWEB003077: Coyote HTTP/1.1 stopping on : http-/192.168.100.181:8080
16:07:55,961 INFO  [org.apache.catalina.core] (MSC service thread 1-1) JBWEB001079: Container org.apache.catalina.core.ContainerBase.[jboss.web].[default-host].[/] has not been started
16:07:55,962 INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-1) JBAS010409: Unbound data source [java:jboss/datasources/ExampleDS]
16:07:55,984 INFO  [org.jboss.as] (MSC service thread 1-1) JBAS015950: JBoss EAP 6.4.0.GA (AS 7.5.0.Final-redhat-21) stopped in 43ms
```

De la misma manera el terminal con el usuario root, podemos verificar que el sistema ya no publica en los puertos de java
```
[root@jboss81 ~]# netstat -antup | grep LISTEN | grep java
```

Para implementar una nueva instancia sobre JBoss 7.4 vamos a reutilizar la infraestructura anterior pero ahora en la ruta /opt/jboss-eap/eap7, sin embargo segun la documentacion de Red Hat Jboss 7.4 este solo funciona con Java jdk 1.8 no 1.7, para ellos primero debemos instalarlo
```
[root@jboss81 ~]# yum search java | grep jdk
java-1.6.0-openjdk.x86_64 : OpenJDK Runtime Environment
java-1.6.0-openjdk-devel.x86_64 : OpenJDK Development Environment
java-1.7.0-openjdk.x86_64 : OpenJDK Runtime Environment
java-1.7.0-openjdk-devel.x86_64 : OpenJDK Development Environment
java-1.7.0-openjdk-headless.x86_64 : The OpenJDK runtime environment without
java-1.8.0-openjdk.i686 : OpenJDK Runtime Environment 8
java-1.8.0-openjdk.x86_64 : OpenJDK Runtime Environment 8
java-1.8.0-openjdk-devel.i686 : OpenJDK Development Environment 8
java-1.8.0-openjdk-devel.x86_64 : OpenJDK Development Environment 8
java-1.8.0-openjdk-headless.i686 : OpenJDK Headless Runtime Environment 8
java-1.8.0-openjdk-headless.x86_64 : OpenJDK Headless Runtime Environment 8
java-11-openjdk.i686 : OpenJDK Runtime Environment 11
java-11-openjdk.x86_64 : OpenJDK Runtime Environment 11
java-11-openjdk-devel.i686 : OpenJDK Development Environment 11
java-11-openjdk-devel.x86_64 : OpenJDK Development Environment 11
java-11-openjdk-headless.i686 : OpenJDK Headless Runtime Environment 11
java-11-openjdk-headless.x86_64 : OpenJDK Headless Runtime Environment 11
ldapjdk.noarch : The Mozilla LDAP Java SDK
[root@jboss81 ~]# yum install -y java-1.8.0-openjdk.x86_64
```

Por default el ultimo java es el que se configura automaticamente, sin embargo podemos seleccionar si deseamos cambiar entre la version 1.7 o 1.8 con el comando
```
[root@jboss81 ~]# /usr/sbin/alternatives --config java

There are 2 programs which provide 'java'.

  Selection    Command
-----------------------------------------------
   1           java-1.7.0-openjdk.x86_64 (/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.261-2.6.22.2.el7_8.x86_64/jre/bin/java)
*+ 2           java-1.8.0-openjdk.x86_64 (/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.262.b10-1.el7.x86_64/jre/bin/java)

Enter to keep the current selection[+], or type selection number: 2

[root@jboss81 ~]# java -version
openjdk version "1.8.0_262"
OpenJDK Runtime Environment (build 1.8.0_262-b10)
OpenJDK 64-Bit Server VM (build 25.262-b10, mixed mode)
```

Ahora que tenemos el java 1.8 como default, descargamos el instalador de jboss 7.4
```
[root@jboss81 ~]# cd /tmp
[root@jboss81 tmp]# wget ftp://192.168.100.203/jboss/jboss-eap-7.4.0-installer.jar
100%[===========================================>] 243,781,275  751MB/s   in 0.3s
[root@jboss81 tmp]# cd
```

Como los demas requisitos se van a reutilizar de la instalacion anterior, solo resta ejecutar el nuevo despliegue de la instancia desde el terminal del usuario jboss-eap
```
[jboss-eap@jboss81 ~]$ java -jar /tmp/jboss-eap-7.4.0-installer.jar
Select your language below :
0: English
1: 中文
2: Deutsch
3: français
4: 日本語
5: português
6: español
Please choose [0] :
0
END USER LICENSE AGREEMENT
 RED HAT JBOSS(r) MIDDLEWARE(tm)
PLEASE READ THIS END USER LICENSE AGREEMENT CAREFULLY BEFORE USING SOFTWARE FROM RED HAT. BY USING RED HAT SOFTWARE, YOU SIGNIFY YOUR ASSENT TO AND ACCEPTANCE OF THIS END USER LICENSE AGREEMENT AND ACKNOWLEDGE YOU HAVE READ AND UNDERSTAND THE TERMS. AN INDIVIDUAL ACTING ON BEHALF OF AN ENTITY REPRESENTS THAT HE OR SHE HAS THE AUTHORITY TO ENTER INTO THIS END USER LICENSE AGREEMENT ON BEHALF OF THAT ENTITY. IF YOU DO NOT ACCEPT THE TERMS OF THIS AGREEMENT, THEN YOU MUST NOT USE THE RED HAT SOFTWARE. THIS END USER LICENSE AGREEMENT DOES NOT PROVIDE ANY RIGHTS TO RED HAT SERVICES SUCH AS SOFTWARE MAINTENANCE, UPGRADES OR SUPPORT. PLEASE REVIEW YOUR SERVICE OR SUBSCRIPTION AGREEMENT(S) THAT YOU MAY HAVE WITH RED HAT OR OTHER AUTHORIZED RED HAT SERVICE PROVIDERS REGARDING SERVICES AND ASSOCIATED PAYMENTS.
This end user license agreement (EULA) governs the use of the Red Hat JBoss Middleware and any related updates, source code, appearance, structure and organization (the Programs), regardless of the delivery mechanism.
1. License Grant.  Subject to the following terms, Red Hat, Inc. (Red Hat) grants to you a perpetual, worldwide license to the Programs (each of which may include multiple software components) pursuant to the GNU Lesser General Public License v. 2.1. With the exception of certain image files identified in Section 2 below, each software component is governed by a license that permits you to run, copy, modify, and redistribute (subject to certain obligations in some cases) the software component. This EULA pertains solely to the Programs and does not limit your rights under, or grant you rights that supersede, the license terms applicable to any particular component.
2. Intellectual Property Rights.  The Programs and each of their components are owned by Red Hat and other licensors and are protected under copyright law and under other laws as applicable. Title to the Programs and any component, or to any copy, modification, or merged portion shall remain with Red Hat and other licensors, subject to the applicable license. The JBoss trademark, Red Hat trademark, the individual Program trademarks, and the Shadowman logo are registered trademarks of Red Hat and its affiliates in the U.S. and other countries. This EULA does not permit you to distribute the Programs using Red Hat's trademarks, regardless of whether they have been modified. You may make a commercial redistribution of the Programs only if (a) permitted under a separate written agreement with Red Hat authorizing such commercial redistribution or (b) you remove and replaced all occurrences of Red Hat trademarks and logos. Modifications to the software may corrupt the Programs. You should read the information found at http://www.redhat.com/about/corporate/trademark/ before distributing a copy of the Programs.
3. Limited Warranty.  Except as specifically stated in this Section 3, a separate agreement with Red Hat, or a license for a particular component, to the maximum extent permitted under applicable law, the Programs and the components are provided and licensed as is without warranty of any kind, expressed or implied, including the implied warranties of merchantability, non-infringement or fitness for a particular purpose. Red Hat warrants that the media on which the Programs and the components are provided will be free from defects in materials and manufacture under normal use for a period of 30 days from the date of delivery to you. Neither Red Hat nor its affiliates warrant that the functions contained in the Programs will meet your requirements or that the operation of the Programs will be entirely error free, appear or perform precisely as described in the accompanying documentation, or comply with regulatory requirements. This warranty extends only to the party that purchases subscription services for the Programs from Red Hat and/or its affiliates or a Red Hat authorized distributor.
4. Limitation of Remedies and Liability.  To the maximum extent permitted by applicable law, your exclusive remedy under this EULA is to return any defective media within 30 days of delivery along with a copy of your payment receipt and Red Hat, at its option, will replace it or refund the money you paid for the media. To the maximum extent permitted under applicable law, under no circumstances will Red Hat, its affiliates, any Red Hat authorized distributor, or the licensor of any component provided to you under this EULA be liable to you for any incidental or consequential damages, including lost profits or lost savings arising out of the use or inability to use the Programs or any component, even if Red Hat, its affiliates, an authorized distributor, and/or licensor has been advised of the possibility of such damages. In no event shall Red Hat's or its affiliates' liability, an authorized distributor's liability or the liability of the licensor of a component provided to you under this EULA exceed the amount that you paid to Red Hat for the media under this EULA.
5. Export Control. As required by the laws of the United States and other countries, you represent and warrant that you: (a) understand that the Programs and their components may be subject to export controls under the U.S. Commerce Department's Export Administration Regulations (EAR (b) are not located in a prohibited destination country under the EAR or U.S. sanctions regulations (currently Cuba, Iran, Iraq, North Korea, Sudan and Syria, subject to change as posted by the United States government); (c) will not export, re-export, or transfer the Programs to any prohibited destination, persons or entities on the U.S. Bureau of Industry and Security Denied Parties List or Entity List, or the U.S. Office of Foreign Assets Control list of Specially Designated Nationals and Blocked Persons, or any similar lists maintained by other countries, without the necessary export license(s) or authorizations(s); (d) will not use or transfer the Programs for use in connection with any nuclear, chemical or biological weapons, missile technology, or military end-uses where prohibited by an applicable arms embargo, unless authorized by the relevant government agency by regulation or specific license; (e) understand and agree that if you are in the United States and export or transfer the Programs to eligible end users, you will, to the extent required by EAR Section 740.17(e), submit semi-annual reports to the Commerce Department's Bureau of Industry and Security, which include the name and address (including country) of each transferee; and (f) understand that countries including the United States may restrict the import, use, or export of encryption products (which may include the Programs and the components) and agree that you shall be solely responsible for compliance with any such import, use, or export restrictions.
6. Third Party Programs. Red Hat may distribute third party software programs with the Programs that are not part of the Programs. These third party software programs are not required to run the Programs, are provided as a convenience to you, and are subject to their own license terms. The license terms either accompany the third party software programs or can be viewed at http://www.redhat.com/licenses/thirdparty/eula.html. If you do not agree to abide by the applicable license terms for the third party software programs, then you may not install them. If you wish to install the third party software programs on more than one system or transfer the third party software programs to another party, then you must contact the licensor of the applicable third party software programs.
7. General. If any provision of this EULA is held to be unenforceable, the enforceability of the remaining provisions shall not be affected. Any claim, controversy or dispute arising under or relating to this EULA shall be governed by the laws of the State of New York and of the United States, without regard to any conflict of laws provisions. The rights and obligations of the parties to this EULA shall not be governed by the United Nations Convention on the International Sale of Goods.
Copyright (c) 2013 Red Hat, Inc. All rights reserved. Red Hat, JBoss and the JBoss logo are registered trademarks of Red Hat, Inc. All other trademarks are the property of their respective owners.
press 1 to continue, 2 to quit, 3 to redisplay.
1

Select the installation path:  [/opt/jboss-eap/EAP-7.4.0]
/opt/jboss-eap/eap7
press 1 to continue, 2 to quit, 3 to redisplay.
1


Select the packs you want to install:
1    [x] [Required]      [Red Hat JBoss Enterprise Application Platform] (33.15 MB)
2    [x]                 [AppClient] (31.93 KB)
3    [x]                 [Docs] (19.94 MB)
4    [x] [Required]      [Modules] (195.61 MB)
5    [x] [Required]      [Welcome Content] (2.1 MB)
Total Size Required: 250.83 MB
Press 0 to confirm your selections
Please select which packs you want to install
0
Pack Selection Done
press 1 to continue, 2 to quit, 3 to redisplay.
1

Create an Administrative User
This user will be added to the host container's management realm for administrative purposes. It can be used to access the management console, the management CLI, or other applications secured in this realm.

For minimal security, the password should be at least eight characters long, with one alphabetic character, one digit, and one non-alphanumeric symbol excluding "&".

Admin username: [admin]
admin

Admin password: []
Passw0rd$
Confirm admin password: [*********]
Passw0rd$
press 1 to continue, 2 to quit, 3 to redisplay.
1

[ Starting to unpack ]
[ Processing package: Red Hat JBoss Enterprise Application Platform (1/5) ]
[ Processing package: AppClient (2/5) ]
[ Processing package: Docs (3/5) ]
[ Processing package: Modules (4/5) ]
[ Processing package: Welcome Content (5/5) ]
[ Unpacking finished. ]

Configure Runtime Environment
There are several additional options for configuring Red Hat JBoss Enterprise Application Platform now that the server has been installed. Each option can be individually chosen, and will be configured in the order displayed upon pressing "Next". What would you like to do now?
0  [x] Perform default configuration
1  [ ] Perform advanced configuration
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

[ Starting processing ]
Starting process Logging installation information (1/3)
IzPack variable state written to /opt/jboss-eap/eap7/installation/InstallationLog.txt
Starting process Adding admin user (2/3)
Starting process Cleanup extraneous folders and tepmorary files (3/3)

Create shortcuts in the start menu (y/n) [y]:

Select a program group for the shortcuts: [JBoss Platform]:

[ Creating shortcuts ....... ]
Installation has completed successfully.
Application installed on /opt/jboss-eap/eap7

Would you like to generate an automatic installation script and properties file? (y/n) [n]:

[ Console installation done ]
```

En el mismo terminal del usuario jboss-eap ejecutamos el script de inicio de instancia(recuerde cambiar la IP a su propia instancia)
```
[jboss-eap@jboss81 ~]$ /opt/jboss-eap/eap7/bin/standalone.sh -b 192.168.100.181 -bmanagement 192.168.100.181
```

Como los puertos de jboss y el firewall son los mismos del ejercicio anterior, abra directamente la consola de JBoss y valide el acceso con el usuario admin y clave Passw0rd$ en el url http://192.168.100.181:9990

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss03.png?raw=true"></p>

Tambien puede valiar el deployment default en http://192.168.100.181:8080

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss04.png?raw=true"></p>

Podemos revisar algunos componentes de la instancia, por ejemplo en la seccion RUNTIME > Instancia jbossX1 > status podemos ver la version de Java con la que esta funcionando la instancia

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss05.png?raw=true"></p>

Por requerimiento del administrador de acplicaciones debemos reemplazar esa version de java por una entregada por IBM en la ruta ftp://192.168.100.203/jboss/java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64.rpm

Para cumplir este requerimiento, usamos un terminal root al servidor jbossX1 para instalar y jabilitar el nuevo java
```
[root@jboss81 ~]# yum install -y ftp://192.168.100.203/jboss/java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64.rpm
[root@jboss81 ~]# /usr/sbin/alternatives --config java
There are 3 programs which provide 'java'.

  Selection    Command
-----------------------------------------------
   1           java-1.7.0-openjdk.x86_64 (/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.261-2.6.22.2.el7_8.x86_64/jre/bin/java)
*+ 2           java-1.8.0-openjdk.x86_64 (/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.262.b10-1.el7.x86_64/jre/bin/java)
   3           /usr/lib/jvm/java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64/jre/bin/java

Enter to keep the current selection[+], or type selection number: 3
[root@jboss81 ~]# java -version
java version "1.8.0_351"
Java(TM) SE Runtime Environment (build 8.0.7.20 - pxa6480sr7fp20-20221020_01(SR7 FP20))
IBM J9 VM (build 2.9, JRE 1.8.0 Linux amd64-64-Bit Compressed References 20220929_37824 (JIT enabled, AOT enabled)
OpenJ9   - 02180fe
OMR      - 48fc32a
IBM      - bf759bf)
JCL - 20220922_01 based on Oracle jdk8u351-b10
```

Podemos ir a terminal donde la instancia de jboss esta funcionando y cerramos el proceso con CONTROL+C y volvemos a ejecutar el comando 
```
[jboss-eap@jboss81 ~]$ /opt/jboss-eap/eap7/bin/standalone.sh -b 192.168.100.181 -bmanagement 192.168.100.181
```

Actualizamos el navegador de la consola de jboss y verificamos de nuevo el status

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss06.png?raw=true"></p>

<h3><strong>Laboratorio 01</strong></h3>
<br>En su sistema jbossX1 donde X es su numero de alumno:
<br>- Implemente la instancia de JBoss 6.4
<br>- Detenga la instancia de jboss 6.4 e implemente la instancia de JBoss 7.4
<br>- Instale el java disponible en ftp://192.168.100.203/jboss/java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64.rpm y valide que su instancia de JBoss 7.4 trabaje con el JVM de IBM
<br>- Intente intercalar la ejecucion de las instancia 6.4 y 7.4 y valide su funcionamiento
<br>


<strong><h3>## Implementar JBoss EAP como servicio del sistema operativo</h3></strong>

Para la implementacion de este ejercicio vamos a usar el sistema jbossX2 con IP 192.168.100.1X2, como vamos a implementar el sistema JBoss 7.4 se recomienda instalar el Java JDK 1.8, usando el usuario root
```
[root@jboss82 ~]# yum search java | grep 1.8
java-1.8.0-openjdk.i686 : OpenJDK Runtime Environment 8
java-1.8.0-openjdk.x86_64 : OpenJDK Runtime Environment 8
java-1.8.0-openjdk-devel.i686 : OpenJDK Development Environment 8
java-1.8.0-openjdk-devel.x86_64 : OpenJDK Development Environment 8
java-1.8.0-openjdk-headless.i686 : OpenJDK Headless Runtime Environment 8
java-1.8.0-openjdk-headless.x86_64 : OpenJDK Headless Runtime Environment 8
[root@jboss82 ~]# yum install -y java-1.8.0-openjdk.x86_64
```

Creamos el usuario jboss-eap para la ejecucion de los procesos java
```
[root@jboss82 ~]# useradd -u 2048 -d /opt/jboss-eap jboss-eap
[root@jboss82 ~]# echo redhat |  passwd jboss-eap --stdin
```

Descargamos el instalador de JBoss 7.4 pero en formato ZIP desde el ftp del salon
```
[root@jboss82 ~]# yum install -y zip unzip net-tools wget
[root@jboss82 ~]# cd /tmp
[root@jboss82 tmp]# wget ftp://192.168.100.203/jboss/jboss-eap-7.4.0.zip
100%[===========================================>] 220,377,044  616MB/s   in 0.3s
[root@jboss82 tmp]# cd
```

Ahora cambiamos al usuario jboss-eap y descomprimimos el instalador de jboss en zip
```
[root@jboss82 ]# su - jboss-eap
[jboss-eap@jboss82 ~]$ cd /opt/jboss-eap/
[jboss-eap@jboss82 ~]$ unzip /tmp/jboss-eap-7.4.0.zip
[jboss-eap@jboss82 ~]$ mv jboss-eap-7.4/* .
[jboss-eap@jboss82 ~]$ mv jboss-eap-7.4/.installation/ .
[jboss-eap@jboss82 ~]$ mv jboss-eap-7.4/.well-known/ .
[jboss-eap@jboss82 ~]$ rmdir jboss-eap-7.4/
[jboss-eap@jboss82 ~]$ ll
total 528
drwxr-xr-x. 3 jboss-eap jboss-eap     27 Jun 23  2021 appclient
drwxr-xr-x. 4 jboss-eap jboss-eap   4096 Jun 23  2021 bin
drwxr-xr-x. 5 jboss-eap jboss-eap     52 Jun 23  2021 docs
drwxr-xr-x. 4 jboss-eap jboss-eap     38 Jun 23  2021 domain
-rw-r--r--. 1 jboss-eap jboss-eap    419 Jun 23  2021 JBossEULA.txt
-rw-r--r--. 1 jboss-eap jboss-eap 496975 Jun 23  2021 jboss-modules.jar
-rw-r--r--. 1 jboss-eap jboss-eap  26530 Jun 23  2021 LICENSE.txt
drwxr-xr-x. 3 jboss-eap jboss-eap     44 Jun 23  2021 migration
drwxr-xr-x. 3 jboss-eap jboss-eap     20 Jun 23  2021 modules
drwxr-xr-x. 6 jboss-eap jboss-eap     68 Jun 23  2021 standalone
-rw-r--r--. 1 jboss-eap jboss-eap     65 Jun 23  2021 version.txt
drwxr-xr-x. 4 jboss-eap jboss-eap    158 Jun 23  2021 welcome-content
```

Creamos un usuario admin para la instancia
```
[jboss-eap@jboss82 ~]$ bin/add-user.sh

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

Ahora con un terminal root, vamos a crear el servicio jboss como parte del sistema operativo
```
[root@jboss82 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap.conf /etc/default/
[root@jboss82 ~]# cp /opt/jboss-eap/bin/init.d/jboss-eap-rhel.sh /etc/init.d/
[root@jboss82 ~]# vi /etc/default/jboss-eap.conf
JBOSS_HOME="/opt/jboss-eap"
JBOSS_USER=jboss-eap
JBOSS_MODE=standalone
JBOSS_CONFIG=standalone.xml
STARTUP_WAIT=60
SHUTDOWN_WAIT=60
JBOSS_CONSOLE_LOG="/var/log/jboss-eap/console.log"
[root@jboss82 ~]# chmod +x /etc/init.d/jboss-eap-rhel.sh
[root@jboss82 ~]# chkconfig --add jboss-eap-rhel.sh
[root@jboss82 ~]# systemctl daemon-reload
[root@jboss82 ~]# systemctl enable jboss-eap-rhel.sh
[root@jboss82 ~]# chkconfig jboss-eap-rhel.sh on
[root@jboss82 ~]# systemctl start jboss-eap-rhel
[root@jboss82 ~]# systemctl status jboss-eap-rhel
```

Abrimos los mismos puertos del firewall
```
[root@jboss82 ~]# firewall-cmd --permanent --add-port=9990/tcp
success
[root@jboss82 ~]# firewall-cmd --permanent --add-port=9999/tcp
success
[root@jboss82 ~]# firewall-cmd --permanent --add-port=8080/tcp
success
[root@jboss81 ~]# firewall-cmd --reload
success
```
Podemos validar que el servicio inicia solo con el sistema operativo al reiniciar el sistema
```
[root@jboss82 ~]# init 6
[root@jboss82 ~]# systemctl status jboss-eap-rhel
[root@jboss82 ~]# top -u jboss-eap -b -n 1
[root@jboss82 ~]# netstat -antup | grep LISTEN | grep java
tcp        0      0 127.0.0.1:8443          0.0.0.0:*               LISTEN      1731/java
tcp        0      0 127.0.0.1:9990          0.0.0.0:*               LISTEN      1731/java
tcp        0      0 127.0.0.1:8080          0.0.0.0:*               LISTEN      1731/java
```

Vemos que la instancia esta funcionando sobre la IP 127.0.0.1, con el jboss-cli podemos reconfigurarla para que ahora escuche sobre la IP de gestion 192.168.100.1X2, al reiniciar el servicio es normal que se desconecte la sesion de jboss-cli porque estamos cambiando de IP
```
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh -c
[standalone@localhost:9990 /] /interface=public/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@localhost:9990 /] /interface=management/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@localhost:9990 /] reload
Failed to establish connection in 6024ms

[disconnected /] exit
```

Ahora puede gestionar la instancia de JBoss por el url http://192.168.100.1X2:9990 con las credenciales admin/Passw0rd$

<h3><strong>Laboratorio 02</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Implemente la instancia de JBoss 7.4 usando el instalador ZIP
<br>- La instancia debe estar configurada para funcionar con la IP 192.168.100.1X2
<br>- La instancia debera iniciar automaticamente con el sistema operativo

<strong><h3>## Customizando parametros de instancia</h3></strong>
Usando un terminal de root, examinamos el log de inicio de la instancia previamente configurada en su servidor jbossX2
```
[root@jboss82 ~]# cat /var/log/jboss-eap/console.log | grep --color JAVA_OPTS
  JAVA_OPTS:  -server -verbose:gc -Xloggc:"/opt/jboss-eap/standalone/log/gc.log" -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=3M -XX:-TraceClassUnloading -Xms4303m -Xmx4303m -XX:MetaspaceSize=96M -XX:MaxMetaspaceSize=256m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true
```

Valide los parametros de opciones de JAVA que afecta a toda la instancia, estos son algunos conceptos:

-Xms - Esta opción es para definir el tamaño de pila inicial para JVM, por ejemplo,Xms2048m lo que significa que un tamaño de pila inicial de JVM es de 2 GB aproximadamente. Entonces, cuando se inicia una JVM, la memoria del montón será así de grande. ¡Sorprendentemente sí! Esto se lleva a cabo para evitar el cambio de tamaño durante el inicio y mejorar el tiempo de inicio de JVM.

<p>-Xmx - Esta opción es para definir el tamaño máximo de pila de JVM, por ejemplo,Xmx2048m lo que significa que el tamaño máximo de almacenamiento dinámico de JVM será solo de 2 GB.

<p>-XX:MetaspaceSize: Tamaño inicial del espacio Metaspace, si no se establece, el valor predeterminado es 20.79M, este tamaño inicial es el umbral que activa el primer GC completo de Metaspace, por ejemplo -XX: MetaspaceSize = 256M

<p>-XX:MaxMetaspaceSize: El valor máximo de Metaspace, el tamaño no está limitado de forma predeterminada, pero se recomienda establecer el entorno en línea, por ejemplo -XX:MaxMetaspaceSize=256M

<p>-XX:MinMetaspaceFreeRatio: Relación inactiva mínima. Cuando se produce GC en Metaspace, se calculará la relación inactiva de Metaspace. Si la relación inactiva (espacio libre / tamaño actual de Metaspace) es menor que este valor, se activará la expansión de Metaspace. El valor predeterminado es 40, que es 40%, por ejemplo -XX: MinMetaspaceFreeRatio = 40

<p>-XX:MaxMetaspaceFreeRatio: Relación inactiva máxima. Cuando se produce GC en Metaspace, se calculará la relación inactiva de Metaspace. Si la relación inactiva (espacio libre / tamaño actual de Metaspace) es mayor que este valor, Metaspace se activará para liberar espacio. El valor predeterminado es 70, que es 70%, por ejemplo -XX: MaxMetaspaceFreeRatio = 70


Con un terminal como root, modifique el parametro de JAVA_OPTS en
```
[root@jboss82 ~]# vi /opt/jboss-eap/bin/standalone.conf
```

Para que Xms sea 2048m y Xmx a 3072m y reinicie el servicio de jboss
```
[root@jboss82 ~]# systemctl restart jboss-eap-rhel
```

Vuelva a validar los parametros en el log
```
[root@jboss82 ~]# cat /var/log/jboss-eap/console.log | grep --color JAVA_OPTS
  JAVA_OPTS:  -server -verbose:gc -Xloggc:"/opt/jboss-eap/standalone/log/gc.log" -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=3M -XX:-TraceClassUnloading -Xms2048m -Xmx3072m -XX:MetaspaceSize=96M -XX:MaxMetaspaceSize=256m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true
```

Agregamos algunas configuraciones globales para la plataforma en la consola web en la seccion CONFIGURATION > SYSTEM PROPERTIES > VIEW > ADD

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss07.png?raw=true"></p>

Con el jboss-cli podemos validar esos parametros globales
```
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] ls /system-property=test01
value=1024

[standalone@192.168.100.182:9990 /] ls /system-property=test02
value=2048

[standalone@192.168.100.182:9990 /] ls /system-property=test03
value=3072
```

Tambien podemos crear nuevos parametros
```
[standalone@192.168.100.182:9990 /] /system-property=test04:add(value=32)
{"outcome" => "success"}

[standalone@192.168.100.182:9990 /] /system-property=test05:add(value=64)
{"outcome" => "success"}

[standalone@192.168.100.182:9990 /] /system-property=test06:add(value=128)
{"outcome" => "success"}
```

<h3><strong>Laboratorio 03</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Actualice los parametros Xms y Xmx manipulando el archivo .CONF respectivo
<br>- Agrege 3 parametros en el system properties via GUI
<br>- Agrege 3 parametros en el system properties via CLI
<br>- Reinicie su sistema y verifique que todas sus configuraciones son persistentes
<br>


<p><br><a href="jboss">volver</a></p>