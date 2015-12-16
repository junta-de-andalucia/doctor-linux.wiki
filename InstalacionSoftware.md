
Instalación de Software
==
 
* El sistema de paquetes **DEB** y el concepto de **distribución**
 
Un sistema de gestión de paquetes, también conocido como gestor de paquetes, es una colección de herramientas que sirven para automatizar el proceso de instalación, actualización, configuración y eliminación de paquetes de software. El término se usa comúnmente para referirse a los gestores de paquetes en sistemas GNU/Linux.


En estos sistemas, el software se distribuye en forma de paquetes, frecuentemente encapsulado en un solo fichero. Estos paquetes incluyen otra información importante, además del software mismo, como pueden ser el nombre completo, una descripción de su funcionalidad, el número de versión, el distribuidor del software, la suma de verificación y una lista de otros paquetes requeridos para el correcto funcionamiento del software.


**deb** es la extensión del formato de paquetes de software de Debian y derivadas como Guadalinex, y el nombre más usado para dichos paquetes.


El programa predeterminado para manejar estos paquetes es dpkg, generalmente vía apt/aptitude aunque hay interfaces gráficas como Synaptic, PackageKit, Gdebi o actualmente en Ubuntu Software Center 3.0 que simplifican el trabajo.
Gdebi instalando un paquete .deb.


Los paquetes deb son archivos ar estándar de Unix que incluyen dos archivos tar en formato gzip, bzip2 o lzma: uno de los cuales alberga la información de control y el otro los datos. Un paquete deb también puede ser convertido a otros formato de paquete y viceversa usando la aplicación alien.


Estos paquetes contienen tres archivos:


- debian-binary (número de versión del formato .deb)


- control.tar.gz (toda la meta-información del paquete)


- data.tar, data.tar.gz, data.tar.bz2 o data.tar.lzma: (los archivos que se instalan)


<br>
Una distribución Linux o distro es una distribución de software basada en el núcleo Linux que incluye determinados paquetes de software para satisfacer las necesidades de un grupo de usuarios, dando así origen a ediciones domésticas, empresariales y para servidores. Si bien suelen estar conformadas en su mayoría por Software Libre, pueden incorporar aplicaciones o controladores propietarios para su mejor funcionamiento.


Además del núcleo Linux, las distribuciones incluyen habitualmente bibliotecas y herramientas del proyecto GNU y el sistema de ventanas X Window System. Dependiendo del tipo de usuarios a los que la distribución esté dirigida se incluye también otro tipo de software como Suites Ofimáticas, reproductores multimedia, herramientas administrativas, etcétera. En el caso de incluir herramientas del proyecto GNU, también se utiliza el término distribución GNU/Linux.


Existen distribuciones que están soportadas comercialmente, como Fedora (Red Hat), openSUSE (Novell), Ubuntu (Canonical Ltd.), Mandriva, y distribuciones mantenidas por la comunidad como Debian y Gentoo. También hay otras distribuciones que están relacionadas con alguna empresa o comunidad, como es el caso de Guadalinex, mantenida por la Junta de Andalucía


<br>

 
* Los repositorios: seguridad y certificados
 
"Un repositorio es una **bodega** donde se encuentran los paquetes a instalar en cualquier distro.


**Estructura de los repositorios**


Un repositorio se puede dividir a grandes rasgos en secciones:


Encontraríamos un directorio con los siguientes subdirectorios;


**dist** en esta rama están contenidos los archivos de control, que permiten el funcionamiento del sistema de empaquetamiento. Lógicamente están presentes los archivos que describen los paquetes presentes en el archivo (divididos por la release o rama a la que pertenecen).


**doc** recoge la documentación de base para Debian (señalaciones de bugs, Faq, el contrato social y demás)


**indices** contiene los índices de los archivos contenidos en todos los paquetes. Esta información es usada por apt-file.
apt-file es un potente motor de búsqueda en grado de indicarnos a que paquete pertenece un determinado archivo., para saber mas man apt-file.


**non-US OBSOLETOS** a causa de problemas legales debidos a la prohibición de exportación de material para la defensa (entre ellos material criptográfico, utilizados en PGP, SSH etc).


Para solucionar este problema,los paquetes han sido puestos en una sección diferente, cuya distribución esta ligada a servers no estadounidenses.


**pool** este es el verdadero archivo, donde son contenidos los paquetes, ordenados alfabéticamente


**project** contiene material para los desarrolladores.


**tools** contiene instrumentos Dos para la creación de discos de boot, particionamiento y arranque de Linux.


Subdivision del repositorio


Navegando un poco entre los directorios Debian, notamos una particular subdivisión, los repositorios están divididos en :


**main** es la sección principal, que contiene el 90% de los paquetes presentes en nuestra Debian.


**contrib** encontramos los paquetes que cumplen con 5 o 6 puntos de las DFSG (Debian Free Software Guidelines), pero que dependen de paquetes que no la respetan.


