
Redes e Internet
==
 
* Configuración de red en distribuciones actuales: Network Manager
 
NetworkManager es un programa que gestiona tus conexiones fácilmente, ya sea con una Wi-Fi, cable, 3G..., y nos permite pasar rápidamente de una red a otra una vez a la red está configurada y que enlace directamente por defecto la siguiente vez que iniciemos.


Hay veces que resulta molesto que NetworkManager se adueñe de los dispositivos y los configure, porque tú quieres hacer cualquier cosa con ellos de manera manual. Ya no solo es que NetworkManager los configure al inicio, sino que recarga esa configuración cada cierto tiempo.


Para la versión actual de NetworkManager hay que editar el archivo /etc/NetworkManager/NetworkManager.conf. Este archivo de configuración se divide en plugins o secciones, y en la sección main hay que indicar cuales de estos plugins queremos configurar.


Para ignorar una interfaz de red, necesitamos añadir un identificador suyo (por ejemplo la MAC) a la la lista de unmanaged-devices, en el plugin keyfile.


Esto parece bastante complicado, pero veamos a continuación un archivo de configuración muy básico:

 
<pre>   [main]
   plugins=ifupdown,keyfile
   [ifupdown]
   managed=false
   [keyfile]
   unmanaged-devices=mac:XX:XX:XX:XX:XX:XX;mac:YY:YY:YY:YY:YY:YY

</pre>
 
Como vemos, en la sección main se indica que entre otros plugins o secciones, está el de keyfile. Así que si examinando la sección keyfile, podemos ver que incluye la lista unmanaged-devices con diferentes MACs, separadas por punto y coma (;).


Para ver cual es la MAC del dispositivo, podemos:


- preguntárselo a NetworkManager en el applet, mediante información de la conexión.


- preguntárselo a NetworkManager con nm-tool.


- usar ifconfig.


Por último nos queda reiniciar NetworkManager para que cargue de nuevo la configuración:

 
<pre>   # service network-manager restart

</pre>
 
ó

 
<pre>   # /etc/init.d/network-manager restart

</pre>
 
<br> **Que ocurre si no aparece NetworkManager en nuestro sistema?**


Pues abrimos un términal y escribimos

 
<pre>    sudo gedit /etc/NetworkManager/nm-system-settings.conf

</pre>
 
y modificamos lo siguiente “managed=false” por “managed=true” y guardamos, y sin salir del terminal, matamos el siguiente proceso

 
<pre>    sudo killall nm-system-settings

</pre>
 
ahora reiniciamos y así tendremos disponible y funcionando Network Manager


<br>

 
* Detección de errores: ifconfig, netstat, resolv.conf, dhclient, iftop,
 
**IFCONFIG**


Ifconfig es un programa que gestiona los dispositivos de red conectados a tu equipo y los enlaza con interfaces de red.


Ejemplos de dispositivos de red posibles son tarjetas de red (interfaz ethX), modems (pppX), puerto paralelo (plipX), infrarrojos ...


Una vez que tengamos la tarjeta de red bien instalada, (es decir, cargados los modulos correspondientes o compilado en el kernel el soporte para la tarjeta) tendremos que crear un interfaz que será por el que se envíe la información a los equipos conectados a este dispositivo de red.


Para ello ejecutaremos el comando ifconfig.


Ifconfig es una utilidad de línea de comandos que permite obtener y configurar las interfaces de red de un equipo.


Si no se proporcionan argumentos, ifconfig muestra el estado de las interfaces de red que se encuentran activas.


Si se proporciona una interfaz como argumento, ifconfig muestra el estado de dicha interfaz.


Si se utiliza con la opción -a, muestra el estado de todas las interfaces, incluso aquellas que se encuentren desactivadas. Para configurar una interfaz se debe utilizar el formato:


ifconfig &lt;interfaz&gt; &lt;familia&gt; &lt;dir_ip&gt; netmask &lt;máscara&gt;

 
<pre>        broadcast &lt;dir_broadcast&gt; up

</pre>
 
En **interfaz** debe proporcionarse el nombre de la interfaz de red que se desea configurar. Generalmente el nombre de interfaz se forma a partir de un nombre de manejador seguido de un número de unidad. El nombre de manejador para redes Ethernet es eth y las unidades comienzan a enumerarse a partir de 0 hasta el número de interfaces existentes del mismo tipo menos uno (eth0, eth1, etc.).


