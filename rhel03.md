# 3. Instalación de paquetes de software
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel006-0.png)

**Meta:**
  * Descargar, instalar, actualizar y administrar paquetería de software Red Hat.

**Objetivos:** 
  * Entender el proceso de registro de suscripción utilizando Red Hat Subscription Management (RHSM).
  * Revision de paquetes de software rpm.
  * Aprender a utilizar el utilitario dnf/yum para la gestión de paquetería de software.
  * Habilitar y des-habilitar repositorios locales de software.

**Secciones:**
  * Registrando sistemas vía Red Hat Subscription Manager (Teórico - Demostrativo)
  * Utilizando el gestor de paquetería dnf/yum (Teórico - Demostrativo)
  * Configurando repositorios locales con yum (Demostrativo)

**Laboratorio:**
  * Configurando repositorio local e instalando software.

# Registrando sistemas vía Red Hat Subscription Management (Teórico - Demostrativo)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar el registro de suscripciones en el portal de Red Hat.

# Red Hat Subscription Management y Red Hat Subscription Manager (Teórico - Demostración)
![RHSM01](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel007.png)
Red Hat Subscription Management le permite a los usuarios realizar un seguimiento de la calidad y consumo de sus suscripciones.

![RHSM02](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel008.png)
Red Hat Subscription-Manager el registro y uso de una suscripción es un proceso que consta de dos partes. Primero, registre el sistema, luego aplique la suscripción.

**1. Registro de suscripción**
```
[root@server ~]# subscription-manager register
Registering to: subscription.rhsm.redhat.com:443/subscription
Username: <username>
Password: ********
```
**2. Adjuntar la suscripción**
<br>Listar suscripciones disponibles, si se tienen mas de un tipo de suscripciones se puede utilizar el dato del Pool ID, para asociar una suscripciones en particular.
```
[root@server ~]# subscription-manager list --available
+-------------------------------------------+
    Available Subscriptions
+-------------------------------------------+
...
Subscription Name:   Red Hat Cloud Infrastructure, Premium (4 Sockets)
...
Pool ID: 123asdzxc123asdzxc123asdzxccvbnh
```
**Ajuntar suscripción automática**
```
[root@server ~]# subscription-manager attach --auto
```
**Ajuntar suscripción indicando el Pool ID especifico**
```
[root@server ~]# subscription-manager attach --pool=<POOL_ID>
```
**Verificar los repositorios habilitados por defecto**
```
[root@server ~]# subscription-manager repos --list | grep -B 2 Enabled.*1
Repo Name: Red Hat Enterprise Linux 9 for x86_64 - AppStream (RPMs)
Repo URL:  https://cdn.redhat.com/content/dist/rhel9/$releasever/x86_64/appstream/os
Enabled:   1
--
Repo Name: Red Hat Enterprise Linux 9 for x86_64 - BaseOS (RPMs)
Repo URL:  https://cdn.redhat.com/content/dist/rhel9/$releasever/x86_64/baseos/os
Enabled:   1
```
También podemos utilizar el siguiente comando:
```
[root@server ~]# subscription-manager repos --list-enabled
+----------------------------------------------------------+
    Available Repositories in /etc/yum.repos.d/redhat.repo
+----------------------------------------------------------+
Repo ID:   rhel-9-for-x86_64-appstream-rpms
Repo Name: Red Hat Enterprise Linux 9 for x86_64 - AppStream (RPMs)
Repo URL:  https://cdn.redhat.com/content/dist/rhel9/$releasever/x86_64/appstream/os
Enabled:   1

Repo ID:   rhel-9-for-x86_64-baseos-rpms
Repo Name: Red Hat Enterprise Linux 9 for x86_64 - BaseOS (RPMs)
Repo URL:  https://cdn.redhat.com/content/dist/rhel9/$releasever/x86_64/baseos/os
Enabled:   1
```
**Validar el registro automático vía dnf**
```
[root@server ~]# dnf clean all
[root@server ~]# dnf repolist
[root@server ~]# dnf repolist
repo id                                               repo name
rhel-9-for-x86_64-appstream-rpms                      Red Hat Enterprise Linux 9 for x86_64 - AppStream (RPMs)
rhel-9-for-x86_64-baseos-rpms                         Red Hat Enterprise Linux 9 for x86_64 - BaseOS (RPMs)
```

