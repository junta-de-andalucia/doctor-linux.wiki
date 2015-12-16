
Detección de Hardware
==
 
NOTAS:

 
* Diagnóstico de tarjetas PCI
 
Distinguiremos dos tipos de programas:


**1. Programas de propósito general**


kudzu: programa para detectar y/o configurar hardware de todo tipo. No viene con Guadalinex. Para instalarlo, usa Synaptic:
Busca por 'kudzu'


Instale los paquetes 'kudzu' y 'kudzu-dev'


Le pedirá que instale tambien 'hwdata'. Es una base de datos de hardware.


Actualmente es usado por una de las mejores distribuciones de linux en detección de hardware. 
**hardinfo**: información de parte del hardware.
No viene con Guadalinex. Para instalarlo:

 
# apt-get update
# apt-get install hardinfo
 
**infhard**: genera un informe hardware. Incluido en guadalinex.
Se puede acceder desde el menú: **Aplicaciones-&gt;Configuración-&gt;Sistema-&gt;Informe Hardware**


Gestor de dispositivos.
Incluido en Guadalinex. Se puede acceder desde el menú: **Aplicaciones-&gt;Configuración-&gt;Sistema-&gt;Gestor de dispositivos** 
discover: programa para detectar dispositivos de tipo PCI, PCMCIA y USB. No viene con Guadalinex.


Para instalarlo:

 
<pre> # apt-get update
 # apt-get install discover

</pre>
 
**2. Programas específicos**


**xvidtune**: programa que permite calcular los **modelines** de su monitor. Viene instalado con Guadalinex.


Para ejecutarlo tecleamos en un terminal: $ xvidtune


[[Image:Xvidtune.png|Imagen:xvidtune.png]]


**alsaconf**: programa para detectar y configurar tarjetas de sonido. Viene instalado con Guadalinex.


Para ejecutarlo tecleamos en un terminal: # alsaconf


**sndconf**: programa para detectar y configurar tarjetas de sonido (usado en versiones anteriores de guadalinex).


**lspci**: lista los dispositivos PCI detectados en su PC.


**lsusb**: lista los elementos USB de su ordenador.


**mdetect**: autodetección de ratones.


**read-edid**: detecta y configura monitores VGA Plug and Play.


**printtool**: detecta impresoras (en puerto paralelo, USB o en red).


**hotplug**: permite la detección de dispositivos USB, PCMCIA y PCI en el instante en que son conectados o activados (incluido en Guadalinex).


**nictool-pci**: diagnóstico y configuración de tarjetas ethernet de tipo PCI.


**nictool-nopci**: diagnóstico y configuración de tarjetas ethernet de tipo NO PCI (PCMCIA, ISA, ..).


<br>

 
* El sistema UDEV
 
Udev es el gestor de dispositivos que usa el kernel Linux en su versión 2.6. Su función es controlar los ficheros de dispositivo en /dev.


Es el sucesor de devfs y de hotplug, lo que significa que maneja el directorio /dev y todas las acciones del espacio de usuario al agregar o quitar dispositivos, incluyendo la carga de firmwares.


La forma en la que udev gestiona los dispositivos del sistema es a través de reglas.
Estas reglas se escriben en archivos de texto con el sufijo .rules, y se leen del directorio /etc/udev/rules.d/.


Como en otros sistemas en GNU/Linux, las reglas se ejecutan en orden lexicográfico, por eso suelen contener un número, que ayuda a ejecutar la regla en el orden deseado.
Estos archivos deben tener al menos permisos de lectura para el superusuario (root), y están formados por varias líneas, siendo cada una de estas líneas una regla.
Cada regla contiene uno o más parámetros descriptivos que sirven para referirse a uno o más dispositivos concretos, y en una o más acciones a ejecutar sobre los dispositivos que han cumplido los parámetros anteriores.


**Sintaxis de las reglas**


Las reglas se componen de una serie de pares clave/valor, separados por comas. Las claves pueden ser de coincidencia y de asignación.
Las distinguimos porque las de coincidencia llevan dos signos igual (==) mientras que las de asignación llevan un solo signo igual (=).
Cada regla debe tener al menos una coincidencia y una asignación. Cuando los valores de todas las claves de coincidencia coinciden con un dispositivo, se invocan todas las acciones especificadas por las claves de asignación.


Una regla tiene la siguiente forma


clave1==valor1, clave2==valor2, ...accion1, accion2 y con un ejemplo práctico:


KERNEL=="hdb", NAME="disco_extra"


<br> **Característica de Udev**


Estas son algunas carácterísticas de udev sobre su predecesor:


**Sólo dispositivos conectados**

 
<pre>    udev mantiene en /dev sólo las entradas correspondientes a los dispositivos que hay conectados al sistema.
    Así se soluciona el problema del /dev superpoblado.

</pre>
 
**No se usa mayor y menor**

 
<pre>    No se usa el número mayor y menor para reconocer a cada dispositivo.
    Puede funcionar incluso aunque estén elegidos al azar.
    Por tanto, no le afecta el que se acaben las combinaciones mayor/menor asignables.

</pre>
 
**Permite dar nombre fijo**

 
<pre>    Permite dar un nombre fijo para cada dispositivo, por ejemplo cámara, sin que éste dependa de qué otros dispositivos hay conectados ni del orden en que se han conectado.

</pre>
 
**Avisa a los programas**

 
<pre>    Avisa mediante mensajes D-BUS para que cualquier programa del espacio de usuario pueda enterarse cuando un dispositivo se conecta o desconecta (útil para HAL).
    También permite a los programas consultar la lista de dispositivos conectados y la forma de acceder a cada uno.

