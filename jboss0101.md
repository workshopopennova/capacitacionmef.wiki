<h1>Día 01: Introducción a Red Hat JBoss</h1>

<p>
<strong>Meta:</strong>
<br>Entender el sistema Red Hat Jboss.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Conocer la solución Red Hat JBoss
</p>

<h3><strong>Productos Red Hat JBoss</strong></h3>
Teoria de los productos JBoss

<h3><strong>JBoss Enterprise Application Platform</strong></h3>

<h3><strong>¿Qué es JBoss?</strong></h3>

JBoss es un servidor de aplicaciones Java EE de código abierto implementado en Java puro.  Al estar basado en Java, JBoss puede ser utilizado en cualquier sistema operativo, para así estar disponible la máquina virtual de Java.  JBoss implementa todo el estándar JEE.  El  «JBoss Enterprise Application Platform» es el primer servidor de aplicaciones de código abierto, preparado para la producción y certificado JEE 6.0, disponible en el mercado, ofreciendo una plataforma de alto rendimiento para aplicaciones de e-business.

<h3><strong>Las características destacadas de JBoss incluyen :</strong></h3>

<br>Producto de licencia de código abierto sin coste adicional.
<br>Cumple todos los estándares.
<br>Confiable a nivel de empresa.
<br>Incrustable, orientado a arquitectura de servicios.
<br>Servicios del middleware para cualquier objeto de Java.


<h3><strong>Funciones de JBoss EAP</strong></h3>

| Característica | Descripción |
| --- | --- |
| Cumple con Java EE 7 | Perfil completo y web de Java Enterprise Edition 7 certificado. |
| Dominio administrado | Gestión centralizada de varias instancias de servidores y hosts físicos, al tiempo que el servidor autónomo permite una única instancia de servidor. Gestión de configuración, implementación, vinculación de sockets, módulos, extensiones y propiedades del sistema por grupo de servidores. Gestión centralizada y simplificada de la seguridad de las aplicaciones (incluidos los dominios de seguridad). |
| Consola de administración y CLI de administración | Nuevas interfaces de administración de dominios o servidores autónomos. La CLI de administración también incluye un modo de lote que puede generar scripts y automatizar las tareas de administración. No se recomienda editar directamente los archivos de configuración de JBoss EAP XML. |
| Distribución de directorio simplificada | El directorio de módulos contiene todos los módulos del servidor de aplicaciones. Los directorios de dominio y autónomo contienen los artefactos y archivos de configuración para implementaciones de dominio y autónomas respectivamente. |
| Mecanismo modular de carga de clases | Los módulos se cargan y se descargan a pedido. Esto mejora el rendimiento, otorga beneficios para la seguridad y reduce los tiempos de inicio e reinicio. |
| Gestión optimizada de fuentes de datos | Los controladores de la base de datos se implementan como otros servicios. Asimismo, las fuentes de datos se crean y se gestionan mediante la consola de administración y la CLI de administración. |


<h3><strong>Subsistemas</strong></h3>

Muchas de las API y capacidades expuestas a aplicaciones implementadas en JBoss EAP se organizan en subsistemas. Estos subsistemas pueden ser configurados por administradores para proporcionar un comportamiento diferente, según la meta de la aplicación. Por ejemplo, si una aplicación requiere una base de datos, se puede configurar una fuente de datos en el subsistema datasources a la que puede acceder la aplicación después de ser implementada en ese servidor o dominio JBoss EAP.


<h3><strong>Alta disponibilidad</strong></h3>

La alta disponibilidad (HA) en JBoss EAP se refiere a varias instancias de JBoss EAP que trabajan a la par para proporcionar aplicaciones más resistentes a fluctuaciones en el tráfico, la carga del servidor y la falla del servidor. HA incorpora conceptos como escalabilidad, balanceo de carga y tolerancia a fallas.


<h3><strong>Modos operativos</strong></h3>

Además de ofrecer funcionalidad y API a sus aplicaciones, JBoss EAP tiene capacidades de administración potentes. Estas capacidades de administración difieren según el modo operativo que se usa para iniciar JBoss EAP. JBoss EAP ofrece un modo operativo de servidor autónomo para gestionar instancias discretas y un modo operativo de servidor administrado para gestionar grupos de instancias desde un único punto de control.


<h3><strong>Ejemplo básico</strong></h3>
<p align="center"><img src="https://raw.githubusercontent.com/workshopopennova/tecnologiasredhat/master/jboss_images/jboss143.png">

En este ejemplo se muestra una configuración simple de JBoss EAP. La instancia de JBoss EAP cuenta con dos aplicaciones implementadas. También está configurada para conectarse a una base de datos mediante el subsistema datasources y el servidor Kerberos, el cual puede usar el subsistema security de legado o el subsistema elytron. Estas conexiones se exponen a las aplicaciones implementadas. La instancia JBoss EAP gestiona solicitudes a través del subsistema undertow y dirige estas solicitudes a la aplicación adecuada. Las aplicaciones usan las API expuestas por JBoss EAP para conectarse a la base de datos y el servidor Kerberos, y llevan a cabo su lógica empresarial implementada. Después de finalizar, las aplicaciones envían una respuesta al solicitante a través del subsistema undertow.

<h3><strong>Ejemplo ampliado</strong></h3>
<p align="center"><img src="https://raw.githubusercontent.com/workshopopennova/tecnologiasredhat/master/jboss_images/jboss144.png">

