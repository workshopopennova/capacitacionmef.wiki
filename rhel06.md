# 6. Control de acceso básico de archivos.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel014.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de permisos básicos en Linux.

**Objetivos:** 
  * Entender el procedimiento de asignación de permisos, propietarios, permisos especiales, permisos predeterminados.

**Secciones:**
  * Administración de permisos con chmod, chown y chgrp. (Teoría - Demostración)
  * Administración de permisos especiales. (Teoría - Demostración)
  * Administración de permisos predeterminados umask. (Teoría - Demostración)


**Laboratorio:**
  * Asignación de permisos básicos.

# Administración de permisos con chmod. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Asignar permisos básicos y cambiar propietarios de diferentes tipos de archivos.

# Permisos básicos en Linux (Teoría - Demostración)
Para la asignación de permisos básicos y cambios de propietarios es importante entender la salida del comando **ls -l**, el cual muestra información como: **permisos, hardlinks, propietarios, peso de archivos, fecha de acceso/modificación, nombre de archivo.**
<br>
En la siguiente imagen entenderemos cada uno de estos puntos.
<br>
<br>
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel014_01.PNG)

## Asignación de permisos para usuario, grupo y otros (UGO).
En el siguiente grafico encontraremos los tipos de permisos básicos que se pueden asignar a los campos de **usuario, grupo y otros**.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel014_02.PNG)

## Asignación de permisos con chmod por el método simbólico UGO.
```
chmod WhoWhatWhich file|directory
```
* Quien es u, g, o, a (para usuario, grupo, otros, todos)
* Que es +, -, = (para agregar, remover, poner exactamente)
* Cual es r, w ,x (para lectura, escritura, ejecución)

**Nota: En la asignación de permisos se puede utilizar la opción -R que significa recursivo**

Ejemplos:
<br>
**1. Listar los permisos del archivo file001 y luego agregarle al campo de usuario el permiso de ejecución.**
```
[root@nova ~]# ls -l file001
-rw-r--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod u+x file001
[root@nova ~]# ls -l file001
-rwxr--r--. 1 root root 0 Feb  6 14:56 file001
```
**2. Listar los permisos del archivo file001 y luego quitarle al campo de usuario el permiso de escritura y ejecución.**
```
[root@nova ~]# ls -l file001
-rwxr--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod u-wx file001
[root@nova ~]# ls -l file001
-r--r--r--. 1 root root 0 Feb  6 14:56 file001
```
**3. Listar los permisos del archivo file001 y luego agregarle al campo de grupo el permiso de escritura.**
```
[root@nova ~]# ls -l file001
-r--r--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod g+w file001
[root@nova ~]# ls -l file001
-r--rw-r--. 1 root root 0 Feb  6 14:56 file001
```
**4. Listar los permisos del archivo file001 y luego quitarle al campo de grupo el permiso de lectura.**
```
[root@nova  ~]# ls -l  file001
-r--rw-r--. 1 root root 0 Feb  6 14:56 file001
[root@nova  ~]# chmod g-r file001
[root@nova  ~]# ls -l  file001
-r---w-r--. 1 root root 0 Feb  6 14:56 file001
```
**5. Listar los permisos del archivo file001 y luego agregarle al campo de otros el permiso de ejecución.**
```
[root@server08 ~]# ls -l  file001
-r---w-r--. 1 root root 0 Feb  6 14:56 file001
[root@server08 ~]# chmod o+x file001
[root@server08 ~]# ls -l  file001
-r---w-r-x. 1 root root 0 Feb  6 14:56 file001
```
**6. Listar los permisos del archivo file001 y luego quitarle al campo de otros el permiso de lectura y ejecución.**
```
[root@server08 ~]# ls -l  file001
-r---w-r-x. 1 root root 0 Feb  6 14:56 file001
[root@server08 ~]# chmod o-rx file001
[root@server08 ~]# ls -l  file001
-r---w----. 1 root root 0 Feb  6 14:56 file001
```
**7. Listar los permisos del archivo file001 y luego asignar los permisos de usuario como lectura y escritura, al grupo como lectura y escritura y a otros solo lectura.**
```
[root@server08 ~]# ls -l file001
-r---w----. 1 root root 0 Feb  6 14:56 file001
[root@server08 ~]# chmod u=rw,g=rw,o=r file001
[root@server08 ~]# ls -l file001
-rw-rw-r--. 1 root root 0 Feb  6 14:56 file001
```
**8. Listar los permisos del archivo file001 y luego asignar a usuario, grupo y otros el permiso de ejecucion**
```
[root@server08 ~]# ls -l  file001
-rw-rw-r--. 1 root root 0 Feb  6 14:56 file001
[root@server08 ~]# chmod a+x file001
[root@server08 ~]# ls -l file001
-rwxrwxr-x. 1 root root 0 Feb  6 14:56 file001
```
## Asignación de permisos con chmod por el método numerico.
```
chmod ### file|directory
```
* Cada digito representa permisos para cada nivel: usuario, grupo, otros.
* Los dígitos son calculados sumando los números de cada permiso que tu necesitas: **4 para lectura, 2 para escritura y 1 para ejecución**.

