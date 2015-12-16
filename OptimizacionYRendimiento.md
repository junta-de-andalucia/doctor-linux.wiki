Optimización y Rendimiento
==
 
* Aceleración gráfica
 
Para comprobar si tenemos instalada la aceleración gráfica. Es bastante sencillo, ejecutamos:

 
<pre>$ glxinfo | grep direct

</pre>
 
La consola te debe devolver esto: direct rendering: Yes


Otra forma más “freak” de averiguar si tenemos la aceleración gráfica instalada es gráficamente, ejecutamos:

 
<pre> $ glxgears

</pre>
 
Y deberían salir estas ruedecitas:


[[Image:Glxgears.png|Imagen:glxgears.png]]


<br>
Ahora también hay disponible una nueva forma de conseguir la aceleración gráfica de forma muy cómoda y rápida. Se consigue sin más que instalar el paquete [Envy](http://www.albertomilone.com/nvidia_scripts1.html) y seleccionar nuestro fabricante de tarjeta.


Este instalador sólo es compatible con las tarjetas gráficas ATI o NVIDIA.


Consiste en un script realizado en el lenguaje Python y que utiliza las librerías gráficas GTK, por lo tanto se integra con los escritorios GNOME y Xfce (también funciona en KDE, aunque no está bien integrado). Realizará todo este trabajo por nosotros y que, al terminar, nos dará la opción de reiniciar nuestro equipo y tendremos ya activa la aceleración gráfica.


**Resolución de posibles problemas**


Iniciar tarjeta gráfica "externa" en vez de la Intel integrada


Esta sección es para los propietarios de placasbases que tienen una tarjeta gráfica Intel integrada que a veces pueden ser poco útiles cuando tratas de usar una tarjeta diferente en GNU/Linux.


Veremos aquí como desactivar la tarjeta integrada tanto en la BIOS como en ubuntu y usar otra tarjeta gráfica. En el ejemplo se muestra el proceso para una Nvidia, aunque también debería funcionar con tarjetas gráficas ATI o de cualquier fabricante.


Requisitos: Ubuntu instalado (no es recomendable hacerlo en un LiveCD) y una tarjeta gráfica compatible con Linux.


Encendemos el ordenador, entramos a la BIOS y la configuramos para que inicie con la tarjeta gráfica integrada ("onboard").


Editamos el archivo /etc/modprobe.d/blacklist/:

 
<pre> $ sudo nano -w /etc/modprobe.d/blacklist

</pre>
 
Añadimos las siguientes líneas al final del archivo:

 
<pre> blacklist agpgart
 blacklist intel_agp

</pre>
 
Guardamos el archivo y salimos del editor, ahora, editamos el archivo xorg.conf:

 
<pre> $ sudo nano -w /etc/X11/xorg.conf

</pre>
 
Nos desplazamos a la sección Device ("Section Device") e insertamos un "#" delante del BUSID de la tarjeta gráfica, como en el siguiente ejemplo:

 
<pre> Section "Device"
 Identifier "NVIDIA Corporation NV34 [GeForce FX 5500]"
 Driver "nv"
 #BusID "PCI:1:9:0"

</pre>
 
Entonces, añadimos la opción NvAGP debajo de BUSID (solo si nuestra tarjeta es nVIDIA):


Section "Device"

 
<pre> Identifier "NVIDIA Corporation NV34 [GeForce FX 5500]"
 Driver "nv"
 #BusID "PCI:1:9:0"
 Option "NvAGP" "1"

</pre>
 
Guardamos el archivo y salimos del editor.


<br>

 
* El disco duro: hdparm, fstune
 
Podemos aumentar el rendimiento de los discos duros usando la herramienta hdparm,

 
<pre> $ sudo aptitude install hdparm

</pre>
 
Esta herramienta nos permite sacar el máximo partido de los discos duros instalados. Lo primero que vamos a hacer es una prueba de rendimiento con la orden:

 
<pre> $ sudo hdparm -tT /dev/sda

</pre>
 
<pre> /dev/sda:
 Timing cached reads: 912 MB in 2.00 seconds = 455.44 MB/sec
 Timing buffered disk reads: 252 MB in 3.00 seconds = 83.89 MB/sec

</pre>
 
**Aviso: en lugar de /dev/sda teneis que poner el dispositivo que tengais vosotros, lo podeis ver con sudo fdisk -l | grep -i linux**


Ahora mostramos toda la información disponible con:

 
<pre> $ sudo hdparm -i /dev/sda

</pre>
 
<pre> /dev/sda:
 Model=SAMSUNG HD501LJ, FwRev=CR100-12, SerialNo=S0MUJ1FPC32705
 Config={ Fixed }
 RawCHS=16383/16/63, TrkSize=34902, SectSize=554, ECCbytes=4
 BuffType=DualPortCache, BuffSize=16384kB, MaxMultSect=16, MultSect=?16?
 CurCHS=16383/16/63, CurSects=16514064, LBA=yes, LBAsects=976773168
 IORDY=on/off, tPIO={min:120,w/IORDY:120}, tDMA={min:120,rec:120}
 PIO modes: pio0 pio1 pio2 pio3 pio4
 DMA modes: mdma0 mdma1 mdma2
 UDMA modes: udma0 udma1 udma2 udma3 udma4 udma5 *udma6
 AdvancedPM=no WriteCache=enabled
 Drive conforms to: unknown: ATA/ATAPI-3,4,5,6,7
 * signifies the current active mode

</pre>
 
Veamos ahora algunas características útiles que se pueden activar:


Activar el modo "read ahead" para acelerar lecturas secuenciales: $ sudo hdparm -A1 /dev/sda


Activar el modo DMA: $ sudo hdparm -d1 /dev/sda


Activar el modo PIO: $ sudo hdparm -p4 /dev/sda


Activar el acceso a disco de 32bits: $ sudo hdparm -c1 /dev/sda


Activar la lectura de multiples sectores: $ sudo hdparm -m16 /dev/sda


Establecer el modo de acceso UDMA: sudo hdparm -Xudma6 /dev/sda


Después de cada cambio debemos ejecutar

 
<pre> sudo hdparm -tT /dev/sda 

</pre>
 
y comprobar si hay mejora en el rendimiento o no.


Para evitar que estos cambios se pierdan al reiniciar podemos escribir una linea para hdparm en el archivo /etc/rc.local:

 
<pre> hdparm -A1 -d1 -p4 -c1 -m16 -Xudma6 /dev/sda

</pre>
 
<br>

 
* Comandos:

  * top
 
El comando TOP muestra a tiempo real un listado de los procesos que se están ejecutando en el sistema, especificando además el % de Cpu y Memoria que están utilizando, sus IDs, usuarios que lo están ejecutando, etc. Todo esto y mucho más lo hace una de las herramientas imprescindibles para la administración de cualquier tipo de sistema Unix y derivado.


La salida por pantalla de Top, puede dividirse en dos partes, la “cabecera” muestra entre otras cosas, el Uptime del servidor, nº de usuarios conectados y load average. En la siguiente línea podemos ver el nº de procesos ejecutandose en el sistema, así como el uso de disco, memoria y cpus.


Posteriormente podemos observar un listado de procesos, que pueden ser ordenados por uso de cpu o memoria, lo que es una excelente ayuda para detectar procesos que consumen excesivos recursos en el servidor. Este listado, muestra varios detalles de cada uno de los procesos, como pueden ser el PID de proceso, usuario que lo ejecuta, %cpu y memoria que consume, comando que está ejecutando o tiempo de ejecución del proceso entre otros.


Si bien podemos obtener toda la información con el comando man top, os facilitamos algunas de las opciones que podemos pasarle al comando:


-c : Para visualizar la línea de comandos completa de cada proceso, activado mostrará las rutas completas, mientras que desactivandolo solo muestra el nombre del programa, ejemplo:

 
<pre> $ top -c:
 4969 root      20   0 55092  39m   9m S   14  7.8  26:08.38 /usr/bin/X :0 -br -audit 0 -auth /var/lib/gdm/:0.Xauth -nolisten tcp vt7
 $ top
 4969 root      20   0 59996  39m   9m S   16  7.8  26:05.87 Xorg

</pre>
 
-d : Intervalo de actualización y refresco, podemos asignarle un valor numérico (segundos) que determinará cada cuanto actualice la información.


-U : Monitorizar solamente los procesos de un determinado UID.


-p : Monitorizar solamente los ID de procesos especificados, ejemplo:

 
<pre>  top -p12 -p133

</pre>
 
-n : Especificaremos el nº de veces que actualizará hasta que finalice la ejecución de Top, ejemplo:

 
<pre> top -n4 # Refrescará la información cuatro veces y finalizará la ejecución de TOP.

</pre>
 
* htop
 
Se trata de una alternativa más interactiva y funcional que top.


La instalación desde el shell dependerá de la distro que utilices. En este caso asumiré que trabajamos en una distribución GNU/Linux de la familia Debian.
$ sudo apt-get install htop
La interfaz
Al ejecutar
$ htop 
notarás que hay tres secciones principales. De arriba a abajo, la primera resume el uso de CPU, memoria RAM y memoria de intercambio (swap), con barras indicadoras horizontales. Arriba, a la derecha, encontrarás breves estadísticas del sistema y sus procesos.
La segunda sección corresponde a un listado de los procesos actualmente en ejecución en todo el sistema, ordenados por uso de CPU. Hay más de diez columnas disponibles por defecto.


[[Image:Htop_interfaz.png|Imagen:htop_interfaz.png]]


La tercera sección es un menú que incluye opciones para pedir ayuda, realizar búsquedas, enviar señales a los procesos, desplegar la lista en forma de árbol y la opción de salida, entre otros.


La barra verde de la segunda sección permite seguir la navegación entre procesos, tanto vertical como horizontalmente mediante las flechas en el teclado. Esto es algo que no puedes hacer con top. La barra espaciadora colorea de amarillo los procesos para poder seguirlos con mayor facilidad. La tecla “t” hace que htop despliegue un árbol de procesos.


[[Image:Htop_opciones.png|Imagen:htop_opciones.png]]


Si tecleas el carácter “h”, htop nos ofrece documentación útil para entender el significado de los distintos colores en las barras indicadoras, así como los atajos de teclado para manipular el despliegue la información.


Así pues htop reúne a través de una interfaz simple, pero potente, las herramientas necesarias para conocer todo sobre los procesos que habitan tu sistema operativo.

 
* iftop
 
iftop. Sirve para ver el tráfico de red que pasa por una interfaz de una manera mucho más visual y divertida que un simple netstat.
Simplemente escribe, usando la interfaz de red que prefieras en vez de ppp0, el siguiente comando:
iftop -i ppp0
Y te muestra una gráfica en modo real, en modo texto, en un estilo relativamente similar al top, con un montón de datos como la velocidad de subida y bajada, la acumulación de datos transferidos, etc.
Hay un comando muy interesante que te muestra el consumo de una sola ip por puerto.


iftop -P -i any -F 62.175.175.245/32


A continuación listo algunas opciones que pueden ayudar a ordenar y filtrar el listado de iftop:
Si no se ejecuta mostrando algún error de acceso a la interfaz eth0, seleccionar otra interfaz activa con el parámetro ”-i”, quedando de esta forma: iftop -i eth1


Para mostrar los puertos de las conexiones (remoto y local), presionar “p”


Para alternar la disposición de la lista (2 filas por host, 1 fila, entrada, salida), presionar “t”


Para habilitar/deshabilitar la resolucion de nombres (DNS), presionar “n”


<br> [[Image:Iftop.png|Imagen:iftop.png]]

 
* lsof
 
Lsof es una potente herramienta disponible en la shell de Linux que lista los ficheros abiertos en la máquina. Partiendo de esta base, podemos conocer rápidamente que ficheros mantiene abiertos un determinado proceso, también muestra información adicional como el puerto utilizado por dichos servicios/ficheros, sockets en uso, etc.


Lanzando el comando lsof sin ningún parámetro listará todos los ficheros abiertos en la máquina en ese momento.


Esto son solo unos pocos ejemplos de lo útil que puede resultar este comando,


Si por ejemplo queremos que nos muestre los ficheros abiertos por un determinado usuario ejecutamos lo siguiente:

 
<pre> lsof -u guadalinex

</pre>
 
Si queremos que nos muestre los ficheros abiertos por un proceso utilizando su PID, lo ejecutamos de la siguiente manera:

 
<pre> lsof -p 4321 

</pre>
 
Si queremos mostrar los ficheros abiertos desde un directorio determinado, lo hacemos así:

 
<pre> lsof /var 

</pre>
 
Si queremos mostrar los puertos que estan escuchando y utilizándose por algún servicio de red utilizamos la opcion -i, en caso de querer especificar el servicio necesitaremos la ayuda de grep:

 
<pre> lsof -i | grep httpd 

</pre>
 
<br>

 
* Borrado de archivos innecesarios
 
Podemos hacerlo de varias formas diferentes,


**1. Eliminamos los paquetes residuales**


Después de eliminar una aplicación pueden quedar paquetes residuales, que no son otra cosa que dependencias asociadas al paquete eliminado que no hacen más que utilizar espacio en el disco duro.


Para deshacerte de ellos debemos abrir el Gestor de Paquetes Synaptic. Luego, en la barra lateral, seleccionamos la opción Estado. Saldrá una lista de filtros que modificarán el listado de paquetes que el sistema te ha de mostrar. Seleccionamos el filtro que dice No instalados (conf. residual). Todos los paquetes que te muestre son los paquetes residuales que puedes eliminar. Si este filtro no se despliega es porque no hay paquetes residuales y no es necesario que te preocupes por ahora.


**2. Autoclean**


El comando apt-get tiene la opción de limpiar el sistema de aquellos paquetes que se descargaron durante una instalación que resultó cancelada o incompleta.
Para eliminarlos es tan simple como abrir el terminal y escribir:

 
<pre> sudo apt-get autoclean

</pre>
 
**3. Localpurge**


Es un script que se encarga de eliminar los archivos de idioma local, es decir aquellos caracteres y archivos que definen la traducción del sistema a un determinado idioma y localidad.


Se ejecuta en cuanto lo instalas y te da la opción de escoger los idiomas que te interesa mantener. El resto de los idiomas será eliminado de manera automática cada vez que instales algo. Puede ser ejecutado mediante el comando:

 
<pre> sudo localepurge
 en
 en_US
 en_US.ISO-8859-15
 en_US.UTF-8
 es
 es_ES
 es_ES.UTF-8

</pre>
 
**4. Limpiar paquetes huérfanos**


Para hacerlo debes instalar vía Synaptic el paquete **deborphan.**


Esta aplicación determina qué paquetes no poseen otros paquetes que dependan de ellos para ser ejecutados. Una vez que el paquete **deborphan** está instalado se debe agregar un nuevo filtro para utilizarlo con Synaptic: en Configuración/Filtros se crea un filtro nuevo haciendo click en New. 
Podemos ponerle el nombre que quieras. Luego en la pestaña Estado escoges Deseleccionar todo y posteriormente seleccionas la opción Huérfanos.

  