En este ejemplo se ilustra una configuración más compleja que implica tres instancias de JBoss EAP, dispuestas en un dominio gestionado con un balanceador de carga o un servidor web. Las tres instancias también están configuradas para respaldar una alta disponibilidad a través del balanceo de carga mediante mod_cluster y de la replicación de sesiones mediante Infinispan. Las tres instancias de JBoss EAP tienen una aplicación web, un servicio web y EJB implementados. Una instancia de JBoss EAP tiene una cola JMS configurada a través del subsistema messaging-activemq. Las tres instancias de JBoss EAP tienen conexiones a una base de datos a través de la fuente de datos. También tienen una conexión con el servidor LDAP mediante el subsistema security de legado o el subsistema elytron. Asimismo, una instancia de JBoss EAP está configurada para conectarse a un agente de mensajes externo a través del subsistema messaging-activemq. Estas conexiones configuradas se exponen a las aplicaciones, los servicios web, EJB y colas JMS implementadas en esa respectiva instancia.

Todas las solicitudes entrantes destinadas a la aplicación, el servicio web o EJB son recibidas en primer lugar por el balanceador de carga o el servidor web. En función del algoritmo de balanceo de carga configurado y la información provista por cada instancia de JBoss EAP, el servidor web o el balanceador de carga dirige esa solicitud a la instancia de JBoss EAP adecuada. La instancia de JBoss EAP maneja las solicitudes a través del subsistema undertow y dirige estas solicitudes a la aplicación adecuada. Las aplicaciones usan las API expuestas por JBoss EAP para conectarse a la base de datos y el servidor Kerberos, y llevar a cabo su lógica empresarial implementada. Después de finalizar, las aplicaciones envían una respuesta al solicitante a través del subsistema undertow. Toda información no persistida, como, por ejemplo, la información de la sesión, se propaga entre las instancias de JBoss EAP a través del subsistema infinispan.


<h3><strong>¿Qué es el modelo de suscripciones de Red Hat?</strong></h3>

El modelo de suscripciones de Red Hat está en vigencia desde hace más de 20 años, y se tienen en cuenta los comentarios de los clientes a la hora de actualizarlas. La suscripción a Red Hat permite que los clientes descarguen el software empresarial probado y certificado de Red Hat. Además, proporciona orientación, estabilidad y seguridad para que implemente con confianza estos productos, incluso en los entornos más importantes.

Una suscripción activa de Red Hat le permite acceder a nuestros sistemas de software en cualquier momento, incluso cuando encuentran en la etapa de desarrollo. Solo necesita mantener una suscripción activa por cada recurso que utiliza los sistemas de software de Red Hat, lo cual le permitirá aprovechar al máximo nuestras ofertas.


<h3><strong>¿Cuáles son los aspectos de las suscripciones de Red Hat que marcan la diferencia?</strong></h3>

Las suscripciones de Red Hat le ofrecen códigos listos para la producción, gestión del ciclo de vida, interoperabilidad de los sistemas de software y acceso a especialistas y herramientas, para que avance su empresa. Además, le ofrecen:

<br>Tecnologías de open source estables, lo suficientemente organizadas y optimizadas para utilizarlas en las empresas
<br>Un asesor de confianza responsable que le brindará seguridad
<br>El conocimiento de las comunidades open source y la posibilidad de influir en ellas, para generar innovaciones y desarrollar aplicaciones
<br>Acceso al servicio de asistencia técnica, la documentación y las herramientas
<br>Flexibilidad para trabajar en sus proyectos, con soluciones compatibles que no dependen de ningún proveedor, además de ciclos de vida más largos
<br>Trabajo en conjunto con Red Hat, desde la prueba de la viabilidad de los conceptos (POC) hasta la implementación, y mucho más
<br>Acceso a un amplio ecosistema de partners


<h3><strong>¿Qué incluyen las suscripciones?</strong></h3>

Las suscripciones activas de Red Hat le proporcionan todo lo necesario para que ejecute sus sistemas de manera confiable y segura, incluso los que son cruciales para la empresa. Es mucho más que un software: brinda acceso a una comunidad de expertos, recursos para adquirir conocimientos, actualizaciones de seguridad y herramientas de asistencia

<br><strong>Distribución continua</strong>
<br>Parches
<br>Corrección de errores
<br>Actualizaciones
<br>Mejoras
<br><strong>Asistencia técnica</strong>
<br>Disponibilidad permanente
<br>Cantidad ilimitada de incidentes
<br>Enrutamiento basado en especializaciones
<br>Responsabilidad por los casos que involucran productos de otros proveedores
<br>Múltiples canales
<br><strong>Compromisos</strong>
<br>Certificaciones de hardware
<br>Certificaciones de software
<br>Certificaciones de proveedores de nube
<br>Garantía del software
<br><strong>Experiencia</strong>
<br>Red Hat Product Security
<br>Portal de clientes de Red Hat
<br>Base de conocimientos
<br>Laboratorios del Portal de clientes
<br>Planes de estudios de las capacitaciones


<h3><strong>¿Cómo acceden los clientes a los beneficios de las suscripciones?</strong></h3>

El galardonado Portal de clientes de Red Hat le permite aprovechar al máximo los beneficios de las suscripciones. Desde allí, puede gestionarlas; descargar soluciones y productos específicos para su entorno, y obtener más información sobre ellos; comunicarse con los partners y la comunidad de Red Hat, y buscar contenido técnico para aprovechar al máximo nuestras soluciones.

<p align="center"><img src="https://raw.githubusercontent.com/workshopopennova/tecnologiasredhat/master/jboss_images/jboss145.png">


<p><br><a href="jboss">volver</a></p>