**Quitar registros de un sistema**
```
[root@server ~]# subscription-manager remove --all
[root@server ~]# subscription-manager unregister
[root@server ~]# subscription-manager clean
[root@server ~]# dnf clean all
```

# Revision de paquetes de software rpm.
**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Revisar paquetes de software de tipo rpm.

# Inspeccionar paquetes de software de tipo rpm (Teórico - Demostración)
El RPM Package Manager, originalmente desarrollado por Red Hat, ofrece una manera estándar de colocar software en paquetes para su distribución.Con los paquetes RPM, los administradores pueden realizar un seguimiento de los archivos que instala el paquete de software, los archivos que el paquete de
software elimina si lo desinstala, y verifica para garantizar que los paquetes de soporte estén presentes cuando lo instala. La información sobre los paquetes instalados se almacena en una base de datos de RPM local en su sistema. Todo el software proporcionado por Red Hat para Red Hat Enterprise Linux se ofrece como un paquete RPM.

**Formato de paquete rpm**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel006-1.png?raw=true"width="600" height="300"></p>

<br>
**El siguiente cuadro referencial indica en resumen la función de cada comando rpm**

| Directorio | Descripción |
| --- | --- |
| rpm -qa| Enumera todos los paquetes instalados.|
| rpm -qf| Determina que paquete proporciona el FILENAME.|
| rpm -q| Detalla la version del paquete instalado actualmente.|
| rpm -qi| Detalla información sobre el paquete. |
| rpm -ql| Enumera los archivos instalados por el paquete.|
| rpm -qc| Enumera los archivos de configuración instalados por el paquete.|
| rpm -qd| Enumera los documentos de configuración instalados por el paquete.|
| rpm -q --scripts| Enumera los scripts que instalo o elimino el paquete.|
| rpm -q --changelog| Enumera la información de registro de cambios del paquete.|

**Nota:** Si el paquete rpm aun no esta instalado puede utilizar la opción **p** con todos los comandos anteriores para inspeccionar un paquete antes de instalar.

**Ejemplos:**

Para listar todos los paquetes instalados:
```
# rpm -qa | head 
libgcc-11.3.1-2.1.el9.x86_64
linux-firmware-whence-20220708-127.el9.noarch
crypto-policies-20220815-1.git0fbe86f.el9.noarch
tzdata-2022d-1.el9_1.noarch
hwdata-0.348-9.5.el9.noarch
subscription-manager-rhsm-certificates-20220623-1.el9.noarch
libreport-filesystem-2.15.2-6.el9.noarch
dnf-data-4.12.0-4.el9.noarch
linux-firmware-20220708-127.el9.noarch
gawk-all-langpacks-5.1.0-6.el9.x86_64
...
```

Para listar que paquete instala este archivo
```
# rpm -qf /etc/ssh/sshd_config
openssh-server-8.7p1-24.el9_1.x86_64
```

Para listar la version de un paquete instalado
```
# rpm -q kernel
kernel-5.14.0-162.6.1.el9_1.x86_64
```

Para listar información de un paquete instalado
```
# rpm -qi openssh-server
Name        : openssh-server
Version     : 8.7p1
Release     : 24.el9_1
Architecture: x86_64
Install Date: Sun 19 Feb 2023 11:29:06 AM -05
Group       : Unspecified
Size        : 1081968
License     : BSD
Signature   : RSA/SHA256, Fri 23 Sep 2022 08:18:30 AM -05, Key ID 199e2f91fd431d51
Source RPM  : openssh-8.7p1-24.el9_1.src.rpm
Build Date  : Fri 23 Sep 2022 04:48:35 AM -05
Build Host  : x86-64-02.build.eng.rdu2.redhat.com
Packager    : Red Hat, Inc. <http://bugzilla.redhat.com/bugzilla>
Vendor      : Red Hat, Inc.
URL         : http://www.openssh.com/portable.html
Summary     : An open source SSH server daemon
Description :
OpenSSH is a free version of SSH (Secure SHell), a program for logging
into and executing commands on a remote machine. This package contains
the secure shell daemon (sshd). The sshd daemon allows SSH clients to
securely connect to your SSH server.
```