En **familia** se debe proporcionar el nombre de una familia de direcciones soportada por el sistema. Este nombre se utilizará para decodificar y mostrar en un formato inteligible todas las direcciones de protocolo. Las familias de direcciones más comúnmente utilizadas son inet para TCP/IP, inet6 para IP versión 6 e ipx para Novell IPX.


**dir_ip** es la dirección IP con que se desea configurar la interfaz de red.


**máscara** establece la máscara de red que se desea utilizar para la interfaz.
Si no se proporciona este valor, se utilizarán las máscaras de red por defecto para direcciones clase A, B o C en función de la dirección IP con que se esté configurando esta interfaz.


**dir_broadcast** al proporcionar una dirección de broadcast con la opción broadcast, se indica a la interfaz de red que se desea que habilite el modo de broadcast dirigido y que contemple dicha dirección.
La dirección de broadcast dirigido a una red se determina a partir de la dirección IP de cualquiera de los equipos pertenecientes a dicha red y su máscara de red, ya que se forma a partir la dirección de red poniendo '1's en la parte de dirección correspondiente a equipos.


El comando ifconfig presenta muchas otras opciones, una de ellas, útil para su potencialidad, es la opción mtu valor, que permite establecer la unidad máxima de transferencia (MTU, del inglés Maximum Transfer Unit) que se desea utilice la interfaz que está configurándose.
Antes de reconfigurar una interfaz de red, es conveniente desactivarla utilizando la opción down.
Utilice para ello el formato ifconfig interfaz down


A continuación veremos algunos ejemplos del uso de ifconfig.


**ifconfig**
invocado sin argumentos mostrará el detalle de todas las interfaces activas. Si como argumento pasamos el nombre de una interfaz, veremos los detalles específicos de una interfaz.
**ifconfig o ifconfig eth0**


Ver un detalle de todas las interfaces (incluidas las deshabilitadas) 
**ifconfig -a**


Deshabilitar una interfaz 
**ifconfig eth0 down**


Habilitar una interfaz 
**ifconfig eth0 up**


Asignar un dirección IP a una interfaz 
**ifconfig eth0 192.168.0.2**


Cambiar la máscara de sub red:
**ifconfig eth0 netmask 255.255.255.0**


Cambiar la dirección de broadcast:
**ifconfig eth0 broadcast 192.168.0.255**


Asignar dirección IP, máscara y broadcast al mismo tiempo:
**ifconfig eth 0192.168.0.2 netmask 255.255.255.0 broadcast 192.168.0.255**


Cambiar el MTU (unidad máxima de transmisión) 
Para Ethernet, el tamaño máximo de un paquete a transmitir por transacción en TCP/IP por defecto es de 1500 bytes.
Para cambiar este valor:
**ifconfig eth0 mtu XX**


**Modo promiscuo**


Por defecto cuando una tarjeta de red recibe un paquete chequea si es para si mismo y si no lo es lo descarta.
En modo promiscuo, la tarjeta no descarta ese paquete y acepta todos los paquetes así no sean para la misma.


El modo promiscuo se utiliza especialmente para capturar y analizar el tráfico de una red.


Para habilitar el modo promiscuo en una interfaz de red:
**ifconfig eth0 promisc**


Para volverla a su modo normal
**ifconfig eth0 -promisc**


<br> **IP’S VIRTUALES**


Las ip’s virtuales son muy útiles en el mundo de las telecomunicaciones, y es algo que solo los usuario de algún S.O. tipo Unix podemos realizar, para definirlas es muy fácil solo hay que escribir


**ifconfig up eth0:0 10.0.0.2**
donde :0 es la direccion virtual donde sera montada nuestra nueva ip, podemos manejar las ip’s virtuales que queramos solo hay que cambiar el :0 por :1,:2 y sin repetir la ip.


**NETSTAT**


Netstat es una herramienta que permite identificar las conexiones TCP que están activas en la máquina en la que se ejecuta el comando. A su vez, esta herramienta crea una lista con todos los puertos TCP y UDP que están abiertos en el ordenador.


