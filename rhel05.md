# 5. Manejo básico de usuarios y grupos.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel013.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de usuarios y grupos.

**Objetivos:** 
  * Entender el procedimiento de creación de usuarios y grupos locales dentro del sistema operativo linux.

**Secciones:**
  * Administración de usuarios locales. (Teoría - Demostración)
  * Administración de contraseñas. (Teoría - Demostración)
  * Administración de grupos locales. (Teoría - Demostración)


**Laboratorio:**
  * Creación de usuarios y asignación de grupos locales.

# Administración de usuarios locales. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Crear usuarios locales y entender los archivos de configuración implicados.

# Usuarios Locales Linux (Teoría - Demostración)
Hay tres tipos principales de cuentas de usuario: **superusuario, usuarios del sistema y usuarios regulares.**

**Superusuario**
<br>
La cuenta de superusuario es para la administración del sistema. El nombre del superusuario es root y la cuenta tiene UID 0. 
El superusuario tiene acceso completo al sistema.
<br>
<br>
**Usuario de sistema o Usuario de servicio**
<br>
El sistema tiene cuentas de usuario del sistema que son utilizadas por procesos que brindan soporte servicios. Estos procesos, o demonios, generalmente no necesitan ejecutarse como superusuario. Son cuentas no privilegiadas asignadas que les permiten proteger sus archivos y otros recursos de entre sí y de los usuarios regulares del sistema. Los usuarios no inician sesión de forma interactiva mediante un sistema cuenta de usuario.
<br>
<br>
**Usuario o Usuario regular**
<br>
La mayoría de los usuarios tienen cuentas de usuario regulares que utilizan para su trabajo diario. Como sistema usuarios, los usuarios habituales tienen acceso limitado al sistema.
<br>
<br>
**UID ranges**
<br>
<br>
El **UID 0** siempre se asigna a la cuenta de superusuario, **root.**
<br>
<br>
El **UID 1-200** es un rango de **"usuarios del sistema"** **asignados estáticamente** a los procesos del sistema por **Red Hat.**
<br>
<br>
El **UID 201-999** es un rango de **"usuarios del sistema"** que **utilizan** los **procesos del sistema** que **no poseen archivos en el sistema de archivos.**
<br>
<br>
El **UID 1000+** es el rango disponible para su asignación a **usuarios regulares.**
<br>
<br>
**Archivo principal:** \/etc\/passwd
<br>**Formato:** user01: x :1000:1000:User One:\/home\/user01:\/bin\/bash
<br>
<br>
**Las columnas representan la siguiente información:**
| Columna | Descripción |
| --- | --- |
| 1 | Nombre del usuario.|
| 2 | Password encryptado en /etc/shadow.|
| 3 | Identificador de usuario uid. |
| 4 | Identificador de grupo guid.|
| 5 | Descripción o Gecos.|
| 5 | Directorio de trabajo.|
| 6 | Shell.|

# Creación de usuarios locales. (Teoría - Demostración)
**Comando para crear usuario**
<br>``useradd <opciones> <username>``
<br>**Comando para modificar usuario**
<br>``usermod <opciones> <username>``
<br>**Comando para borrar usuario**
<br>``userdel <opciones> <username>``
<br>**Comando para listar opciones**
<br>``useradd --help o usermod --help o userdel --help``
<br>
<br>**Ejemplos**
<br>Crear usuario con uid 1001 y shell /bin/bash
```
[root@server ~]# useradd -u 1001 -s /bin/bash operador1001
```
<br>Asignar contraseña al usuario operador1001
```
[root@server ~]# echo "redhat" | passwd --stdin operador1001
```
<br>Tambien se puede asignar contraseña al usuario operador1001 de esta manera
```
[root@server ~]# passwd operador1001
Changing password for user operador1001.
New password: 
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: 
passwd: all authentication tokens updated successfully.
```

<br>Verificador los datos de uid,gid y grupos primarios y secundarios asociados a la cuenta
```
[root@server ~]# id operador1001
uid=1001(operador1001) gid=1001(operador1001) groups=1001(operador1001)
```
<br>Modificar el nombre del usuario operador1001 por operador100
```
[root@server ~]# usermod -l operador100 operador1001
```
<br>Eliminar la cuenta operador100
```
[root@server ~]# userdel -r operador100
```
## Ganando acceso como superusuario
Para poder elevarse a superusuario o cambiarse de usuario existen algunos comandos como su (switch user) y sudo