Para listar todos los archivos instalados por un paquete instalado.
```
# rpm -ql openssh-server
/etc/pam.d/sshd
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d
/etc/ssh/sshd_config.d/50-redhat.conf
/etc/sysconfig/sshd
...
```

Para listar los archivos de configuración instalados por un paquete instalado.
```
# rpm -qc openssh-server
/etc/pam.d/sshd
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/50-redhat.conf
/etc/sysconfig/sshd
```

Para listar los documentos de configuración instalados por un paquete instalado.
```
# rpm -qd openssh-server
/usr/share/man/man5/moduli.5.gz
/usr/share/man/man5/sshd_config.5.gz
/usr/share/man/man8/sftp-server.8.gz
/usr/share/man/man8/sshd.8.gz
```

Para listar los scripts instalados por un paquete instalado.
```
# rpm -q --scripts openssh-server
preinstall scriptlet (using /bin/sh):
getent group sshd >/dev/null || groupadd -g 74 -r sshd || :
getent passwd sshd >/dev/null || \
  useradd -c "Privilege-separated SSH" -u 74 -g sshd \
  -s /sbin/nologin -r -d /usr/share/empty.sshd sshd 2> /dev/null || :
postinstall scriptlet (using /bin/sh):
```

Para listar los registros de cambios de un paquete instalado.
```
# rpm -q --changelog openssh-server
* Fri Sep 23 2022 Dmitry Belyavskiy <dbelyavs@redhat.com> - 8.7p1-24
- Set minimal value of RSA key length via configuration option - support both names
  Resolves: rhbz#2128352

* Thu Sep 22 2022 Dmitry Belyavskiy <dbelyavs@redhat.com> - 8.7p1-23
- Set minimal value of RSA key length via configuration option
  Resolves: rhbz#2128352

* Tue Aug 16 2022 Dmitry Belyavskiy <dbelyavs@redhat.com> - 8.7p1-22
- Avoid spirous message on connecting to the machine with ssh-rsa keys
  Related: rhbz#2115246
- Set minimal value of RSA key length via configuration option
  Related: rhbz#2066882
...
```

En el home del usuario root **/root**, tiene un paquete **httpd-2.4.53-7.el9.x86_64.rpm**, para inspeccionar su información adicionar a los comando rpm la opción de **p** de package.

Ejemplo:

Para listar la información de un paquete que no esta instalado.
```
# rpm -qpi httpd-2.4.53-7.el9.x86_64.rpm 
Name        : httpd
Version     : 2.4.53
Release     : 7.el9
Architecture: x86_64
Install Date: (not installed)
Group       : Unspecified
Size        : 60229
License     : ASL 2.0
Signature   : RSA/SHA256, Mon 15 Aug 2022 12:17:30 PM -05, Key ID 199e2f91fd431d51
Source RPM  : httpd-2.4.53-7.el9.src.rpm
Build Date  : Fri 22 Jul 2022 08:01:38 AM -05
Build Host  : x86-64-02.build.eng.rdu2.redhat.com
Packager    : Red Hat, Inc. <http://bugzilla.redhat.com/bugzilla>
Vendor      : Red Hat, Inc.
URL         : https://httpd.apache.org/
Summary     : Apache HTTP Server
Description :
The Apache HTTP Server is a powerful, efficient, and extensible
web server.
```

Para listar información de sus archivos de configuración
```
# rpm -qpl httpd-2.4.53-7.el9.x86_64.rpm 
/etc/httpd/conf.modules.d/00-brotli.conf
/etc/httpd/conf.modules.d/00-systemd.conf
/usr/lib/.build-id
/usr/lib/.build-id/0b
/usr/lib/.build-id/0b/e8c9feac2a6c23cbecc479f6fec459692fe9b6
/usr/lib/.build-id/4a
/usr/lib/.build-id/4a/68d9c96360adc897e5d74f618531de9c7454a3
...
```