El comando **netstat** también permite a su vez obtener estadísticas de numerosos protocolos (Ethernet, IPv4, TCP, UDP, ICMP y IPv6).


**Configuración del comando Netstat**


Cuando se lo utiliza sin argumentos, el comando netstat muestra todas las conexiones abiertas por el ordenador. El comando netstat posee una serie de configuraciones opcionales, cuya sintaxis es la siguiente:


netstat [-a] [-e] [-n] [-o] [-s] [-p PROTO] [-r] [interval]

 
<pre>Cuando se utiliza con el argumento -a, el comando netstat muestra todas las conexiones y los puertos en escucha de la máquina. 
Cuando se lo utiliza con el argumento -e, el comando netstat muestra las estadísticas Ethernet. 
Cuando se lo utiliza con el argumento -n, el comando netstat muestra las direcciones y los números de puerto en forma numérica, sin resolución de nombres. 
Cuando se lo utiliza con el argumento -o, el comando netstat indica el número del proceso asignado a la conexión. 
Cuando se lo utiliza con el argumento -p seguido del nombre del protocolo (TCP, UPD o IP), el comando netstat muestra la información solicitada relacionada con el protocolo especificado. 
Cuando se lo utiliza con el argumento -r, el comando netstat muestra la tabla de enrutamiento. 
Cuando se lo utiliza con el argumento -s, el comando netstat muestra las estadísticas detalladas para cada protocolo. 

</pre>
 
Por último, un intervalo opcional permite determinar el período de actualización de la información, en segundos. El tiempo predeterminado es de 1 segundo.


<br> **RESOLV.CONF**
Es necesario configurar correctamente el archivo /etc/resolv.conf para poder resolver los nombres de los servidores en Internet.


domain google.es

 
<pre>nameserver 194.179.50.2
nameserver 194.179.1.100

</pre>
 
domain: dominio de Internet al que pertenece la máquina 
nameserver: direcció IP del servidor de nombres a usar. Facilitado por el ISP. Es posible usar más de un servidor de nombres, siendo habitual usar dos, uno como primario y otro como secundario.


El archivo resolv.conf es el fichero de configuración de resolución. Se utiliza para configurar el acceso del lado del cliente para el sistema de nombres de dominio (DNS). Este archivo define qué servidores de nombres para su uso.


La resolución es un conjunto de rutinas de la biblioteca C que proporcionan acceso al Sistema de Nombres de Dominio (DNS).
El archivo de configuración de resolución contiene información que es leída por las rutinas de resolución de la primera vez que se invocan por un proceso.
El archivo está diseñado para ser legible y contiene una lista de palabras clave con valores que proporcionan varios tipos de información de resolución


<br>
Pero, ¿cómo puedo editar el archivo /etc/resolv.conf?


Podemos usar el editor de textos como vi o gedit:

 
<pre>    # vi /etc/resolv.conf 

</pre>
 
Por defecto /etc/resolv.conf

 
<pre>    # cat /etc/resolv.conf 

</pre>
 
El archivo de configuración de Dhcpcd puede ser editado para prevenir la sobreescritura del demonio dhcpcd /etc/resolv.conf. Para hacer esto, agregar lo siguiente a la ultima sección del archivo /etc/dhcpcd.conf:

 
<pre>    nohook resolv.conf

</pre>
 
Uso de resolv.conf.head


Alternativamente, se puede crear un archivo llamado /etc/resolv.conf.head que contenga los servidores DNS. Dhcpcd pretenderá que este archivo es el inicio de resolv.conf. Un ejemplo de /etc/resolv.conf.head para alguien que usa OpenDNS será:


OpenDNS servers

 
<pre>nameserver 208.67.222.222
nameserver 208.67.220.220

</pre>
 
Si no estás satisfecho con los servidores de OpenDNS puedes usar los nameserver de google como alternativa


google nameservers

 
<pre>nameserver 8.8.8.8
nameserver 8.8.4.4

</pre>
 
Uso de la opción timeout para reducir el tiempo de búsqueda de nombre de host
Si se enfrenta a una búsqueda de nombre de host muy largo a menudo ayuda a definir un tiempo de espera menor después de que un nombre de servidor alternativa esta siendo usado. Para hacer esto, se debe crear un archivo llamado /etc/resolv.conf.tail y agregar la siguiente línea:

 
<pre>    options timeout:1

