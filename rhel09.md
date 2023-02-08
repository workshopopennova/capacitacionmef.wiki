<h1>Ajuste de rendimiento del sistema</h1>

![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel017.png)

**Meta:**
  * Entender los conceptos necesarios para la modificación de parámetros de afinamiento del sistema.

**Objetivos:** 
  * Entender el procedimiento de configuración de parámetros de afinamiento del sistema.

**Secciones:**
  * Administración de parámetros de afinamiento con Sysctl. (Teoría - Demostración)
  * Administración de parámetros de afinamiento con Tuned. (Teoría - Demostración)

**Laboratorio:**
  * Ajustar parámetros de afinamiento con sysctl y tuned.


# Administración de parámetros de afinamiento con Sysctl. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Modificar los parámetros de afinamiento del sistema operativo vía sysctl.

## Definición de parámetros de kernel y sysctl (Teoría - Demostración)
Los parámetros del kernel son valores que se pueden ajustar mientras el sistema está en funcionamiento. No es necesario reiniciar o recompilar el kernel para que los cambios surtan efecto.

Es posible dirigirse a los parámetros del núcleo a través de:

* El comando **sysctl** o **/sbin/sysctl** que es usado para visualizar, configurar y automatizar configuraciones del kernel en el directorio **/proc/sys/**.

* El sistema de archivos virtual montado en el directorio **/proc/sys/**

* Los archivos de configuración en el directorio **/etc/sysctl.d/**

* Archivo de configuracion principal **/etc/sysctl.conf**

Los parámetros se dividen en clases que se pueden afinar según el subsistema del Kernel. Red Hat Enteprise Linux tiene las siguientes clases:

**Tabla de clases sysctl:**
| Tunable class| Subsistema |
| --- | --- |
| abi| Dominios de ejecución y personalidades|
| crypto| Interfaces criptográficas|
| debug| Interfaces de depuración del núcleo |
| dev| Información específica del dispositivo|
| fs| Ajustes globales y específicos del sistema de archivos|
| kernel| Ajustes globales del kernel|
| net | Redes sintonizables|
|sunrpc| Sun Remote Procedure Call (NFS) |
|user| Límites del espacio de nombres del usuario|
|vm| Ajuste y gestión de la memoria, los búferes y la caché|

Nota:
* Para más información sobre **sysctl**, consulte las páginas del manual **sysctl(8)**.
* Para más información sobre **/etc/sysctl.d/**, consulte las páginas del manual **sysctl.d(5)**.

## Configurar temporalmente los parámetros del kernel con sysctl
El comando **sysctl** se puede utilizar para establecer parámetros de kernel de forma temporal dentro del tiempo de ejecución (runtime). También es útil para poder listar y filtrar las clases tunables.

Procedimiento:

1. Para listar todos los parámetros de kernel y sus valores, utilizar el siguiente comando:
```
# sysctl -a
```
**Nota:** Estos parámetros pueden ser ajustados tanto para el tiempo de ejecución en memoria como para el tiempo de reinicio de forma persistente.

2. Para configurar los parámetros de kernel, ingresar la siguiente linea:
```
# sysctl -w <TUNABLE_CLASS>.<PARAMETER>=<TARGET_VALUE>
```

Este comando cambia los valores del parámetro mientras el sistema esta en ejecución. Los cambios son tomados inmediatamente sin necesidad de reinicio. Si el sistema se reinicia los cambios se perderán y volver a sus parámetros por defecto.

***
### Ejemplos

* Listar los parámetros de kernel de las clases kernel y fs
```
# sysctl -a |  grep -E "^kernel.*|^fs.*"
```

* Listar los valores del parámetro de kernel kernel.panic
```
# sysctl kernel.panic
kernel.panic = 0
```

* Modificar temporalmente el valor del parámetro kernel.panic para que reinicie en 40 segundos.
```
# sysctl -w kernel.panic=40
kernel.panic = 40
```

* Reiniciar y validar que los paremtros vuelven a sus valores por defecto
```
# reboot
Session was closed
# sysctl kernel.panic
kernel.panic = 0
```
***

## Configurar los parámetros del kernel de forma permanente con sysctl
El comando **sysctl** también se puede utilizar para establecer parámetros de kernel de forma persistente.

Procedimiento:

1. Para listar todos los parámetros de kernel y sus valores, utilizar el siguiente comando:
```
# sysctl -a
```
**Nota:**  Estos parámetros pueden ser ajustados tanto para el tiempo de ejecución en memoria como para el tiempo de reinicio de forma persistente.

2. Para configurar parametros de kernel de forma persistente, ingresar la siguiente linea:

```
# sysctl -w <TUNABLE_CLASS>.<PARAMETER>=<TARGET_VALUE> >> /etc/sysctl.conf
```
**Nota:** También puede editar directamente el archivo **/etc/sysctl.conf**, para que los cambios tengan efecto puede reinicar el sistema o ejecutar:
```
# sysctl -p /etc/sysctl.conf
```