**Ejemplos con su:**

```
[pedro@server ~]$ su - root
Password:
Last login: Tue Feb  9 12:02:11 -05 2021 from 192.168.100.1 on pts/0
[root@server ~]#
```

```
[pedro@server ~]$ su -
Password:
Last login: Tue Feb  9 12:02:25 -05 2021 on pts/0
[root@server ~]#
```
```
[root@server ~]# su - pedro
Last login: Tue Feb  9 12:02:16 -05 2021 on pts/0
[pedro@server ~]$
```
```
[root@server var]# su pedro
[pedro@server var]$ pwd
/var
[pedro@server var]$
```

**Ejemplos con sudo:**
```
[nova@server ~]$ sudo -i

We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:

    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.

[sudo] password for nova:

[root@server ~]# id nova
uid=1000(nova) gid=1000(nova) groups=1000(nova),10(wheel)
```

```
[nova@server ~]$ sudo fdisk -l
[sudo] password for nova:
Disk /dev/sda: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x840a137c

Device     Boot   Start      End  Sectors Size Id Type
/dev/sda1  *       2048  2099199  2097152   1G 83 Linux
/dev/sda2       2099200 41943039 39843840  19G 8e Linux LVM

Disk /dev/mapper/rhel-root: 17 GiB, 18249416704 bytes, 35643392 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

Disk /dev/mapper/rhel-swap: 2 GiB, 2147483648 bytes, 4194304 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

```
[pedro@server ~]$ sudo -i

We trust you have received the usual lecture from the local System
Administrator. It usually boils down to these three things:

    #1) Respect the privacy of others.
    #2) Think before you type.
    #3) With great power comes great responsibility.

[sudo] password for pedro:
pedro is not in the sudoers file.  This incident will be reported.

[root@server ~]# id pedro
uid=1001(pedro) gid=1002(pedro) groups=1002(pedro),1003(produccion)
```

```
[pedro@server ~]$ sudo fdisk -l
[sudo] password for pedro:
pedro is not in the sudoers file.  This incident will be reported.
```

```
[mariano@server ~]$ sudo -i
[root@server08 ~]# cat /etc/sudoers.d/mariano
mariano        ALL=(ALL)       NOPASSWD: ALL

[root@server ~]# id mariano
uid=1007(mariano) gid=1010(mariano) groups=1010(mariano)
```

```
[mariano@server ~]$ sudo fdisk -l
Disk /dev/sda: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x840a137c

Device     Boot   Start      End  Sectors Size Id Type
/dev/sda1  *       2048  2099199  2097152   1G 83 Linux
/dev/sda2       2099200 41943039 39843840  19G 8e Linux LVM

Disk /dev/mapper/rhel-root: 17 GiB, 18249416704 bytes, 35643392 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

Disk /dev/mapper/rhel-swap: 2 GiB, 2147483648 bytes, 4194304 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

# Administración de contraseñas. (Teoría - Demostración)
Las contraseñas se guardan en formato de hash criptográfico sha512 en el archivo /etc/shadow, el cual solamente puede ser leído por root.

**Las columnas representan la siguiente información:**
| Columna | Descripción |
| --- | --- |
| 1 | Algoritmo Hash. El numero 6 es sha-512, el 5 sha-256 y el 1 md5|
| 2 | Salt para fortalecer la encriptación del password.|
| 3 | Password encriptado. |
| 4 | Numero mínimo de dias para cambiar el password.|
| 5 | Numero máximo de dias para cambiar el password.|
| 6 | Periodo de alerta antes que el password expire.|
| 7 | Periodo de inactividad.|
| 8 | Fecha en que el password expira. Se cuenta como referencia el parámetro unix time, desde 1970-01-01 hasta la actualidad.|