Ejemplos:
<br>
**1. Listar los permisos del archivo file001 y luego agregarle al campo de usuario el permiso de ejecución.**
```
[root@nova ~]# ls -l file001
-rw-r--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 744 file001
[root@nova ~]# ls -l file001
-rwxr--r--. 1 root root 0 Feb  6 14:56 file001
```
**2. Listar los permisos del archivo file001 y luego quitarle al campo de usuario el permiso de escritura y ejecución.**
```
[root@nova ~]# ls -l file001
-rwxr--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 444 file001
[root@nova ~]# ls -l file001
-r--r--r--. 1 root root 0 Feb  6 14:56 file001
```
**3. Listar los permisos del archivo file001 y luego agregarle al campo de grupo el permiso de escritura.**
```
[root@nova ~]# ls -l file001
-r--r--r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 464 file001
[root@nova ~]# ls -l file001
-r--rw-r--. 1 root root 0 Feb  6 14:56 file001
```
**4. Listar los permisos del archivo file001 y luego quitarle al campo de grupo el permiso de lectura.**
```
[root@nova  ~]# ls -l  file001
-r--rw-r--. 1 root root 0 Feb  6 14:56 file001
[root@nova  ~]# chmod 424 file001
[root@nova  ~]# ls -l  file001
-r---w-r--. 1 root root 0 Feb  6 14:56 file001
```
**5. Listar los permisos del archivo file001 y luego agregarle al campo de otros el permiso de ejecución.**
```
[root@nova ~]# ls -l  file001
-r---w-r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 425 file001
[root@nova ~]# ls -l  file001
-r---w-r-x. 1 root root 0 Feb  6 14:56 file001
```
**6. Listar los permisos del archivo file001 y luego quitarle al campo de otros el permiso de lectura y ejecución.**
```
[root@nova ~]# ls -l  file001
-r---w-r-x. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 420 file001
[root@nova ~]# ls -l  file001
-r---w----. 1 root root 0 Feb  6 14:56 file001
```
**7. Listar los permisos del archivo file001 y luego asignar los permisos de usuario como lectura y escritura, al grupo como lectura y escritura y a otros solo lectura.**
```
[root@nova ~]# ls -l file001
-r---w----. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 664 file001
[root@nova ~]# ls -l file001
-rw-rw-r--. 1 root root 0 Feb  6 14:56 file001
```
**8. Listar los permisos del archivo file001 y luego asignar a usuario, grupo y otros el permiso de ejecucion**
```
[root@nova ~]# ls -l  file001
-rw-rw-r--. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chmod 775 file001
[root@nova ~]# ls -l file001
-rwxrwxr-x. 1 root root 0 Feb  6 14:56 file001
```

## Asignación de propietarios con chown y chgrp.
Los propietarios de usuario y grupo pueden ser cambiados con el comando chown (change owner). Así también existe el comando chgrp (change group)para cambiar específicamente el propietario de grupo de un archivo o directorio.