Este cambio anula los valores por defecto de los parámetros del kernel. Los cambios de los nuevos valores en los parámetros tienen un efecto inmediato y son persistentes al reinicio.

***
Ejemplos:

* Listar los parámetros de kernel que tengan como patrón (ipv4 icmp ignore)
```
sysctl -a --pattern 'ipv4.*icmp.*ignore'
```

* Modificar de manera persistente el parámetro net.ipv4.icmp_echo_ignore_all=1. Esto restringirá las peticiones de tipo ICMP al servidor.
```
# sysctl -w net.ipv4.icmp_echo_ignore_all=1 >> /etc/sysctl.conf 
```

* Para aplicar los cambios sin reiniciar ejecutar el siguiente comando:
```
# sysctl -p /etc/sysctl.conf 
net.ipv4.icmp_echo_ignore_all = 1
```

* Para validar la configuración abra un terminal externo en su estación de conexión y trate de hacer un ping a la ip del servidor, este debe mostrar un mensaje de "Host de destino inaccesible."
```
ping 192.168.100.91

Haciendo ping a 192.168.100.91 con 32 bytes de datos:
Respuesta desde 172.16.1.10: Host de destino inaccesible.
Respuesta desde 172.16.1.10: Host de destino inaccesible.
Respuesta desde 172.16.1.10: Host de destino inaccesible.
Respuesta desde 172.16.1.10: Host de destino inaccesible.
```

* Configure manualmente el archivo de configuración /etc/sysctl.conf y cambie el valor de net.ipv4.icmp_echo_ignore_all = 0, agregue un comentario y grabe el archivo. Su configuración debe ser similar a esta salida.

```
# cat /etc/sysctl.conf 
...
# Drop icmp packages
net.ipv4.icmp_echo_ignore_all = 0
```

* Para aplicar los cambios sin reiniciar ejecutar el siguiente comando:

```
sysctl -p /etc/sysctl.conf 
net.ipv4.icmp_echo_ignore_all = 0
```

* Para validar la configuración abra un terminal externo en su estación de conexión y trate de hacer un ping a la ip del servidor, en esta oportunidad este debe volver a responder con normalidad.

```
ping 192.168.0.91

Haciendo ping a 192.168.0.91 con 32 bytes de datos:
Respuesta desde 192.168.0.91: bytes=32 tiempo<1m TTL=64
Respuesta desde 192.168.0.91: bytes=32 tiempo<1m TTL=64
Respuesta desde 192.168.0.91: bytes=32 tiempo<1m TTL=64
Respuesta desde 192.168.0.91: bytes=32 tiempo<1m TTL=64
```

***
## Uso de los archivos de configuración en **/etc/sysctl.d/** para ajustar los parámetros del kernel
El siguiente procedimiento describe como utilizar el directorio /etc/sysctl.d/ para establecer parámetros de kernel persistentes.

Procedimiento

1. Cree un nuevo archivo de configuración en /etc/sysctl.d/:
```
# vim /etc/sysctl.d/<some_file.conf>
```
**Nota:** De preferencia trate de utilizar nombres referenciales a con respecto a la configuración que desea realizar.

2. Ingrese los parametros de kernel, uno por linea hasta completar su configuración:
```
<TUNABLE_CLASS>.<PARAMETER>=<TARGET_VALUE>
<TUNABLE_CLASS>.<PARAMETER>=<TARGET_VALUE>
...
```

