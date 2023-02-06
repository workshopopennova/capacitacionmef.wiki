# 7. Control de acceso avanzado de archivos.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel015.png)

**Meta:**
  * Entender los conceptos necesarios para la administración de permisos avanzados en Linux.

**Objetivos:** 
  * Entender el procedimiento de asignación de permisos avanzados.

**Secciones:**
  * Administración de permisos con listas de control de acceso. (Teoría - Demostración)

**Laboratorio:**
  * Asignación de permisos con listas de control de acceso (ACL).

# Administración de permisos con listas de control de acceso. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Administrar las listas de control de accesos de archivos y directorios.

# Listar de control de accesos - ACL (Teoría - Demostración)
Los permisos de archivo estándar de Linux son satisfactorios cuando los archivos son utilizados por un solo propietario y un
único grupo designado de personas. 
<br>
Sin embargo, algunos casos de uso requieren que se acceda a los archivos con
diferentes conjuntos de permisos de archivos por parte de varios usuarios y grupos nombrados. Las listas de control de acceso (ACL)
proporcionar esta función.

### Interpretar los permisos ACL
Los archivos o directorios que contengan un símbolo + al final indican que hay atributos extendidos de tipo ACL que hay que visualizar con comandos particulares de acl.
```
[root@server08 acl]# ls -l /acl/file001
-rw-rwxr--+ 1 root root 0 Feb  7 17:25 /acl/file001
```
Para listar el contenido de la tabla acl de un archivo o directorio se ejecuta el siguiente comando
```
[root@server08 acl]# getfacl /acl/file001
getfacl: Removing leading '/' from absolute path names
# file: acl/file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
mask::rwx
other::r--
```
Lo mismo ocurre para los directorios como se muestra a continuación. 
```
[root@server08 ~]# ls -ld /dir001
drwxrwxr-x+ 2 pedro produccion 6 Feb  7 16:28 /dir001
```
Los directorios tienen un permiso adicional que se denomina permiso por defecto que tiene por finalidad asignar de manera automatica un permiso acl hacia futuros archivos o directorios una vez definidos estos en un directorio principal.
```
[root@server08 ~]# getfacl /dir001
getfacl: Removing leading '/' from absolute path names
# file: dir001
# owner: pedro
# group: produccion
user::rwx
user:pedro:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:user:pedro:rwx
default:group::r-x
default:mask::rwx
default:other::r-x
```

## Comandos ACL
**Agregar o Modificar un permiso ACL**
El comando para agregar o modificar un permiso acl es el comando: **setfacl**
<br>
Algunos ejemplos de uso referencial
```
setfacl -m u:<name>:rwx file or directory
setfacl -m g:<name>:rwx file or directory
setfacl -m o::rwx file or directory

setfacl -m u:name:rw- file or directory
setfacl -m g:name:r-- file or directory
setfacl -m o::--- file or directory
```

**Ejemplo:**
```
[root@server08 acl]# pwd
/acl
[root@server08 acl]# ls -l
total 0
-rw-r--r--. 1 root root 0 Feb  7 19:10 file001
-rw-r--r--. 1 root root 0 Feb  7 19:10 file002

[root@server08 acl]# setfacl -m u:pedro:rwx file001

[root@server08 acl]# setfacl -m g:produccion:rw- file002

[root@server08 acl]# getfacl file001
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
mask::rwx
other::r--

[root@server08 acl]# getfacl file002
# file: file002
# owner: root
# group: root
user::rw-
group::r--
group:produccion:rw-
mask::rw-
other::r--
```

**Agregar o Modificar un Permiso ACL de forma recursiva**
```
setfacl -Rm u:name:rwx file or directory
setfacl -Rm g:name:rwx file or directory
setfacl -Rm o::rwx file or directory
```
**Ejemplo:**
```
[root@server08 acl]# pwd
/acl
[root@server08 acl]# ls -l
total 0
-rw-rwxr--+ 1 root root 0 Feb  7 19:10 file001
-rw-rw-r--+ 1 root root 0 Feb  7 19:10 file002
[root@server08 acl]# setfacl -Rm u:pablo:rw file*
[root@server08 acl]# getfacl file*
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
user:pablo:rw-
group::r--
mask::rwx
other::r--

# file: file002
# owner: root
# group: root
user::rw-
user:pablo:rw-
group::r--
group:produccion:rw-
mask::rw-
other::r--
```

