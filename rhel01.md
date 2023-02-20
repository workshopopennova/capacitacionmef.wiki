# 1. Sistema de archivos linux
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel002.png)

**Meta:**
  * Entender los conceptos necesarios para la administración del sistema de archivos linux.

**Objetivos:** 
  * Describir como se organizan los archivos en Linux, y cual es el propósito de cada directorio en la jerarquía del sistema de archivos.

**Secciones:**
  * Describiendo el sistema de archivos linux conceptos. (Teoría - Quiz)

**Laboratorio:**
  * Explorando el sistema de archivos linux.

# Describiendo el sistema de archivos linux conceptos (Teoría)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Describir la jerarquía de sistema de archivos linux.
* Desplazarse e interactuar sobre el sistema de archivos linux.

# Sistema de archivos linux conceptos (Teoría - Quiz)

![Linux FS](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel001.png)

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Directorio | Descripción |
| --- | --- |
| / | Jerarquía Principal, conocida como raíz |
| /bin | Binarios y/o programas y/o ejecutables de usuarios regulares |
| /boot | Ejecutables, drivers, archivos de configuración de arranque |
| /dev | Dispositivos físicos y lógicos |
| /etc | Archivos de configuración del sistema operativo |
| /home | Espacio de trabajo de usuarios regulares |
| /lib | Librerías 32 bits |
| /lib64 | Librerías 64 bits |
| /mnt | Directorio sugerido para montar recursos de tipo NAS como cliente |
| /opt | Directorio sugerido para instalación de software de terceros |
| /run | Directorio de datos relevantes de procesos en ejecución (se destruye y recrea al reinicio) |
| /usr | Jerarquía secundaria, destinada a usuarios |
| /root | Espacio de trabajo del usuario root |
| /sbin | Binarios y/o programas y/o ejecutables de super usuario |
| /srv | Data para servicios provistas por el sistema |
| /media | Montaje para dispositivos como usb, cdrom, dvd |
| /sys | Directorio de archivos virtual, exporta información sobre dispositivos y sus controladoras |
| /tmp | Archivos temporales |
| /proc | Directorio de archivos virtual, documenta el kernel y estado de procesos como archivos de texto |
| /var | Archivos Variables |

# Describiendo el sistema de archivos linux conceptos (Test)
1. ¿Que directorio contiene información sobre dispositivos lógicos?
<br> a) /tmp
<br> b) /boot
<br> c) /devs
<br> d) /dev

2. ¿Que directorio contiene archivos de configuración persistentes?
<br> a) /root
<br> b) /etc
<br> c) /mnt
<br> d) /sbin

3. ¿Que directorio contiene la información de logs del sistema?
<br> a) /tmp
<br> b) /srv
<br> c) /var/cache
<br> d) /var/log

4. ¿Que directorio contiene información de procesos en ejecución?
<br> a) /root
<br> b) /opt
<br> c) /ran
<br> d) /run

5. ¿Que directorio es utilizado para la instalación de software de terceros?
<br> a) /bin
<br> b) /opt
<br> c) /media
<br> d) /usr

6. ¿Cuales de los siguientes directorios son temporales?
<br> a) /tmp ; /var/tmp
<br> b) /var/cache ; /var
<br> c) /proc ; /sys
<br> d) /mnt ; /srv

7. ¿Que directorio contiene información de arranque del sistema?
<br> a) /proc
<br> b) /boot
<br> c) /etc
<br> d) /usr/local

8. ¿Que directorio contiene los binarios del super usuario?
<br> a) /var
<br> b) /bin
<br> c) /sbin
<br> d) /dev

9. ¿Que directorio es considerado la raíz del sistema?
<br> a) /
<br> b) /root
<br> c) /home
<br> d) /boot

10. ¿Que directorio es utilizado como sugerencia para publicar recursos de servicios?
<br> a) /srv
<br> b) /mnt
<br> c) /opt
<br> d) /media

Solucionario:
| Pregunta| Alternativa |
| --- | --- |
| 1 | d |
| 2 | b |
| 3 | d |
| 4 | d |
| 5 | b |
| 6 | a |
| 7 | b |
| 8 | c |
| 9 | a |
| 10 | a |

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH.
3. Identificar la ruta donde se encuentran los archivos de log: messages y secure.
4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.
6. Listar la información correspondiente a la memoria ram instalada.
7. Listar la información correspondiente al procesador instalado.
8. Indicar a que velocidad esta negociando la interfaz de red ens192 o equivalente.
9. Indicar en que modo de transmisión se encuentra la interfaz de red ens192 o equivalente.
10. Identificar la ruta donde se encuentran la documentación del servicio ssh.

Solución:

1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
```
[root@server ~]# ls -l /dev/sd*
brw-rw----. 1 root disk 8,  0 Feb 19 12:11 /dev/sda
brw-rw----. 1 root disk 8,  1 Feb 19 12:11 /dev/sda1
brw-rw----. 1 root disk 8,  2 Feb 19 12:11 /dev/sda2
brw-rw----. 1 root disk 8,  3 Feb 19 12:11 /dev/sda3
brw-rw----. 1 root disk 8, 16 Feb 19 12:11 /dev/sdb
brw-rw----. 1 root disk 8, 32 Feb 19 12:11 /dev/sdc
brw-rw----. 1 root disk 8, 48 Feb 19 12:11 /dev/sdd
brw-rw----. 1 root disk 8, 64 Feb 19 12:11 /dev/sde
brw-rw----. 1 root disk 8, 80 Feb 19 12:11 /dev/sdf
```

2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH y examinarlo.
```
[root@server ~]# ls -l  /etc/ssh/sshd_config
-rw-------. 1 root root 4269 Feb  6 14:03 /etc/ssh/sshd_config
```
```
[root@server ~]# cat /etc/ssh/sshd_config
```

3. Identificar la ruta donde se encuentran los archivos de log: messages y secure. Luego examinarlos.
```
[root@server ~]# ls -l /var/log/messages
-rw-------. 1 root root 722571 Feb  6 14:04 /var/log/messages
```
```
[root@server ~]# cat var/log/messages
```

```
[root@server ~]# ls -l /var/log/secure
-rw-------. 1 root root 6546 Feb  6 13:51 /var/log/secure
```
```
[root@server ~]# cat /var/log/secure
```

4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
```
[root@server ~]# ls -l /boot/vmlinuz-*
-rwxr-xr-x. 1 root root 11649784 Feb 19 11:29 /boot/vmlinuz-0-rescue-a546eb06241948539f2fc8639d1d744a
-rwxr-xr-x. 1 root root 11649784 Sep 30 06:49 /boot/vmlinuz-5.14.0-162.6.1.el9_1.x86_64
```

