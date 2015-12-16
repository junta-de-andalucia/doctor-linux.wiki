DNIe y certificados
==
 
El DNI electónico o DNIe se puede hacer funcionar en GNU/Linux, tanto para identificarse en webs como para firmar documentos, todo con plena validez legal.

 
<pre>$ wget <a href="http://www.dnielectronico.es/descargas/PKCS11_para_Sistemas_Unix/1.4.6.Debian_Lenny_32/Debian_Lenny_opensc-dnie_1.4.6-2_i386.deb.tar" value="http://www.dnielectronico.es/descargas/PKCS11_para_Sistemas_Unix/1.4.6.Debian_Lenny_32/Debian_Lenny_opensc-dnie_1.4.6-2_i386.deb.tar" >http://www.dnielectronico.es/descargas/PKCS11_para_Sistemas_Unix/1.4.6.Debian_Lenny_32/Debian_Lenny_opensc-dnie_1.4.6-2_i386.deb.tar</a>
</pre>
 
Instalamos los paquetes:

 
<pre> $ tar xv Debian_Lenny_opensc-dnie_1.4.6-2_i386.deb.tar
 libopensc2_0.11.7-7_i386.deb
 opensc-dnie_1.4.6-2_i386.deb
 opensc_0.11.7-7_i386.deb
 # dpkg -i libltdl3_1.5.26-4+lenny1_i386.deb
 # dpkg -i libopenct1_0.6.14-3_i386.deb
 # dpkg -i libopensc2_0.11.7-7_i386.deb
 # dpkg -i opensc_0.11.7-7_i386.deb
 # aptitude install pinentry-gtk2
 # dpkg -i opensc-dnie_1.4.6-2_i386.deb
 # Bloqueamos los paquetes para que no se actualicen, puesto que los de la distribución son
 #+ más modernos y el DNIe no funciona con ellos
 # aptitude hold libltdl3 libopenct1 libopensc2 opensc opensc-dnie

</pre>
 
USO

 
* Piezas necesarias para firmar: tarjeta (y su driver), lector (y su driver), librerías OpenSC, Navegador.
 
**Lector**que necesito para usar mi DNIe


En principio cualquiera que cumpla con estos tres requisitos:


- Que cumpla el estándar ISO 7816 (1, 2 y 3)


- Que soporte tarjetas asíncronas basadas en protocolos T=0 (y T=1)


- Que soporte velocidades de comunicación mínimas de 9.600 bps.


Además ha de soportar unos estándares determinados:


- API PC/SC (Personal Computer/Smart Card)
- CSP (Cryptographic Service Provider, Microsoft)
- API PKCS#11


Una vez cumplidos estos requisitos desde casa y nuestro PC particular ya podemos realizar transacciones electrónicas, si bien hemos de tener un lector de **tarjetas inteligentes**(con chip), con sus correspondiente drivers, y que aunque generalmente el más usado es aquel que usa la conexión USB, también los hay por conexión PCMACIA y los que van iJPGcorporados en el propio teclado.


Además necesitamos una librería especial para hacer uso del DNIe: CSP (para S.O. Microsoft) ó PKCS#11 en nuestro caso y claro, como es obvio, una conexión a Internet para realizar las transacciones telemáticas.


<br>
Se coloca el DNI en un lector similar al que muestra la imagen, se introduce el PIN y se realiza la transacción.


Los navegadores que pueden ser utilizados para hacer transacciones con el DNIe son los que vienen por defecto en la distribución de la GECOS, es decir Mozilla Firefox


**La librería criptográfica.**


Para poder interaccionar adecuadamente con las tarjetas criptográficas en general y con el DNIe en particular, nuestro equipo ha de tener instalados unas "piezas" de software denominadas módulos criptográficos.


En los entornos UNIX / Linux o MAC podemos utilizar el DNI electrónico a través de un módulo criptográfico denominado PKCS#11.


El PKS#11 específico para el DNI electrónico podrán obtenerse en la dirección [www.dnielectronico.es/descargas/](www.dnielectronico.es/descargas/)


Adicionalmente, para operar con un lector de tarjetas inteligentes, será necesario instalar un driver que, normalmente, se distribuye con el propio lector.


<br>

 
* Diagnóstico con OpenSC y PCKS
 
Podemos comprobar si el sistema reconoce correctamente el lector con el comando “pcsc_scan” y probando a introducir y sacar el DNIe:

 
<pre> # aptitude install pcscd pcsc-tools
 $ pcsc_scan
 PC/SC device scanner
 [...]
 Reader 0: ACS ACR 38U-CCID 00 00
 Card state: Card inserted,
 [...]
 Possibly identified card (using /usr/share/pcsc/smartcard_list.txt):
 XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX
 DNI electronico (Spanish electronic ID card)
 <a href="http://www.dnielectronico.es">http://www.dnielectronico.es</a>
 Reader 0: ACS ACR 38U-CCID 00 00
 Card state: Card removed,

</pre>
 
Otras pruebas que podemos hacer son (estas con una tarjeta CardOs M4):

 
<pre> $ opensc-tool -l
 Readers known about:
 Nr.    Driver     Name
 0      pcsc       C3PO LTC31 (00426664) 00 00
 $ opensc-tool -a
 Using reader with a card: C3PO LTC31 (00426664) 00 00
 3b:f2:98:00:ff:c1:10:31:fe:55:c8:04:12
 $ opensc-tool -n
 Using reader with a card: C3PO LTC31 (00426664) 00 00
 CardOS M4