**Agregar o Modificar un Permiso por Defecto ACL (Solo directorios)**
```
setfacl -m d:u:name:rwx directory
setfacl -m d:g:name:rwx directory
setfacl -m d:o::rwx directory

setfacl -m d:u:name:rw- directory
setfacl -m d:g:name:r-- directory
setfacl -m d:o::--- directory
```
**Ejemplo:**
```
[root@server08 acl]# mkdir /acl/dir001
[root@server08 acl]# setfacl -m u:pablo:rwx /acl/dir001
[root@server08 acl]# setfacl -m d:u:pablo:rwx /acl/dir001

[root@server08 acl]# getfacl /acl/dir001/
getfacl: Removing leading '/' from absolute path names
# file: acl/dir001/
# owner: root
# group: root
user::rwx
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:user:pablo:rwx
default:group::r-x
default:mask::rwx
default:other::r-x
```

**Modificar la Mascara ACL para dar permisos efectivos**
```
setfactl -m m::rwx file or directory
```
**Nota: La mascara se auto calcula, no se sugiere modificarla a menos que sea necesario.**

**Ejemplo:**
```
[root@server08 acl]# getfacl file001
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
user:pablo:rw-
group::r--
mask::rwx
other::r--

[root@server08 acl]# setfacl -m m::--- file001
[root@server08 acl]# getfacl file001
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx                  #effective:---
user:pablo:rw-                  #effective:---
group::r--                      #effective:---
mask::---
other::r--
```

**Quitar permisos ACL**
```
setfacl -x u:name file or directory
setfacl -x g:name file or directory
setfacl -x o::--- file or directory or chmod o+rwx or o-rwx
```

**Ejemplos:**
```
[root@server08 acl]# getfacl file002
# file: file002
# owner: root
# group: root
user::rw-
user:pablo:rw-
group::r--
group:produccion:rw-
mask::rw-
other::r--

[root@server08 acl]# setfacl -x u:pablo file002
[root@server08 acl]# setfacl -x g:produccion file002
[root@server08 acl]# getfacl file002
# file: file002
# owner: root
# group: root
user::rw-
group::r--
mask::r--
other::r--
```

**Quitar permisos Default ACL**
```
setfacl -x d:u:name directory
setfacl -x d:g:name directory
setfacl -x d:o::---  directory
```
**Ejemplos:**
```
[root@server08 acl]# getfacl dir001/
# file: dir001/
# owner: root
# group: root
user::rwx
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:user:pablo:rwx
default:group::r-x
default:mask::rwx
default:other::r-x

[root@server08 acl]# setfacl -x d:pablo dir001/
[root@server08 acl]# getfacl dir001/
# file: dir001/
# owner: root
# group: root
user::rwx
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:group::r-x
default:mask::r-x
default:other::r-x
```

**Quitar permisos de forma recursiva**
```
setfacl -Rx u:name directory
setfacl -Rx g:name directory
setfacl -Rx o::--- directory
```

**Ejemplos:**
```
[root@server08 acl]# getfacl file00*
# file: file001
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
group:produccion:rwx
mask::rwx
other::r--

# file: file002
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::r--
group:produccion:rwx
mask::rwx
other::r--

[root@server08 acl]# setfacl -Rx u:pedro file00*
[root@server08 acl]# setfacl -Rx g:produccion file00*
[root@server08 acl]# getfacl file00*
# file: file001
# owner: root
# group: root
user::rw-
group::r--
mask::r--
other::r--

# file: file002
# owner: root
# group: root
user::rw-
group::r--
mask::r--
other::r--
```

**Quitar permisos ACL totales**
```
setacl -b file or directory
```
**Ejemplos:**
```
[root@server08 acl]# setfacl -Rm u:pedro:rwx /etc/*
[root@server08 acl]# setfacl -b /etc/*
```
**Listar los atributos de tipo ACL**
```
getfacl file or directory
getfacl -R files or directories
```

**Ejemplos:**
```
[root@server08 acl]# getfacl dir001/
# file: dir001/
# owner: root
# group: root
user::rwx
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:group::r-x
default:group:produccion:rwx
default:mask::rwx
default:other::r-x
```

**Comandos avanzados**
```
getfacl file | setfacl --set-file=- file
getfac directory| setfacl --set-file=- dir
getfacl --access directory | setfacl -d -M- directory
```
**Ejemplos:**
```
[root@server08 acl]# getfacl dir001/
# file: dir001/
# owner: root
# group: root
user::rwx
user:pedro:rw-
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:group::r-x
default:group:produccion:rwx
default:mask::rwx
default:other::r-x

[root@server08 acl]# mkdir dir002
[root@server08 acl]# getfacl dir002/
# file: dir002/
# owner: root
# group: root
user::rwx
group::r-x
other::r-x

[root@server08 acl]# getfacl dir001/ | setfacl --set-file=- dir002/
[root@server08 acl]# getfacl dir002/
# file: dir002/
# owner: root
# group: root
user::rwx
user:pedro:rw-
user:pablo:rwx
group::r-x
mask::rwx
other::r-x
default:user::rwx
default:group::r-x
default:group:produccion:rwx
default:mask::rwx
default:other::r-x
```

