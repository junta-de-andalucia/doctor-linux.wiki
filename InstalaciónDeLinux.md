
La instalación
==
 
NOTAS:

 
* Elegir un particionado
 
El mejor momento para particionar el disco es durante la instalación, ya que la herramienta de particionado comprueba si existe una partición con la etiqueta / para instalar Guadalinex y otra swap para la memoria de intercambio.


Para hacer las particiones, deberemos seguir con la instalación hasta que tengamos las siguientes opciones: 
- Formatear todo el disco duro. 
- Espacio libre contiguo. 
- Particionamiento manual.


La mejor opción es formatear todo el disco duro y así instalar Guadalinex en nuestro PC, eliminando cualquier sistema operativo previo que tengamos instalado. No obstante si queremos hacerlo guiado y conservar otro Sistema Operativo, escogeremos la tercera opción:


Si esta es tu opción: Vamos allá...
Primero crearemos una nueva partición para la raíz. Elegimos el tamaño y el tipo de sistema de ficheros, en este caso ext3, ya que es en la que se encuentra el gestor de arranque, y le asignaremos el punto de montaje /. 
A continuación realizaremos la misma operación (creando otra partición) para la memoria de intercambio (swap) y elegiremos el tipo linux-swap'. 
Finalmente procederemos de la misma forma creando otra partición para los datos personales. Elegiremos el tamaño y el tipo, al igual que la anterior, ext3 (también podríamos elegir ReiserFS) y le asignaremos el punto de montaje /home.


Una vez hayamos hecho todo esto, al pulsar el botón Finalizar será cuando creemos las particiones, así que no hay problema en experimentar o equivocarse. 
Finalmente debemos mencionar que una vez instalado Guadalinex, si tenemos dos (o más) sistemas operativos, nuestra distribución nos informará que va a instalar el GRUB, un gestor de arranque que cuando arrancamos el ordenador nos permitirá elegir qué sistema operativo iniciar un Windows anterior instalado o el nuevo Gudalinex.

 
* Sistemas de fichero habituales
 
Particionar un disco duro es realizar una división en él, de modo que, a efectos prácticos, el sistema operativo crea que tienes varios discos duros, cuando en realidad sólo hay un único disco físico dividido en varias partes. De este modo, se pueden modificar o borrar particiones sin afectar a los demás datos del disco. 
Las particiones básicas se llaman primarias y puede haber cuatro como máximo. Esto puede ser suficiente para nuestros intereses. Como a veces no es así, se crearon las particiones extendidas que pueden albergar otras particiones, llamadas particiones lógicas. 
Los sistemas de archivos indican el modo en que se gestionan los archivos dentro de las particiones. Según su complejidad tienen características como previsión de apagones, posibilidad de recuperar datos, indexación para búsquedas rápidas, reducción de la fragmentación para agilizar la lectura de los datos, etc. Hay varios tipos, normalmente ligados a sistemas operativos concretos. A continuación se listan los más representativos:


<br> **ntfs:** Es el nuevo sistema de Windows, usado a partir del 2000 y el XP. Suele ser estable, el problema es que es privativo, con lo cual otros sistemas operativos no pueden acceder a él de manera transparente. Desde Linux sólo se recomienda la lectura, siendo la escritura en estas particiones un poco arriesgada.


**ext3:** Es el anterior sistema de archivos, apenas ya usado en las distros actuales.


**ext4:** Actualmente es el más difundido dentro de la comunidad GNU/Linux y considerado el estándar de facto. Es un sistema de archivos con registro por diario (en inglés Journaling), anunciado en octubre de 2006, como una mejora compatible de ext3. La principal novedad en Ext4 es Extent, o la capacidad de reservar un área contigua para un archivo; esto puede reducir y hasta eliminar completamente la fragmentación de archivos.


<br> **ReiserFS:** Es el sistema de archivos de última generación para Linux. Organiza los archivos de tal modo que se agilizan mucho las operaciones con éstos. El problema de ser tan actual es que muchas herramientas (por ejemplo, para recuperar datos) no lo soportan. 
swap: Es el sistema de archivos para la partición de intercambio de Linux. Todos los sistemas Linux necesitan una partición de este tipo para cargar los programas y no saturar la memoria RAM cuando se excede su capacidad.


<br>

 
* Particionar el disco duro
 
