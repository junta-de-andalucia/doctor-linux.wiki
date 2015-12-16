
Personalización
==
 
* El Escritorio: barras, menús, iconos, lanzadores
 
La manera más sencilla para empezar a modificar la apariencia de nuestro sistema es empezar por cualquiera de las herramientas de preferencias, que nos ofrece nuestro Guadalinex, así elegimos Sistema &gt; Preferencias en el panel superior. Seleccionamos la herramienta que necesite del submenú.
Con unas pocas excepciones, los cambios que realice a los ajustes en una herramienta de preferencias, tendrán efecto inmediatamente, sin necesidad de cerrar la herramienta de preferencias. Puede conservar la herramienta de preferencias abierta mientras prueba los cambios, y hacer más cambios si lo desea.
Algunas aplicaciones o componentes del sistema quizá añadan sus propias herramientas de preferencias al menú.


Algunas herramientas de preferencias le permiten modificar partes esenciales de su sistema, y por ello requieren un acceso de administración. Cuando abra la herramienta de preferencias aparecerá una caja de diálogo para que introduzca su contraseña. Éstas están en el submenú Sistema &gt; Administración. Este menú también contiene aplicaciones más complejas para administrar y actualizar su sistema.


**Para añadir un lanzador a un panel**


Podemos añadir un lanzador a un panel de una de las siguientes maneras:


**- Desde el menú emergente del panel**


Pulsamos en con el botón derecho en cualquier espacio vacío en el panel, después elegimos **Añadir al panel**. El diálogo Añadir al panel se abre.


Para crear un lanzador nuevo, seleccione Lanzador de aplicación personalizado de la lista. Se muestra un diálogo Crear lanzador.


Alternativamente, para añadir un lanzador existente al panel, seleccionamos Lanzador de aplicación de la lista y elegimos el lanzador que queramos añadir de la lista de elementos del menú.


**- Desde cualquier menú**


Podemos añadirlo siguiendo cualquiera de estos dos pasos:


Abrimos un menú que contenga el lanzador. Arrastramos el lanzador al panel.


Abrimos el menú que contiene el lanzador desde el panel donde queremos que resida el lanzador y elegimos Añadir este lanzador al panel. (Éste método sólo funcionará si el lanzador está en un submenú del menú que ha abierto).


Desde el gestor de archivos


Para añadir un lanzador a un panel desde el gestor de archivos, buscamos el archivo .desktop para el lanzador en su sistema de archivos, después arrastramos el archivo .desktop al panel


**Cajones**


Un cajón es una extensión de un panel. Podemos abrir y cerrar un cajón de la misma manera que podemos mostrar y ocultar un panel. Un cajón puede contener todos los objetos de un panel, incluyendo lanzadores, menús, miniaplicaciones y otros cajones. Cuando se abre un cajón, se pueden usar los objetos de la misma forma que en un panel.


Se puede añadir, mover y quitar objetos de los cajones de la misma forma que puede añadir, mover y quitar objetos de los paneles.


**Para añadir un cajón al panel**


Podemos añadir un cajón a un panel de las siguientes formas:


**Desde el menú emergente del panel**


1. Pulse con el botón derecho del ratón en cualquier espacio vacío en el panel, después elija Añadir al panel.


2. En el diálogo Añadir al panel seleccione Cajón. Pulse Añadir, después Cerrar.


**Desde cualquier menú**


Podemos añadir un menú como un objeto cajón a un panel.
Para añadir un menú como un cajón a un panel, abrimos el menú desde el panel. Pulsamos con el botón derecho en cualquier lanzador en el menú, después seleccionamos Menú entero &gt; Añadir esto como un cajón al panel.


**Iconos y Temas**


Si usas Gnome, un buen sitio donde puedes encontrar temas e iconos es gnome-look.
Como ejemplo probamos a descargarnos un tema que vamos a instalar en nuestro Guadalinex