Para chown se puede utilizar las opciones para solo usuario , solo grupo o ambos
```
chown <usuario> file|directory
chown :<grupo> file|directory
chown <usuario>:<grupo> file|directory
```

Para chgrp se utiliza solo para cambiar el propietario de grupo
```
chgrp <grupo> file|directory
```
Ejemplos:
<br>
**1. Listar los permisos del archivo file001 y cambiar el propietario al usuario nova.**
```
[root@nova ~]# ls -l file001
-rwxrwxr-x. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chown nova file001
[root@nova ~]# ls -l file001
-rwxrwxr-x. 1 nova root 0 Feb  6 14:56 file001
```
**2. Listar los permisos del archivo file001 y cambiar el grupo propietario a nova.**
```
[root@nova ~]# ls -l  file001
-rwxrwxr-x. 1 nova root 0 Feb  6 14:56 file001
[root@nova ~]# chown :nova file001
[root@nova ~]# ls -l  file001
-rwxrwxr-x. 1 nova nova 0 Feb  6 14:56 file001
```
**3. Listar los permisos del archivo file001 y cambiar el usuario y grupo propietario a root.**
```
[root@nova ~]# ls -l  file001
-rwxrwxr-x. 1 nova nova 0 Feb  6 14:56 file001
[root@nova ~]# chown root:root file001
[root@nova ~]# ls -l  file001
-rwxrwxr-x. 1 root root 0 Feb  6 14:56 file001
```
**4. Listar los permisos del archivo file001 y cambiar solo el grupo propietario a nova.**
```
[root@nova ~]# ls -l file001
-rwxrwxr-x. 1 root root 0 Feb  6 14:56 file001
[root@nova ~]# chgrp nova file001
[root@nova ~]# ls -l file001
-rwxrwxr-x. 1 root nova 0 Feb  6 14:56 file001
```

# Administración de permisos especiales. (Teoría - Demostración)
Los permisos especiales constituyen un cuarto tipo de permiso además del usuario básico, grupo y otros tipos. 
<br>
Como su nombre lo indica, estos permisos proporcionan funciones adicionales relacionadas con el acceso más allá de lo que permiten los tipos de permisos básicos. 
<br>
<br>
**La siguiente tabla detalla el impacto de permisos especiales:**
<br>
| Permiso Especial | Efectivo en archivos | Efectivo en directorios |
| --- | --- | --- |
| u+s (suid) | El archivo se ejecuta como el usuario que posee el archivo, no el usuario que ejecutó el archivo.| Sin efecto. |
| g+s (sgid) | El archivo se ejectura como el grupo que posee el archivo.| Archivos nuevos creados en el directorio tienen como propietario de grupo al grupo declarado en el directorio donde se ejecuto el permiso.|
| o+t (sticky) | Sin efecto. | Usuarios con permisos de escritura en el directorio solo podrán remover archivos que les pertenecen, ellos no pueden remover o forzar cambios de otros usuarios.|

### Asignando permisos especiales.

* Simbolicamente: setuid = u+s; setgid = g+s; sticky = o+t
* Numéricamente: (permiso de 4 dígitos, donde el primero de izquierda a derecha es el permiso especial): setuid = 4; setgid = 2; sticky = 1

Ejemplos:
<br>
**1. Asignar el permiso especial de tipo suid al binario fdisk.**
```
[root@nova ~]# su - nova
Last login: Sun Feb  7 13:16:50 -05 2021 on pts/0

[nova@nova ~]$ fdisk -l
fdisk: cannot open /dev/sda: Permission denied
fdisk: cannot open /dev/sr0: Permission denied
fdisk: cannot open /dev/mapper/rhel-root: Permission denied
fdisk: cannot open /dev/mapper/rhel-swap: Permission denied

[nova@nova ~]$ exit
logout

[root@nova ~]# ls -l /usr/sbin/fdisk
-rwxr-xr-x. 1 root root 134184 Jun 26  2020 /usr/sbin/fdisk

[root@nova ~]# chmod u+s /usr/sbin/fdisk

[root@nova ~]# ls -l /usr/sbin/fdisk
-rwsr-xr-x. 1 root root 134184 Jun 26  2020 /usr/sbin/fdisk

[root@nova ~]# su - nova
Last login: Sun Feb  7 13:17:15 -05 2021 on pts/0

[nova@nova ~]$ fdisk -l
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
**2. Asignar el permiso especial de tipo sgid al /shares y configurar accesos para usuarios y grupos.**
```
[root@nova ~]# groupadd prod
[root@nova ~]# useradd pedro
[root@nova ~]# useradd pablo
[root@nova ~]# usermod -aG prod pedro
[root@nova ~]# usermod -aG prod pablo
[root@nova ~]# id pedro
uid=1001(pedro) gid=1002(pedro) groups=1002(pedro),1001(prod)