# Laboratorio: Asignación de permisos con listas de control de acceso (ACL).
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Modificar el archivos de log /var/log/messages de tal manera que el usuario pedro tenga control total, sin modificar los permisos standard linux.
2. Crear la siguiente estructura de directorio:
   - Crear en la raíz la carpeta /investigacion.
   - Configurar los permisos 770 al directorio /investigacion
   - Los propietarios del directorio son root.produccion
   - El directorio tiene configurado el sgid
   - Crear los usuarios betty y vilma y asignarlas al grupo desarrollo
   - Crear el usuario dino 
   - Crear dentro del directorio los archivos file001 y file002
   Nota: Para todos los usuarios el password es **redhat**
3. Configurar el directorio /investigacion de tal manera que el grupo desarrollo tenga acceso con los permisos de: lectura, escritura y ejecución tanto al directorio /investigacion como a los archivos file001 y file002.
4. Configurar el directorio /investigacion de tal manera que el usuario dino tenga acceso con los permisos de: lectura, escritura tanto al directorio /investigacion como a los archivos file001 y file002.
5. Configurar el directorio /investigacion de tal manera que archivos y/o directorios nuevos tengan configurado los acl por defecto para el grupo desarrollo con los permisos de lectura y escritura. Crear dentro del directorio /investigacion los archivos file003 y file004 y validar que tengan el permiso acl asignado.
6. Configurar el directorio /investigacion de tal manera que archivos y/o directorios nuevos tengan configurado los acl para el usuario dino con los permisos de lectura y escritura.
7. Crear un nuevo directorio llamado /investigacion2 el cual deberá contar con los mismos acl configurados en /investigacion.


Solución:

1. Modificar el archivos de log /var/log/messages de tal manera que el usuario pedro tenga control total, sin modificar los permisos standard linux.
```
[root@server08 ~]# setfacl -m u:pedro:rwx /var/log/messages

[root@server08 ~]# getfacl /var/log/messages
getfacl: Removing leading '/' from absolute path names
# file: var/log/messages
# owner: root
# group: root
user::rw-
user:pedro:rwx
group::---
mask::rwx
other::---
```

2. Crear la siguiente estructura de directorio:
   - Crear en la raíz la carpeta /investigacion.
   - Configurar los permisos 770 al directorio /investigacion
   - Los propietarios del directorio son root.produccion
   - El directorio tiene configurado el sgid
   - Crear los usuarios betty y vilma y asignarlas al grupo desarrollo
   - Crear el usuario dino 
   - Crear dentro del directorio los archivos file001 y file002
   Nota: Para todos los usuarios el password es **redhat**