3. Guarde los cambios dentro del archivo de configuración.

4. Reinicie la maquina para que los cambios tengan efecto.

* Alternativamente, puede aplicar los cambios sin necesidad de reiniciar utilizando:
```
sysctl -p /etc/sysctl.d/<some_file.conf>
```
***
Ejemplos:
* Cree un archivo /etc/sysctl.d/60-netipv4_sysctl.conf y deposite una regla para el parametro net.ipv4.ip_forward = 0, tambien agregar el comentario  Ensure IP forwarding is disabled para poder saber a que se refiere la configuracion. Tomar la siguiente salida como referencia. 
```
# cat /etc/sysctl.d/60-netipv4_sysctl.conf 
# Ensure IP forwarding is disabled
net.ipv4.ip_forward = 0
```

* Para aplicar los cambios sin reiniciar ejecutar el siguiente comando:
```
sysctl -p /etc/sysctl.d/60-netipv4_sysctl.conf 
net.ipv4.ip_forward = 0
```
***

## Configurar los parámetros del kernel temporalmente a través de /proc/sys/
Este procedimiento describe como configurar los parámetros de kernel de forma temporal a través del sistema de archivos virtual **/proc/sys**

Procedimiento:

1. Identifique un parametro de kernel que desee configurar:
```
# ls -l /proc/sys/<TUNABLE_CLASS>/
```
Los archivos con permisos de escritura devueltos por el comando pueden utilizarse para configurar el kernel. Los archivos con permisos de sólo lectura proporcionan información sobre la configuración actual.

2. Asignar un valor al parámetro de kernel que desee configurar:
```
# echo <TARGET_VALUE> > /proc/sys/<TUNABLE_CLASS>/<PARAMETER>
```
**Nota:** Estos cambios son temporales una vez que el sistema se reinicie se perderán.

3. Para verificar el parámetro de kernel configurado ejecute el siguiente comando:
```
# cat /proc/sys/<TUNABLE_CLASS>/<PARAMETER>
```
***
Ejemplos:
* Listar el directorio **/proc/sys**
```
ls -l /proc/sys
total 0
dr-xr-xr-x. 1 root root 0 Feb  6 18:28 abi
dr-xr-xr-x. 1 root root 0 Feb  6 17:15 crypto
dr-xr-xr-x. 1 root root 0 Feb  6 18:28 debug
dr-xr-xr-x. 1 root root 0 Feb  6 18:28 dev
dr-xr-xr-x. 1 root root 0 Feb  6 17:15 fs
dr-xr-xr-x. 1 root root 0 Feb  6 17:15 kernel
dr-xr-xr-x. 1 root root 0 Feb  6 17:15 net
dr-xr-xr-x. 1 root root 0 Feb  6 18:28 user
dr-xr-xr-x. 1 root root 0 Feb  6 17:15 vm
```

*  Listar el contenido del archivo **/proc/sys/net/ipv4/ip_local_port_range**
```
cat /proc/sys/net/ipv4/ip_local_port_range 
32768   60999
```
* Configurar el rango de puertos de 32768 a 62000
```
echo "32768 62000" > /proc/sys/net/ipv4/ip_local_port_range
```

* Listar nuevamente el contenido de los puertos locales
```
cat /proc/sys/net/ipv4/ip_local_port_range 
32768   62000
```
***
**Nota:** 
* Para información complementaria consultar la documentación de [kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/index.html)
* Tambien puede instalar el paquete kernel-doc y consultar la documentacion en /usr/share/doc/kernel-doc-<kernel-version>/Documentation/ip-sysctl.rst
```
# dnf install kernel-doc -y
# vim /usr/share/doc/kernel-doc-5.14.0-162.12.1.el9_1/Documentation/networking/ip-sysctl.rst
```

# Administración de parámetros de afinamiento con TuneD. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Modificar configurar y crear perfiles de afinamiento del sistema operativo vía TuneD.

## Definición de TuneD (Teoría - Demostración)
TuneD es un servicio que monitorea el sistema y optimiza el rendimiento bajo ciertas cargas de trabajo. El núcleo de TuneD son los perfiles, que ajustan su sistema para diferentes casos de uso.