</pre>
 
Luego reiniciamos el demonio de red (network darmon) y listo para funcionar¡¡


<br> ** DHCLIENT**


Para que el cliente de **dhcp** pueda enviar el nombre de la maquina al servidor se debe configurar el siguiente archivo:


/etc/dhcp3/dhclient.conf


Hay que modificar la siguiente línea para que la maquina pueda enviar el nombre (hostname)

 
<pre>    send host-name "nombreMaquina"; # &lt;---- esta es la linea que hay que modificar
    #send dhcp-client-identifier 1:0:a0:24:ab:fb:9c;
    #send dhcp-lease-time 3600;
    #supersede domain-name "fugue.com home.vix.com";
    #prepend domain-name-servers 127.0.0.1;

</pre>
 
Si tenemos conflictos de ip en un servidor DHCP podemos liberarla para que nos asigne otra y así poder navegar, para ello:


Abre el terminal y ejecuta el siguiente comando

 
<pre>    sudo dhclient-r 

</pre>
 
Renovar la dirección IP DHCP


Abre el terminal y ejecute el siguiente comando

 
<pre>    sudo dhclient

</pre>
 
o

 
<pre>   sudo dhclient eth0 

</pre>
 
<br> **IFTOP** 
es una programa para escanear el tráfico de red, monitorea el tráfico existente y lo muestra gráficamente, entregando un análisis en tiempo real del uso del ancho de banda de una red.
Sirve para ver el tráfico de red que pasa por una interfaz de una manera mucho más visual que un simple netstat.
Instalación
Para instalar

 
<pre>    $ apt-get install iftop

</pre>
 
y requiere: libpcap y libcurses


Utilización
El comando iftop muestra la utilización del ancho de banda del primer dispositivo.


También puedes especificar la interfaz a monitorear con la opción -i:

 
<pre>    iftop -i eth1

</pre>
 
Puedes utilizar alguna de las siguientes opciones para filtrar u ordenar la información:


Para mostrar los puertos de las conexiones (remoto y local), presiona “p”


Para alternar la disposición de la lista (2 filas por host, 1 fila, entrada, salida), presiona “t”


Para habilitar/deshabilitar la resolución de nombres (DNS), presiona “n”


Opciones:

 
<pre>    -h                mostrar este mensaje 
    -n                no hacer busquedas del nomre de host name 
    -N                no convierta los numeros de puerto a los servicios 
    -p                modo promiscuo (tráfico muestran entre otros hosts en el mismo segmento de red) 
    -b                mostrar ancho de banda en bytes 
    -i                interface 
    -F net/mask       mostrar el resultado de los flujos de tráfico de entrada y salida de la red 
    -P                mostrar los puertos 
    -m limit          establece el límite superior de la escala de ancho de banda 
    -c config file    especifica un archivo de configuración de alternativas 

</pre>
 
<br>

 
* Redes Wifi: iwconfig, wpa-supplicant
 
Iwconfig es similar a ifconfig, pero está dedicado a las interfaces inalámbricas.
Se utiliza para establecer los parámetros de la interfaz de red que son específicas de la operación inalámbrica (por ejemplo: la frecuencia).


Iwconfig también puede ser utilizada para mostrar los parámetros y estadísticas de servicios inalámbricos (extraído de / proc / net / wireless) . Todos estos parámetros y las estadísticas son dependientes de dispositivo.
Cada conductor va a ofrecer sólo algunos de ellos en función de soporte de hardware, y la gama de valores pueden cambiar. No obstante, estas son las acciones que podemos modificar:


**essid nombre:**
Nos referimos al identificativo de red o ESSID, el punto de acceso nos informa constantemente de este identificativo para así poder asociarnos añadiendo en la configuración de nuestro cliente este identificativo.


**freq/channel num:** Con esta opción podemos fijar el canal o la frecuencia a la que queremos que trabaje el cliente o el punto de acceso que vayamos a configurar. Si no fijamos un canal o frecuencia en concreto escaneará automáticamente fijándose en el del punto de acceso al que estemos asociándonos.