Antes de instalar Guadalinex, hemos de saber si queremos que conviva con otros sistemas operativos, necesitaremos realizar una serie de particiones.
Vamos a tratar de exponer todo para los usuarios principiantes, para que les sea fácil cambiar de distribución o, si no les gusta GUADALINEX, eliminar sus particiones de forma fácil y segura.


Tamaño de las particiones


Tenemos un disco duro con mucho espacio pero no sabemos cómo administrarlo. Puesto que a cada partición se le va a dar un uso diferente, cada una tendrá un tamaño diferente. En este ejemplo, particionaremos el disco de tal modo que podamos instalar el sistema operativo Windows en una partición separada, que es la configuración más habitual. 
Para empezar, necesitamos la partición para la memoria de intercambio, que será de tipo swap.

Es una costumbre extendida que ésta sea del doble de tamaño que la memoria RAM disponible. Por ejemplo, si tenemos 256 MB de memoria RAM, nuestra partición de intercambio será de 512 MB. Sin embargo esto únicamente es aplicable a tamaños de memoria de hasta 1GB.


Si tenemos más memoria tenemos que utilizar la siguiente regla: entre 2GB y 4GB, utilizaremos como tamaño del swap la mitad del valor de la RAM; mientras que si tenemos más de 4 GB, utilizaremos una swap de sólo 2GB. 
La partición donde instalaremos Guadalinex (/) debe tener al menos 2 GB.
Si pretendemos instalar más programas es recomendable darle un poco más de espacio. Para un uso normal, unos 10Gb estarán bien.


Por otra parte tendremos la partición de Windows. Éste ocupa más o menos 2 GB (sin programas ni nada), pero si piensa instalar juegos, programas y demás, hay que ser generoso con el tamaño y asignarle unos 20 GB como mínimo. 
Finalmente, es recomendable guardar los archivos personales (documentos, imágenes, películas, etc.) en una partición aparte.


Así, si en algún momento quiere reinstalar Guadalinex desde cero, podrá formatear sin miedo y sin perder la configuración de sus programas. Esta partición suele montarse en /home. Su tamaño depende principalmente de cuántos usuarios usen el sistema y del volumen de datos que almacenen.


Un ejemplo es el siguiente (suponiendo que tenemos un disco de 100 GB de capacidad): 
Windows: 20 GB, para juegos y alguna aplicación ofimática.


/: 10 GB, para todo lo que instale en Guadalinex.


swap: 2 GB, suponiendo que tenemos 1 Gb de RAM.


/home: el resto, en este caso 68 GB, para datos, música, configuraciones, etc.


Para particionar el disco podemos seguir esta excelente guía: [Partition-HOWTO](http://tldp.org/HOWTO/Partition/). También puede ser útil para este paso obtener alguno de los programas existentes para particionar sin perdida de datos como puede ser, [GParted](http://gparted.sourceforge.net/), igual que el Partition Magic, pero libre.


<br>

 
* Compatibilidad con otros sistemas
 
Como en cualquier sistema operativo, los programas ejecutables no son portables; es decir, los ejecutables de Linux no corren en otros sistemas operativos ni los ejecutables de otros sistemas operativos corren en Linux.


Lo que puede usarse para solucionar este problema son los emuladores. Un emulador es un programa que se encarga de correr un programa hecho para otro sistema operativo, haciendo las "traducciones" necesarias.


En Linux existen dos excelentes emuladores: el DOSEmu y WINE. El primero es para correr aplicaciones de DOS y el segundo de las distintas versiones de Windows. Hay que destacar que al ser emuladores, no pueden correr todas las aplicaciones hechas para otros sistemas operativos, pero corren la mayoría. Ambos están en pleno desarrollo y acercándose a la meta de correr el 100% de las aplicaciones.


No hay emuladores para otros sistemas UNIX, pero usualmente los códigos fuente si son compatibles. Esto quiere decir que en vez del ejecutable, puede obtenerse el programa para construir este ejecutable y crear un ejecutable de Linux.


Respecto a los datos, Linux puede acceder a discos con formato de DOS, Windows, OS/2, Macintosh, y otros UNIX.


Los protocolos de red soportados son los standard usados en la Internet (TCP/IP, HTTP, FTP), y otros como IPX, y el nativo de Windows NT (SMB). Gracias a esto pueden crearse redes entre estaciones Linux y estaciones con otros sistemas operativos sin diferenciar las unas de las otras.