[root@nova ~]# id pablo
uid=1002(pablo) gid=1003(pablo) groups=1003(pablo),1001(prod)

[root@nova ~]# mkdir /shares
[root@nova ~]# ls -ld /shares/
drwxr-xr-x. 2 root root 6 Feb  7 13:22 /shares/

[root@nova ~]# chmod 770 /shares/
[root@nova ~]# chown :prod /shares/
[root@nova ~]# ls -ld /shares/
drwxrwx---. 2 root prod 6 Feb  7 13:22 /shares/

[root@nova ~]# su - pedro
[pedro@nova ~]$ touch /shares/pedro_file01
[pedro@nova ~]$ exit
logout

[root@nova ~]# su - pablo
[pablo@nova ~]$ touch /shares/pablo_file01
[pablo@nova ~]$ exit
logout

[root@nova ~]# ls -l /shares/*
-rw-rw-r--. 1 pablo pablo 0 Feb  7 13:24 /shares/pablo_file01
-rw-rw-r--. 1 pedro pedro 0 Feb  7 13:23 /shares/pedro_file01

[root@nova ~]# chmod g+s /shares/
[root@nova ~]# ls -ld /shares/
drwxrws---. 2 root prod 46 Feb  7 13:24 /shares/

[root@nova ~]# su - pedro
Last login: Sun Feb  7 13:23:26 -05 2021 on pts/0
[pedro@snova ~]$ touch /shares/pedro_file100
[pedro@nova ~]$ exit
logout

[root@nova ~]# su - pablo
Last login: Sun Feb  7 13:23:56 -05 2021 on pts/0
[pablo@nova ~]$ touch /shares/pablo_file100
[pablo@nova ~]$ exit
logout

[root@nova ~]# ls -l /shares/* | grep file100
-rw-rw-r--. 1 pablo prod  0 Feb  7 13:37 /shares/pablo_file100
-rw-rw-r--. 1 pedro prod  0 Feb  7 13:36 /shares/pedro_file100
```
**3. Asignar el permiso especial de tipo sticky bot al directorio /shares y verificar.**
```
[root@nova ~]# ls -ld /shares/
drwxrws---. 2 root prod 88 Feb  7 13:37 /shares/

[root@nova ~]# chmod o+t /shares/
[root@nova ~]# ls -ld /shares/
drwxrws--T. 2 root prod 88 Feb  7 13:37 /shares/

[root@nova ~]# ls -l /shares/* | grep .*100
-rw-rw-r--. 1 pablo prod  0 Feb  7 13:37 /shares/pablo_file100
-rw-rw-r--. 1 pedro prod  0 Feb  7 13:36 /shares/pedro_file100

[root@nova ~]# su - pedro
Last login: Sun Feb  7 13:36:31 -05 2021 on pts/0
[pedro@nova ~]$ rm -rf /shares/pablo_file100
rm: cannot remove '/shares/pablo_file100': Operation not permitted
[pedro@nova ~]$ exit
logout

