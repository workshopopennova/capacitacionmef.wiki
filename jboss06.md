<h1>Aseguramiento de plataforma</h1>

<p>
<strong>Meta:</strong>
<br>Entender los RBAC sobre JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Desplegar usuario, grupos y roles via GUI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>


<strong><h3>## Subsistema Security</h3></strong>

Antes de realizar cualquier operación, hacemos un respaldo temporal de nuestra instancia de jboss
```
[jboss-eap@server02 ~]$ tar -czvf standalone_bk01.tar.gz standalone/
```

Para este ejercicio vamos a reutilizar los recursos del datasource de MySql/MariaDB, específicamente el modulo y driver, por lo que el driver de mysql deberá estar disponible
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss85.png?raw=true"></p>

Ahora creamos una nueva base de datos dedicada a la autenticacion de usuarios, en este caso vamos a crear una base de datos InnoDB con la tabla usuario, sin embargo se recomienda crear mas tablas como las de permisos y roles

En el servidor jbossX1 con el usuario root creamos la nueva base de datos y agregamos información a ella
```
[root@jboss81 ~]#  mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 6666
Server version: 5.5.68-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE InnoDB;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> USE InnoDB;
Database changed

MariaDB [InnoDB]> CREATE TABLE usuario (login varchar(255) DEFAULT NULL, nombre varchar(255) DEFAULT NULL, password varchar(255) DEFAULT NULL, PRIMARY KEY (login)) ENGINE=InnoDB DEFAULT CHARSET=utf8;
Query OK, 0 rows affected (0.00 sec)

MariaDB [InnoDB]> INSERT INTO usuario(login,nombre, password) VALUES ('andy','Andy Reyes',SHA1('redhat')),('jaime','Jaime Zamudio',SHA1('centos')),('alvaro','Alvaro Quispe',SHA1('suse'));
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

MariaDB [InnoDB]> select * from usuario;
+--------+---------------+------------------------------------------+
| login  | nombre        | password                                 |
+--------+---------------+------------------------------------------+
| alvaro | Alvaro Quispe | 0bc9948b081ada720d27e3c73d23c6802dcc1f49 |
| andy   | Andy Reyes    | 3c767c41afb12ada140190ed82db3fd930e2efa3 |
| jaime  | Jaime Zamudio | b3a5425f7ebac5a1b19d0d34418ce0a4f64a7a51 |
+--------+---------------+------------------------------------------+
3 rows in set (0.00 sec)

MariaDB [InnoDB]> exit
Bye
```

Con la base de datos implementada crearemos un nuevo datasource llamado ```ejemplo_autenticacion```  que use justamente esa base de datos
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss86.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss87.png?raw=true"></p>

Customizamos el nombre del datasource a ```ejemplo_autenticacion``` y el jndi a ```java:jboss/datasources/ejemplo_autenticacion```
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss88.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss89.png?raw=true"></p>

Ingresamos los datos de conexión a la base de datos InnoDB
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss90.png?raw=true"></p>

Testeamos la conexión
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss91.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss92.png?raw=true"></p>

Ahora vamos al subsistema security donde vemos 4 security-domains creados por default, agregamos uno nuevo para nuestro ejemplo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss93.png?raw=true"></p>

Lo creamos con el nombre ```ejemplo-autenticacion-security-domain``` y el tipo default
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss94.png?raw=true"></p>

Ingresamos al nuevo security-domain, a la seccion de autenticacion donde agregaremos un nuevo modulo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss95.png?raw=true"></p>

El modulo sera Database
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss96.png?raw=true"></p>

Debido a un bug del entorno gráfico, las opciones del modulo lo agregaremos manipulando el XML, recuerde realizar un respaldo del archivo
```
[jboss-eap@jboss82 ~]$ cd standalone/configuration/
[jboss-eap@jboss82 configuration]$ cp standalone.xml standalone.xml.bk002
```

Ahora ingresamos al archivo standalone.xml y buscamos el modulo del tipo Database y reemplezamos las lineas
```
                </security-domain>
                <security-domain name="ejemplo-autenticacion-security-domain" cache-type="default">
                    <authentication>
                        <login-module code="Database" flag="required"/>
                    </authentication>
                </security-domain>
```

Por las lineas
```
                <security-domain name="ejemplo-autenticacion-security-domain" cache-type="default">
                    <authentication>
                        <login-module code="Database" flag="required">
                            <module-option name="dsJndiName" value="java:jboss/datasources/ejemplo_autenticacion"/>
                            <module-option name="principalsQuery" value="SELECT password FROM usuario WHERE login=?"/>
                            <module-option name="rolesQuery" value="SELECT 'registrado', 'Roles' FROM usuario WHERE login=?"/>
                            <module-option name="hashAlgorithm" value="SHA1"/>
                            <module-option name="hashEncoding" value="hex"/>
                            <module-option name="ignorePasswordCase" value="true"/>
                        </login-module>
                    </authentication>
                </security-domain>
```

Hacemos un reload a la instancia para que aplique los cambios, en caso de una mala manipluacion la instancia no iniciara por lo que deberá usar el respaldo para retornar a la configuración anterior

Con el datasource y el security-domain creados con los nombre indicados, podemos desplegar el app web-1.0-SNAPSHOT desde el ftp del salon en el server jbossX2
```
[jboss-eap@jboss82 ~]$ cd /tmp
[jboss-eap@jboss82 tmp]$ wget ftp://192.168.100.203/jboss/web-1.0-SNAPSHOT.war
100%[=========================================================>] 16,681      --.-K/s   in 0s

[jboss-eap@jboss82 tmp]$ cd
[jboss-eap@jboss82 ~]$ jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] deploy /tmp/web-1.0-SNAPSHOT.war
```

Verificamos la web del app  al enlace que indica acceso con login
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss97.png?raw=true"></p>

Accedemos con alguno de los usuarios en la base de datos
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss98.png?raw=true"></p>

Verificamos el acceso al app
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss99.png?raw=true"></p>

En caso ingresemos un usuario que no existe o una contraseña incorrecta veremos
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss100.png?raw=true"></p>


<h3><strong>Laboratorio</strong></h3>
<br>- Habilite el subsistema security para el acceso seguro de su aplicacion web-1.0-SNAPSHOT.war con autenticacion de base de datos


<p><br><a href="jboss">volver</a></p>




