```
[root@server ~]# ls -l /boot/initramfs-*
-rw-------. 1 root root 76276451 Feb 19 11:30 /boot/initramfs-0-rescue-a546eb06241948539f2fc8639d1d744a.img
-rw-------. 1 root root 36400959 Feb 19 11:32 /boot/initramfs-5.14.0-162.6.1.el9_1.x86_64.img
-rw-------. 1 root root 35595264 Feb 19 11:34 /boot/initramfs-5.14.0-162.6.1.el9_1.x86_64kdump.img
```
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.
```
[root@server ~]# ls -l /usr/lib
total 40
drwxr-xr-x.  2 root root     6 Aug 28 10:53 binfmt.d
drwxr-xr-x.  4 root root    76 Feb  2 13:23 debug
drwxr-xr-x.  4 root root   236 Feb  2 13:24 dracut
drwxr-xr-x.  2 root root    33 Feb  2 13:24 environment.d
drwxr-xr-x.  7 root root    81 Feb  2 13:23 firewalld
drwxr-xr-x. 84 root root 12288 Feb  2 13:24 firmware
dr-xr-xr-x.  2 root root     6 Apr 23  2020 games
drwxr-xr-x.  3 root root    21 Feb  2 13:23 grub
drwxr-xr-x.  6 root root    76 Feb  2 13:23 kbd
drwxr-xr-x.  2 root root    56 Feb  2 13:24 kdump
drwxr-xr-x.  3 root root    23 Aug 28 10:53 kernel
drwxr-xr-x. 38 root root  4096 Feb  2 13:23 locale
drwxr-xr-x.  2 root root    53 Feb  2 13:24 modprobe.d
drwxr-xr-x.  3 root root    35 Feb  2 13:24 modules
drwxr-xr-x.  2 root root    32 Feb  2 13:24 modules-load.d
drwxr-xr-x.  6 root root    77 Feb  2 13:24 NetworkManager
-rw-r--r--.  1 root root   501 Sep 23 04:38 os-release
drwxr-xr-x.  2 root root    50 Feb  2 13:24 polkit-1
drwxr-xr-x.  3 root root    27 Aug 18 07:35 python3.6
drwxr-xr-x.  5 root root  4096 Feb  2 13:23 rpm
dr-xr-xr-x.  2 root root     6 Apr 23  2020 sse2
drwxr-xr-x.  3 root root    24 Feb  2 13:23 swidtag
drwxr-xr-x.  2 root root   145 Feb  2 13:24 sysctl.d
drwxr-xr-x.  2 root root     6 Apr 23  2020 sysimage
drwxr-xr-x. 16 root root  4096 Feb  2 13:34 systemd
drwxr-xr-x.  2 root root    61 Feb  2 13:24 sysusers.d
drwxr-xr-x.  2 root root  4096 Feb  2 13:34 tmpfiles.d
drwxr-xr-x. 16 root root  4096 Feb  2 13:24 tuned
drwxr-xr-x.  4 root root   246 Feb  2 13:24 udev
```
6. Listar la información correspondiente a la memoria ram instalada.
```
[root@server ~]# cat /proc/meminfo
MemTotal:        3742436 kB
MemFree:         3280760 kB
MemAvailable:    3264676 kB
Buffers:            5348 kB
Cached:           179884 kB
SwapCached:            0 kB
Active:           115804 kB
Inactive:         147268 kB
Active(anon):       2268 kB
Inactive(anon):    87924 kB
Active(file):     113536 kB
Inactive(file):    59344 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       2097148 kB
SwapFree:        2097148 kB
Dirty:                 0 kB
Writeback:             0 kB
AnonPages:         77788 kB
Mapped:            55320 kB
Shmem:             12352 kB
KReclaimable:      30052 kB
Slab:              82460 kB
SReclaimable:      30052 kB
SUnreclaim:        52408 kB
KernelStack:        3376 kB
PageTables:         1740 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:     3968364 kB
Committed_AS:     283752 kB
VmallocTotal:   34359738367 kB
VmallocUsed:       25240 kB
VmallocChunk:          0 kB
Percpu:              484 kB
HardwareCorrupted:     0 kB
AnonHugePages:     24576 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
FileHugePages:         0 kB
FilePmdMapped:         0 kB
CmaTotal:              0 kB
CmaFree:               0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
Hugetlb:               0 kB
DirectMap4k:      118172 kB
DirectMap2M:     3026944 kB
DirectMap1G:     3145728 kB
```
7. Listar la información correspondiente al procesador instalado.
```
[root@server ~]# cat /proc/cpuinfo 
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 85
model name      : Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz
stepping        : 7
microcode       : 0x500320a
cpu MHz         : 2399.999
cache size      : 16896 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 22
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon nopl xtopology tsc_reliable nonstop_tsc cpuid tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch cpuid_fault invpcid_single ssbd ibrs ibpb stibp ibrs_enhanced fsgsbase tsc_adjust bmi1 avx2 smep bmi2 invpcid avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves arat pku ospke avx512_vnni md_clear flush_l1d arch_capabilities
bugs            : spectre_v1 spectre_v2 spec_store_bypass swapgs itlb_multihit mmio_stale_data retbleed eibrs_pbrsb
bogomips        : 4799.99
clflush size    : 64
cache_alignment : 64
address sizes   : 45 bits physical, 48 bits virtual
power management:
```
8. Indicar a que velocidad esta negociando la interfaz de red ens192 o equivalente.
```
[root@server ~]# cat /sys/class/net/ens192/speed
10000
```
9. Indicar en que modo de transmisión se encuentra la interfaz de red ens192 o equivalente.
```
[root@server ~]# cat /sys/class/net/ens192/duplex
full
```
10. Identificar la ruta donde se encuentran la documentación del servicio ssh.
```
[root@server ~]# ls -l /usr/share/doc/openssh/
total 448
-rw-r--r--. 1 root root 331065 Apr 17  2019 ChangeLog
-rw-r--r--. 1 root root   5493 Apr 17  2019 CREDITS
-rw-r--r--. 1 root root   9239 Apr 17  2019 INSTALL
-rw-r--r--. 1 root root   6333 Apr 17  2019 OVERVIEW
-rw-r--r--. 1 root root  18433 Apr 17  2019 PROTOCOL
-rw-r--r--. 1 root root    220 Apr 17  2019 PROTOCOL.agent
-rw-r--r--. 1 root root  12231 Apr 17  2019 PROTOCOL.certkeys
-rw-r--r--. 1 root root   4626 Apr 17  2019 PROTOCOL.chacha20poly1305
-rw-r--r--. 1 root root   1539 Apr 17  2019 PROTOCOL.key
-rw-r--r--. 1 root root   5254 Apr 17  2019 PROTOCOL.krl
-rw-r--r--. 1 root root   9079 Apr 17  2019 PROTOCOL.mux
-rw-r--r--. 1 root root   2451 Apr 17  2019 README
-rw-r--r--. 1 root root   1607 Apr 17  2019 README.dns
-rw-r--r--. 1 root root   4046 Apr 17  2019 README.platform
-rw-r--r--. 1 root root   2307 Apr 17  2019 README.privsep
-rw-r--r--. 1 root root   4890 Apr 17  2019 README.tun
-rw-r--r--. 1 root root   2600 Apr 17  2019 TODO
```

<p><br><a href="rhel">Volver al Indice</a></p>