[root@nova ~]# su - pablo
Last login: Sun Feb  7 13:36:54 -05 2021 on pts/0
[pablo@nova ~]$ rm -rf /shares/pedro_file100
rm: cannot remove '/shares/pedro_file100': Operation not permitted
```

# Administración de permisos predeterminados umask. (Teoría - Demostración)

Cuando se crean archivos y directorios inicialmente el sistema les asigna unos permisos por defecto estos permisos por defecto se calculan con un valor de umask que tiene las siguientes consideraciones:

* Para archivos 0666 - umask.
* Para directorios 0777 - umask.

El valor del parámetro umask uno lo puede configurar en:

1. El home de un usuario especifico dentro del archivo .bashrc y/o .bash_profile
2. Globalmente en los archivos /etc/profile /etc/bashrc

Ejemplos:
<br>
**1. Modificar el valor de umask con el valor 0022 para el usuario pedro .**
```
[root@nova ~]# su - pedro
Last login: Sun Feb  7 14:08:39 -05 2021 on pts/0
[pedro@nova ~]$ umask
0002
[pedro@nova ~]$ echo "umask 0022" >> ~/.bashrc
[pedro@nova ~]$ cat ~/.bashrc
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific environment
if ! [[ "$PATH" =~ "$HOME/.local/bin:$HOME/bin:" ]]
then
    PATH="$HOME/.local/bin:$HOME/bin:$PATH"
fi
export PATH

# Uncomment the following line if you don't like systemctl's auto-paging feature:
# export SYSTEMD_PAGER=

# User specific aliases and functions
umask 0022
[pedro@nova ~]$ exit
logout

[root@nova ~]# su - pedro
Last login: Sun Feb  7 14:18:33 -05 2021 on pts/0
[pedro@nova ~]$ umask
0022

[pedro@nova ~]$ touch file01
[pedro@nova ~]$ mkdir dir01

[pedro@nova ~]$ ls -l ~
total 0
drwxr-xr-x. 2 pedro pedro 6 Feb  7 14:25 dir01
-rw-r--r--. 1 pedro pedro 0 Feb  7 14:24 file01
```
**2. Modificar el valor de umask de forma global para todos los usuarios ecepto root.**
```
[root@nova ~]# vi /etc/profile
59 if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
60     umask 002   # << Modificar esta linea para usuarios 
61 else
62     umask 022   # << Modificar esta linea para root
63 fi

[root@nova ~]# vi /etc/bashrc
74 if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
75     umask 002   # << Modificar esta linea para usuarios
76 else
77     umask 022   # << Modificar esta linea para root 
78 fi

[root@nova ~]# su - nova
Last login: Sun Feb  7 14:27:29 -05 2021 on pts/0
[nova@nova ~]$ umask
0027

[nova@server08 ~]$ touch file01
[nova@server08 ~]$ mkdir dir01
[nova@server08 ~]$ ls -l ~
total 0
drwxr-x---. 2 nova nova 6 Feb  7 14:33 dir01
-rw-r-----. 1 nova nova 0 Feb  7 14:33 file01