**mode nombre:**
Impone el modo en el que opera el dispositivo, dependiendo si están o no implementados todos los modos podemos destacar. El modo **Ad-Hoc** (formando una red punto a punto sin necesidad de Access Point), **Managed** (el mas usado para conectarnos a un Access Point, incluyendo Roaming), **Master** (hacemos la función de Access Point), **Repeater** (Para repetir la señal de un nodo wireless), **Monitor** (Con este modo no estamos asociados pero captamos pasivamente los paquetes en la frecuencia que fijemos), y finalmente **Auto**


**ap dmac_ap:**
Fuerza a asociarnos a un punto de acceso en concreto, muy útil cuando tenemos dos puntos de acceso con el mismo identificativo y solo queremos asociarnos a uno determinado aunque no tengamos tan buena señal como con el otro. Podemos fijar por dirección MAC. iwconfig wlan0


**key clave:**
La clave podemos asignarla de forma hexadecimal XXXX-XXXX-XXXX-XXXX o XXXXXXXX o en ASCII teniendo. Teniendo para 64bits (48b) de encriptación 10 dígitos y para 128bits (104b) 26 dígitos. Para ASCII key serian 5 y 13 respectivamente. Si desactivamos el parámetro con off deshabilitamos la criptografía. 
freq/channel num: Con esta opción podemos fijar el canal o la frecuencia a la que queremos que trabaje el cliente o el punto de acceso que vayamos a configurar. Si no fijamos un canal o frecuencia en concreto escaneará automáticamente fijándose en el del punto de acceso al que estemos asociándonos.

 
* Modems USB [[[1]]]
 
Con la llegada de las nuevas versiones de linux y las últimas actualizaciones del entorno GNOME, conectarse a internet desde cualquier lugar utilizando un módem USB de banda ancha móvil es más fácil que nunca.


**De manera gráfica:**


Al conectar el módem al puerto USB, con la tarjeta SIM insertada, el sistema lo detectará automáticamente y se abrirá un asistente de configuración paso a paso. En las dos primeras pantallas, el usuario podrá elegir la compañía con la que está contratada la línea y el nombre que se le quiere dar a la conexión para que se pueda seleccionar y activar fácilmente desde el gestor de red.


[[Image:Modem_movil.jpg|Imagen:modem_movil.jpg]]


**Imagen de Proveedor de Servicios**


En la siguiente pantalla, directamente pedirá que se introduzca el código PIN de la tarjeta. Si todo es correcto, la nueva conexión ya estará disponible y se podrá navegar por internet sin ningún problema, dependiendo de la cobertura en ese lugar geográfico.


<br>
Qué pasa si tenemos problemas.


Lo primero es descartar posibles conflictos que nos surjan y para ello hemos de saber si nuestro modem está soportado.


**Los módems Huawei, que son los más extendidos deberían de funcionar sin problemas.**


Después de pinchar el módem en tu puerto USB y tras ejecutar lsusb, puedes ver si está soportado:

 
<pre>$ Bus 001 Device 008: ID 12d1:1003 Huawei Technologies Co., Ltd. E220 HSDPA Modem / E270 HSDPA/HSUPA Modem

</pre>
 
Además, la salida de dmesg deberá mostrar algo como ésto:

 
<pre>$ dmesg
..............
[ 4180.956314] usb 1-4.3: new high speed USB device using ehci_hcd and address 7
[ 4181.067257] usb 1-4.3: New USB device found, idVendor=12d1, idProduct=1003
[ 4181.067260] usb 1-4.3: New USB device strings: Mfr=2, Product=1, SerialNumber=0
[ 4181.067262] usb 1-4.3: Product: HUAWEI Mobile
[ 4181.067264] usb 1-4.3: Manufacturer: HUAWEI Technology
[ 4181.067376] usb 1-4.3: configuration #1 chosen from 1 choice
[ 4181.072393] usb-storage: probe of 1-4.3:1.0 failed with error -1
[ 4181.179711] usb 1-4.3: USB disconnect, address 7 

</pre>
 
<br>
Si no lo detecta, hemos de instalar **usb-modeswitch**, que permite cambiar la configuración seleccionada del módem para que pueda actuar como tal.


Como es un paquete Debian, tan sólo instalarlo:

 
<pre>$ apt-get install usb-modeswitch

</pre>
 