# Utilizando el gestor de paquetería dnf/yum (Teórico - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Administrar la paquetería de software mediante el uso de dnf/yum.

# Administrando paquetería de software con dnf/yum (Teórico - Demostración)
![Linux FS](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel009.png)
<br>
**El siguiente cuadro referencial indica en resumen la función de cada comando dnf**

| Directorio | Descripción |
| --- | --- |
| dnf list '\<packagename\>'| Muestra los paquetes instalados y disponibles.|
| dnf search '\<packagename>\'|Enumera los paquetes por palabras clave que se encuentran solo en los campos de nombre y resume.|
| dnf info '\<packagename>\'| Muestra información detallada sobre le paquete en consulta.|
| dnf provides '\<pathname>\' | Muestra paquetes que coinciden con el nombre de ruta especificada. |
| dnf install '\<packagename>\'| Instala el paquete y sus dependencias de software. |
| dnf update '\<packagename>\' | Actualiza el paquete de software y sus dependencias relacionadas.|
| dnf remove '\<packagename>\' | Remueve el paquete de software instalado.|
| dnf history | Muestra el listado de paquetes instalados y removidos.|
| dnf history undo '\<num>\' | Retorna al estando anterior antes de instalar o remover un paquete, esta opción borra incluso las dependencias.|
| dnf group list |Lista grupo de paquetes. Si se le agrega la palabra 'hidden' mostrara la lista completa incluida ocultos.|
| dnf group info '\<groupname>\'| Muestra la información del grupo de paquetes a instalar.|
| dnf group install '\<groupname>\'| Instala el grupo de paquetes indicado.|

**Ejemplos:**

Para listar el paquete httpd
```
# dnf list httpd
...
Available Packages
httpd.x86_64                                              2.4.53-7.el9                                              rhel91-AppStream
```

Para buscar un paquete con el nombre de httpd
```
# dnf search httpd
...
=================================================== Name Exactly Matched: httpd ====================================================httpd.x86_64 : Apache HTTP Server
================================================== Name & Summary Matched: httpd ===================================================httpd-core.x86_64 : httpd minimal core
keycloak-httpd-client-install.noarch : Tools to configure Apache HTTPD as Keycloak client
python3-keycloak-httpd-client-install.noarch : Tools to configure Apache HTTPD as Keycloak client
redhat-logos-httpd.noarch : Red Hat-related icons and pictures used by httpd
======================================================= Name Matched: httpd ========================================================httpd-devel.x86_64 : Development interfaces for the Apache HTTP Server
httpd-filesystem.noarch : The basic directory layout for the Apache HTTP Server
httpd-manual.noarch : Documentation for the Apache HTTP Server
httpd-tools.x86_64 : Tools for use with the Apache HTTP Server
libmicrohttpd.i686 : Lightweight library for embedding a webserver in applications
libmicrohttpd.x86_64 : Lightweight library for embedding a webserver in applications
====================================================== Summary Matched: httpd ======================================================mod_auth_mellon.x86_64 : A SAML 2.0 authentication module for the Apache Httpd Server
mod_dav_svn.x86_64 : Apache httpd module for Subversion server
mod_proxy_cluster.x86_64 : JBoss mod_proxy_cluster for Apache httpd
```

Para consultar información de un paquete
```
# dnf info httpd
...
Available Packages
Name         : httpd
Version      : 2.4.53
Release      : 7.el9
Architecture : x86_64
Size         : 54 k
Source       : httpd-2.4.53-7.el9.src.rpm
Repository   : rhel91-AppStream
Summary      : Apache HTTP Server
URL          : https://httpd.apache.org/
License      : ASL 2.0
Description  : The Apache HTTP Server is a powerful, efficient, and extensible
             : web server.
```