[root@server08 umask]# touch file01
[root@server08 umask]# mkdir dir01
[root@server08 umask]# ls -l ~/umask/
total 0
drwxr-xr-x. 2 root root 6 Feb  7 14:34 dir01
-rw-r--r--. 1 root root 0 Feb  7 14:34 file01
```

# Laboratorio: Asignación de permisos básicos
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Crear el directorio /root/permisos, luego crear los archivos file001, file002, file003, file004 y crear el directorio /dir001 y /dir 002 en la raíz.
2. Asignar los permisos básicos por el método simbólico al archivo file001 de tal manera que: el usuario tenga permisos de lectura, escritura y ejecución, el grupo tenga permisos de lectura y ejecución y otros no tenga permisos asociados.
3. Asignar los permisos básicos por el método simbólico al archivo file002 de tal manera que: tanto usuario, grupo y otros tengan el permiso de ejecución.
4. Asignar los permisos básicos por el método numérico al archivo file003 de tal manera que: el usuario tenga lectura, escritura , el grupo tenga lectura, escritura y otros solo lectura.
5. Crear el usuario pedro y el grupo produccion, pedro debe pertener al grupo produccion, posteriormente cambiar de propietario y grupo propietario al directorio /dir001 de tal forma que pedro sea el propietario y produccion el grupo propietario.
6. Cambiar en el directorio /dir002 solo el propietario de grupo a produccion.
7. Asignar al binario fdisk el permiso especial suid. Hint: Validar que el usuario pedro inicialmente no pueda utilizar fdisk -l , posterior a la asignación del suid el usuario pedro debe poder utilizar el fdisk -l.
8. Crear el recurso colaborativo /shares a nivel de la raíz, configurarlo con permisos de la siguiente forma: usuario deberá ser root y tendrá los permisos de lectura, escritura y ejecución, el grupo deberá ser produccion y tendrá los permisos de lectura, escritura y ejecución, otros no deberán tener ningún permiso asociado. El Directorio deberá tener configurado el sgid de tal manera que los archivos que se creen dentro de /shares hereden el grupo produccion definido.
9. Configurar el directorio /shares de tal manera que los usuario pertenecientes al grupo produccion no puedan eliminarse archivos unos de otros. Para este ejercicio crear el usuario pablo, que deberá también pertenecer al grupo produccion. Hint: para validar la configuración tanto pedro y pablo deberán crear un archivo dentro de /shares con su nombre, luego al hacer un su - pedro y ejecutar rm -rf /shares/pablo deberá salir operación no permitida, de la misma manera al hacer un su - pablo y ejecutar rm -rf /shares/pedro deberá salir el mismo mensaje.
10. Configurar para el usuario pedro el valor de umask 0022.
11. Configurar de manera global el valor de umask para usuario a 027. Hint: Al hacer un su - pablo y ejecutar el comando umask el deberá mostrar el valor de 0027, para root el valor de umask será 0022 y para pedro su - pedro el valor será 0022, crear en cada usuario un archivo y un directorio.

Solución:

1. Crear el directorio /root/permisos, luego crear los archivos file001, file002, file003, file004 y crear el directorio /dir001 y /dir002 en la raíz.
```
[root@server08 ~]# mkdir /root/permisos
[root@server08 ~]# touch /root/permisos/file00{1..4}
[root@server08 ~]# ls -l /root/permisos/
total 0
-rw-r--r--. 1 root root 0 Feb  7 16:28 file001
-rw-r--r--. 1 root root 0 Feb  7 16:28 file002
-rw-r--r--. 1 root root 0 Feb  7 16:28 file003
-rw-r--r--. 1 root root 0 Feb  7 16:28 file004

[root@server08 ~]# mkdir /dir00{1..2}
[root@server08 ~]# ls -ld /dir*
drwxr-xr-x. 2 root root 6 Feb  7 16:28 /dir001
drwxr-xr-x. 2 root root 6 Feb  7 16:28 /dir002
```

2. Asignar los permisos básicos por el método simbólico al archivo file001 de tal manera que: el usuario tenga permisos de lectura, escritura y ejecución, el grupo tenga permisos de lectura y ejecución y otros no tenga permisos asociados.
```
[root@server08 ~]# cd /root/permisos/

[root@server08 permisos]# ls -l file001
-rw-r--r--. 1 root root 0 Feb  7 16:33 file001

[root@server08 permisos]# chmod u=rwx,g=rx,o=- file001
[root@server08 permisos]# ls -l file001
-rwxr-x---. 1 root root 0 Feb  7 16:33 file001
```

3. Asignar los permisos básicos por el método simbólico al archivo file002 de tal manera que: tanto usuario, grupo y otros tengan el permiso de ejecución.
```
[root@server08 ~]# cd /root/permisos/

[root@server08 permisos]# ls -l file002
-rw-r--r--. 1 root root 0 Feb  7 16:28 file002

[root@server08 permisos]# chmod a+x file002
[root@server08 permisos]# ls -l file002
-rwxr-xr-x. 1 root root 0 Feb  7 16:28 file002
```
4. Asignar los permisos básicos por el método numérico al archivo file003 de tal manera que: el usuario tenga lectura, escritura , el grupo tenga lectura, escritura y otros solo lectura.
```
[root@server08 ~]# cd /root/permisos/

