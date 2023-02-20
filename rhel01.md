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
[root@server ~]# ls -l /dev/sda*
brw-rw----. 1 root disk 8, 0 Feb  5 22:48 /dev/sda
brw-rw----. 1 root disk 8, 1 Feb  5 22:48 /dev/sda1
brw-rw----. 1 root disk 8, 2 Feb  5 22:48 /dev/sda2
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
-rwxr-xr-x. 1 root root 9514352 Jan 16 17:46 /boot/vmlinuz-0-rescue-f8ac68383da945698bed9b8dda74937e
-rwxr-xr-x. 1 root root 9514352 Sep 23  2020 /boot/vmlinuz-4.18.0-240.el8.x86_64
```

```
[root@server ~]# ls -l /boot/initramfs-*
-rw-------. 1 root root 77660387 Jan 16 17:46 /boot/initramfs-0-rescue-f8ac68383da945698bed9b8dda74937e.img
-rw-------. 1 root root 34220114 Jan 16 17:48 /boot/initramfs-4.18.0-240.el8.x86_64.img
-rw-------. 1 root root 19383799 Jan 18 14:20 /boot/initramfs-4.18.0-240.el8.x86_64kdump.img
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
MemTotal:        1860548 kB
MemFree:         1398908 kB
MemAvailable:    1486680 kB
Buffers:            3164 kB
Cached:           215492 kB
SwapCached:            0 kB
Active:           183556 kB
Inactive:         118632 kB
Active(anon):      85124 kB
Inactive(anon):    15372 kB
Active(file):      98432 kB
Inactive(file):   103260 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       2097148 kB
SwapFree:        2097148 kB
Dirty:                 0 kB
Writeback:             0 kB
AnonPages:         83560 kB
Mapped:            86380 kB
Shmem:             16964 kB
KReclaimable:      34028 kB
Slab:              91644 kB
SReclaimable:      34028 kB
SUnreclaim:        57616 kB
KernelStack:        3468 kB
PageTables:         6544 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:     3027420 kB
Committed_AS:     378748 kB
VmallocTotal:   34359738367 kB
VmallocUsed:           0 kB
VmallocChunk:          0 kB
Percpu:              612 kB
HardwareCorrupted:     0 kB
AnonHugePages:     14336 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
Hugetlb:               0 kB
DirectMap4k:      106432 kB
DirectMap2M:     1990656 kB
DirectMap1G:           0 kB
```
7. Listar la información correspondiente al procesador instalado.
```
[root@server ~]# cat /proc/cpuinfo
processor       : 0
vendor_id       : AuthenticAMD
cpu family      : 23
model           : 1
model name      : AMD EPYC 7371 16-Core Processor
stepping        : 2
microcode       : 0x8001230
cpu MHz         : 3094.187
cache size      : 512 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 13
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 syscall nx mmxext fxsr_opt pdpe1gb rdtscp lm constant_tsc rep_good nopl tsc_reliable nonstop_tsc cpuid extd_apicid pni pclmulqdq ssse3 fma cx16 sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand hypervisor lahf_lm extapic cr8_legacy abm sse4a misalignsse 3dnowprefetch osvw ssbd ibpb vmmcall fsgsbase bmi1 avx2 smep bmi2 rdseed adx smap clflushopt xsaveopt xsavec xsaves arat
bugs            : fxsave_leak sysret_ss_attrs null_seg spectre_v1 spectre_v2 spec_store_bypass
bogomips        : 6188.37
TLB size        : 2560 4K pages
clflush size    : 64
cache_alignment : 64
address sizes   : 43 bits physical, 48 bits virtual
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