```
[root@server08 ~]# mkdir -pm 2770 /investigacion
[root@server08 ~]# chown root.produccion /investigacion
[root@server08 ~]# ls -ld /investigacion
drwxrws---. 2 root produccion 6 Feb  7 21:26 /investigacion

[root@server08 ~]# useradd betty
[root@server08 ~]# useradd vilma
[root@server08 ~]# useradd dino

[root@server08 ~]# echo "redhat" | passwd --stdin betty
Changing password for user betty.
passwd: all authentication tokens updated successfully.
[root@server08 ~]# echo "redhat" | passwd --stdin vilma
Changing password for user vilma.
passwd: all authentication tokens updated successfully.
[root@server08 ~]# echo "redhat" | passwd --stdin dino
Changing password for user dino.
passwd: all authentication tokens updated successfully.

[root@server08 ~]# groupadd desarrollo
[root@server08 ~]# usermod -aG desarrollo betty
[root@server08 ~]# usermod -aG desarrollo vilma
[root@server08 ~]# id betty
uid=1003(betty) gid=1005(betty) groups=1005(betty),1008(desarrollo)
[root@server08 ~]# id vilma
uid=1004(vilma) gid=1006(vilma) groups=1006(vilma),1008(desarrollo)

[root@server08 ~]# touch /investigacion/file001
[root@server08 ~]# touch /investigacion/file002
```
3. Configurar el directorio /investigacion de tal manera que el grupo desarrollo tenga acceso con los permisos de: lectura, escritura y ejecución tanto al directorio /investigacion como a los archivos file001 y file002.
```
[root@server08 ~]# setfacl -Rm g:desarrollo:rwx /investigacion
[root@server08 ~]# ls -l /investigacion/
total 0
-rw-rwxr--+ 1 root produccion 0 Feb  7 21:28 file001
-rw-rwxr--+ 1 root produccion 0 Feb  7 21:28 file002
[root@server08 ~]# getfacl /investigacion/
getfacl: Removing leading '/' from absolute path names
# file: investigacion/
# owner: root
# group: produccion
# flags: -s-
user::rwx
group::rwx
group:desarrollo:rwx
mask::rwx
other::---

[root@server08 ~]# getfacl /investigacion/file00*
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file001
# owner: root
# group: produccion
user::rw-
group::r--
group:desarrollo:rwx
mask::rwx
other::r--

# file: investigacion/file002
# owner: root
# group: produccion
user::rw-
group::r--
group:desarrollo:rwx
mask::rwx
other::r--
```
4. Configurar el directorio /investigacion de tal manera que el usuario dino tenga acceso con los permisos de: lectura, escritura tanto al directorio /investigacion como a los archivos file001 y file002.
```
[root@server08 ~]# setfacl -Rm u:dino:rw- /investigacion

[root@server08 ~]# getfacl /investigacion/
getfacl: Removing leading '/' from absolute path names
# file: investigacion/
# owner: root
# group: produccion
# flags: -s-
user::rwx
user:dino:rw-
group::rwx
group:desarrollo:rwx
mask::rwx
other::---

[root@server08 ~]# getfacl /investigacion/file00*
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file001
# owner: root
# group: produccion
user::rw-
user:dino:rw-
group::r--
group:desarrollo:rwx
mask::rwx
other::r--

# file: investigacion/file002
# owner: root
# group: produccion
user::rw-
user:dino:rw-
group::r--
group:desarrollo:rwx
mask::rwx
other::r--
```
5. Configurar el directorio /investigacion de tal manera que archivos y/o directorios nuevos tengan configurado los acl por defecto para el grupo desarrollo con los permisos de lectura y escritura. Crear dentro del directorio /investigacion los archivos file003 y file004 y validar que tengan el permiso acl asignado.
```
[root@server08 ~]# setfacl -m d:g:desarrollo:rw- /investigacion
[root@server08 ~]# getfacl /investigacion/
getfacl: Removing leading '/' from absolute path names
# file: investigacion/
# owner: root
# group: produccion
# flags: -s-
user::rwx
user:dino:rw-
group::rwx
group:desarrollo:rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:group:desarrollo:rw-
default:mask::rwx
default:other::---

[root@server08 ~]# touch /investigacion/file003
[root@server08 ~]# touch /investigacion/file004

[root@server08 ~]# getfacl /investigacion/file003
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file003
# owner: root
# group: produccion
user::rw-
group::rwx                      #effective:rw-
group:desarrollo:rw-
mask::rw-
other::---

[root@server08 ~]# getfacl /investigacion/file004
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file004
# owner: root
# group: produccion
user::rw-
group::rwx                      #effective:rw-
group:desarrollo:rw-
mask::rw-
other::---
```
6. Configurar el directorio /investigacion de tal manera que archivos y/o directorios nuevos tengan configurado los acl por defecto para el usuario dino con los permisos de lectura y escritura. Crear dentro del directorio /investigacion los archivos file005 y file006 y validar que tengan el permiso acl asignado.
```
[root@server08 ~]# setfacl -m d:u:dino:rw- /investigacion
[root@server08 ~]# getfacl /investigacion/
getfacl: Removing leading '/' from absolute path names
# file: investigacion/
# owner: root
# group: produccion
# flags: -s-
user::rwx
user:dino:rw-
group::rwx
group:desarrollo:rwx
mask::rwx
other::---
default:user::rwx
default:user:dino:rw-
default:group::rwx
default:group:desarrollo:rw-
default:mask::rwx
default:other::---

[root@server08 ~]# touch /investigacion/file005
[root@server08 ~]# touch /investigacion/file006

[root@server08 ~]# getfacl /investigacion/file005
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file005
# owner: root
# group: produccion
user::rw-
user:dino:rw-
group::rwx                      #effective:rw-
group:desarrollo:rw-
mask::rw-
other::---

[root@server08 ~]# getfacl /investigacion/file006
getfacl: Removing leading '/' from absolute path names
# file: investigacion/file006
# owner: root
# group: produccion
user::rw-
user:dino:rw-
group::rwx                      #effective:rw-
group:desarrollo:rw-
mask::rw-
other::---
```
7. Crear un nuevo directorio llamado /investigacion2 el cual deberá contar con los mismos acl configurados en /investigacion.
```
[root@server08 ~]# mkdir /investigacion2

[root@server08 ~]# getfacl /investigacion | setfacl --set-file=- /investigacion2
getfacl: Removing leading '/' from absolute path names

[root@server08 ~]# getfacl /investigacion2
getfacl: Removing leading '/' from absolute path names
# file: investigacion2
# owner: root
# group: root
user::rwx
user:dino:rw-
group::rwx
group:desarrollo:rwx
mask::rwx
other::---
default:user::rwx
default:user:dino:rw-
default:group::rwx
default:group:desarrollo:rw-
default:mask::rwx
default:other::---
```