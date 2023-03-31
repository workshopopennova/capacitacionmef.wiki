<strong>El instructor publicara el ejercicio de final de taller el ultimo día de clases</strong>

<br><strong>Instale el servicio IDM en su equipo 192.168.100.(10+X) bajo los siguientes requerimientos:</strong>
<br>Incluya el servicio DNS con forwarder a 192.168.100.200
<br>El servidor deberá sincronizar la hora del servidor NTP 192.168.100.200
<br>Los usuarios tengan el ID desde 70000 hasta 80000
<br><a href="idm02">- Apóyese en la siguiente documentación</a>


<br><strong>Cree los siguientes usuarios y grupos de usuarios:</strong>
<br>Cree al menos 8 usuarios personales de la forma Nombre.Apellido
<br>Los 8 usuarios deberán ser de ID consecutivo y con el shell /bin/bash
<br>Aplique a un usuario la autenticación del modo Password+OTP
<br>Cree el grupo redes y agregue 2 de sus usuarios en ese grupo
<br>Cree el grupo almacenamiento y agregue 2 de sus usuarios en ese grupo
<br>Cree el grupo aplicaciones y agregue 2 de sus usuarios en ese grupo
<br>Cree el grupo soporte y agregue a los 7 usuarios en ese grupo
<br>Reserve un usuario para el servicio ftp implementado mas adelante
<br><a href="idm03">- Apóyese en la siguiente documentación</a>


<br><strong>Modifique el servicio DNS de la siguiente forma:</strong>
<br>Incluir un segundo forwarder a 4.2.2.1
<br>Crear una zona directa e inversa opennovalabs.pe 172.16.0.0/24 con al menos el registro client 181
<br>Cree el registro MX que rediriga las peticiones de correo al registro mail(192.168.100.80+X) el cual también deberá crear en la zona default(domainX.net)
<br><a href="idm04">- Apóyese en la siguiente documentación</a>

<br><strong>Cree la estructura de reglas SUDO:</strong>

Grupos de comandos SUDO

<br>REDES
<br>/sbin/route
<br>/sbin/ifconfig
<br>/bin/ping
<br>/sbin/dhclient
<br>/usr/bin/net
<br>/sbin/iptables
<br>/usr/bin/rfcomm
<br>/usr/bin/wvdial
<br>/sbin/iwconfig
<br>/sbin/mii-tool


<br>ALMACENAMIENTO
<br>/sbin/fdisk
<br>/sbin/sfdisk
<br>/sbin/parted
<br>/sbin/partprobe
<br>/bin/mount
<br>/bin/umount


<br>APLICACIONES
<br>/usr/bin/funzip
<br>/usr/bin/gpg-zip
<br>/usr/bin/gunzip
<br>/usr/bin/gzip
<br>/usr/bin/unzip
<br>/usr/bin/unzipsfx
<br>/usr/bin/zip
<br>/usr/bin/zipcloak
<br>/usr/bin/zipdetails
<br>/usr/bin/zipgrep
<br>/usr/bin/zipinfo
<br>/usr/bin/zipnote
<br>/usr/bin/zipsplit

GRUPOS DE EQUIPOS

<br>TODOS
<br>idm
<br>client
<br>node


<br>LINUX SERVERS
<br>client
<br>node

Tomando como referencia los grupos del ejercicio anterior, cree la siguiente estructura de reglas SUDO
<br>Politica-Quien-Que-Donde
<br>AccesoRedes-Redes-Redes-LinuxServers
<br>AccesoAlmacenamiento-Almacenamiento-Almacenamiento-LinuxServers
<br>AccesoAplicaciones-Aplicaciones-Aplicaciones-LinuxServers
<br>AccesoSoporte-Soporte-(Todos los grupos de comandos)-Todos

<br><a href="idm05">- Apóyese en la siguiente documentación</a>
<br><a href="idm06">- Apóyese en la siguiente documentación</a>

<br><strong>Cree las siguientes políticas de contraseña:</strong>

<br><strong>Para los de soporte</strong>
<br>Vida máxima (días): 90
<br>Vida mínima (horas): 1
<br>Tamaño del historial (number of passwords): 0
<br>Clases de caracteres: 0
<br>Longitud mínima: 8
<br>Número máximo de fallas: 6
<br>Falló reajuste de intervalo (seconds): 60
<br>Duración de bloqueo (seconds): 600

<br><strong>Para los administradores de red</strong>
<br>Vida máxima (días): 45
<br>Vida mínima (horas): 1
<br>Tamaño del historial (number of passwords): 0
<br>Clases de caracteres: 0
<br>Longitud mínima: 8
<br>Número máximo de fallas: 6
<br>Falló reajuste de intervalo (seconds): 60
<br>Duración de bloqueo (seconds): 900


<br><strong>Para todos los demas</strong>
<br>Vida máxima (días): 60
<br>Vida mínima (horas): 1
<br>Tamaño del historial (number of passwords): 0
<br>Clases de caracteres: 0
<br>Longitud mínima: 8
<br>Número máximo de fallas: 6
<br>Falló reajuste de intervalo (seconds): 60
<br>Duración de bloqueo (seconds): 450

<br>Se asume que la política de contraseñas para soporte tiene prioridad sobre los administradores de red

<br><a href="idm07">- Apóyese en la siguiente documentación</a>


<br><strong>Aplique los HBAC para:</strong>
<br>Deshabilite las 2 políticas de HBAC default
<br>El grupo soporte pueda tener acceso a todos los servidores para los servicios basicos de logueo remoto(ssh, login, bash y los que crea necesario)
<br>Implemente en su equipo node (192.168.100.30+X) el servicio VSFTP para que solo un usuario del idm pueda acceder solo al servicio vsftpd
<br><a href="idm07">- Apóyese en la siguiente documentación</a>

<br><strong>Cree la siguiente acción de auditoria:</strong>
<br>Instale el aplicativo zip en su equipo cliente (192.168.100.20+X)
<br>Audite el binario /usr/bin/zip de tal manera que pueda auditar la ejecución por parte de usuarios locales y del idm

```
Ejemplo de uso del comando zip
$ mkdir folder
$ touch folder/file01
$ touch folder/file02
$ touch folder/file03
$ zip -r folder.zip folder
```

<br><a href="idm08">- Apóyese en la siguiente documentación</a>

<br><strong>Implemente el sistema syslog:</strong>
<br>El equipo node (192.168.100.30+X) sera el syslog server con rotación de logs cada 3 semanas a través del protocolo UDP
<br>Los equipos idm y client (192.168.100.10+X y 192.168.100.20+X) seran clientes syslog
<br><a href="idm08">- Apóyese en la siguiente documentación</a>

<br><strong>Operaciones de mantenimiento:</strong>
<br>Usando la linea de comandos, resetee la clave de admin asumiendo que desconoce esa clave
<br>Realice un respaldo de su plataforma IDM
<br>Actualice su plataforma IDM de la versión de rhel 8.2 a 8.3
<br><a href="idm09">- Apóyese en la siguiente documentación</a>


<p><br><a href="idm">volver</a></p>