</pre>
 
<br> 
Para que funcione correctamente y detecte el módulo sin problemas es necesario que reiniciemos el navegador.


<br>

 
* Manejo de certificados: importación, conversión de formatos, exportación
 
**¿Cómo puedo importar mi certificado?**


Lo primero es acudir al almacén de certificados de Firefox:


Herramientas/Opciones/Avanzado,pestaña Cifrado/Ver Certificados,pestaña de "Sus Certificados".


<br>
- Pulsamos en el botón "Importar"


- Buscamos la ubicación donde tenemos alojada la copia de nuestro certificado que queramos importar (cd, memoria usb, carpeta del pc., etc )


- Si es la primera vez que usa este navegador con certificados, inserte una contraseña y la confirme, este contraseña será requerida cada vez que quiera usar su certificado en las webs que lo requieran.


- Insertamos la contraseña con la que protegimos nuestra copia de seguridad


- Ahora hemos de recibir un mensaje de confirmación del tipo: "Se han restaurado satisfactoriamente su certificado de seguridad y clave privada."


**¿Cómo puedo exportar mi certificado?**


Acudir al almacén de certificados del navegador Mozilla Firefox: 
Herramientas &gt; Opciones &gt; Avanzado y en la pestaña de Cifrado/Ver Certificados,pestaña de "Sus Certificados".


- Seleccionamos nuestro certificado y pulsamos en "Hacer copia"


- Le indicamos dónde queremos realizar nuestra copia de seguridad (cd, memoria usb, unidad de red, etc..)


- Insertamos una contraseña y la confirmamos para proteger la copia de seguridad que vamos a realizar.


- Si todo el proceso es correcto, recibiremos un mensaje del tipo :


"La copia de seguridad de su certificado de seguridad y clave privada se ha realizado con éxito."


<br> **Por último si lo que queremos es exportar sin clave privada nuestro certificado**


Hemos de acceder a la ruta del contenedor de certificados:
HERRAMIENTAS &gt; OPCIONES &gt; AVANZADO &gt; CIFRADO &gt; VER CERTIFICADOS


En la pestaña de SUS CERTIFICADOS seleccionamos el certificado que queremos copiar haciendo doble click.


A continuación se le abrirá una pantalla que muestra dos pestañas: General y Detalles.
Hemos de elegir la pestaña de Detalles y pulsamos el botón Exportar.


Se nos va a abrir una ventana emergente donde nos indica donde queremos guardar la copia que vamos a realizar (por defecto el nombre de la copia lo pone el propio asistente; y son los datos del certificado) y pulsamos guardar.


Antes de guardar, en tipo de archivo seleccionamos la opción más adecuada según el tipo de copia a realizar.

 
* Cambio de PIN en DNIe
 
Cuando tengamos que cambiar el PIN de nuestro DNI-e, pueden presentarse dos situaciones:


a) Que no conozcamos el PIN actual o que el DNI-e esté bloqueado:


En este caso, el titular debe acudir a un Punto de Actualización del DNIe, ubicado en una Oficina de Expedición.


b) Que sepamos nuestro PIN actual.


En este caso, el titular del DNI electrónico tiene dos alternativas:


- Acudir a un Punto de Actualización del DNI electrónico, ubicado en una Oficina de Expedición y cambiar su PIN, indicando su PIN actual.
- Desde cualquier ordenador que disponga de un lector de tarjetas criptográficas y conexión a Internet, mediante un procedimiento telemático.


"Nota: Para hacer uso del software de cambio de PIN virtual, deberá tener instalado en el equipo la versión JAVA 1.5 o superior"


Al cambiar de PIN no olvide:


Que el nuevo PIN ha de tener una longitud entre 8 y 16 caracteres alfanuméricos. Fácil de recordar para ud. Evite contraseñas el tipo nombre y apellidos del usuario, familiares cercanos. Al ser el PIN la contraseña que protege sus claves privadas y permite activarlas en las aplicaciones que generan firma electrónica y, por tanto, es confidencial, personal e intransferible.

 
* DNIe portable
 
Una opción reciente es llevar un pendrive usb con una versión "portable" que te permitirá ejecutarlo en cualquier ordenador y que además podrás:


- Comprobar el estado de una instalación anterior del DNIe en su ordenador.


- Instalar todos los elementos necesarios para poder utilizar el DNIe.


- Desinstalar el DNIe.


Para ello puedes descargarte este asistente en la siguiente url: [Descarga Asistente Dnie](https://zonatic.usatudni.es/aplicaciones/asistente-dnie/descarga)


<br> **Adenda:**
Para validarse en algunos sistemas como Infocor con nuestro certificado digital.


Una opción es borrar y volver a instalar las librerias opensc* que suele funcionar en la mayoría de las webs, pero si aún así, siguiese sin funcionar, lo que debemos de hacer es simplemente eliminar de nuestro navegador Firefox el certificado y volverlo a importar.


Se puede hacer sencillamente [exportar - borrar - importar].

  