Para instalar el paquete httpd
```
# dnf install httpd 
...
Dependencies resolved.
==================================================================================================================================== Package                             Architecture            Version                        Repository                         Size
====================================================================================================================================Installing:
 httpd                               x86_64                  2.4.53-7.el9                   rhel91-AppStream                   54 k
Installing dependencies:
 apr                                 x86_64                  1.7.0-11.el9                   rhel91-AppStream                  127 k
 apr-util                            x86_64                  1.6.1-20.el9                   rhel91-AppStream                   98 k
 apr-util-bdb                        x86_64                  1.6.1-20.el9                   rhel91-AppStream                   15 k
 httpd-core                          x86_64                  2.4.53-7.el9                   rhel91-AppStream                  1.5 M
 httpd-filesystem                    noarch                  2.4.53-7.el9                   rhel91-AppStream                   18 k
 httpd-tools                         x86_64                  2.4.53-7.el9                   rhel91-AppStream                   89 k
 mailcap                             noarch                  2.1.49-5.el9                   rhel91-BaseOS                      35 k
 redhat-logos-httpd                  noarch                  90.4-1.el9                     rhel91-AppStream                   18 k
Installing weak dependencies:
 apr-util-openssl                    x86_64                  1.6.1-20.el9                   rhel91-AppStream                   17 k
 mod_http2                           x86_64                  1.15.19-2.el9                  rhel91-AppStream                  153 k
 mod_lua                             x86_64                  2.4.53-7.el9                   rhel91-AppStream                   64 k

Transaction Summary
====================================================================================================================================Install  12 Packages

Total download size: 2.2 M
Installed size: 6.0 M
Is this ok [y/N]: y
```

Para remover el paquete httpd
```
# dnf remove httpd 
...
Dependencies resolved.
==================================================================================================================================== Package                            Architecture           Version                          Repository                         Size
====================================================================================================================================Removing:
 httpd                              x86_64                 2.4.53-7.el9                     @rhel91-AppStream                  59 k
Removing unused dependencies:
 apr                                x86_64                 1.7.0-11.el9                     @rhel91-AppStream                 289 k
 apr-util                           x86_64                 1.6.1-20.el9                     @rhel91-AppStream                 213 k
 apr-util-bdb                       x86_64                 1.6.1-20.el9                     @rhel91-AppStream                  16 k
 apr-util-openssl                   x86_64                 1.6.1-20.el9                     @rhel91-AppStream                  24 k
 httpd-core                         x86_64                 2.4.53-7.el9                     @rhel91-AppStream                 4.6 M
 httpd-filesystem                   noarch                 2.4.53-7.el9                     @rhel91-AppStream                 400  
 httpd-tools                        x86_64                 2.4.53-7.el9                     @rhel91-AppStream                 198 k
 mailcap                            noarch                 2.1.49-5.el9                     @rhel91-BaseOS                     78 k
 mod_http2                          x86_64                 1.15.19-2.el9                    @rhel91-AppStream                 385 k
 mod_lua                            x86_64                 2.4.53-7.el9                     @rhel91-AppStream                 142 k
 redhat-logos-httpd                 noarch                 90.4-1.el9                       @rhel91-AppStream                  12 k

Transaction Summary
====================================================================================================================================Remove  12 Packages

Freed space: 6.0 M
Is this ok [y/N]: 
```

Para listar los grupos disponibles para instalación
```
# dnf group list 
...
Available Environment Groups:
   Server with GUI
   Server
   Workstation
   Custom Operating System
   Virtualization Host
Installed Environment Groups:
   Minimal Install
Available Groups:
   Legacy UNIX Compatibility
   Console Internet Tools
   Container Management
   Development Tools
   .NET Development
...
```

Para listar los grupos incluso los ocultos disponibles para instalar
```
# dnf group list --hidden
```

Para instalar un grupo disponible de paquetes
```
# dfn group install 'Networking Tools'
# dnf group install 'Networking Tools'
...
Dependencies resolved.
==================================================================================================================================== Package                        Architecture             Version                           Repository                          Size
====================================================================================================================================Installing group/module packages:
 libreswan                      x86_64                   4.6-3.el9                         rhel91-AppStream                   1.3 M
 nmap-ncat                      x86_64                   3:7.91-10.el9                     rhel91-AppStream                   230 k
 socat                          x86_64                   1.7.4.1-5.el9                     rhel91-AppStream                   309 k
 tcpdump                        x86_64                   14:4.99.0-6.el9                   rhel91-AppStream                   547 k
Installing dependencies:
 ldns                           x86_64                   1.7.1-11.el9                      rhel91-AppStream                   163 k
 nss-tools                      x86_64                   3.79.0-14.el9_0                   rhel91-AppStream                   448 k
 unbound-libs                   x86_64                   1.16.2-2.el9                      rhel91-AppStream                   552 k
Installing Groups:
 Networking Tools                                                                                                                  

Transaction Summary
====================================================================================================================================Install  7 Packages

Total download size: 3.5 M
Installed size: 11 M
Is this ok [y/N]: 
```