### Configuración de password aging
Para realizar la configuración de los parámetros de contraseña se utiliza el comando **chage**
```
[root@server ~]# chage -l
Usage: chage [options] LOGIN

Options:
  -d, --lastday LAST_DAY        set date of last password change to LAST_DAY
  -E, --expiredate EXPIRE_DATE  set account expiration date to EXPIRE_DATE
  -h, --help                    display this help message and exit
  -I, --inactive INACTIVE       set password inactive after expiration
                                to INACTIVE
  -l, --list                    show account aging information
  -m, --mindays MIN_DAYS        set minimum number of days before password
                                change to MIN_DAYS
  -M, --maxdays MAX_DAYS        set maximum number of days before password
                                change to MAX_DAYS
  -R, --root CHROOT_DIR         directory to chroot into
  -W, --warndays WARN_DAYS      set expiration warning days to WARN_DAYS

```
```
[root@server ~]# chage -l nova
Last password change                                    : Feb 09, 2021
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```
```
[root@server ~]# chage -m 1 -M 30 -W 7 -I 10 -E 2021-12-31 nova
[root@server ~]# chage -l nova
Last password change                                    : Feb 09, 2021
Password expires                                        : Mar 11, 2021
Password inactive                                       : Mar 21, 2021
Account expires                                         : Dec 31, 2021
Minimum number of days between password change          : 1
Maximum number of days between password change          : 30
Number of days of warning before password expires       : 7
```

```
[root@server ~]# chage -d 0 nova
[root@server ~]# ssh nova@localhost
The authenticity of host 'localhost (::1)' can't be established.
ECDSA key fingerprint is SHA256:gWAKRwzbAyxeQp6gRenN18GlfkqEzfAut5VYEDX6Dcg.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'localhost' (ECDSA) to the list of known hosts.
nova@localhost's password:
You are required to change your password immediately (administrator enforced)
```
# Administración de grupos locales. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Crear grupos locales y entender los archivos de configuración implicados.

# Grupos Locales Linux (Teoría - Demostración)
Hay dos tipos de grupos: **grupos primarios, grupos secundarios o suplementarios.**
<br>
<br>**Grupos primarios**
<br>
Es el que provee el parámetro gid que es el identificador del grupo primario, por lo general cuando se crea un usuario este grupo se crea con el mismo nombre del usuario y sirve para asignar los permisos para ese usuario a los recursos del sistema.
<br>
<br>**Grupo secundario o suplementarios**
<br>
Son los grupos que sea crean con el propósito de agrupar usuarios que realizan tareas en conjunto con un cierto propósito. 
<br>Por ejemplo: developers,devops,netadmins,storageadmins, entre otros. Estos deben agregarse al usuario sin modificar su grupo primario.

**Archivo principal:** \/etc\/group
<br>**Formato:** group01: x: 10000: user01,user02,user03
<br>
<br>
**Las columnas representan la siguiente informacion:**
| Columna | Descripción |
| --- | --- |
| 1 | Nombre del grupo.|
| 2 | Password de grupo, valor teórico.|
| 3 | Identificador de grupo gid. |
| 4 | Lista de usuarios.|

# Creación de grupos locales. (Teoría - Demostración)
**Comando para crear grupo**
<br>``groupadd <opciones> <groupname>``
<br>**Comando para modificar grupo**
<br>``groupmod <opciones> <groupname>``
<br>**Comando para borrar grupo**
<br>``groupdel <opciones> <groupname>``
<br>**Comando para listar opciones**
<br>``groupadd --help o groupmod --help o groupdel --help``
<br>
<br>**Ejemplos**
<br>Crear grupo con gid 2000 y de nombre developers
```
[root@server ~]# groupadd -g 2000 developers
```
<br>Verificador los datos del grupo
```
[root@server ~]# grep developers /etc/group
developers:x:2000:
```
<br>Modificar el nombre del grupo developers por devops
```
[root@server ~]# groupmod -n devops developers
```
<br>Eliminar el grupo devops
```
[root@server ~]# groupdel devops
```
<br>Crear el usuario devops01 y agregar los grupos prod, dev y qa como grupos secundarios.
```
[root@server ~]# useradd devops
[root@server ~]# groupadd prod
[root@server ~]# groupadd dev
[root@server ~]# groupadd qa
[root@server ~]# usermod -aG prod devops
[root@server ~]# usermod -aG dev devops
[root@server ~]# usermod -aG qa devops
[root@server ~]# id devops
uid=1002(devops) gid=1002(devops) groups=1002(devops),2001(prod),2002(dev),2003(qa)

```
# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Crear el grupo prod con identificador de grupo 2000
2. Crear el grupo dev con identificador de grupo 3000
3. Crear el grupo qa con identificador de grupo 4000
4. Crear los usuarios jonas, martha, claudia los cuales deberán pertenecer al grupo prod como grupo secundario
5. Crear los usuarios hannah, katharina, charlotte los cuales deberán pertenecer al grupo dev como grupo secundario.
6. Crear los usuarios noah, helge, peter los cuales deberán pertenecer al grupo qa como grupo secundario.
Nota: El password para todos los usuarios deberá ser ``redhat`` y deberán conservar su grupo primario.
7. Asignas la siguiente política de contraseña para los usuarios jonas, martha y claudia.
   - Cantidad Minima de dias = 2
   - Cantidad Máxima de dias = 60
   - Periodo de alerta = 10
   - Periodo de inactividad = 7
   - Expiración = 2021-12-31

