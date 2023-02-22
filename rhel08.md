# 8. Programación de tareas futuras.

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel016.png)

**Meta:**
  * Entender los conceptos necesarios para la programación de tareas en linux.

**Objetivos:** 
  * Entender el procedimiento de creación y programación de tareas en el sistema operativo linux.

**Secciones:**
  * Administración de tareas con crontab. (Teoría - Demostración)

**Laboratorio:**
  * Creación y programacion de tareas con crontab.

# Administración de tareas con crontab. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Crear y programar tareas en linux.

# Programación de tareas futuras contrab (Teoría - Demostración)
En Linux los trabajos programados repetitivos se denominan trabajos recurrentes estos son administrados por el 
demonio crond, proporcionado por el paquete cronie, el cual esta habilitado e iniciado de forma predeterminada.
<br>
El demonio crond lee varios archivos de configuración: uno por usuario (editado con el comando crontab) y un conjunto de archivos de todo el sistema. Estos archivos de configuración dan los usuarios y administradores tienen un control detallado sobre cuándo deben ejecutarse sus trabajos recurrentes.

**Tiene la siguiente estructura:**
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel016_01.PNG)


**Programación de trabajos recurrentes:**
| Comando| Descripción |
| --- | --- |
| crontab -l| Listar tareas de usuarios.|
| crontab -r| Remover todas las tareas de un usuario.|
| crontab -e| Editar tareas de usuario. |
| crontab filename| Remueve todas las tareas, y las reemplaza por las que están en el archivo.|

NOTA:

* Cada usuario puede crear y borrar sus propias tareas programadas.
* Solo root puede gestionar las tareas programadas de otros usuarios con la opción **crontab -u <username>**.

### FORMATOS CRONTAB ADICIONALES
* \* para no importa o siempre.
* Para semanas 0 y 7 = domingo, 1 = lunes, 2 = martes, 3 = miércoles, 4 = jueves , 5 = viernes, 6 = sabado.
* x-y para un rango de tiempo.
* x,y para listas de tiempo. Ejemplo: 5,10-13,17 ( minuto 5, 10, 11, 12, 13, 17 ).
* \*/x para intervalos. Ejemplo: \*/5 cada 5 minutos por ejemplo 

### Ejemplos de tareas programadas

Ejecutar el comando backup_mensual todos los 25 a las 11:45 pm.
```
45 23 25 * * /usr/local/bin/backup_mensual
```
Ejecutar el comando mon_clients todos los viernes de diciembre de 9:00 am a 6:00 pm cada 10 minutos.
```
*/10 9-18 * 12 5 /bin/bash /root/mon_clients
```
Ejecutar de lunes a viernes a las 11:58 pm un script llamado reporte_diario
```
58 23 * * 1-5 /usr/loca/bin/reporte_diario
```
Ejecutar todos los dias a las 11:30 pm el script depuracion_filesystem
```
30 23 * * * /usr/local/bin/depuracion_filesystem
```

### Estructura de directorios cron

**Programación de trabajos recurrentes:**
| Directorio| Descripción |
| --- | --- |
| /etc/crontab| Archivo donde también se pueden especificar tareas como root.|
| /etc/cron.d| Directorio donde se depositan archivos con tareas programadas, lo utilizan por lo general algunos programas que al instalarse programan su ejecucion periodica.|
| /etc/cron.hourly| Directorio donde se depositan scripts que se ejecutaran cada hora. |
| /etc/cron.daily| Directorio donde se depositan scripts que se ejecutaran cada día.|
| /etc/cron.weekly| Directorio donde se depositan scripts que se ejecutaran cada semana.|
| /etc/cron.monthly| Directorio donde se depositan scripts que se ejecutaran cada mes.|
| /etc/cron.deny| Archivo donde se puede indicar la lista por linea de los usuarios que no pueden programar tareas con cron.|
| /etc/anacrontab| Archivo que contiene información del tiempo en el cual se ejecutaran las tareas de los archivos /etc/cron.{hourly,daily,weekly,monthly}|



# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Crear una tarea que capture la hora en un archivo llamado my_cron_job.txt, este deberá ejecutarse de lunes a domingo, de 6:00 pm a 11:00 pm cada minuto.
2. Crear un script en /root/myscript01.sh que contenga lo siguiente:
   ```
   #/bin/bash
   touch /root/file{0..9}.txt
   ```
   Este script deberá ejecutarse dentro de 3 minutos de la hora actual, para saber la hora actual ejecutar el comando date.
3. Realizar un script que haga el backup del directorio /etc, el formato de compresión deberá ser .tar.xz, el nombre del backup será etc.tar.xz, el nombre del script será myscript02.sh, este deberá ser colocado en el directorio cron que se ejecuta cada hora.
4. La configuración de seguridad indica que solo los usuarios pedro y pablo podrán programar tareas con cron, los usuarios betty y vilma no podrán programar tareas con cron.

Nota: Si no hizo algún laboratorio anterior es posible que algunos usuarios y grupos no existan. Si los necesita para la practica simplemente créelos con el comando useradd y asignarles la contraseña redhat.

Solución:

1. Crear una tarea que capture la hora en un archivo llamado my_cron_job.txt, este deberá ejecutarse de lunes a viernes, de 6:00 pm a 11:00 pm cada minuto.
   ```
   [root@server08 ~]# crontab -e
   [root@server08 ~]# crontab -l
   */1 18-23 * * 1-7 /usr/bin/date >> /root/my_cron_job.txt
   ```

2. Crear un script en /root/myscript01.sh que contenga lo siguiente:
   ```
   #/bin/bash
   touch /root/file{0..9}.txt
   ```
   Este script deberá ejecutarse dentro de 3 minutos de la hora actual, para saber la hora actual ejecutar el comando date.
  
```
[root@server08 ~]# cat /root/myscript01.sh
#/bin/bash
touch /root/file{0..9}.txt

[root@server ~]# crontab -l
*/1 18-23 * * 1-7 /usr/bin/date >> /root/my_cron_job.txt
03 00 * * * /bin/bash /root/myscript01.sh

[root@server08 ~]# ls -l | grep file*.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file0.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file1.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file2.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file3.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file4.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file5.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file6.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file7.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file8.txt
-rw-r--r--. 1 root root       0 Feb  8 00:03 file9.txt
```
3. Realizar un script que haga el backup del directorio /etc, el formato de compresión deberá ser .tar.xz, el nombre del backup será etc.tar.xz, el nombre del script será myscript02.sh, este deberá ser colocado en el directorio cron que se ejecuta cada hora.
```
[root@server08 ~]# cat /root/myscript02.sh
#!/bin/bash
tar -Jcvf /root/etc.tar.xz /etc

[root@server ~]# chmod +x myscript02.sh
[root@server ~]# cp myscript02.sh /etc/cron.hourly/
[root@server ~]# ls -l /etc/cron.hourly/
total 8
-rwxrwxr-x+ 1 root root 575 Jun 12  2019 0anacron
-rwxr-xr-x. 1 root root  44 Feb  8 00:12 myscript02.sh
```
4. La configuración de seguridad indica que solo los usuarios pedro y pablo podrán programar tareas con cron, los usuarios betty y vilma no podrán programar tareas con cron.
```
[root@server ~]# cat /etc/cron.deny
vilma
betty

[root@server ~]# su - pedro
Last login: Mon Feb  8 00:13:24 -05 2021 on pts/1
[pedro@server ~]$ crontab -l
no crontab for pedro
[pedro@server ~]$ exit
logout

[root@server ~]# su - pedro
Last login: Mon Feb  8 00:13:45 -05 2021 on pts/1
[pedro@server ~]$ crontab -l
no crontab for pedro
[pedro@server ~]$ exit
logout

[root@server ~]# su - vilma
Last login: Mon Feb  8 00:13:36 -05 2021 on pts/1
[vilma@server ~]$ crontab -l
You (vilma) are not allowed to use this program (crontab)
See crontab(1) for more information
[vilma@server ~]$ exit
logout

[root@server ~]# su - betty
[betty@server ~]$ crontab -l
You (betty) are not allowed to use this program (crontab)
See crontab(1) for more information
```

<p><br><a href="rhel">Volver al Indice</a></p>