</pre>
 
**Todo en espacio de usuario**

 
<pre>    udev hace que toda la política de nombres de dispositivo esté en espacio de usuario, y no en el kernel.
    Esto hace posible que un programa cualquiera pueda decidir el nombre de un dispositivo, por ejemplo basándose en sus características.
    No es necesario modificar el kernel si no se está conforme el nombre que se le da a un dispositivo.

</pre>
 
**Denominación de dispositivos**

 
<pre>    udev respeta la forma de nombrar dispositivos definida en el LSB, aunque permite que los usuarios usen otros nombres.

</pre>
 
El proceso (udevd) ocupa poca memoria y no necesita ejecutarse siempre. Esto también favorece a los sistemas embebidos y equipos poco potentes.


<br>

 
* Los módulos del Kernel
 
En un sistema Linux la interacción final con dispositivos la realizan los controladores o el kernel. Expresado de otro modo, un dispositivo sólo podrá ser usado si el kernel lo soporta o si existe un controlador capaz de controlarlo y si se configura apropiadamente para hacerlo. 
Si eventualmente, actualizamos nuestro hardware con un periférico nuevo o si deseamos usar un cierto servicio del kernel, también deberemos actualizar algún módulo o eventualmente el kernel completo.


Aunque algunos controladores autodetectan la configuración del dispositivo, esto no siempre ocurre y en algunos casos tendremos que probar, hasta hacer funcionar el módulo que maneja el dispositivo.
Una forma sencilla de hacerlo es utilizando modconf.


Las fuentes en C de cada versión del kernel cuentan con controladores para diversos dispositivos. Cuando se compila una versión, algunos de esos controladores pueden unirse con el kernel mismo, otros pueden dejarse como módulos para cargarse/descargarse cuando la parte estática del kernel este operando, otros pueden ser excluidos del proceso de compilación.


Entre las funciones más importantes del kernel:

 
1. Administración de la memoria del computador
2. Establecimiento de la comunicación entre aplicaciones y dispositivos de hardware
3. Administración de procesos (o tareas).
 
**Existen los siguientes comandos para trabajar con módulos:**


**insmod**

 
<pre>   El comando insmod carga el módulo indicado que se busca en un subdirectorio de /lib/modules//&lt;version&gt;.
   Se recomienda dejar de usar insmod en favor del comando modprobe.

</pre>
 
**rmmod**

 
<pre>   Este comando descarga el módulo indicado, lo cual solo es posible cuando se ha dejado de usar esta función del módulo.
   No es posible descargar por ejemplo el módulo isofs cuando todavía hay un CD montado.

</pre>
 
**depmod**

 
<pre>   Este comando genera en el directorio /lib/modules/&lt;version&gt; el archivo modules.dep que registra la dependencia de los módulos entre sí.
   De este modo hay seguridad de que se cargan automáticamente todos los módulos que dependen del primero.
   El archivo con las dependencias de los módulos se genera automáticamente cuando Linux se inicia (salvo que el archivo ya exista).

</pre>
 
**modprobe**

 
<pre>   Carga o descarga de un módulo considerando las dependencias con otros.
   El comando es muy versátil así que se puede usar para muchas otras cosas (por ejemplo para probar todos los módulos de un determinado tipo hasta que se cargue uno exitosamente).
   Al contrario de insmod, modprobe evalúa el archivo /etc/modprobe.conf y por eso solo se debería usar para cargar módulos.
   La página de manual de modprobe explica todas las posibilidades.

</pre>
 
**lsmod**

 
<pre>   Muestra los módulos actualmente cargados y sus dependencias.
   Los módulos que fueron cargados por el daemon del kernel se identifican por autoclean al final de la línea.
   Esta palabra indica que se trata de un módulo que se descarga automáticamente cuando deja de ser usado para un determinado tiempo y si se hayan tomado las medidas necesarias para ello, ver 10.4.4, “Kmod (Kernel Module Loader)”.

</pre>
 
**modinfo**

 
<pre>   Muestra información sobre un módulo.

</pre>
 
<br>

 
* Monitorizar mensajes del sistema: DBUS
 
D-Bus (Desktop Bus) es un sistema de comunicación entre procesos (IPC), para aplicaciones de software con el fin de comunicarse entre sí.
D-Bus es desarrollado como parte del proyecto [[freedesktop.org]]


D-Bus es un mecanismo de comunicación entre procesos (IPC) consistente en tres capas:


- Una biblioteca, libdbus, que permite a dos aplicaciones conectarse e intercambiar mensajes.


- Un demonio ejecutable que funciona como bus de mensajes, construido sobre libdbus, al cual pueden conectarse varias aplicaciones.
El demonio puede encaminar mensajes desde una aplicación a ninguna o más aplicaciones.


- Bibliotecas adaptadas (wrappers en inglés) para su uso en frameworks concretos.


Los dos principales puntos de uso de D-Bus son los siguientes:


- Comunicación entre aplicaciones de escritorio en la misma sesión, facilitando la integración de aplicaciones dentro de un mismo entorno de escritorio y el tratamiento de asuntos relativos al ciclo de vida de procesos.


- Comunicación entre el sistema operativo y la sesión de escritorio, incluyendo dentro del sistema operativo al núcleo y algunos demonios o procesos


La rama **stable** es la 1.4.x, y la última versión estable es D-Bus 04/01/10.


La rama **legacy** actual es 1.2.x. Esto sigue siendo compatible, pero sólo para las revisiones de seguridad: sólo el uso de esta versión al actualizar desde versiones estables.


La rama de **development** actual es 1.5, y la última versión de desarrollo es D-Bus 1.5.2 .

  
