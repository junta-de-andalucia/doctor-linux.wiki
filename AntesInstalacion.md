
Antes de la instalación
==
 
NOTAS:

 
* Medios de instalación (USB, CD, DVD)
 
Si hemos bajado la distribución de Internet bien a través de las fuentes oficiales [Descarga Guadalinex](http://www.guadalinex.org/mas-programas/descargas/cds-de-instalacion/ultima-version) o de algún mirror, lo primero que hemos de hacer es grabar esa imagen que vendrá en formato .iso y para ello utilizaremos cualquier programa de grabación de imágenes para quemarla en un CD-DVD
Si ya tenemos un CD-DVD de Guadalinex, podemos proceder a la instalación directamente pues es muy sencilla, y podemos hacerla de dos modos, introducir el CD-DVD en el lector y arrancar el ordenador y seguir los pasos que nos va guiando durante la instalación.


O bien, si no tenemos puesto por defecto que el arranque sea a través de la unidad de lectura de CD-DVD, hemos de configurarla y para ello vamos a entrar en la BIOS de la máquina y configurar las opciones de arranque para permitir el arranque desde el dispositivo de CD.
La forma de entrar es pulsando la tecla que al principio nos muestra la pantalla de arranque y que varía según marcas, si bien suele ser la tecla Supr, F2, F12 etc. 
No obstante si no tenemos puesto por defecto que arranque desde el lector de CD-DVD no pasa nada porque el sistema se arrancará normalmente y una vez listo para trabajar en el escritorio tendremos el icono de Gudalinex, por si queremos desde ahí iniciar la instalación completa de Guadalinex.


Si por el contrario tenemos un dispositivo de almacenamiento USB y ahí tenemos nuestra iso el proceso es idéntico, solo que en vez de seleccionar en el arranque de la BIOS, la opción CD-DVD elegiremos la opción USB. 
Si bien hemos de utilizar un programita denominado **UNetBootin** para quemar el CD-DVD pues te permite crear tu "Live bootable" y esta herramienta es válida para la mayoría de las distros Linux (Ubuntu, Fedora, Guadalinex) o bien utilizar el que viene con Guadalinex usb-creator que lo instalamos a través de los repositorios y luego podemos ejecutarlo yendo a “**Sistema&ndash;&gt;Administración&ndash;&gt;Create a USB Startup Dis**k”


Vamos a entrar en la BIOS y vamos a configurarla para que arranque desde una unidad de CD-DVD:


Vamos a configurar la secuencia de arranque y esto simplemente es indicar a la BIOS a qué unidad ha de ir para buscar el arranque del sistema operativo. La secuencia indica el orden de izq. a der. en que se buscará en las unidades. Antiguamente el orden solía marcar C/ D/ USB/ SCSI/otros lo cual indicaba que primero que debía mirar en la unidad C (disco duro principal), gracias a esto se podía arrancar el ordenador con un disco de arranque antes que el sistema operativo.


La opción suele encontrarse en **BIOS Features** &gt;&gt; **Boot Sequence** para las BIOS Award. En algunos casos en vez de integrarse en una sola opción, esto se realiza en varias, suelen referirse al orden de arranque de dispositivos y se llaman:** First Boot Device, Second Boot Device, Third Boot Device y Boot Other Device**. Basta especificar en cada una cuál es el dispositivo que arrancará en ese orden (First = primero, Second = segundo, Third = tercero, Other = otro) y luego salir de ese menú grabando los cambios, para que tenga efectos las modificaciones realizadas. Es tan fácil como movernos con las flechas de dirección que tenemos en nuestro teclado o bien utilizando los accesos teclados que nos marcará la bios y que muy probablemente sea la tecla F10, donde tendrá una leyenda del tipo: “**Salir Guardando los cambios**” o en inglés “**Exit and Saving Changes**”


[[Image:Secuencia_boot.jpg|Imagen:secuencia_boot.jpg]]


**Imagen de la BIOS**

 
* Qué hacer si no arranca la BIOS.
 
Es inusual que no arranque la BIOS, pero puede suceder, alguno de los trucos que puedes probar son:

 
1. Quita la pila que tiene la Placa-Base durante un minuto y vuélvela a poner esto restaurará la configuración de tu BIOS.
2. En algunos casos existe un PIN de borrado en la BIOS: es un PIN que las tarjetas madres poseen para restaurar la configuración original de la BIOS, para ello necesitas saber cual es ese PIN y en que posición debes ponerlo para restaurar la configuración.
3. Por último si lees el manual de la placa-base  y suele haber un Push-boton, el cual presionas y restaura la configuración original de tu BIOS.
 
[[Image:Placabase.jpg|Imagen:placabase.jpg]]

 
* Teclas y parámetros para arrancar en caso de problemas
 
En ciertas ocasiones nos encontramos con determinados casos donde nuestro PC, no reconoce algún tipo de hardware o no carga el driver apropiado, entonces mediante algunas teclas o parámetros podremos resolver el proceso de instalación.


Si el problema está en la placa de vídeo que el kernel Linux que no consigue identificarla.
En la pantalla inicial de carga del LiveCD, presione la flecha para abajo una vez hasta llegar en la segunda opción: Cargar en modo seguro


Teclee Enter para iniciar la carga


**Desactivar párametros del kernel**


En otros será necesario modificar algunos párametros de inicialización del kernel.


En la pantalla inicial de carga de LiveCD, presione la flecha para abajo 3 veces hasta llegar en la cuarta opción: Cargar en modo texto


Presione la tecla Tab.


Esto irá a abrir una linea de opciones para el arranque del kernel 
Añada al final de la linea, después de “guión guión” una de dos opciones:


[espacio]nolapic[espacio]nomodeset[espacio]vga=771


[espacio]noacpi


Teclee Enter para iniciar la carga.


**Sonido mudo**


El sonido consiste en quedar mudo para algunas placas de audio (soundmax ac 97 y realtek entre otras); a pesar de ello ya tenemos solucionado el problema para la mayoría.


Al iniciar el LiveCD sin sonido, después el CD para de leer intente las siguientes teclas:


Ctrl+Alt+D


Ctrl+Alt+V


End


Si el sonido no comienza aqui, continue con estas combinaciones:


Tab


Espacio


**y para cerrar el aplicativo de preferencias de sonido:**


Alt+F