**non-free** contiene los paquetes que poseen limitaciones en su distribución (como por ejemplo aquellos que no pueden ser usados en ámbito comercial o porque dependen de paquetes que no respetan las DFSG).


Este es el ejemplo clásico que nos encontraríamos si estuviésemos navegando por: [http://ftp.de.debian.org/debian/](http://ftp.de.debian.org/debian/)


<br>

 
* Cómo instalar paquetes
 
<br>
Lo más facil es usar el Gestor de paquetes que traen todas las distribuciones. Con él podemos instalar gran cantidad de programas de forma inmediata usando los repositorios desde Internet o desde un CD. Por ejemplo, en Ubuntu puedes instalar aplicaciones utilizando el Centro de Software, si vamos a Aplicaciones &gt; Centro de software o también en Sistema &gt; Administración &gt; Synaptic.


Otra opción es optar por descargar los programas desde alguna página web, para ello lo mejor es bajarlos en un formato especifico para tu distribución: En Ubuntu, Debian y derivados se usa el formato de paquetes .deb, y tienes varias páginas dedicadas a recopilar programas como www.getdeb.net. En el caso de otras distribuciones como Suse o Fedora se usa el formato .rpm.
Una vez descargados los paquetes puedes instalarlos haciendo click sobre ellos o botón derecho e instalar con **gdeby**. Los programas se añadirán a la lista de aplicaciones instaladas del gestor de paquetes de tu equipo.


Si el programa viene en un archivo ejecutable, como los formatos .bin, los .run, o los scripts .sh, para instalarlo primero debes darle privilegios de ejecución haciendo click con el botón derecho sobre su icono y accediendo a "Propiedades". Cuando el archivo ya tenga permisos de ejecución puedes ejecutarlo de 2 formas: pulsando sobré el o desde un terminal.


Si decides ejecutarlo desde un terminal sigue estos pasos: Abres una consola (en Aplicaciones &gt; Accesorios &gt; Terminal), arrastras el icono del archivo encima de la linea de comandos y pulsas Intro. Si no funciona lo de arrastrar y soltar, debes ejecutarlo como: "./direccion_del_archivo.bin".


Recuerda que algunos archivos ejecutables necesitan instalarse como administrador: Para esto o bien inicias sesión como root o sino ejecuta el archivo con permisos de administración (en el terminal se hace ejecutando la orden "sudo su" para trabajar todo el rato como administrador o escribiendo "sudo " antes del comando que quieras ejecutar).


Otro tipo de paquetes que podemos instalar son los archivos .jar son programas escritos en Java que funcionan en todos los sistemas operativos siempre que tengas Java instalado. Para usarlos debes abrirlos con Java Runtime, para ello te tienes que instalar previamente Sun Java Runtime, OpenJDK Java Runtime o alguna otra herramienta análoga.


<br>
Los archivos .tar, .tar.gz o .tar.bz2 son carpetas comprimidas que suelen traer el programa en código fuente. La ventaja es que sirven para todas las distribuciones y la desventaja que son mas difíciles de instalar. Muchas veces basta con descomprimir la carpeta y hacer correr el archivo ejecutable que trae, aunque otras veces hace falta compilarlos desde un terminal, no recomendable si eres un usuario novel.


Puedes crear fácilmente archivos instalables .deb a partir del código fuente con la aplicación Deb Creator.


<br>
En Ubuntu y derivados el programa Ultamatix te permite instalar más de 100 aplicaciones, algunas de ellas son restringidas y no están disponibles en los repositorios, por lo que esta es la forma más fácil de instalarlas. Aun así, si es posible, se recomienda no usar este tipo de programas e instalar las aplicaciones directamente desde los repositorios de tu distribución.


<br>
Si necesitas usar algún programa creado para Windows, podrás hacerlo si antes has instalado las librerias de Wine. Con Wine puedes ejecutar aplicaciones de Windows en Linux descargándote los archivos de instalación .exe e instalándolos de la manera tradicional. Para más información lee cómo instalar en Linux programas de Windows.


También puedes usar Wine Doors o Play on Linux, estas aplicaciones sirven para automatizar la instalación de programas y juegos de Windows, de forma que simplemente escoges un programa de la lista y se instalará de forma automatica.


<br>
Por último puedes usar cualquier programa de cualquier sistema operativo por medio de la virtualización. Esto consiste en ejecutar un sistema operativo dentro de otro. Por ejemplo puedes tener Windows ejecutándose en una ventana de tu escritorio Linux como si fuera una aplicación más.


<br>

 
* Cómo eliminar paquetes
 
Vamos a eliminarlos primero utilizando la consola como herramienta principal, y los comandos aptitude y apt-get.


<br>
- **Usando aptitude**


Los pasos a seguir son los siguientes:


1. Primero desinstalaremos, y purgaremos, el programa y todo lo que tiene que ver con el mismo.

 
<pre>    # sudo aptitude --purge remove nombre_programa

</pre>
 
2. Ahora limpiaremos el registro de todas las librerías que tienen que ver con la aplicación recientemente desinstalada, y que han quedado inservibles.

 
<pre>    # sudo aptitude clean nombre_programa

</pre>
 
<br>
- ** Usando apt-get**


Esta vez utilizaremos apt-get, para hace la misma operación.


1. Usaremos purge como en el caso anterior.

 
<pre>    # sudo apt-get --purge remove nombre_programa

</pre>
 
2. En este caso usaremos autoremove eliminar todas las librerías caídas en desuso tras la desinstalación.

 
<pre>    # sudo apt-get autoremove nombre_programa

</pre>
 
Un ejemplo práctico puede ser el siguiente: apt-get remove **nombre_paquete**.

 
<pre>    # apt-get remove gnome-panel
    Reading Package Lists... Done
    Building Dependency Tree... Done
    The following packages will be REMOVED:
    gnome-applets gnome-panel gnome-panel-data gnome-session
    0 packages upgraded, 0 newly installed, 4 to remove and 1 not upgraded.
    Need to get 0B of archives. After unpacking 14.6MB will be freed.
    Do you want to continue? [Y/n]

</pre>
 
Al igual que hemos instalados programas a través del Centro de Software podemos eliminarlos de igual manera. Seleccionando el programa y eligiendo la opción **Desinstalar**


<br>

 
* Problemas de dependencias
 
Identificar las dependencias de un paquete .deb o un archivo binario de Linux siempre puede resultar útil a la hora de evitar errores al instalar aplicaciones nuevas.


En caso de que el paquete se encuentre en los repositorios del sistema:

 
<pre>    apt-cache depends nombre_paquete

</pre>
 
<br>
Para ver las dependencias de un paquete DEB descargado de internet:

 
<pre>    dpkg-deb -I nombrepaquete.deb

</pre>
 
Hasta ahí todo fácil, pero tenemos que saber cuál es el paquete "madre" en base al cual debemos buscar
Es sencillo, sólo requiere algo de pericia y análisis previo.


Supongamos que queramos conocer todas las aplicaciones basadas en MONO. En ese caso, lo que hemos de buscar son las dependencias de una aplicación (GBrainy) que sepamos que usa MONO y, en base a eso, detectar el paquete "madre" y buscar las dependencias inversas. 
Abrimos un terminal:

 
<pre>    apt-cache depends gbrainy

</pre>
 
<br>
Los resultados son estos:

 
<pre> Depende: mono-runtime
|Depende: libc6
|Depende: libc6.1
 Depende: libc0.1
 Depende: libglib2.0-cil
 Depende: libgtk2.0-0
 Depende: libgtk2.0-cil
 Depende: liblaunchpad-integration1.0-cil
 Depende: libmono-addins-gui0.2-cil
 Depende: libmono-addins0.2-cil
 Depende: libmono-cairo2.0-cil
 Depende: libmono-corlib2.0-cil
 Depende: libmono-posix2.0-cil
 Depende: libmono-system2.0-cil
 Depende: librsvg2-2
 Depende: mono-csharp-shell

</pre>
 
Vemos que mono-runtime podía ser la opción correcta, así que decidimos buscar todos los paquetes que dependan de mono-runtime:

 
<pre>    apt-cache rdepends mono-runtime

</pre>
 
Aparecen todos los paquetes que usan MONO.


Para ver un listado completo de todos los paquetes que dependen de algún paquete de MONO, podíamos haber escrito:

 
<pre>    apt-cache rdepends mono*

</pre>
 
<br>

 
* Averiguar de qué paquete viene un fichero
 
Si tenemos un paquete ya instalado y queremos ver sus dependencias, podemos abrir un terminal y usar ldd que es un comando muy interesante que nos muestra las librerías que necesita un programa o librería compartida.


Por ejemplo, si queremos ver qué librerías necesita bash:

 
<pre>    # ldd /bin/bash

</pre>
 
* Averiguar qué ficheros ha instalado un paquete
 
Para saber qué ficheros se han instalado junto con la instalación de un paquete, hemos de teclear lo siguiente en la consola:

 
<pre>   $ apt-file list nombrePaquete

</pre>
 
Y nos mostrará un listado de todos los ficheros que ha instalado un paquete.


Esto mismo lo hace la siguiente instrucción, pero debemos tener el paquete previamente instalado, recuerda que con con apt-file no es necesario tenerlo instalado:

 
<pre>   $ dpkg -L nombrePaquete

</pre>
 
<br> **A través de Synaptic**


Esto mismo podemos hacerlo con Synaptic de forma gráfica.
Nos dirigimos al paquete instalado, hacemos clic derecho sobre él. Vamos a “Propiedades” y en la ventana que nos sale vamos a la pestaña “Archivos instalados”.
**Os dejamos como muestra esta imagen**:


[[Image:Binutils.png|Imagen:binutils.png]]


**Con un paquete.deb**


Esto mismo se puede hacer con un paquete .deb de la siguiente forma:

 
<pre>    dpkg --contents nombrePaquete.deb

</pre>
  
 