Además de usb-modeswitch, también necesitaremos **ivman** para poder detectar cuando se conecta el módem a nuestro equipo y autoconfigurarlo llamando a **usb-modeswitch**...

 
<pre>$ apt-get install ivman

</pre>
 
**Configurándolo todo**


Una vez que ya lo tenemos todo instalado, solo falta escribir un poco de configuración para que el módem eche a andar. Una de las primeras cosas que debemos hacer, es configurar ivman para que arranque automáticamente al iniciar sesión.


Ésto se puede hacer de manera fácil desde **Sistema--&gt;Preferencias--&gt;Aplicaciones al inicio**


Después de ésto, abrimos el archivo $HOME/.ivman/IvmConfigActions.xml. 
Este archivo dice a ivman qué tiene que hacer según qué eventos detecte en la capa HAL. En nuestro caso, con añadir lo siguiente, debería ser mas que suficiente:

 
<pre>    &lt;ivm:Match name="hal.storage.physical_device" value="/org/freedesktop/Hal/devices/usb_device_12d1_1003_noserial_if0"&gt;
            &lt;ivm:Option name="exec" value="xterm -e $HOME/.e160.sh" /&gt;
    &lt;/ivm:Match&gt;
&lt;/ivm:ActionsConfig&gt;

</pre>
 
Con ésto, lo que se le dice a ivman es que cuando detecte el módem insertado (se puede ver en la tercera línea como en el valor para la clave name se compone el nombre con el vendorID = 0x12d1 y el productID = 0x1003, que se obtuvieron al ejecutar lsusb) ejecute el script $HOME/.e160.sh. En éste script están los comando para activar usb-modeswitch y hacer que configure correctamente el módem.


Dicho script tiene el siguiente contenido:

 
<pre>#!/bin/bash
if [ -z "`/bin/ls /dev/ttyUSB0`" ]; then
if [ "`/usr/sbin/lsusb | grep 12d1 | cut -d : -f3 | cut -b -4`" = "1003" ]; then
#                /usr/bin/usb_modeswitch -v 12d1 -p 1003 -d 1
                /usr/bin/usb_modeswitch -v 12d1 -p 1003 -H 1
     fi
fi

</pre>
 
No olvides darle permisos de ejecución después de editarlo.


En principio con ésto, el módem quedaría perfectamente configurado.
Sería aconsejable reiniciar gdm, pues ivman crea su propio usuario y puede que no funcione correctamente hasta que no salgas y vuelvas a entrar al sistema.
Si todo ha ido bien, cuando insertes el módem, dmesg te debería devolver algo como ésto:

 
<pre>$ dmesg

</pre>
 
<pre>..............
[16197.508056] usb 2-6: new high speed USB device using ehci_hcd and address 12
[16197.655583] usb 2-6: New USB device found, idVendor=12d1, idProduct=1003
[16197.655590] usb 2-6: New USB device strings: Mfr=2, Product=1, SerialNumber=0
[16197.655596] usb 2-6: Product: HUAWEI Mobile
[16197.655600] usb 2-6: Manufacturer: HUAWEI Technology
[16197.655756] usb 2-6: configuration #1 chosen from 1 choice
[16197.742661] Initializing USB Mass Storage driver...
[16197.743679] usb-storage: probe of 2-6:1.0 failed with error -1
[16197.743727] usbcore: registered new interface driver usb-storage
[16197.743732] USB Mass Storage support registered.
[16197.744153] usb 2-6: USB disconnect, address 12
[16205.112108] usb 2-6: new high speed USB device using ehci_hcd and address 13
[16205.255571] usb 2-6: New USB device found, idVendor=12d1, idProduct=1003
[16205.255578] usb 2-6: New USB device strings: Mfr=2, Product=1, SerialNumber=0
[16205.255584] usb 2-6: Product: HUAWEI Mobile
[16205.255588] usb 2-6: Manufacturer: HUAWEI Technology
[16205.255737] usb 2-6: configuration #1 chosen from 1 choice
[16205.262311] usb-storage: probe of 2-6:1.2 failed with error -1
[16205.263306] usb-storage: probe of 2-6:1.3 failed with error -1
[16205.343381] usbcore: registered new interface driver usbserial
[16205.343408] USB Serial support registered for generic
[16205.343497] usbcore: registered new interface driver usbserial_generic
[16205.343501] usbserial: USB Serial Driver core
[16205.354928] USB Serial support registered for GSM modem (1-port)
[16205.355014] option 2-6:1.0: GSM modem (1-port) converter detected
[16205.355174] usb 2-6: GSM modem (1-port) converter now attached to ttyUSB0
[16205.355192] option 2-6:1.1: GSM modem (1-port) converter detected
[16205.355278] usb 2-6: GSM modem (1-port) converter now attached to ttyUSB1
[16205.355311] usbcore: registered new interface driver option
[16205.355315] option: v0.7.2:USB Driver for GSM modems