Tema [[1](http://gnome-look.org/?xcontentmode=100)]


Pack de iconos [[2](http://gnome-look.org/?xcontentmode=120)]


Elige los que más te guste y así tendrás descargado dos ficheros en formato comprimido.


El primero contiene el tema de escritorio y el segundo el paquete de iconos.


Para cambiar el tema nos vamos a: **Sistema &gt; Preferencias &gt; Apariencia**


Aparece una ventana nueva donde podemos ver los temas que tenemos instalados de manera predeterminada y seleccionando sobre cualquiera de ellos lo cambiamos de manera inmediata.


Pero queremos instalar un tema nuevo, para ello pulsamos el botón Instalar un tema e indicamos la ruta del primer fichero descargado.


Al pulsar en Abrir nos aparece una ventana indicando que el tema se ha instalado y si queremos usarlo de manera inmediata.


Si pulsas en Aplicar tema nuevo, ya te cambia el aspecto de las ventanas de manera instantánea.


Ahora vamos a proceder a cambiar ahora los iconos.


Para ello selecciona el tema y pulsa sobre el botón **Personalizar**.
Aparecerá una ventana nueva con varias pestañas, la que nos interesa es la de Iconos.


Podemos ver todos los paquetes de iconos que tenemos instalados por defecto. Ahora vamos a instalar el que hemos descargado con anterioridad y para ello pulsamos sobre el botón Instalar desde esta ventana indicamos cuál es la ruta del fichero que contiene el nuevo pack de iconos.


Al pulsar Abrir sobre el fichero .tar.gz, se instalan los iconos nuevos de manera automática en el sistema y podemos emplearlos ya si queremos tal y como hicimos antes con el tema de escritorio.


<br>

 
* Ajustes en Gnome
 
Vamos a utilizar la herramienta Gconf para realizar ajustes, ya que mantiene una base de datos a la que se puede acceder fácilmente usando la herramienta gconf-editor, que permite navegar por los diferentes directorios de cada aplicación o librería y modificar los valores definidos. También mediante gconftool-2 pueden establecerse directamente desde el terminal dichos valores, haciendo el proceso quizá menos intuitivo pero más rápido.


Vamos a ver una selección de parámetros de configuración avanzada que pueden modificarse utilizando estas herramientas.


Si queremos antes de comenzar a tocar valores de configuración avanzada,vamos a realizar un backup de seguridad de estos valores para poder recuperarlos con posterioridad en el caso de que algo saliera mal. Para ello, accedemos a un terminal y ejecutar el comando:

 
<pre> gconftool-2 &mdash;dump / &gt; ~/gconf_backup.xml

</pre>
 
<br>
Para recuperar los valores que teníamos por defecto, antes de realizar cualquier cambio, ejecutaremos el siguiente comando:

 
<pre> gconftool-2 &mdash;load ~/gconf_backup.xml /

</pre>
 
<br> **Establecer el volumen por defecto**


Generalmente el volumen del escritorio está preestablecido a “6”, pero puede aumentarse o disminuirse.


Le ponemos por ejemplo, un valor 2 al volumen por defecto del escritorio escribiendo y ejecutando el siguiente comando en un terminal:

 
<pre> gconftool-2 &mdash;set &mdash;type int /apps/gnome_settings_daemon/volume_step 2

</pre>
 
También podemos modificar este valor abriendo el diálogo de ejecución de aplicaciones (combinación [Alt]+[F2]) y ejecutando el comando gconf-editor. En la ventana del editor, habrá que navegar por el árbol de directorios de la columna izquierda hasta:


apps -&gt; gnome-settings-daemon


y ahí hacer doble click sobre el valor del parámetro “volume_step” para cambiarlo por el deseado.


<br> **Mejorar el diálogo de modificación de permisos de ficheros**


El diálogo de modificación de permisos en el navegador de archivos Nautilus es muy sencillo. Desde gconf-editor puede activarse el modo avanzado de este diálogo, para así poder marcar exactamente todas las opciones de acceso de forma gráfica y con una vista tipo Unix. Para activarlo, basta con ir a:


apps -&gt; nautilus -&gt; preferences


y establecer a “verdadero“ el parámetro “show_advanced_permissions“. Automáticamente cargará el nuevo diálogo en el mismo lugar de siempre, al visualizar las propiedades de un fichero o directorio y en la pestaña de Permisos.


<br> **Cambiar las combinaciones de teclas para copiar/pegar en el terminal**


Por defecto, para copiar o pegar textos en el terminal se añade la tecla [Shift] a la combinación habitual de cualquier otra aplicación. Para cambiar este comportamiento y conseguir que se copie texto del terminal con la combinación [Control]+[C] y que se use [Control]+[V] para pegar texto sobre la línea de comandos, se debe ir a:


apps -&gt; gnome-terminal -&gt; keybindings


y quitar la cadena "shift" de los valores “copy“ y “paste“.


<br> **Cambiar el orden y la posición de los botones en el borde de la ventana**


Los botones que aparecen en el borde superior de las ventanas, correspondientes a las acciones de menú, minimizar, maximizar y cerrar, pueden ser modificados para que se muestren en la otra esquina y también para que aparezcan en un orden diferente. Sólo hay que ir de nuevo a gconf-editor y allí navegar por el árbol de directorios hasta:


apps -&gt; metacity -&gt; general


En el parámetro “button_layout“ aparecerá por defecto una secuencia del tipo “menu:minimize,maximize,close“. Se pueden reordenar libremente estas palabras clave para modificar la posición de los botones, sabiendo que los que se pongan antes del símbolo dos puntos aparecerán en la esquina izquierda y los demás en la derecha.


Por ejemplo, para quitar el botón de “menú” y poner una estructura tipo Mac, con los botones en la izquierda, escribiríamos: “close,minimize,maximize:”.


<br> **Mostrar/Ocultar en el escritorio iconos de los volúmenes montados**


Activando esta función, cada vez que se monte cualquier dispositivo aparecerá en el escritorio un icono para acceder cómodamente a él. De igual manera que hemos realizado con anterioridad, vamos a


apps -&gt; nautilus -&gt; desktop


y modificar el valor del parámetro “volumes_visible“ para ponerlo a “Verdadero“ o a “Falso“, según se desee. También pueden activarse los parámetros para que muestre los iconos de Carpeta Personal, Red y Papelera activando los valores “home_icon_visible“, “network_icon_visible“ y “trash_icon_visible“, respectivamente.


<br> **Hacer que Nautilus siempre muestre la barra de lugares de texto**


En el navegador de archivos Nautilus se puede pulsar la combinación de teclas [Control]+[L] para que muestre la barra de lugares como un campo de texto en vez de una serie de botones. Esta opción es muy útil para muchos usuarios, especialmente cuando se suele acceder a directorios FTP o cuando se conocen bien los nombres de los directorios, permitiendo editar directamente las rutas a visualizar y consiguiendo una navegación más rápida.


<br>
Para establecer la barra de lugares por defecto en “modo texto“ en vez de con botones, hay que ir a:


apps -&gt; nautilus -&gt; preferences


y ahí se debe marcar la opción llamada “always_use_location_entry“.
Cambiar el tamaño de los paneles al estar ocultos


En el entorno GNOME, al hacer click derecho sobre un panel y marcar en sus propiedades la opción de Ocultar automáticamente, el panel se minimiza pero se sigue viendo ligeramente. Ese trocito de panel que se ve puede hacerse desaparecer del todo hasta que el puntero del ratón vuelva a pasar por el borde de la pantalla.


En el árbol de directorios de gconf-editor, hay que moverse hasta:


apps -&gt; panel -&gt; toplevels -&gt; top_panel_screen0


y cambiar el valor del parámetro “auto_hide_size“ a “0“ para que no se vea nada al ser ocultado automáticamente. También es recomendable modificar los valores de “hide_delay“ y “unhide_delay“, que son los tiempos que tarda en ocultarse o volver a aparecer el panel al salir el puntero del ratón de su área o al volver a colocarse por encima para que reaparezca. Estos dos valores son los milisegundos que debe durar el retraso en tiempo, por lo que también puede ser interesante establecer a “0“ el “unhide_delay“


<br>

 
* Automatizar tareas
 
**Crontab y gnome-schedule**


Para automatizar tareas disponemos de una función muy simple pero de una gran utilidad: **Crontab**, que es una aplicación para programar cuándo ha de ejecutarse o cerrarse una aplicación.


Imaginaros que estamos descargando algo, hemos de salir pero la descarga aún no ha finalizado, pues con esta aplicación, lo que haremos será programarla para que se apague cuando queramos.


crontab es un pequeño programa de consola que se usa tradicionalmente para automatizar ciertas tareas. Por otro lado **gnome-schedule** es una interfaz gráfica que usa dicho programa, de tal forma que es mucho más fácil programar nuestras tareas: Indicamos la periodicidad, la fecha, la hora, el minuto, el día, mes y año…


Incluso podemos definirlo como una plantilla que queramos usar más veces, añadiendo una descripción y un icono.


Crontab vienen instalado por defecto, pero gnome-schedule la aplicación gráfica de crontab, es posible que no, para ello:

 
<pre> $ sudo aptitude install gnome-schedule

</pre>
 
Para ello tenemos dos opciones:


- Mediante menú: Aplicaciones &gt; Herramientas del Sistema &gt; Horario 
- Ejecución directa: Alt+F2 y dentro escribimos gnome-schedule


[[Image:Gnome-chedule.png|Imagen:gnome-chedule.png]]


Es sencillo, pues básicamente lo que tenemos delante es un botón para una nueva tarea, otro para ver editar una existente, otro para borrarla y una lista de las tareas programadas.


Vamos a ver un caso práctico de cómo usar esta aplicación:


Supongamos que tenemos el portátil sin apagar de manera continua, una buena forma de levantarse es con música.


Para ello vamos a tener el ordenador a modo de despertador con música, programado para que inicie el reproductor a la hora que nos queremos despertarnos.


Abrimos el gnome-schedule y le damos al botón Nuevo. Nos preguntará si queremos programar una tarea que sólo se ejecutará una vez, o tendrá cierta periodicidad. La que nos interesa es la primera, así que vamos allá.


En la descipción pondremos por ejemplo “Despertador”. En la repetición, pues cada día si es una alarma diaria y en el comando, escribiremos…

 
<pre> vlc -t

</pre>
 
…para abrir y a la vez reproducir vlc.


Nos falta programar la hora y fecha. Vamos a la pestaña “Avanzado”.


A priori queremos que nos despierte todos los días de todos los meses a las 7:00. Así que la configuración sería esta:


Los ‘*’ funcionan a modo de comodín para indicar “cualquier…” minuto, hora, día, mes, etc. Os podéis ayudar del botón “Seleccionar” donde tenéis más opciones.


Esto os puede ser orientativo:


Minutos: 0..59


Hora: 0..23


Día del mes: 1..31


Día de la semana: 0..7 (0 y 7 es el domingo)


Mes: 1..12


Configuradas ambas pestañas le damos a “Aceptar” y nos aparecerá la tarea en la lista de las tareas programadas. Ya tenemos nuestro despertador listo.


Este sería el ejemplo contrario. Ahora tenemos el ordenador y lo dejamos encendido con la música pero queremos que se apague sólo mientras conciliamos el sueño. Queremos programar que se apague nuestro vlc o cualquier aplicación que usemos para escuchar la música.


El procedimiento es idéntico al ejemplo anterior.


Le damos a “Nuevo” y elegimos la segunda opción.
En la primera pestaña pondríamos como descripción “Ovejitas” por ejemplo y como script…

 
<pre> vlc -s

</pre>
 
que es el comando stop para vlc.


Si quisiéramos cerrar el reproductor directamente…

 
<pre> vlc -q

</pre>
 
Si ahora vamos a la pestaña Fecha y Hora, vemos que es mucho más sencillo que el ejemplo anterior.


Supongamos que nos dormimos a las 2 de la noche y queremos que se pare a las 2:30 del día 17 (hemos pasado las 00:00).


Para cambiarlo podemos seleccionar el día en el calendario y usar las flechas para cambiar la hora y los minutos, o bien editarlo todo a mano en la caja de texto de “Fecha”.


<br>

 
*  Lanzar programas...
** ... al iniciar el equipo
*
 
Para ello hemos de hacer que nuestro sistema inicie aplicaciones cuando se esté arrancando y levante procesos de manera automática sin necesidad que un usuario inicie la sesión.


Ejecutar un programa al inicio de una sesión Bash


Si queremos que se ejecuten ciertos comandos al inicio de nuestra sesión shell creamos el fichero "$HOME/.bashrc" con permisos exclusivos al usuario y atributo de ejecución. Ojo que el . inicial de ".bashrc", nos indica que se trata de un archivo oculto.

 
<pre> touch $HOME/.bashrc
 chmod 700 $HOME/.bashrc
 vi $HOME/.bashrc

</pre>
 
<br>
El script de inicio podría contener algo como un mensaje de bienvenida:

 
<pre> #!/bin/bash
 echo Bienvenido $USER! $HOSTNAME está listo para ti.

</pre>
 
<br>

 
** ... al arrancar el escritorio
*
 
La manera más sencilla de iniciar algunos servicios y/o programas en el momento en que el sistema arranca, es habilitarlo en el menú que nos permite realizar esto sin problemas:** Sistema &gt; Preferencias &gt; Aplicaciones al inicio,** sin embargo, en algunas ocasiones es necesario especificarle al sistema que ejecute un programa desde la consola, para ello, vamos a realizar los siguientes pasos:


1. Crear un script que ejecute el programa.


Vamos a crear un script desde el cual se mande a llamar el o los programas que necesitamos ejecutar, para ello desde la consola escribimos lo siguiente:

 
<pre> # nano /etc/init.d/script_inicio.sh

</pre>
 
Con la instrucción anterior se llama el editor de textos nano y creamos un archivo llamado script_inicio.sh en la ruta /etc/init.d/ que es donde el sistema tiene almacenados todos los scripts con los programas.


Una vez hecho lo anterior, la consola se establece en modo de edición de texto, desde ahí escribimos algo parecido a lo siguiente:

 
<pre># !/bin/sh cd /srv/intranet/zopeHome/bin ./runzope exit

</pre>
 
En el ejemplo anterior primeramente me traslado hacia la ruta donde se encuentra el programa que quiero ejecutar (cd ...) y posteriormente lo ejecuto (./runzope).


Debes reemplazar estas líneas con aquellas que tú necesites. Para guardar el archivo presionamos Ctrl + O y posteriormente Ctrl + X para salir.


2. Dar permisos de ejecución al script.


Ya que creamos el script ahora debemos de darle permisos para que pueda ejecutarse, esto debemos de hacerlo de la siguiente manera:

 
<pre> # chmod 755 /etc/init.d/miScript.sh

</pre>
 
Hemos dado permiso 755 que indica que el usuario root puede leer, escribir y ejecutar el archivo.


3. Crear enlace simbólico hacia el nivel de ejecución.


Tenemos el script con sus permisos de ejecución y solamente falta crear un enlace simbólico para su ejecución correspondiente (en este caso es el nivel 2):

 
<pre> # ln -s /etc/init.d/miScript.sh /etc/rc2.d/S88zope

</pre>
 
En este caso ln -s nos sirve para crear un enlace simbólico, posteriormente es la ruta de origen del archivo y después el destino. En esta última parte es muy importante la sintáxis, la primera letra 'S' significa que el script se debe de ejecutar, el número '88' significa el orden de ejecución que puede ir desde 0 hasta 99 y al final una palabra de referencia para saber a qué proceso o programa apunta este enlace.


Ahora cada vez que iniciemos nuestro Guadalinex, sabrá que tiene que ejecutar al inicio nuestro **programita.**

 
** ... al conectarse a la red [[[3]]]
*
 
<br>

 
** ... al apagar el ordenador
*
 
<br>
Imaginemos que hemos decidido descargar un archivo mediante torrent, pero no queremos esperar delante de él, a que finalice su descarga para apagar el pc, pues bien tenemos varias opciones para poder apagar o encender el sistema de manera que lo haga totalmente automatizado.


Vía consola solo tendríamos que teclar:

 
<pre> sudo shutdown -h +25

</pre>
 
El parámetro (+25) indica que dentro de 25 minutos tu PC se apagará.


Aunque también está la opción de hacerlo gráficamente y mejor aún controlando el apagado, y encendido de tu PC, para esto instalamos gShutdown, y después vamos a **Aplicaciones &gt;&gt; Accesorios &gt;&gt; gShutdown** y lo configuramos a nuestro gusto.


[[Image:Gshutdown.png|Imagen:gshutdown.png]]

 
** ... cada cierto tiempo
*
 
Para lanzar aplicaciones, ejecutar tareas, crear avisos, etc tenemos varias clases de herramientas.


1. KAlarm: [[[4]]]


Con KAlarm puedes crear alarmas y recordatorios que te avisen un día a una hora determinada, también puedes programarlo para que ejecute comandos, scripts o abra algún programa o archivo en el momento que le digas (por ejemplo, para abrir Firefox le dices que ejecute el comando "firefox"), y por ultimo puedes escribir emails y enviarlos a alguien a una hora preestablecida. Puedes automatizar estas tareas para convertirlas en repetitivas, pudiendo ejecutarse automáticamente cada vez que inicies sesión, cada día, cada semana o cada cierto tiempo. También puedes establecer una fecha final para que deje de repetirlas (por ejemplo: ejecutar un comando cada día desde el día 15 de este mes hasta el día 8 del mes que viene).


Como también puedes autoejecutar comandos y scripts en la consola, puedes usar ordenes complejas como apagar el ordenador (comando "shutdown"), cerrar sesión, reiniciar ("reboot") o cualquier orden creada a partir de un script personalizado.


2. Alarm Clock: [[[5]]]


Este gestor de tareas te permite crear alarmas, contadores, recordatorios ...o simplemente se puede usar como despertador.


Puedes configurarlo para que las alarmas te avisen con un sonido, abran una ventana descriptiva, ejecuten un comando o realicen una acción común como apagar el ordenador, reiniciarlo, apagar el monitor o bloquear la pantalla. Además las alarmas pueden ser únicas o repetitivas (cada día, varios días determinados de la semana, etc...).


<br>
3. Gnome-Schedule: [[[6]]]


Ya hemos hablado de él con anterioridad, con esta aplicación podrás ejecutar comandos y abrir programas en un momento determinado.
Cada programa que usas tiene asociado un comando para abrirlo, que es el que deberás escribir para que ejecute. Si pulsamos Alt+F2 te saldrá una lista con todos los programas que tienes instalados y sus respectivos comandos.


<br>

 
* Acceder a discos de red
 
Crear carpeta en consola para el disco duro externo:

 
<pre> ~$ sudo mkdir /media/DDD

</pre>
 
Ir a la "consola/terminal/línea de comandos" y escribir lo siguiente para conocer algunas características del volumen del disco (puede ser /dev/sdc1 ó /dev/sdb1, según aparezca en la ventana de advertencia):


<br>
Ubuntu:

 
<pre> ~$ sudo /dev/sdc1 

</pre>
 
Debian:

 
<pre> # /dev/sdc1 

</pre>
 
Esto da una respuesta, en donde se puede ver en la cuarta línea algo así:

 
<pre> ID_FS_UUID=F49CD8C69CD88015

</pre>
 
<br>
Esto se debe copiar y luego ejecutar:

 
<pre> ~$sudo gedit /etc/fstab 

</pre>
 
cómo hemos comentado en anteriores ocasiones podemos abrirlo con gedit, con nano o con cualquier editor y debemos de tener un archivo (/etc/fstab) que nos mostrará algo así:

 
<pre> $ 
 # /etc/fstab: static file system information.
 #
 #      
 proc /proc proc defaults 0 0
 # /dev/sda8
 UUID=ccd0caef-8dba-476b-a603-ae958bb2bee8 / ext3 relatime,errors=remount-ro 0 1
 # /dev/sda7
 UUID=4a0ba019-e0b6-4b01-88c3-61eec2f8925b /home ext3 relatime 0 2
 # /dev/sda5
 UUID=B8E6-AC0D /mnt/VARGUX vfat utf8,umask=007,gid=46 0 1
 # /dev/sda6
 UUID=07b7cc7a-9c13-43c9-9127-cf7e3cfc14ca none swap sw 0 0
 /dev/scd0 /media/cdrom0 udf,iso9660 user,noauto,exec,utf8 0 0

</pre>
 
Se debe agregar esto al final, para activar el volumen de disco duro externo:

 
<pre> # /dev/sdc1
 UUID=F49CD8C69CD88015 /media/DDD ntfs-3g defaults,locale=es_CL.UTF-8 0 1 

</pre>
 
Guardar el archivo y cerrarlo (gedit, nano, lo que hayamos utilizado)


Dar permisos al directorio de montaje de lectura y escritura, en consola:

 
<pre> ~$ sudo chmod -Rf 777 /media/DDD 

</pre>
 
Montar la unidad:

 
<pre> ~$  sudo mount -a 

</pre>
 
y listo...

 
* Compartir carpetas
 
Lo primero que debemos de hacer es instalar una serie de paquetes que nos harán falta a la hora de poder compartir archivos tanto con Windows como con otros equipos con Linux.

 
<pre> $sudo aptitude install samba samba-client smbfs smbclient system-config-samba

</pre>
 
Realizado esto ya podremos compartir carpetas. Lo único que debemos de hacer es irnos a la carpeta que queremos compartir y hacer clic con el botón derecho del ratón se nos desplegará el cuadro de propiedades de la carpeta. En esta ventana seleccionamos la pestaña de Compartir y activamos los checkbox de:


Compartir esta carpeta y Acceso de invitado.


[[Image:Compartir_archivos.jpg|Imagen:compartir_archivos.jpg]]


Al hacer esto conseguiremos que dichas carpetas queden compartidas y puedan ser accesibles por cualquier usuario conectado a la red. Si queremos establecer permisos de acceso o tenemos algún problema con la visibilidad de estas carpetas en otros equipos podemos usar el programa de configuración de samba:


Sistema &gt; Administración &gt; Samba.


Para abrir una carpeta compartida, únicamente tenemos que dirigirnos a Nautilus y pulsar Ctrl + L, esto hará que se muestre una barra de direcciones donde podemos escribir la ruta hacia el elemento compartido.

 
<pre> \\IP_destino\nombrecarpeta_compartida

</pre>
 
también sería accesible escribiendo:

 
<pre> smb://nombre_equipodestino/nombrecarpeta_compartida

</pre>
  