[root@server08 permisos]# ls -l file003
-rw-r--r--. 1 root root 0 Feb  7 16:28 file003

[root@server08 permisos]# chmod 664 file003
[root@server08 permisos]# ls -l file003
-rw-rw-r--. 1 root root 0 Feb  7 16:28 file003
```
5. Crear el usuario pedro y el grupo produccion, pedro debe pertener al grupo produccion, posteriormente cambiar de propietario y grupo propietario al directorio /dir001 de tal forma que pedro sea el propietario y produccion el grupo propietario.
```
[root@server08 permisos]# useradd pedro
[root@server08 permisos]# echo "redhat" | passwd --stdin pedro
Changing password for user pedro.
passwd: all authentication tokens updated successfully.

[root@server08 permisos]# groupadd produccion
[root@server08 permisos]# usermod -aG produccion pedro
[root@server08 permisos]# id pedro
uid=1001(pedro) gid=1002(pedro) groups=1002(pedro),1003(produccion)

[root@server08 ~]# ls -ld /dir001
drwxr-xr-x. 2 root root 6 Feb  7 16:28 /dir001

[root@server08 ~]# chown pedro.produccion /dir001
[root@server08 ~]# ls -ld /dir001
drwxr-xr-x. 2 pedro produccion 6 Feb  7 16:28 /dir001
```
6. Cambiar en el directorio /dir002 solo el propietario de grupo a produccion.
```
[root@server08 ~]# ls -ld /dir002
drwxr-xr-x. 2 root root 6 Feb  7 16:28 /dir002

[root@server08 ~]# chown :produccion /dir002/
[root@server08 ~]# ls -ld /dir002
drwxr-xr-x. 2 root produccion 6 Feb  7 16:28 /dir002
```

7. Asignar al binario fdisk el permiso especial suid. Hint: Validar que el usuario pedro inicialmente no pueda utilizar fdisk -l , posterior a la asignación del suid el usuario pedro debe poder utilizar el fdisk -l.
```
[root@server08 ~]# which fdisk
/usr/sbin/fdisk

[root@server08 ~]# ls -l /usr/sbin/fdisk
-rwxr-xr-x. 1 root root 134184 Jun 26  2020 /usr/sbin/fdisk

[root@server08 ~]# su - pedro
[pedro@server08 ~]$ fdisk -l
fdisk: cannot open /dev/sda: Permission denied
fdisk: cannot open /dev/sr0: Permission denied
fdisk: cannot open /dev/mapper/rhel-root: Permission denied
fdisk: cannot open /dev/mapper/rhel-swap: Permission denied
[pedro@server08 ~]$ exit
logout

[root@server08 ~]# chmod u+s /usr/sbin/fdisk
[root@server08 ~]# ls -l /usr/sbin/fdisk
-rwsr-xr-x. 1 root root 134184 Jun 26  2020 /usr/sbin/fdisk

[root@server08 ~]# su - pedro
Last login: Sun Feb  7 16:59:27 -05 2021 on pts/0

