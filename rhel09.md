<h1>Ajuste de rendimiento del sistema</h1>

<p>
<strong>Meta:</strong>
<br>Modificar los parametros de afinamiento del sistema
</p>


<p>
<strong>Secciones:</strong>
<br>- Tunning
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Ajustar sysctl</strong>
<br><strong>- Perfiles de tuned</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema RHEL 8</strong>

<h3><br><strong>## Definición de sysctl y tuned</strong></h3>
<br>El comando /sbin/sysctl es usado para visualizar, configurar y automatizar configuraciones del kernel en el directorio /proc/sys/
<br>Cada vez que el sistema arranque, el programa init ejecuta el script /etc/rc.d/rc.sysinit. Este script contiene un comando para ejecutar sysctl mediante el uso de /etc/sysctl.conf para determinar los valores pasados al kernel.Cualquier valor añadido a /etc/sysctl.conf surtirá efecto cada vez que el sistema arranque.

Para visualizar los parametros actuales del sysctl usamos el comando
<br>`# sysctl -a`

Para configurar los parámetros de sysctl modificamos el archivo de configuración
<br>`# vi /etc/sysctl.conf`
Forzamos la sincronización con el comando
<br>`# sysctl -p`

Algunos parámetros de ejemplo que se pueden customizar

Para que reinicie a los 10 segundos de entrar en un temido «kernel panic«.
<br>`kernel.panic=10`
 
Para aleatorizar las direcciones «mmap» y la VDSO.
<br>`kernel.randomize_va_space=2`

Ignorar errores malignos ICMP.
<br>`net.ipv4.icmp_ignore_bogus_error_responses=1`
 
Protegerte contra la creación o seguimiento de los enlaces.
<br>`fs.protected_hardlinks=1`
<br>`fs.protected_symlinks=1`

<h3>Tuned</h3>
<br>Tuned es un servicio que monitorea su sistema y optimiza el rendimiento bajo ciertas cargas de trabajo. El núcleo de Tuned son los perfiles , que ajustan su sistema para diferentes casos de uso.
<br>También puede configurar Tuned para reaccionar a los cambios en el uso del dispositivo y ajustar la configuración para mejorar el rendimiento de los dispositivos activos y reducir el consumo de energía de los dispositivos inactivos.
<br>Un análisis detallado de un sistema puede llevar mucho tiempo. Tuned proporciona una serie de perfiles predefinidos para casos de uso típicos. También puede crear, modificar y eliminar perfiles.

Para listar los perfiles disponibles en tuned
<br>`# tuned-adm list`

Cada perfil tiene un descripcion que detalla la funcion, para revisar el perfil actua lusamos
<br>`# tuned-adm active`

Para modificar el perfil actual al perfil network-throughput usamos
<br>`# tuned-adm profile network-throughput`

Volvemos a verificar el perfil activo con
<br>`# tuned-adm active`

Podemos crear un perfil de tuned a medida en caso los perfiles disponibles no cumplan con los requerimientos de las aplicaciones, para crear un perfil nuevo llamado custom01 empezamos creando la carpeta 
<br>`# mkdir /usr/lib/tuned/custom01`

Luego creamos el archivo de configuración y editamos su contenido para que tenga los parametros de deseamos
<br>`# vi /usr/lib/tuned/custom01/tuned.conf` 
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
<br>`# tuned-adm profile custom01`

Verificamos el perfil activo
<br>`# tuned-adm active`

Verificamos el parámetro de sysctl
<br>`# sysctl -a | grep sysrq`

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