Para remover un grupo disponible de paquetes
```
# dnf group remove 'Networking Tools'
# dnf group remove 'Networking Tools'
...
Dependencies resolved.
==================================================================================================================================== Package                       Architecture            Version                             Repository                          Size
====================================================================================================================================Removing:
 libreswan                     x86_64                  4.6-3.el9                           @rhel91-AppStream                  4.8 M
 nmap-ncat                     x86_64                  3:7.91-10.el9                       @rhel91-AppStream                  470 k
 socat                         x86_64                  1.7.4.1-5.el9                       @rhel91-AppStream                  1.1 M
 tcpdump                       x86_64                  14:4.99.0-6.el9                     @rhel91-AppStream                  1.4 M
Removing unused dependencies:
 ldns                          x86_64                  1.7.1-11.el9                        @rhel91-AppStream                  426 k
 nss-tools                     x86_64                  3.79.0-14.el9_0                     @rhel91-AppStream                  1.3 M
 unbound-libs                  x86_64                  1.16.2-2.el9                        @rhel91-AppStream                  1.4 M
Removing Groups:
 Networking Tools                                                                                                                  

Transaction Summary
====================================================================================================================================Remove  7 Packages

Freed space: 11 M
Is this ok [y/N]: 
```




# Configurando repositorios locales con dnf/yum (Demostrativo)
**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Gestionar repositorios locales