[pedro@server08 ~]$ fdisk -l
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
8. Crear el recurso colaborativo /shares a nivel de la raíz, configurarlo con permisos de la siguiente forma: usuario deberá ser root y tendrá los permisos de lectura, escritura y ejecución, el grupo deberá ser produccion y tendrá los permisos de lectura, escritura y ejecución, otros no deberán tener ningún permiso asociado. El Directorio deberá tener configurado el sgid de tal manera que los archivos que se creen dentro de /shares hereden el grupo produccion definido. Hint: Para este ejercicio crear un usuario adicional llamado pablo que también pertenezca al grupo produccion, una vez configurado el recurso crear dentro de /shares tanto con el usuario pedro y pablo un archivo con el nombre de cada usuario correspondientemente.
```
[root@server08 ~]# mkdir /shares
[root@server08 ~]# chown root.produccion /shares/
[root@server08 ~]# chmod 770 /shares/
[root@server08 ~]# chmod g+s /shares/
[root@server08 ~]# useradd pablo
[root@server08 ~]# echo "redhat" | passwd --stdin pablo
Changing password for user pablo.
passwd: all authentication tokens updated successfully.

[root@server08 ~]# usermod -aG produccion pablo
[root@server08 ~]# su - pablo
Last login: Sun Feb  7 17:04:36 -05 2021 on pts/0
[pablo@server08 ~]$ touch /shares/pablo
[pablo@server08 ~]$ exit
logout

[root@server08 ~]# su - pedro
Last login: Sun Feb  7 16:59:45 -05 2021 on pts/0
[pedro@server08 ~]$ touch  /shares/pedro
[pedro@server08 ~]$ exit
logout

[root@server08 ~]# ls -l /shares/*
-rw-r-----. 1 pablo produccion 0 Feb  7 17:04 /shares/pablo
-rw-r-----. 1 pedro produccion 0 Feb  7 17:05 /shares/pedro
```
9. Configurar el directorio /shares de tal manera que los usuario pertenecientes al grupo produccion no puedan eliminarse archivos unos de otros. Para este ejercicio crear el usuario pablo, que deberá también pertenecer al grupo produccion. Hint: para validar la configuración tanto pedro y pablo deberán crear un archivo dentro de /shares con su nombre, luego al hacer un su - pedro y ejecutar rm -rf /shares/pablo deberá salir operación no permitida, de la misma manera al hacer un su - pablo y ejecutar rm -rf /shares/pedro deberá salir el mismo mensaje.
```
[root@server08 ~]# ls -ld /shares/
drwxrws---. 2 root produccion 32 Feb  7 17:05 /shares/

[root@server08 ~]# chmod o+t /shares/
[root@server08 ~]# ls -ld /shares/
drwxrws--T. 2 root produccion 32 Feb  7 17:05 /shares/

[root@server08 ~]# su - pedro
Last login: Sun Feb  7 17:05:01 -05 2021 on pts/0
[pedro@server08 ~]$ rm -rf /shares/pablo
rm: cannot remove '/shares/pablo': Operation not permitted
[pedro@server08 ~]$ exit
logout
[root@server08 ~]# su - pablo
Last login: Sun Feb  7 17:04:55 -05 2021 on pts/0
[pablo@server08 ~]$ rm -rf /shares/pedro
rm: cannot remove '/shares/pedro': Operation not permitted
```
10. Configurar para el usuario pedro el valor de umask 0024.
```
[root@server08 ~]# su - pedro
Last login: Sun Feb  7 17:07:28 -05 2021 on pts/0
[pedro@server08 ~]$ umask
0002

[pedro@server08 ~]$ echo "umask 0024" >> ~/.bashrc
[pedro@server08 ~]$ exit
logout

[root@server08 ~]# su - pedro
Last login: Sun Feb  7 17:08:28 -05 2021 on pts/0
[pedro@server08 ~]$ umask
0024

[pedro@server08 ~]$ touch file0024
[pedro@server08 ~]$ mkdir dir0024
[pedro@server08 ~]$ ls -l
total 0
drwxr-x-wx. 2 pedro pedro 6 Feb  7 17:09 dir0024
-rw-r---w-. 1 pedro pedro 0 Feb  7 17:09 file0024
```
11. Configurar de manera global el valor de umask para usuario a 027. Hint: Al hacer un su - pablo y ejecutar el comando umask el deberá mostrar el valor de 0027, para root el valor de umask será 0022 y para pedro su - pedro el valor será 0022, crear en cada usuario un archivo y un directorio.
```
[root@server08 ~]# vi /etc/profile
...
59 if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
60     umask 027
61 else
62     umask 022
63 fi
...
[root@server08 ~]# vim /etc/bashrc
...
74 if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
75     umask 027
76 else
77     umask 022
78 fi
...
[root@server08 ~]# su - pablo
Last login: Sun Feb  7 17:06:22 -05 2021 on pts/0
[pablo@server08 ~]$ umask
0027

[root@server08 ~]# umask
0022

[root@server08 ~]# su - pedro
Last login: Sun Feb  7 17:09:04 -05 2021 on pts/0
[pedro@server08 ~]$ umask
0024
```