Solución:

1. Crear el grupo prod con identificador de grupo 2000
```
[root@server ~]# groupadd -g 2000 prod
```

2. Crear el grupo dev con identificador de grupo 3000
```
[root@server ~]# groupadd -g 3000 dev
```
3. Crear el grupo qa con identificador de grupo 4000
```
[root@server ~]# groupadd -g 4000 qa
```
4. Crear los usuarios jonas, martha, claudia los cuales deberán pertenecer al grupo prod como grupo secundario
```
[root@server ~]# useradd jonas 
[root@server ~]# useradd martha
[root@server ~]# useradd claudia
[root@server ~]# echo "redhat" | passwd --stdin jonas
[root@server ~]# echo "redhat" | passwd --stdin martha
[root@server ~]# echo "redhat" | passwd --stdin claudia
[root@server ~]# usermod -aG prod jonas
[root@server ~]# usermod -aG prod martha
[root@server ~]# usermod -aG prod claudia
```
5. Crear los usuarios hannah, katharina, charlotte los cuales deberán pertenecer al grupo dev como grupo secundario.
```
[root@server ~]# useradd hannah 
[root@server ~]# useradd katharina
[root@server ~]# useradd charlotte
[root@server ~]# echo "redhat" | passwd --stdin hannah
[root@server ~]# echo "redhat" | passwd --stdin katharina
[root@server ~]# echo "redhat" | passwd --stdin charlotte
[root@server ~]# usermod -aG dev hannah
[root@server ~]# usermod -aG dev katharina
[root@server ~]# usermod -aG dev charlotte
```
6. Crear los usuarios noah, helge, peter los cuales deberán pertenecer al grupo qa como grupo secundario.
```
[root@server ~]# useradd noah
[root@server ~]# useradd helge
[root@server ~]# useradd peter
[root@server ~]# echo "redhat" | passwd --stdin noah
[root@server ~]# echo "redhat" | passwd --stdin helge
[root@server ~]# echo "redhat" | passwd --stdin peter
[root@server ~]# usermod -aG qa noah
[root@server ~]# usermod -aG qa helge
[root@server ~]# usermod -aG qa peter 
```
7. Asignas la siguiente política de contraseña para los usuarios jonas, martha y claudia.
   - Cantidad Minima de dias = 2
   - Cantidad Máxima de dias = 60
   - Periodo de alerta = 10
   - Periodo de inactividad = 7
   - Expiración = 2021-12-31
```
[root@server ~]# chage -m 2 -M 60 -W 10 -I 7 -E 2023-12-31 jonas
[root@server ~]# chage -m 2 -M 60 -W 10 -I 7 -E 2023-12-31 martha
[root@server ~]# chage -m 2 -M 60 -W 10 -I 7 -E 2023-12-31 claudia
```
```
[root@server ~]# chage -l jonas
Last password change                                    : Jan 19, 2023
Password expires                                        : Mar 20, 2023
Password inactive                                       : Mar 27, 2023
Account expires                                         : Dec 31, 2023
Minimum number of days between password change          : 2
Maximum number of days between password change          : 60
Number of days of warning before password expires       : 10
```
```
[root@server ~]# chage -l martha
Last password change                                    : Jan 19, 2023
Password expires                                        : Mar 20, 2023
Password inactive                                       : Mar 27, 2023
Account expires                                         : Dec 31, 2023
Minimum number of days between password change          : 2
Maximum number of days between password change          : 60
Number of days of warning before password expires       : 10
```
```
[root@server ~]# chage -l claudia
Last password change                                    : Jan 19, 2023
Password expires                                        : Mar 20, 2023
Password inactive                                       : Mar 27, 2023
Account expires                                         : Dec 31, 2023
Minimum number of days between password change          : 2
Maximum number of days between password change          : 60
Number of days of warning before password expires       : 10
```

<p><br><a href="rhel">Volver al Indice</a></p>