</pre>
 
Aquí se puede ver que el módem se detecta, se activa el soporte para almacenamiento masivo y después se cambia al modo módem y listo para acceder a la red.

 
* VPN
 
La manera más sencilla de conectarnos a nuestra VPN es hacerlo con nuestro gestor de red que tenemos injstalado por defecto **Networkmanager**.
Para ello iremos al applet que aparece en nuestro panel, para gestionar de forma sencilla la configuración de la conexión. Nos situamos con el cursor sobre el applet de NetworkManager y pulsamos el botón derecho del ratón y nos aparecerá el menú contextual.


<br>
Es importante, comprobar que esta activa nuestra interfaz de red. Ahora vamos a repetir el paso anterior pero pulsando el botón izquierdo del ratón.


En el caso de que no aparezca el submenu “Conexiones VPN...” lo activaremos de la siguiente forma:


Desde el gestor de paquetes Synaptic o el correspondiente a la distribución que usamos habitualmente, buscamos los paquetes:


pptp-linux y network-manager-pptp


y procedemos a instalarlos como ya hemos visto en secciones anteriores.


Seleccionamos el submenu **Conexiones VPN...** clikamos sobre **Configurar VPN...**, y veremos la ventana Conexiones de Red donde esta marcada la pestaña VPN.


El siguiente paso es añadir una conexión VPN, clikamos sobre el botón añadir. Seguidamente veremos un cuadro de dialogo como el siguente:


[[Image:Vpn1.png|Imagen:vpn1.png]]


Dejaremos seleccionada la opción por defecto **Protocolo de túnel punto a punto (PPTP)** y pulsamos con el ratón sobre el botón “Crear...”


<br> [[Image:Vpn2.png|Imagen:vpn2.png]]


En la nueva ventana, en la pestaña VPN escribiremos nuestra configuración:


Pasarela: vpn.juntaandalucia.es
Usuario: mi_nombre@correojuntaandalucia.es


El resto de campos no se modifican. La configuración quedaría así.


[[Image:Vpn3.png|Imagen:vpn3.png]]


Para seguir configurando nuestra conexión hacemos click sobre el botón “Avanzado...” que podemos ver en la imagen anterior.


Al hacer click sobre el botón “OK” del formulario, se generara una contraseña
especifica para conectarnos a la red via VPN. Esta contraseña es temporal, si al día
siguiente necesitamos conectarnos de nuevo a la VPN necesitaremos una nueva
contraseña.


<br>


Aparecerá una nueva ventana con la Clave Temporal de Acceso:
Es posible que la configuración de nuestro navegador no permita que aparezcan ventanas emergentes. Lo mas probable es que nos avise de que esta bloqueando dicha ventana. En este momento le indicaremos que muestre la ventana bloqueada.


Volvemos a trabajar sobre el applet de NetworkManager, en el submenu “Conexiones VPN...” ya aparece nuestra nueva conexión, clicamos sobre su nombre, en la imagen siguiente Conexión VPN JUNTAANDALUCIA


Antes de conectarnos esperaremos dos o tres minutos para que la contraseña se active correctamente.


En la siguiente ventana escribiremos la clave de acceso temporal, que nos fue proporcionado mediante nuestro navegador, y hacemos click sobre el botón aceptar.


Nuevamente a través del applet podemos ver que la conexión se ha establecido: Además se ha activado la opción “Desconectar VPN...”.
Otra forma de comprobar que nuestra conexión esta activa es mediante el comando ifconfig, lo ejecutamos en el interprete de ordenes y nos aparece una nueva interfaz de red ppp0.