# Creando repositorios locales mediante la ISO (Demostrativo)
A continuación se indicaran los pasos necesario para la creación de repositorios locales mediante el uso de la ISO
<br>
**1. Descargar la iso de la versión de sistema operativo a utilizar**
<br> Descargar la iso necesario de la pagina de Red Hat [Descargar ISO](https://access.redhat.com/downloads/). Deberán autenticarse utilizando sus credenciales Red Hat.

**2. Crear una carpeta en el sistema y montar la iso**
```
[root@server ~]# mkdir /mnt/rhel91 ; mount -o loop /root/rhel91.iso /mnt/rhel91
```
**3. Configuración del repositorio local**
```
[root@server ~]# cat /etc/yum.repos.d/rhel91.repo
[rhel91-BaseOS]
name=RHEL91 BaseOS Local Repository
baseurl=file:///mnt/rhel91/BaseOS
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[rhel91-AppStream]
name=RHEL91 AppStream Local Repository
baseurl=file:///mnt/rhel91/AppStream
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```
**Verificar que el repositorio cargue sin problema**
```
[root@server ~]# dnf repolist
Updating Subscription Management repositories.
Unable to read consumer identity
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
repo id                                                   repo name
rhel91-AppStream                                          RHEL91 AppStream Local Repository
rhel91-BaseOS                                             RHEL91 BaseOS Local Repository
[root@nova ~]# dnf list all
```
**Instalar y Desinstalar software para validar que el repositorio es funcional**
```
[root@server ~]# dnf install zsh -y
```
```
[root@server ~]# dnf remove zsh -y
```

# Creando repositorios locales por red local (Demostrativo)
**1. Configuración del repositorio local via ftp**
```
[root@server ~]# cat /etc/yum.repos.d/rhel91.repo
[rhel91-BaseOS]
name=RHEL91 BaseOS Local Repository
baseurl=ftp:///192.168.100.203/rhel91/BaseOS
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[rhel91-AppStream]
name=RHEL91 AppStream Local Repository
baseurl=ftp:///192.168.100.203/rhel91/AppStream
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```
**Verificar que el repositorio cargue sin problema**
```
[root@server ~]# dnf repolist
Updating Subscription Management repositories.
Unable to read consumer identity
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
repo id                                                   repo name
rhel91-AppStream                                          RHEL91 AppStream Local Repository
rhel91-BaseOS                                             RHEL91 BaseOS Local Repository
[root@server ~]# dnf list all
```
**Instalar software para validar que el repositorio es funcional**
```
[root@nova ~]# dnf install -y vim git net-tools
```

# Laboratorio: Configurando repositorio local e instalando software
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Configurar un repositorio local con la iso y/o url proporcionada. El nombre del repositorio deberá ser rhel91.repo y deberá contener las directivas de configuración para los repositorios BaseOS y AppStream.
2. Instalar el paquete git, sysstat.
3. Instalar el grupo de paquetes Development Tools.
4. Instalar el servicio vsftpd.
5. Instalar el servicio httpd
6. Desinstalar el servicio httpd y sus dependencias
7. Enumere todos los paquetes instalados en su sistema y haga una copia en /root/rpm_installed_packages.txt
8. Enumere todos los paquetes que comiencen con la palabra kernel y haga una copia en /root/kernel_installed_packages.txt
9. Liste la información del kernel actual y haga una copia en /root/kernel_info.txt
10. Liste la version y todos los archivos desplegados por el demonio systemd y haga una copia en /root/systemd_installed_files.txt

Solución:

1. Configurar un repositorio local con la iso y/o url proporcionada. El nombre del repositorio deberá ser rhel91.repo y deberá contener las directivas de configuración para los repositorios BaseOS y AppStream.
```
[rhel91-BaseOS]
name=RHEL91 BaseOS Local Repository
baseurl=ftp:///192.168.100.203/rhel91/BaseOS
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
[rhel91-AppStream]
name=RHEL91 AppStream Local Repository
baseurl=ftp:///192.168.100.203/rhel91/AppStream
enabled=1
gpgecheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

2. Instalar los paquetes de git, sysstat.
```
[root@server ~]# dnf install -y git sysstat
```
3. Instalar el grupo de paquetes Networking Tools.
```
[root@server ~]# dnf group install 'Development Tools'
```
4. Instalar el servicio vsftpd.
```
[root@server ~]# dnf install -y vsftpd 
```
5. Instalar el servicio httpd
```
[root@server ~]# dnf install -y httpd
```
6. Desinstalar el servicio httpd y sus dependencias
<br> En este punto con el comando dnf history validar que ID contiene la instalación previa de httpd para poder deshacer el cambio.
```
[root@server ~]# dnf history
Updating Subscription Management repositories.
Unable to read consumer identity
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
ID     | Command line             | Date and time    | Action(s)      | Altered
-------------------------------------------------------------------------------
     4 | install httpd            | 2020-08-24 00:33 | Install        |   10
     3 | group install Networking | 2020-08-24 00:29 | Install        |   13
     2 | install -y vim git net-t | 2020-08-24 00:21 | Install        |   53
     1 |                          | 2020-08-23 23:43 | Install        |  422 EE
[root@server ~]# dnf history undo 4

```

7. Enumere todos los paquetes instalados en su sistema y haga una copia en /root/rpm_installed_packages.txt
```
[root@server ~]# rpm -qa > /root/rpm_installed_packages.txt
```

8. Enumere todos los paquetes que comiencen con la palabra kernel y haga una copia en /root/kernel_installed_packages.txt
```
[root@server ~]# rpm -qa | grep kernel > /root/kernel_installed_packages.txt
```

9. Liste la información del kernel actual y haga una copia en /root/kernel_info.txt
```
[root@server ~]# rpm -qi kernel-5.14.0-162.6.1.el9_1.x86_64 > /root/kernel_info.txt
```

10. Liste la version y todos los archivos desplegados por el demonio systemd y haga una copia en /root/systemd_installed_files.txt
```
[root@server ~]# rpm -q systemd > /root/systemd_installed_files.txt
```
```
[root@server ~]# rpm -ql systemd >> /root/systemd_installed_files.txt
```


<p><br><a href="sat">Volver al Indice</a></p>