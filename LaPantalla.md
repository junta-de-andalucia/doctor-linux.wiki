
La pantalla
==
 
NOTAS:

 
* La pantalla en Linux: Xwindow
 
El sistema X-Window, (o simplemente las X o X11) se trata de la herramienta de software para el desarrollo de interfaces gráficas de usuario (GUI's) para estaciones de trabajo. X-Window es el estándar para los sistemas de ventanas basados en UNIX.


Esencialmente, lo que X proporciona es un programa (el servidor X) el cual controla la placa de vídeo y realiza tareas de dibujo gráfico tales como dividir la pantalla en ventanas, dibujar el puntero del mouse, dibujar líneas, acceder al teclado, etc. Corre el driver de vídeo real, así como también proporciona una interfaz a través de la cual otros programas pueden suministrar comandos de dibujo (usando el protocolo X11), obtener entrada, etc, sin tener que saber qué hardware está usándose. Los programas que se conectan al servidor X son llamados clientes X, y pueden incluir aplicaciones tales como procesadores de texto, juegos, etc.


El inicio del sistema Xwindow, implica que se ha de cargar tanto el servidor de las X como algunos clientes para poder empezar a utilizar el entorno gráfico. Hay un par de maneras de iniciar el X-window. La más usada sea mediante el comando **starx** que se ejecuta desde la consola en modo texto.

 
* Si no se ve nada
* Drivers propietarios
 
Versión tras versión vemos una enorme mejoría en los drivers libre sobre todo para tarjetas gráficas como Ati y Nvidia.


Pero a pesar de esto, aún no está al nivel de los drivers propietarios (al menos en la tarjetas más recientes) y para poder utilizar toda la potencia de nuestra gráfica tendremos que instalar estos drivers de código cerrado o propietarios.


Ya en las versiones nuevas de linux, disponemos de estos drivers y es tan fácil como **Sistema --&gt; Administración --&gt; Controladores adicionales** en nuestro menú.


La idea es facilitarle a los usuarios noveles evitar que tengan que editar el archivo xorg.conf.


<br>

 
* Cambiar la resolución
 
Si cuando iniciamos nuestra Guadalinex, nos aparece con una resolución muy básica del tipo 640x480px podemos aumentarla para tener una mejor definición, sobre todo ahora con las pantallas TFT. Una forma de hacerlo es a través de terminal y reconfigurando las X con el comando **dpkg-reconfigure xserver-xorg**, cuando estamos en modo superusuario.


También podemos editar el archivo xorg.conf, con un editor tipo gedit /etc/X11/xorg.conf, donde lo único que tendremos que hacer es buscar el siguiente código:

 
<pre>    Section "Screen"
    Identifier "Default Screen"
    Device "ATI Technologies Inc RV350 [Mobility Radeon 9600 M10]"
    Monitor "Monitor genérico"
    DefaultDepth 24
    SubSection "Display"
    Depth 1
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    SubSection "Display"
    Depth 4
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    SubSection "Display"
    Depth 8
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    SubSection "Display"
    Depth 15
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    SubSection "Display"
    Depth 16
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    SubSection "Display"
    Depth 24
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    EndSection

</pre>
 
En caso de que no este lo copiamos y lo pegamos, ahora bien si queremos resoluciones mayores solo las vamos agregando de la siguiente forma:
Modes "1280x800" "1024x768" "800x600" "640x480


Tenemos que tener en cuenta que la tarjeta gráfica debe de aceptar la resolución seleccionada. Por último guardamos el archivo y reiniciamos el servidor gráfico con las teclas Ctrl+Alt+Backspace.


<br>

 
* Rotado de la pantalla
 
Si tenemos un monitor TFT de los que tienen la opción de girar la pantalla, esta opción es especialmente útil para leer documentos, navegar por internet o si
eres desarrollador, pues al girar la pantalla, rotando 90 º tienes mas espacio vertical de trabajo. Lo que es ideal para usar editores de texto o IDEs de desarrollo.


La opción de rotar la pantalla la encuentras en **Sistema &gt; Preferencias &gt; Resolucion de pantalla **.
Nosotros vamos a usar la opción de linea de comandos, mediante la utilidad xrandr.
Lo primero es instalarlo:
$ sudo apt-get install xrandr


Despues ya puedes invertir la pantalla p.ej con la opcion:


$ xrandr -o left


Las opciones del parámetro -o son inverted (invertido 180º), normal, left (-90º) y right (+90º), para girar la pantalla en la opción deseada.


Si te da un error de tipo “Bad parameter” a la hora de ejecutar este comando puede que tengas que añadir la siguiente linea:


**Option "RandRRotation true** a la seccion **Screen** de tu fichero **/etc/X11/xorg.conf** reiniciamos las X y listo¡¡.


<br>

 
* Más de una pantalla
 
En las últimas ediciones de Linux ya viene implementada una herramienta para que los usuarios puedan tener múltiples monitores en un mismo PC o el denominado **dual view**: **DisplayConfigGTK**
No es necesaria tener dos tarjetas gráficas, las actuales ya soportan dos monitores sean TFT o CTR


Hay 2 maneras de hacerlo: utilizando 1 tarjeta de video con dos salidas (una para CTR y otra DVI), o con 2 tarjetas de video.


Primero, para evitar problemas si nos equivocamos, debemos realizar una copia de seguridad con el siguiente comando en la consola de Linux:


sudo cp /etc/X11/xorg.conf /etc/X11/xorg.conf.func


Si tenemos en Linux, una tarjeta de video y dos monitores, debemos editar el archivo xorg.conf y en la parte donde aparecen los datos de nuestro monitor, agregamos otro igual, es decir:

 
<pre>    Section "Device"
    Identifier "NVIDIA Corporation NV34 [GeForce FX 5200] - 0"
    Driver "nvidia" #solo si tienes el driver instalado, de lo contrario usa solo "nv"
    BusID "PCI:1:0:0"
    Option "NvAgp" "1"
    Screen 0
    EndSection
    Section "Device"
    Identifier "NVIDIA Corporation NV34 [GeForce FX 5200] - 1"
    Driver "nvidia" #solo si tienes el driver instalado, de lo contrario usa solo "nv"
    BusID "PCI:1:0:0" #
    Option "NvAgp" "1"
    Screen 1
    EndSection

</pre>
 
Debemos asegurarnos que los datos correspondan a nuestra tarjeta de video.


En caso de tener dos tarjetas y dos monitores, la cosa cambia. La configuración de xorg.conf debe ser:

 
<pre>    Section "Device"
    Identifier "Tarjeta 1"
    Driver "nvidia" #solo si tienes el driver instalado, de lo contrario usa solo "nv"
    Option "NvAgp" "1"
    Screen 0
    EndSection
    Section "Device"
    Identifier "tarjeta 2"
    Driver "nvidia" #solo si tienes el driver instalado, de lo contrario usa solo "nv"
    BusID "PCI:1:0:0"
    Option "NvAgp" "1"
    Screen 1
    EndSection

</pre>
 
Tambien tenemos que añadir los monitores:

 
<pre>    Section "Monitor"
    Identifier "izquierda"
    Option "DPMS"
    HorizSync 28-51
    VertRefresh 43-60
    EndSection
    Section "Monitor"
    Identifier "derecha"
    Option "DPMS"
    HorizSync 28-51
    VertRefresh 43-60
    EndSection

</pre>
 
y luego los modos en que van a trabajar los monitores:

 
<pre>    Section "Screen"
    Identifier "izquierda"
    Device "tarjeta 1"
    Monitor "izquierda"
    DefaultDepth 24
    SubSection "Display"
    Depth 24
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    EndSection
    Section "Screen"
    Identifier "derecha"
    Device "tarjeta 2"
    Monitor "derecha"
    DefaultDepth 24
    SubSection "Display"
    Depth 24
    Modes "1024x768" "800x600" "640x480"
    EndSubSection
    EndSection

</pre>
 
Por ultimo las opciones de Xinerama

 
<pre>    Section "ServerLayout"
    Identifier "Default Layout"
    Option "Xinerama" "on"
    Screen "derecha"
    Screen "izquierda" RightOf "derecha"
    Screen "derecha" LeftOf "izquierda"
    Screen "izquierda"
    InputDevice "Generic Keyboard"
    InputDevice "Configured Mouse"
    EndSection

</pre>
 
En todos los casos, asegurarnos que los datos que agreguemos al archivo xorg.conf corresponden a nuestro hardware.


Si algo falla, podemos volver a la anterior configuración de Linux simplemente restaurando la copia de seguridad que realizamos al principio.


<br>

 
* Proyectores
 
Cuando conectes el portátil al proyector, lo sencillo es conectar la salida VGA y que lo detecte de manera automática y esté listo para trabajar. Aunque quizás nos encontremos con la sorpresa que las pantallas no estén clonadas y sólo podamos visualizar la del proyector y no la del portátil con los inconvenientes que eso puede producir.


Para proyectar la imagen que tenemos en el monitor de la computadora podemos presionar la combinación de teclas Fn+F5 (puede variar según modelos y marcas) y así tendremos la misma imagen en el proyector y en el portátil.


No obstante podemos trastear con **xrandr**, el comando que permite controlar la salida de imagen LVDS (portátil) y VGA (proyector).


En un terminal, si escribimos:

 
<pre>    $ xrandr

</pre>
 
Así sin parámetros nos mostrará información sobre los modos de vídeo soportados por la pantalla LVDS y la VGA y si ha detectado **en caliente** si el proyector está conectado o no.


Con la orden:

 
<pre>    $ xrandr --output VGA  --auto

</pre>
 
Logramos que emita la señal de vídeo, desde el PC a el proyector. Es el equivalente a pulsar Fn+Fn5 que hemos comentado antes.


Puede que la resolución que tengas en el portátil sea alta y no la soporte el proyector y haya márgenes de trabajo que pierdas. La solución más rápida es cambiar la resolución del portátil a 1024×768 y ejecutar el comando **xrandr**anterior.


Por último para aquellos que quieran evitar alguna sorpresa durante el uso del proyector podéis utilizar los siguientes parámetros:


<br>

 
<pre>    $ xset -dpms
    $ xset s off

</pre>
 
Con la primera opción desactivamos el modo ahorro de energía, evitando que en medio de la presentación, el portátil entre en suspensión y con la segunda opción desactiva el screensaver.

   