TuneD se distribuye con una serie de perfiles predefinidos para casos de uso como:

* High throughput
* Low latency
* Saving power

También puede configurar Tuned para reaccionar a los cambios en el uso del dispositivo y ajustar la configuración para mejorar el rendimiento de los dispositivos activos y reducir el consumo de energía de los dispositivos inactivos.

Un análisis detallado de un sistema puede llevar mucho tiempo. Tuned proporciona una serie de perfiles predefinidos para casos de uso típicos. También puede crear, modificar y eliminar perfiles personalizados. 

**Perfiles de ajuste distribuido para Red Hat Enterprise Linux 9**
| Perfil| Proposito |
| --- | --- |
| balanced| Ideal para los sistemas que requieren un equilibrio entre ahorro de energía y rendimiento.|
| powersave| Ajusta el sistema para maximizar el ahorro de energía.|
| throughput-performance| Ajusta el sistema para maximizar el rendimiento.|
| accelerator-performance| Ajusta lo mismo que throughput-performance y tambiénreduce la latencia a menos de 100 μs. |
| latency-performance| Ideal para los sistemas de servidores que requieren bajalatencia a expensas del consumo de energía.|
| network-throughput| Este perfil se deriva del perfil throughput-performance.Se aplican parámetros de ajuste de red adicionales para maximizar el rendimiento de la red. |
| network-latency| Este perfil se deriva del perfil latency-performance. Habilita parámetros de ajuste de red adicionales para proporcionar una baja latencia de red.|
| desktop| Este perfil se deriva del perfil balanced. Proporciona una respuesta más rápida de las aplicaciones interactivas.|
| hpc-compute| Este perfil se deriva del perfil latency-performance. Ideal para computación de alto rendimiento.|
| virtual-guest| Ajusta el sistema para maximizar el rendimiento si se ejecuta en una máquina virtual.|
| virtual-host| Ajusta el sistema para maximizar el rendimiento si actúa como host de máquinas virtuales.|
| intel-sst| Optimizado para sistemas con configuraciones de tecnología Intel Speed Select. Úselo como superposición en otros perfiles.|
| optimize-serial-console| Aumenta la capacidad de respuesta de la consola serial. Úselo como superposición en otros perfiles.|

### Archivos de configuracion TuneD y ubicacion de perfiles TuneD

Para instalar tuned debemos seguir los siguientes pasos

```
# dnf install tuned -y
```

Luego habiltamos el servicio tuned de forma persistente
```
# systemctl enable --now tuned
```

Luego consultamos el estado del servicio
```
# systemctl status tuned
```

Una vez instalado el podremos explorar el archivo de configuracion principal en:
```
# vim /etc/tuned/tuned-main.conf
```

Los perfiles TuneD se encuentran en los siguientes directorios:

* En el directorio **/usr/lib/tuned/** encontraremos la configuracion por defecto de los perfiles que maneja tuned. Cada perfil se encuentra en una carpeta con el nombre referente al mismo, la cual contiene un archivo llamado tuned.conf que contiene la configuracion del perfil.

```
# cd /usr/lib/tuned/
```

```
# ls -l
total 16
drwxr-xr-x. 2 root root    24 Feb  8 17:34 accelerator-performance
drwxr-xr-x. 2 root root    24 Feb  8 17:34 balanced
drwxr-xr-x. 2 root root    24 Feb  8 17:34 desktop
-rw-r--r--. 1 root root 15373 Aug 19 13:28 functions
drwxr-xr-x. 2 root root    24 Feb  8 17:34 hpc-compute
drwxr-xr-x. 2 root root    24 Feb  8 17:34 intel-sst
drwxr-xr-x. 2 root root    24 Feb  8 17:34 latency-performance
drwxr-xr-x. 2 root root    24 Feb  8 17:34 network-latency
drwxr-xr-x. 2 root root    24 Feb  8 17:34 network-throughput
drwxr-xr-x. 2 root root    24 Feb  8 17:34 optimize-serial-console
drwxr-xr-x. 2 root root    41 Feb  8 17:34 powersave
drwxr-xr-x. 2 root root    27 Feb  8 17:34 recommend.d
drwxr-xr-x. 2 root root    24 Feb  8 17:34 throughput-performance
drwxr-xr-x. 2 root root    24 Feb  8 17:34 virtual-guest
drwxr-xr-x. 2 root root    24 Feb  8 17:34 virtual-host
```
```
# tree throughput-performance/
throughput-performance/
└── tuned.conf
```


*En el directorio **/etc/tuned/** podremos configurar y personalizar los perfiles que querramos que tengan una configuracion particular, este directorio tiene mayor presedencia sobre el directorio **/usr/lib/tuned/**. Por lo que si 2 perfiles existen en ambas rutas la de **/etc/tuned/** tendra mayor precedencia.

```
# cd /etc/tuned/
```

```
# ls -l
total 16
-rw-r--r--. 1 root root   14 Feb  8 17:35 active_profile
-rw-r--r--. 1 root root 1111 Aug 19 13:28 bootcmdline
-rw-r--r--. 1 root root    0 Feb  8 17:35 post_loaded_profile
-rw-r--r--. 1 root root    5 Feb  8 17:35 profile_mode
drwxr-xr-x. 2 root root    6 Aug 19 15:45 recommend.d
-rw-r--r--. 1 root root 1730 Aug 19 15:45 tuned-main.conf
```

### Comandos TuneD

Para identificar el perfil activo ejecutar:
```
# tuned-adm active
Current active profile: virtual-guest
```

Para listar los perfiles disponibles en tuned ejecutar:
```
# tuned-adm list
Available profiles:
- accelerator-performance     - Throughput performance based tuning with disabled higher latency STOP states
- balanced                    - General non-specialized tuned profile
- desktop                     - Optimize for the desktop use-case
- hpc-compute                 - Optimize for HPC compute workloads
- intel-sst                   - Configure for Intel Speed Select Base Frequency
- latency-performance         - Optimize for deterministic performance at the cost of increased power consumption
- network-latency             - Optimize for deterministic performance at the cost of increased power consumption, focused on low latency network performance
- network-throughput          - Optimize for streaming network throughput, generally only necessary on older CPUs or 40G+ networks
- optimize-serial-console     - Optimize for serial console use.
- powersave                   - Optimize for low power consumption
- throughput-performance      - Broadly applicable tuning that provides excellent performance across a variety of common server workloads
- virtual-guest               - Optimize for running inside a virtual guest
- virtual-host                - Optimize for running KVM guests
Current active profile: virtual-guest
```

Para modificar el perfil actual al perfil network-throughput ejecutamos:
```
# tuned-adm profile network-throughput
```

Para verificar que el perfil ha tomado el cambio ejecutamos:
```
# tuned-adm active
Current active profile: network-throughput
```

Para consultar por un perfil recomendado ejecutar:
```
# tuned-adm recommend 
virtual-guest
```

Para desactivar el perfil tuned ejecutar:
```
# tuned-adm off
```
```
# tuned-adm active
No current active profile.
```




Podemos crear un perfil de tuned a medida en caso que los perfiles disponibles no cumplan con los requerimientos que necesitamos. Para crear un perfil nuevo llamado my_custom_profile procedemos a ejecutar los siguientes comandos:

* Crear un directorio dentro de /etc/tuned/my_custom_profile/
```
# mkdir -pv /etc/tuned/my_custom_profile/
```

* Crear el archivo de configuracion tuned.conf dentro de /etc/tuned/my_custom_profile/, debera contener la informacion que se muestra en la siguiente salida.
```
# cat /etc/tuned/my_custom_profile/tuned.conf
[main]
summary=Custom profile for testing purpose
description=Testing Profile
include=balanced

[cpu]
force_latency=1

[vm]
transparent_hugepages=never

[sysctl]
kernel.sysrq=1
vm.nr_hugepages=4100
kernel.numa_balancing=0 
```

* Verificar que se ha adicionado un nuevo perfil a la lista
```
# tuned-adm list
Available profiles:
...
- my_custom_profile           - Custom profile for testing purpose
```
Con el perfil creado listamos los perfiles disponibles
<br>`# tuned-adm list`

Antes de aplicar el nuevo perfil verificamos el valor del parámetro de sysctl kernel.sysrq
```
# sysctl -a | grep sysrq`
```

Aplicamos el perfil creado
```
# tuned-adm profile my_custom_profile
```

Verificamos el perfil este como activo
```
# tuned-adm active
Current active profile: my_custom_profile
```

Verificamos el parámetro de sysctl
```
# sysctl -a | grep sysrq
```

# Laboratorio: Configurando parametros de afinamiento con sysctl y tuned.
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Hacer una copia del archivo /etc/sshd_config y colocarlo en /root como sshd_config_template luego editar el archivo sshd_config_template entre al archive y coloque el modo de numeración de linea.
2. Modificar la directiva de #LoginGraceTime 2m yes a LoginGraceTime 5m  utilizando la función de buscar (/), luego edite y grabe sin salir del archivo.
3. Modificar la directiva #ListenAddress 0.0.0.0 a ListenAddress <ipv4_asignada> utilizando el modo de ejecución :%s/\<old\>/\<new\>/g
4. Copiar las primeras 10 lineas del archivo sshd_config_template y pegarlas al final del archivo.
5. Modificar la directiva #Banner none a Banner /etc/issue que se encuentra en la linea 123, utilizando el modo de ejecucion :\<number_line\> 
6. Grabar los cambios en un nuevo archivo que se llame sshd_config_template_final.

Solución:














<h3><br><strong>## Laboratorio 01: Configurando parámetros de sysctl</strong></h3>

En este ejercicio se va a restringir la opción de ping al servidor, primero validamos la opcion de ping
Ingresamos a nuestro equipo client e intentamos hacer ping al server, en caso de tener respuesta regresamos al server y ejecutamos el comando
<br>`# sysctl -w net.ipv4.icmp_echo_ignore_all=1`

Ingresamos a nuestro equipo client e intentamos hacer ping al server otra vez, para que este parametro sea permanente modificamos el archivo de configuración
<br>`# vi /etc/sysctl.conf`
<br>`net.ipv4.icmp_echo_ignore_all = 1`

Hacemos el cambio persistente con
<br>`# sysctl -p`

Si queremos recuperar el ping temporalmente usamos
<br>`# sysctl -w net.ipv4.icmp_echo_ignore_all=0`

<h3><br><strong>## Laboratorio 02: Perfiles de tuned</strong></h3>
Verificamos el perfil de tuned actual con
<br>`# tuned-adm active`

Para modificar el perfil actual al perfil network-throughput usamos
<br>`# tuned-adm profile network-throughput`

Volvemos a verificar el perfil activo con
<br>`# tuned-adm active`

Podemos verificar cual es el perfil que el sistema recomienda
<br>`# tuned-adm recommend`

Podemos aplicar el perfil recomendado con
<br>`# tuned-adm auto_profile`

Volvemos a verificar el perfil activo con
<br>`# tuned-adm active`

<h3><br><strong>## Laboratorio 03: Perfiles customizado de tuned</strong></h3>
Creamos el perfil de tuned migraciones
<br>`# mkdir /usr/lib/tuned/migraciones`

Luego creamos el archivo de configuración y editamos su contenido para que tenga los parametros de deseamos
<br>`# vi /usr/lib/tuned/migraciones/tuned.conf` 
<br>[main]
<br>include=balanced
<br>
<br>[cpu]
<br>force_latency=1
<br>
<br>[vm]
<br>transparent_hugepages=never
<br>
<br>[sysctl]
<br>kernel.sysrq=1
<br>vm.nr_hugepages=4100
<br>kernel.numa_balancing=0
<br>

Con el perfil creado listamos los perfiles disponibles
<br>`# tuned-adm list`

Antes de aplicar el nuevo perfil verificamos el parámetro de sysctl kernel.sysrq
<br>`# sysctl -a | grep sysrq`

Aplicamos el perfil
<br>`# tuned-adm profile migraciones`

Verificamos el perfil activo
<br>`# tuned-adm active`

Verificamos el parámetro de sysctl
<br>`# sysctl -a | grep sysrq`


<p><br><a href="rhel">volver</a></p>
