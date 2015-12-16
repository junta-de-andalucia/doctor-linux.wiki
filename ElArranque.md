
El arranque
==
 
NOTAS:

 
* Que hacer si no arranca
 
Pueden ser varios los motivos de que una vez arrancado, tu Guadalinex no arranque al inicio.


**Es importante usar los repositorios oficiales y no los inestables.**


Has de ver en que fase del arranque se queda **colgado**, si es antes o después del Grub, pues ayuda para saber si vamos a reinstalar de nuevo todo el sistema o simplemente instalar el [gestor de arranque](http://www.http.com//www.supergrubdisk.org/software/)


Lo más normal es que si lo has instalado en un Pc algo antiguo, esté limitado de RAM y no logre inicializar, bastaría con ampliar la RAM.


También puede ocurrir que se haya producido un error durante la instalación y necesites volver a iniciar el proceso de nuevo.


No obstante, una ayuda de qué le ocurre es, cuando el sistema está bloqueado pulsar **Alt+F2** y así entrar en modo texto en el sistema y con el comando **dmesg** puedes saber que aplicación está colgada y bloqueando el arranque.


<br>

 
* Parámetros de kernel
 
Pasarle parámetros al kernel sirve para habilitar, deshabilitar o cambiar opciones que de lo contrario tienen un valor por defecto. 
En lo que se refiere a los parámetros del kernel, en **/usr/src/linux/Documentation/kernel-parameters.txt** existe una completa lista con todas las opciones que tiene el kernel para su funcionamiento y optimización.
Estos son algunos de los parámetros que podemos habilitar o inhabilitar según preferencias.


**acpi=on/off** - Enciende/apaga la compatibilidad con ACPI (Advanced Configuration and Power Interface)


**apm=on/off** - Enciende/apaga la compatibilidad con AMP (Advanced Power Management)


**init=/bin/xxx** - Iniciar otro prográma en vez de /bin/init (por ejemplo init=/bin/sash)


**noresume** - No hacer deshibernanacion


**root=/dev/hdxy** - Indicarle al kernel donde esta nuestra partición root


**vga=771** - Cambia el modo de video a 800x600x8 (tabla de modos VGA)


**video=vga16** Desactiva el frame bufer, útil en monitores antiguos y problemáticos


**single** - Iniciar en modo de recuperación (no pasa del primer runlevel)


**quiet** - Suprime los mensajes del kernel


<br>

 
* ¿Y si no veo la pantalla?
 
Bueno es bastante improbable que eso ocurra, la mayor parte de las veces puede ser que la tarjeta gráfica no esté soportada o mal configurada.
Alguno de los pasos que puedes dar cuando veas una pantalla negra es presionar ALT+F2 e iniciarás una sesión en modo texto.
Iniciamos como root: **El root es un perfil de superusuario que nos permite hacer modificaciones que para un usuario normal estarían restringidas.**


Ejecuta la herramienta de configuración de tarjetas gráficas para generar el archivo **/etc/X11/xorg.conf**


Acepta todas las configuraciones predeterminadas, cierra y reinicia.

  
 