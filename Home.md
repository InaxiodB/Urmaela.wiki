**Esto es Urmaela wiki!**

Ruta Proyecto

**1 ] M5STACK  **
**2 ] NB IOT**
**3 ] Hive MQ
**4 ] Node Red 
**5] THINGSBOARD**

Componentes Hardware & Software :

**HARDWARE**
Kit M5 Stack básico
Raspberry pi 5 
Sensor de Temperatura 
Sensor de Ph 
**SOFTWARE**
Node-red
HiveMq
Things Board

# **[1] M5STACK]**

![](https://drive.google.com/file/d/1yDB7nKcAev1erzRNM3UoObeAX5nJPDKN/view?usp=drive_link)

**1.1)¿Qué es?**
M5StickC es un mini controlador, dotado del procesador ESP32. Es una plataforma apta para el desarrollo de aplicaciones IoT, fácil de usar y de código abierto.

*******************************************************************************

**1.2) Características**

Alimentación:5V-5.5V @500mA
Interface:SPIx1, I2C(GROVE)x1, Uartx2, IISx1, TFx1
TFT:320x240 Colorful TFT LCD, ILI9341
Peso:120g
Tamaño:54*54*17mm with bottom, 54*54*13mm only core
Batería:150mAh @ 3.7V
Altavoz:1W-0928
IMU: Mpu9250 de 9 ejes.

Imagen en Anexo 



[M5] En primer lugar pusimos el M5 Stack en marcha con un código de arduino (PC ANDER) e hicimos la prueba de sensores con lecturas simples.

*Una vez acabado el tutorial copiaremos [este documento de desarrollo](https://docs.google.com/document/d/1lLqQBVseK-u9Hf9trB93wI-ntNnm_BzgZO75gRIrCJE/edit) creado por ander.

*******************************************************************************

**1 Inicio TUTORIAL **

1.0 Información básica de los pasos realizados para realizar el código del proyecto.

**1.1 M5STACK HARDWARE.**

En este documento explicaremos todo lo que tiene que ver con el M5STACK con nuestro proyecto ( módulos, programación, pruebas… ).
El M5STACK está compuesto por módulos que se acoplan a su estructura principal, esto es algo importante ya que tenemos que tener en cuenta que para realizar algunas acciones extra nuestra M5STACK deberá tener algún módulo especial.
Nosotros, por ejemplo, para utilizar unas librerías específicas para la comunicación de una tarjeta SIM con nuestra M5STACK tuvimos que utilizar un módulo NB-IoT.

*******************************************************************************

**1.2 SOFTWARE M5STACK Y SENSORES.**

Nuestra forma de hacer el código entero del proyecto fue realizando un código funcional para cada sensor, un código para mandar a dormir el M5STACK, un código para la conexión wifi y un código para el PubSubClient.
El primer código que hicimos fue el de wifi, este código consiste en realizar una conexión entre nuestro dispositivo y la red wifi, una vez realizada la conexión wifi el código hace que el M5STACK dotado con wifi se conecte a la web de HiveMQ iniciando sesión con un usuario. 

Una vez nos llegaron los sensores, comenzamos realizando el código del sensor de humedad, este sensor consiste en dos patas metálicas que se colocan bajo tierra para calcular la humedad del terreno. No utiliza ninguna librería y no resulta difícil encontrar en internet información de este tipo de sensor.

El próximo sensor que pusimos en marcha fue el de temperatura y humedad del aire, este sensor si que utiliza una librería llamada <DHT.h> y es un poco más complicado de encontrar información en caso de utilizar un M5STACK. Tiene una programación sencilla utilizando la librería.

Teniendo los 2 sensores funcionales decidimos comenzar a programar el código para mandar a dormir (sleep) el M5STACK, fue sencillo ya que en el propio Arduino tras instalar librerías de M5STACK tendrás un código de ejemplo que precisamente realiza la función de mandar a dormir el dispositivo y volver a encender tras pulsar un botón, nosotros tuvimos que cambiar el código para que el propio M5STACK vuelva a encender sin tocar botones pasado un tiempo x. 


Estando en este punto en lo que realizamos el código del sensor de ph decidimos unir todos los códigos que ya teníamos en uno solo y comprobar si funcionaba todo junto. 
Todo funcionó correctamente, con el código que realizamos el M5STACK encendía solo, calibraba sus sensores, se conectaba a internet y posteriormente tras realizar una lectura de sensores mandaba la información a HiveMQ y se va a dormir, pasados 30 segundos vuelve a encenderse y a realizar el mismo proceso.

El código del sensor de pH que utilizamos fue el código de ejemplo que nos daba el fabricante para Arduino, lo único que hicimos fue adaptarlo a nuestro M5STACK.

*******************************************************************************

**2.1 CÓDIGO CONECTARSE A INTERNET Y A HIVEMQ.**

Este código nos permite poner nuestros datos para conectarnos a internet y a hiveMQ, el código también realiza el mandar mensajes y el recibir mensajes que se pueden ver en el monitor serie (como mensajes el código mandara números aleatorios de prueba ).

Las librerías que utilizaremos:

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/3dbdcb34-9d6f-44dd-a6d0-0c14d9a73382)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/0ff62ba8-d30d-46b0-bb94-02c9cce36b0b)


La parte para conectarnos a HiveMQ y wifi:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/5a054b59-ed76-4ebf-a3ab-455864355396)


**Necesidad de un certificado:** Por alguna extraña razón en una de las webs donde encontramos información de códigos parecidos tenían puesto en el codigo un certificado para poder usar unos comandos, por alguna razón lo necesitamos añadir en el código para que todo funcione correctamente:

La siguiente parte son básicamente funciones que hemos añadido para que realice las tareas que queremos:

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/24ee2744-f3ce-4437-ac8f-cc9565cd1434)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/7fbdb15a-1ddd-485c-a1b4-6fdb7f92333d)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/40468822-741c-45c3-a125-984078749388)





Aquí termina el código para la conexión wifi y de HiveMQ, aquí queremos agregar una página web que ha sido vital para lograr realizar el código:
( Más abajo en la bibliografía encontramos también este enlace ). 

[ https://www.luisllamas.es/enviar-y-recibir-mensajes-por-mqtt-con-arduino-y-la-libreria-pubsubclient/]( https://www.luisllamas.es/enviar-y-recibir-mensajes-por-mqtt-con-arduino-y-la-libreria-pubsubclient/)


*******************************************************************************

**2.2 CÓDIGO SENSOR DE HUMEDAD.**

El código que vamos a ver a continuación es el que hace funcionar el sensor de humedad, este sensor estará conectado en el pin 36 de nuestro M5STACK y no precisará de ninguna librería para él, solo usaremos la librería del M5STACK.

**Para empezar el código añadimos la librería del M5STACK y añadimos el pin del sensor:**
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/6b698d50-39ac-4b2d-8d8c-d8c0cdbb1930)

**Seguiremos añadiendo el Void Setup:**

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/74291099-3af6-43cf-a472-a4ba05900c01)

Y terminaremos con el Void Loop, aquí, en este apartado tenemos una línea en especial que quizás tengas que cambiar dependiendo del sensor que estés utilizando, es linea funciona añadiendo en orden el valor analogico minimo del sensor, el valor analogico maximo del sensor, el número mínimo que mostrar, el número máximo que puede mostrar:

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/41022162-6b98-4990-836c-eaab39f33ca1)

Para obtener información para realizar el código utilizamos Chat GPT, una herramienta muy buena a la hora de crear códigos pero recomendamos que reviséis el código que proporciona ya que no siempre funciona.

*******************************************************************************

**2.3 SENSOR DE TEMPERATURA Y HUMEDAD DEL AIRE.**

Con este sensor hemos tenido un pequeño problema, la cosa es que este sensor llamado DHT11 al menos en nuestro caso las primeras 20-40 lecturas no las hace de forma correcta ya que necesita unas lecturas para calibrarse, por esa razón, en el código final hemos añadido un bucle para que este sensor recoja datos x veces en un lapso muy corto de tiempo para comenzar el codigo calibrando. 

Otra cosa a tener en cuenta el DHT11 es que necesita llevar su propia librería, esto será para poder usar después una serie de comandos especiales predefinidos para realizar la lectura del sensor. 

Podemos descargar la libreria aqui:

[ https://www.arduino.cc/reference/en/libraries/dht-sensor-library/]( https://www.arduino.cc/reference/en/libraries/dht-sensor-library/)


Comenzaremos el código añadiendo precisamente las librerías del DHT11 y del M5STACK:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/be656bde-5e7b-4062-82f8-437907ae4982)

Continuaremos el código añadiendo una línea en la que asignaremos el pin de nuestro sensor y el tipo de sensor del que se trata ( DHT11 ):
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/4003b812-b309-45f9-99bd-2149ea1d0f4a)

Una vez tengamos lo anterior preparado comenzaremos con el void setup:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/57f9851b-4a31-4dc7-aa00-288cef1d0419)

Terminaremos añadiendo el void loop al codigo utilizando el dht.read para leer los datos de humedad y temperatura con nuestro sensor:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/922a0cbb-d36f-404f-b5c8-c70b7b1990b7)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/48c778d7-fb21-442c-a04d-45cdf36cf306)


*******************************************************************************

**2.4 CÓDIGO ENCENDER Y APAGAR M5STACK**

El código de sleep del M5STACK que vamos a poner aquí será el código de ejemplo que nos trae el M5STACK en arduino es una versión muy simple y fácil de configurar a nuestro gusto.
Este código nosotros lo hemos cambiado para que despierte sin tener que pulsar el botón, esto es para que cuando quede instalado intente ahorrar la máxima batería posible entrando en periodos de dormir de incluso 1 hora. ( el código que vemos abajo es el que esta sin editar por nosotros ).
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/82763cc2-2a30-43c5-9ead-3a56d6f8184d)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/7c5a5f01-6c9d-49af-ba31-3b2885e26aaf)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/e3cb4282-519d-4574-9015-4ff227fff5a2)


*******************************************************************************
**2.5 PRIMER CÓDIGO GRANDE FUNCIONAL**

Este código fue el primer código que hicimos usando más de un sensor, usando la función de sleep con el M5STACK y usando la función de mandar la información a nuestro servidor de HiveMQ.

Es importante tener en cuenta que este código necesita que instalemos primero las librerías que necesita, en este caso dejaremos los links de descarga más abajo.
  
Vamos a empezar este código instalando las librerías previamente mencionadas:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/6d636bc7-1689-48d2-8ac2-fb85b39144ec)


Lo próximo en el código será añadir la red wifi y algunas funciones que utilizaremos después:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/414017bc-c620-4897-8918-099de17a1008)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/e3a3022e-9abe-4eb0-a7bb-a77d4df40190)

Siguiendo con el código ahora toca la parte de declarar la pertinente información para el servidor HiveMQ y la certificación para la utilización:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/1880c60a-bb22-4a82-a312-a1f88efe2c59)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/389d764c-8ac5-481b-80af-2ec3b75b6ccf)

Después de esto tenemos que añadir el bucle de lectura de los sensores para realizar una calibración de los sensores, este bucle es para el sensor de temperatura y humedad del aire ya que el sensor DHT11 en nuestro caso al menos tarda unas cuantas lecturas en calibrar la temperatura:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/c33da38d-a065-4cb6-b374-c3958b6f6c7b)



Ahora vamos a empezar a añadir diferentes funciones para realizar acciones como la de conectarse a nuestro wifi o realizar un callback:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/b8c7f4b8-a3bd-4fec-a8b7-0aba483710bf)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/c2c98e88-d9eb-409a-9728-d9ce687fbcf5)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/07849b00-a1ef-411f-984c-3823eb1a9fe8)

Llegados a este punto ya vamos a comenzar configurando nuestro void setup:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/c65592de-830a-4f7a-9b1d-964480434540)

Ahora vamos a finalizar el codigo con el void loop:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/f67e2621-5acc-4d55-b6b3-b56705f408ac)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/b9ff0b32-7c3f-4ea6-8015-bc390a403510)

Con todos estos códigos ya juntos y funcionando lo único que nos faltaria es terminar de configurar los 2 sensores que tenemos y realizar el código final con todos los sensores funcionando.

**2.6 CODIGO TEMPERATURA DEL AGUA.**

Este código lleva 2 librerías nuevas que vamos a tener que descargar desde el propio arduino IDE, es un código muy sencillo que con sus propias librerías realiza una lectura en valor analógico de nuestro sensor.

Comenzamos el código incluyendo las librerías:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/78841a96-59e6-4411-aeb2-e33004d3b6ec)

Vamos a seguir el código añadiendo el pin en el que tenemos conectado el sensor y a utilizar la programación de la librería:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/1d8f4ece-3429-477c-b11c-91b6634af759)

Seguiremos con el void setup:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/b0288c4a-e7ee-4198-8f70-ee5bf65f9f9d)
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/722379b1-0b3c-4f92-aad3-1e0924b93271)

Terminamos el código añadiendo el void loop:
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/991c59e5-b999-4f68-a2b9-a8bd0c13e622)

Con esto el código ya estaría funcional, podemos ver los valores que refleja en el monitor serie, nosotros hemos utilizado para este sensor el pin 21 pero se puede cambiar por otro pin.

2.7 CÓDIGO SENSOR PH.

El sensor de pH es el último sensor que tenemos que configurar en nuestro proyecto, para usarse no requiere de ningún tipo de librería, no separaremos en partes el programa ya que no es muy largo y al no tener librerías es como un código convencional.

*******************************************************************************

**3.0 Librerías que vamos a necesitar.**

Las librerías son un elemento que nos permite utilizar comandos adicionales a los “tradicionales” para poder configurar diferentes aparatos como pueden ser unos sensores ( como por ejemplo con el DHT11 ) o para poder usar funciones de escritura nuevas con comandos específicos nuevos ( como por ejemplo con el PubSubClient ):

*******************************************************************************

**3.1 CÓMO INSTALAR LIBRERIAS.**

Es importante a la hora de programar saber como instalar las librerías ya que las usaremos constantemente.
Las dos formas más comunes de instalar librerias serían las siguientes:
Podemos instalar las librerías desde una página web ( normalmente usaremos reddit ) o también podemos descargar las librerías directamente en el arduino IDE.
Para poder instalarlas desde internet es muy sencillo, buscaremos la librería que queremos instalar y la descargamos en formato .ZIP, posteriormente tendremos que acceder a nuestro arduino IDE, ir al apartado de sketch, darle a incluir biblioteca y posteriormente a añadir biblioteca .ZIP.

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/98d04742-1a46-4185-b8a2-5028d60948fe)


La otra forma para poder instalar las librerías sería directamente desde arduino IDE, el problema con esto es que muchas de las librerías que utilizaremos no se encuentran para descargar de forma nativa, por lo tanto, la única forma de poder instalar las librerías será directamente desde internet.
Para descargar la librería desde arduino IDE lo único que tenemos que hacer es presionar en el icono de las librerías y buscar la que estamos buscando.

 
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/27cf4ed1-d317-4642-8d38-aa6b02b2481c)

*******************************************************************************

**3.2 LINKS DESCARGA LIBRERIAS UTILIZADAS ( 2.5 )**

Aquí vamos a proporcionar todas las librerías utilizadas en el código 2.5 de este documento, con todas estas librerías posteriormente podremos utilizar individualmente todos los códigos desde el 2.1 a 2.5 ya que utilizan las mismas librerías:

**Librería WiFi.h:**
[https://www.arduinolibraries.info/libraries/wi-fi](https://www.arduinolibraries.info/libraries/wi-fi)

**Librería PubSubClient.h:**
[https://www.arduinolibraries.info/libraries/pub-sub-client](https://www.arduinolibraries.info/libraries/pub-sub-client)

**Libreria WiFiClientSecure.h:**
[https://github.com/hugethor/WiFiClientSecure](https://github.com/hugethor/WiFiClientSecure)

**Libreria cstring:**
Esta librería la descargamos desde el propio arduino IDE.

**Librería M5Stack.h:**
[https://github.com/m5stack/M5Stack](https://github.com/m5stack/M5Stack)

**Librería DHT.h:**
[https://www.arduino.cc/reference/en/libraries/dht-sensor-library/](https://www.arduino.cc/reference/en/libraries/dht-sensor-library/)

*******************************************************************************

# **[2] NB IOT]**

En estos momentos la conexion con HIVE MQ funciona con WIFI, en breve actualizaremos a NB IOT.

*******************************************************************************

# **[3] HIVE MQ]**
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/67fb5e15-0d45-4c26-8491-a78b7898f52c)

**3.1) Inicio TUTORIAL**

**3.1) INSTALACIÓN NODE RED**

¿ Qué es y para qué sirve ?

Node-RED es una herramienta visual de programación de código abierto que facilita la creación de flujos de trabajo (flows) para la automatización de tareas y el intercambio de datos entre diferentes servicios y dispositivos. Aquí tienes una explicación sencillo.


**Cómo instalar y configurar Node-RED en Ubuntu 20.04**


**Paso 1: Actualizar el sistema**
Antes de comenzar, es una buena idea actualizar su sistema. Abra una terminal y escriba el siguiente comando:

sudo apt update && sudo apt upgrade

**Paso 2: Instalar Node.jsa**
Node-RED requiere Node.js para funcionar. Escriba el siguiente comando para instalar Node.js:
sudo apt install nodejs
Verifique la versión de Node.js instalada con el comando:
node -v

**Paso 3: Instalar Node-RED**
Una vez que Node.js está instalado, puede instalar Node-RED usando el comando Node Package Manager (NPM). Escribe el siguiente comando:

sudo npm install -g --unsafe-perm node-red
Este comando instalará Node-RED globalmente y le permitirá acceder a él desde cualquier parte del sistema.



**Paso 4: Inicie Node-RED**
Para iniciar Node-RED, escriba el comando:
node-red
Este comando iniciará la interfaz web de Node-RED, accesible a través de su navegador en http://localhost:1880/.

Después creamos una cuenta en HIVE MQ para crear nuestro servidor del proyecto.

*******************************************************************************

**3.2) INSTALACIÓN BROKER MOSQUITO**

El protocolo MQTT (también conocido como "Mosquitto") es un protocolo de mensajería ligero y eficiente diseñado para la comunicación entre dispositivos en redes con ancho de banda limitado o conexiones inestables.

**Protocolo de Comunicación:**
MQTT es un protocolo de comunicación que permite que diferentes dispositivos se envíen mensajes entre sí de manera eficiente y rápida.
Modelo Cliente-Servidor:
Utiliza un modelo cliente-servidor donde los dispositivos pueden ser tanto productores como consumidores de mensajes. Hay un componente central llamado "broker MQTT" que facilita la comunicación entre los dispositivos.

**Publicar y Suscribir:**
La característica principal de MQTT es el modelo de "publicar" y "suscribir". Un dispositivo puede "publicar" mensajes en un "tema" específico, y otros dispositivos pueden suscribirse a ese tema para recibir esos mensajes.
Topicos (Temas):
Los "temas" son como canales de comunicación. Los dispositivos se conectan a un tema específico para enviar o recibir mensajes. Los mensajes se envían a un tema y cualquier dispositivo que esté suscrito a ese tema recibe el mensaje.





Esquema básico de un sistema MQTT (créditos: IBM)








**Cómo instalar y configurar Broker  Mosquitto**

Como en nuestro caso lo que queremos es instalar Mosquitto MQTT en nuestra Raspberry Pi, abrimos una consola y primero nos aseguramos de que tenemos todos los paquetes actualizados.
**sudo apt update**
**sudo apt upgrade**

Un vez hecho esto, pasamos a instalar Mosquitto
**sudo apt-get install mosquitto mosquitto-clients**

Aquí se descargan los paquetes y dependencias necesarias y ya lo tendremos instalado. Ahora veamos cómo podemos probar su correcto funcionamiento antes de entrar de lleno con Node-Red.

**Cómo probar Mosquitto MQTT**

Lo primero que vamos a hacer es abrir dos consolas SSH al mismo tiempo y que estén ambas logeadas en nuestro servidor de Raspberry Pi. 
Esto es por que necesitamos similar por un lado un dispositivo que publica datos y otro dispositivos que se suscriben a esos datos.
El broker Mosquitto proporciona dos herramientas para eso llamadas mosquitto_pub y mosquitto _sub que usaremos precisamente para eso.
El la primera consola inicializamos un suscriptor, que escuchará los mensajes publicados en un topic:
**mosquitto sub -d -h localhost -p 1883 -t "casa/prueba"**


Lo parámetro necesarios son muy simples:
-d: Activa los mensaje de depuración (muy útil mientras probamos cosas)
-h localhost: Especifica dónde está el servidor broker. Si no se indica, por defecto es localhost
- 1883: Puerto de conexión. Por defecto es 1883
- t "casa/prueba": El Topic a donde nos suscribimos

El topic es la parte más fundamental y no es necesario darla de alta en ningún sitio. Solamente indicarla. Si no existe, o más bien si nadie publica en ella, lo peor que puede pasar es que el suscriptor nunca recibirá mensajes de nadie.
Es muy recomendable organizar los topics en forma de árbol, especialmente si vas a tener muchos dispositivos ya que de esa forma quedará todo mucho más claro.

Cualquier cliente que se suscriba a este topic recibirá los valores de temperatura de todas las habitaciones. Como ves, si organizas bien tu árbol de topics, es mucho más sencillo hacer cosas así.

Ahora volvamos a nuestro ejemplo y en la segunda consola, vamos a crear o "publicar" un mensaje a nuestro topic "casa/prueba" y lo hacemos usando el comando mosquitto _pub:
**mosquitto_pub -d -h localhost -p 1883 -t "casa/prueba" -m "Esto es un mensaje de prueba!"**

Los parámetros utilizados son básicamente los mismos que ya hemos visto con mosquitto _sub, salvo que ahora tenemos uno más:
-m "mensaje": Define el mensaje a enviar
Con esto se enviará el mensaje al broker y a su vez lo recibirán todos los dispositivos suscritos al topic, como la primera consola que dejaste abierta antes y lo mostrará tal que así:

Fichero de configuración de Mosquitto
Para comprobar que esta okey, y como casi todo en un entorno Linux, tenemos disponible un fichero de configuración que está localizado en **/etc/mosquitto/mosquitto.conf**
Ese fichero guarda toda la configuración del servidor Broker Mosquitto y podremos ajustar los parámetros a nuestro gusto. 

*******************************************************************************

**3.3)HiveMQ**
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/a41f009f-f2d6-4639-9c8b-e0122921148d)


Es un broker de mensajes que implementa el protocolo MQTT muy usado en aplicaciones de Internet Of Things(IoT). 

**HiveMQ nos da dos posibilidades : **
1ª la primera crea un servidor público , y que la información sea pública 
2ª la otra es que el servidor sea siendo público , pero la información privada , eso lo hacemos creando un usuario y contraseña en la opción “access management” luego  añadimos nuestro usuario en “web client” , nos suscribimos a un topic , el mismo que tiene que estar en código arduino , ya en el node red , en nuestro topic tenemos que ir a seguridad y poner nuestro usuario y contraseña , el mismo que creamos en el access management y web client , con eso ya podemos recibir datos que nos llegue en el M5 STACK y visualizarlo en el nodo red.

*******************************************************************************

**3.4)¿Qué es un bróker de mensajería?**

Con un bróker de mensajería, la aplicación fuente (productor) envía un mensaje a un proceso del servidor que podrá proporcionar clasificación de datos, ruteo, traducción de mensajes, persistencia y entrega a todos los respectivos destinatarios (consumidores).

El bróker de mensajería generalmente proporciona todo el manejo del estado y el seguimiento de los clientes, de modo que las aplicaciones individuales no requieren asumir esta responsabilidad, y la complejidad de la entrega de mensajes está integrada en el propio bróker de mensajería.


Existen dos formas básicas de comunicación con un bróker de mensajería:

**Publicar y suscribir (temas)**
**Punto a punto (colas)**

*******************************************************************************

**3.5)Publicar y suscribir mensajes**
En un sistema de mensajería de publicación y suscripción, los productores envían mensajes sobre un tema. En este modelo, el productor se conoce como publicador y el consumidor se conoce como suscriptor. Uno o varios publicadores pueden publicar sobre el mismo tema, y muchos suscriptores pueden recibir un mensaje de uno o varios publicadores. 

Los suscriptores se suscriben a temas y todos los mensajes publicados sobre el tema son recibidos por todos los suscriptores sobre el tema. Este modelo proporciona una entrega simple impulsada por el interés en función de los temas a los que se suscriben las aplicaciones.

*******************************************************************************

**3.6)Comunicación punto a punto**
Las comunicaciones punto a punto en su forma más simple tienen un productor y un consumidor. Este estilo de mensajería generalmente utiliza una cola para almacenar los mensajes enviados por el productor hasta que el consumidor las reciba. 
El productor de mensajes envía el mensaje a la cola; el consumidor de mensajes recupera los mensajes de la cola y envía una confirmación de que se recibió el mensaje. 

*******************************************************************************

**3.7)Puertos 1883  y 8880**
Este contenedor nos mapea dos puertos, el 1883 que es el estándar de MQTT y el que se va a usar para publicar y suscribirse a 'topics' y el puerto 8080 donde HiveMQ provee de un 'dashboard' donde monitorizar el servidor(El user/password don admin/hivemq).
*******************************************************************************

# **[4] NODE RED & RASPBERRY]**

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/47f04cfd-47b3-43f9-b159-c0037161882a)


La Raspberry Pi 5 es una nueva versión que ofrece un rendimiento y conectividad mejorados en comparación con sus predecesoras. Es una excelente alternativa para proyectos que requieren de mayor potencia gráfica, así como de procesamiento y almacenamiento.

**3.1)Características técnicas de la Raspberry Pi 5**

CPU Arm Cortex-A76 de 64 bits y cuatro núcleos a 2.4 GHz
GPU VideoCore VII, compatible con OpenGL ES 3.1, Vulkan 1.2
Salida de pantalla HDMI dual 4Kp60
Decodificador HEVC 4Kp60
WiFi 802.11ac de doble banda
Bluetooth 5.0 y Bluetooth de bajo consumo (BLE)
Interfaz de tarjeta microSD de alta velocidad compatible con el modo SDR104
2 puertos USB 3.0, que admiten funcionamiento simultáneo de 5 Gbps
2 puertos USB 2.0
Gigabit Ethernet, con soporte PoE+ (requiere PoE+ HAT separado)
Transceptores de pantalla/cámara MIPI de 2 × 4
Interfaz PCIe 2.0 x1 para periféricos rápidos
Conector GPIO estándar de 40 pines Raspberry Pi
Reloj en tiempo real
Botón de encendido
Lo primero que hicimos fue instalar UBUNTU 23.10 en la raspberry, haciendo unos pasos previos.

*******************************************************************************

**3.2) Inicio TUTORIAL**

INSTALACIÓN UBUNTU

Formatear la SD e instalar el S.O con la herramienta nativa de Raspberry, llamada  [Raspberry PI IMAGER](https://www.raspberrypi.com/software/)

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/92d54772-9076-4099-8e19-3eb9ec194996)

En el primer arranque poniendo las credenciales de login del WIFI, actualizamos Ubuntu y pasamos al siguiente paso.

![image](https://github.com/InaxiodB/Urmaela/assets/159003695/c5d2ca8b-ccc8-43b0-aa59-07b67aa72761)


La Raspberry Pi 5 es una nueva versión que ofrece un rendimiento y conectividad mejorados en comparación con sus predecesoras. Es una excelente alternativa para proyectos que requieren de mayor potencia gráfica, así como de procesamiento y almacenamiento.

**3.1)Características técnicas de la Raspberry Pi 5**
CPU Arm Cortex-A76 de 64 bits y cuatro núcleos a 2.4 GHz
GPU VideoCore VII, compatible con OpenGL ES 3.1, Vulkan 1.2
Salida de pantalla HDMI dual 4Kp60
Decodificador HEVC 4Kp60
WiFi 802.11ac de doble banda
Bluetooth 5.0 y Bluetooth de bajo consumo (BLE)
Interfaz de tarjeta microSD de alta velocidad compatible con el modo SDR104
2 puertos USB 3.0, que admiten funcionamiento simultáneo de 5 Gbps
2 puertos USB 2.0
Gigabit Ethernet, con soporte PoE+ (requiere PoE+ HAT separado)
Transceptores de pantalla/cámara MIPI de 2 × 4
Interfaz PCIe 2.0 x1 para periféricos rápidos
Conector GPIO estándar de 40 pines Raspberry Pi
Reloj en tiempo real
Botón de encendido
Lo primero que hicimos fue instalar UBUNTU 23.10 en la raspberry, haciendo unos pasos previos.

*******************************************************************************

**3.2) Inicio TUTORIAL**

INSTALACIÓN UBUNTU

Formatear la SD e instalar el S.O con la herramienta nativa de Raspberry, llamada [Raspberry Pi IMAGER](https://www.raspberrypi.com/software/).




En el primer arranque poniendo las credenciales de login del WIFI, actualizamos Ubuntu y pasamos al siguiente paso.
RASPBERRY]**

![](https://drive.google.com/file/d/1UXL4TDReaSRQfXhOxD1KjaOJSBvK6q6U/view?usp=drive_link)

La Raspberry Pi 5 es una nueva versión que ofrece un rendimiento y conectividad mejorados en comparación con sus predecesoras. Es una excelente alternativa para proyectos que requieren de mayor potencia gráfica, así como de procesamiento y almacenamiento.

**3.1)Características técnicas de la Raspberry Pi 5**
CPU Arm Cortex-A76 de 64 bits y cuatro núcleos a 2.4 GHz
GPU VideoCore VII, compatible con OpenGL ES 3.1, Vulkan 1.2
Salida de pantalla HDMI dual 4Kp60
Decodificador HEVC 4Kp60
WiFi 802.11ac de doble banda
Bluetooth 5.0 y Bluetooth de bajo consumo (BLE)
Interfaz de tarjeta microSD de alta velocidad compatible con el modo SDR104
2 puertos USB 3.0, que admiten funcionamiento simultáneo de 5 Gbps
2 puertos USB 2.0
Gigabit Ethernet, con soporte PoE+ (requiere PoE+ HAT separado)
Transceptores de pantalla/cámara MIPI de 2 × 4
Interfaz PCIe 2.0 x1 para periféricos rápidos
Conector GPIO estándar de 40 pines Raspberry Pi
Reloj en tiempo real
Botón de encendido
Lo primero que hicimos fue instalar UBUNTU 23.10 en la raspberry, haciendo unos pasos previos.

*******************************************************************************

**3.2) Inicio TUTORIAL**

INSTALACIÓN UBUNTU

Formatear la SD e instalar el S.O con la herramienta nativa de Raspberry, llamada [Raspberry Pi IMAGER](https://www.raspberrypi.com/software/).




En el primer arranque poniendo las credenciales de login del WIFI, actualizamos Ubuntu y pasamos al siguiente paso.
RASPBERRY]**

![](https://drive.google.com/file/d/1UXL4TDReaSRQfXhOxD1KjaOJSBvK6q6U/view?usp=drive_link)

La Raspberry Pi 5 es una nueva versión que ofrece un rendimiento y conectividad mejorados en comparación con sus predecesoras. Es una excelente alternativa para proyectos que requieren de mayor potencia gráfica, así como de procesamiento y almacenamiento.

**3.1)Características técnicas de la Raspberry Pi 5**
CPU Arm Cortex-A76 de 64 bits y cuatro núcleos a 2.4 GHz
GPU VideoCore VII, compatible con OpenGL ES 3.1, Vulkan 1.2
Salida de pantalla HDMI dual 4Kp60
Decodificador HEVC 4Kp60
WiFi 802.11ac de doble banda
Bluetooth 5.0 y Bluetooth de bajo consumo (BLE)
Interfaz de tarjeta microSD de alta velocidad compatible con el modo SDR104
2 puertos USB 3.0, que admiten funcionamiento simultáneo de 5 Gbps
2 puertos USB 2.0
Gigabit Ethernet, con soporte PoE+ (requiere PoE+ HAT separado)
Transceptores de pantalla/cámara MIPI de 2 × 4
Interfaz PCIe 2.0 x1 para periféricos rápidos
Conector GPIO estándar de 40 pines Raspberry Pi
Reloj en tiempo real
Botón de encendido
Lo primero que hicimos fue instalar UBUNTU 23.10 en la raspberry, haciendo unos pasos previos.

*******************************************************************************

**3.2) Inicio TUTORIAL**

INSTALACIÓN UBUNTU

Formatear la SD e instalar el S.O con la herramienta nativa de Raspberry, llamada [Raspberry Pi IMAGER](https://www.raspberrypi.com/software/).




En el primer arranque poniendo las credenciales de login del WIFI, actualizamos Ubuntu y pasamos al siguiente paso.


Una vez lista la Raspberry , pasamos a instalar una serie de servicios en ella. En primer lugar NODE RED, después instalaremos el Broker MQTT, y por último crearemos e implementaremos HIVE MQ que hará la función de Servidor.

**Node Red  **        (Para visualizar y gestionar esta parte de comunicación)
**Broker MQTT    **(Es el servidor que gestiona los mensajes) 
**Hive MQ   **          (Plataforma de mensajería basada en el protocolo MQTT)

*******************************************************************************

**4.1) Inicio TUTORIAL**

**4.1) INSTALACIÓN NODE RED**

¿ Qué es y para qué sirve ?

Node-RED es una herramienta visual de programación de código abierto que facilita la creación de flujos de trabajo (flows) para la automatización de tareas y el intercambio de datos entre diferentes servicios y dispositivos. Aquí tienes una explicación sencillo.


**Cómo instalar y configurar Node-RED en Ubuntu 20.04**


**Paso 1: Actualizar el sistema**
Antes de comenzar, es una buena idea actualizar su sistema. Abra una terminal y escriba el siguiente comando:

sudo apt update && sudo apt upgrade

**Paso 2: Instalar Node.jsa**
Node-RED requiere Node.js para funcionar. Escriba el siguiente comando para instalar Node.js:
sudo apt install nodejs
Verifique la versión de Node.js instalada con el comando:
node -v

**Paso 3: Instalar Node-RED**
Una vez que Node.js está instalado, puede instalar Node-RED usando el comando Node Package Manager (NPM). Escribe el siguiente comando:

sudo npm install -g --unsafe-perm node-red
Este comando instalará Node-RED globalmente y le permitirá acceder a él desde cualquier parte del sistema.



**Paso 4: Inicie Node-RED**
Para iniciar Node-RED, escriba el comando:
node-red
Este comando iniciará la interfaz web de Node-RED, accesible a través de su navegador en http://localhost:1880/.

Después creamos una cuenta en HIVE MQ para crear nuestro servidor del proyecto.

*******************************************************************************

**4.2) INSTALACIÓN BROKER MOSQUITO**

El protocolo MQTT (también conocido como "Mosquitto") es un protocolo de mensajería ligero y eficiente diseñado para la comunicación entre dispositivos en redes con ancho de banda limitado o conexiones inestables.

**Protocolo de Comunicación:**
MQTT es un protocolo de comunicación que permite que diferentes dispositivos se envíen mensajes entre sí de manera eficiente y rápida.
Modelo Cliente-Servidor:
Utiliza un modelo cliente-servidor donde los dispositivos pueden ser tanto productores como consumidores de mensajes. Hay un componente central llamado "broker MQTT" que facilita la comunicación entre los dispositivos.

**Publicar y Suscribir:**
La característica principal de MQTT es el modelo de "publicar" y "suscribir". Un dispositivo puede "publicar" mensajes en un "tema" específico, y otros dispositivos pueden suscribirse a ese tema para recibir esos mensajes.
Topicos (Temas):
Los "temas" son como canales de comunicación. Los dispositivos se conectan a un tema específico para enviar o recibir mensajes. Los mensajes se envían a un tema y cualquier dispositivo que esté suscrito a ese tema recibe el mensaje.





Esquema básico de un sistema MQTT (créditos: IBM)








**Cómo instalar y configurar Broker  Mosquitto**

Como en nuestro caso lo que queremos es instalar Mosquitto MQTT en nuestra Raspberry Pi, abrimos una consola y primero nos aseguramos de que tenemos todos los paquetes actualizados.
**sudo apt update**
**sudo apt upgrade**

Un vez hecho esto, pasamos a instalar Mosquitto
**sudo apt-get install mosquitto mosquitto-clients**

Aquí se descargan los paquetes y dependencias necesarias y ya lo tendremos instalado. Ahora veamos cómo podemos probar su correcto funcionamiento antes de entrar de lleno con Node-Red.

**Cómo probar Mosquitto MQTT**

Lo primero que vamos a hacer es abrir dos consolas SSH al mismo tiempo y que estén ambas logeadas en nuestro servidor de Raspberry Pi. 
Esto es por que necesitamos similar por un lado un dispositivo que publica datos y otro dispositivos que se suscriben a esos datos.
El broker Mosquitto proporciona dos herramientas para eso llamadas mosquitto_pub y mosquitto _sub que usaremos precisamente para eso.
El la primera consola inicializamos un suscriptor, que escuchará los mensajes publicados en un topic:
**mosquitto sub -d -h localhost -p 1883 -t "casa/prueba"**


Lo parámetro necesarios son muy simples:
-d: Activa los mensaje de depuración (muy útil mientras probamos cosas)
-h localhost: Especifica dónde está el servidor broker. Si no se indica, por defecto es localhost
- 1883: Puerto de conexión. Por defecto es 1883
- t "casa/prueba": El Topic a donde nos suscribimos

El topic es la parte más fundamental y no es necesario darla de alta en ningún sitio. Solamente indicarla. Si no existe, o más bien si nadie publica en ella, lo peor que puede pasar es que el suscriptor nunca recibirá mensajes de nadie.
Es muy recomendable organizar los topics en forma de árbol, especialmente si vas a tener muchos dispositivos ya que de esa forma quedará todo mucho más claro.

Cualquier cliente que se suscriba a este topic recibirá los valores de temperatura de todas las habitaciones. Como ves, si organizas bien tu árbol de topics, es mucho más sencillo hacer cosas así.

Ahora volvamos a nuestro ejemplo y en la segunda consola, vamos a crear o "publicar" un mensaje a nuestro topic "casa/prueba" y lo hacemos usando el comando mosquitto _pub:
**mosquitto_pub -d -h localhost -p 1883 -t "casa/prueba" -m "Esto es un mensaje de prueba!"**

Los parámetros utilizados son básicamente los mismos que ya hemos visto con mosquitto _sub, salvo que ahora tenemos uno más:
-m "mensaje": Define el mensaje a enviar
Con esto se enviará el mensaje al broker y a su vez lo recibirán todos los dispositivos suscritos al topic, como la primera consola que dejaste abierta antes y lo mostrará tal que así:

Fichero de configuración de Mosquitto
Para comprobar que esta okey, y como casi todo en un entorno Linux, tenemos disponible un fichero de configuración que está localizado en **/etc/mosquitto/mosquitto.conf**
Ese fichero guarda toda la configuración del servidor Broker Mosquitto y podremos ajustar los parámetros a nuestro gusto. 

*******************************************************************************

**4.3)HiveMQ**

Es un broker de mensajes que implementa el protocolo MQTT muy usado en aplicaciones de Internet Of Things(IoT). 

**HiveMQ nos da dos posibilidades : **
1ª la primera crea un servidor público , y que la información sea pública 
2ª la otra es que el servidor sea siendo público , pero la información privada , eso lo hacemos creando un usuario y contraseña en la opción “access management” luego  añadimos nuestro usuario en “web client” , nos suscribimos a un topic , el mismo que tiene que estar en código arduino , ya en el node red , en nuestro topic tenemos que ir a seguridad y poner nuestro usuario y contraseña , el mismo que creamos en el access management y web client , con eso ya podemos recibir datos que nos llegue en el M5 STACK y visualizarlo en el nodo red.

*******************************************************************************

**4.4)¿Qué es un bróker de mensajería?**

Con un bróker de mensajería, la aplicación fuente (productor) envía un mensaje a un proceso del servidor que podrá proporcionar clasificación de datos, ruteo, traducción de mensajes, persistencia y entrega a todos los respectivos destinatarios (consumidores).

El bróker de mensajería generalmente proporciona todo el manejo del estado y el seguimiento de los clientes, de modo que las aplicaciones individuales no requieren asumir esta responsabilidad, y la complejidad de la entrega de mensajes está integrada en el propio bróker de mensajería.


Existen dos formas básicas de comunicación con un bróker de mensajería:

**Publicar y suscribir (temas)**
**Punto a punto (colas)**

*******************************************************************************

**4.5)Publicar y suscribir mensajes**
En un sistema de mensajería de publicación y suscripción, los productores envían mensajes sobre un tema. En este modelo, el productor se conoce como publicador y el consumidor se conoce como suscriptor. Uno o varios publicadores pueden publicar sobre el mismo tema, y muchos suscriptores pueden recibir un mensaje de uno o varios publicadores. 

Los suscriptores se suscriben a temas y todos los mensajes publicados sobre el tema son recibidos por todos los suscriptores sobre el tema. Este modelo proporciona una entrega simple impulsada por el interés en función de los temas a los que se suscriben las aplicaciones.

*******************************************************************************

**4.6)Comunicación punto a punto**
Las comunicaciones punto a punto en su forma más simple tienen un productor y un consumidor. Este estilo de mensajería generalmente utiliza una cola para almacenar los mensajes enviados por el productor hasta que el consumidor las reciba. 
El productor de mensajes envía el mensaje a la cola; el consumidor de mensajes recupera los mensajes de la cola y envía una confirmación de que se recibió el mensaje. 

*******************************************************************************

**4.7)Puertos 1883  y 8880**
Este contenedor nos mapea dos puertos, el 1883 que es el estándar de MQTT y el que se va a usar para publicar y suscribirse a 'topics' y el puerto 8080 donde HiveMQ provee de un 'dashboard' donde monitorizar el servidor(El user/password don admin/hivemq).

RASPBERRY]**

![](https://drive.google.com/file/d/1UXL4TDReaSRQfXhOxD1KjaOJSBvK6q6U/view?usp=drive_link)

La Raspberry Pi 5 es una nueva versión que ofrece un rendimiento y conectividad mejorados en comparación con sus predecesoras. Es una excelente alternativa para proyectos que requieren de mayor potencia gráfica, así como de procesamiento y almacenamiento.

**3.1)Características técnicas de la Raspberry Pi 5**
CPU Arm Cortex-A76 de 64 bits y cuatro núcleos a 2.4 GHz
GPU VideoCore VII, compatible con OpenGL ES 3.1, Vulkan 1.2
Salida de pantalla HDMI dual 4Kp60
Decodificador HEVC 4Kp60
WiFi 802.11ac de doble banda
Bluetooth 5.0 y Bluetooth de bajo consumo (BLE)
Interfaz de tarjeta microSD de alta velocidad compatible con el modo SDR104
2 puertos USB 3.0, que admiten funcionamiento simultáneo de 5 Gbps
2 puertos USB 2.0
Gigabit Ethernet, con soporte PoE+ (requiere PoE+ HAT separado)
Transceptores de pantalla/cámara MIPI de 2 × 4
Interfaz PCIe 2.0 x1 para periféricos rápidos
Conector GPIO estándar de 40 pines Raspberry Pi
Reloj en tiempo real
Botón de encendido
Lo primero que hicimos fue instalar UBUNTU 23.10 en la raspberry, haciendo unos pasos previos.

*******************************************************************************

**3.2) Inicio TUTORIAL**

INSTALACIÓN UBUNTU

Formatear la SD e instalar el S.O con la herramienta nativa de Raspberry, llamada [Raspberry Pi IMAGER](https://www.raspberrypi.com/software/).




En el primer arranque poniendo las credenciales de login del WIFI, actualizamos Ubuntu y pasamos al siguiente paso.


*******************************************************************************

# **[5] THINGSBOARD]**
![image](https://github.com/InaxiodB/Urmaela/assets/159003695/40b4091a-8387-412e-a3d9-647f3b27f262)


**5.1) ¿Qué es? **
ThingsBoard es una plataforma de código abierto para el desarrollo de soluciones de Internet de las cosas (IoT). Proporciona herramientas y servicios que permiten la conexión, recopilación, visualización y análisis de datos provenientes de dispositivos IoT. 

*******************************************************************************

**5.2) Características**
Algunas características clave de Things Board incluyen:

- **Gestión de Dispositivos:** Permite registrar, rastrear y gestionar dispositivos IoT de manera eficiente.

- **Conectividad:** Ofrece soporte para varios protocolos de comunicación como MQTT, CoAP, HTTP y otros, facilitando la integración de dispositivos IoT.
Almacenamiento y Visualización de Datos: Almacena datos de dispositivos y proporciona interfaces gráficas para visualizar y analizar estos datos. Puedes crear dashboards personalizados para monitorizar y controlar dispositivos.

- **Reglas y Automatización:** Permite definir reglas y lógica de negocio para automatizar acciones basadas en eventos o condiciones específicas.

- **Seguridad: **Incorpora funciones de seguridad, como autenticación de dispositivos, control de acceso y cifrado de datos, para garantizar la protección de la información sensible.
- Escalabilidad: Puede escalar para gestionar grandes flotas de dispositivos IoT y grandes volúmenes de datos.

- **APIs y Extensiones:** Ofrece APIs que facilitan la integración con otras aplicaciones y servicios. También permite la creación de extensiones para personalizar y ampliar las funcionalidades.

- **Licencia de Código Abierto:** Things Board se distribuye bajo la licencia de código abierto Apache 2.0, lo que significa que puedes acceder al código fuente, modificarlo y distribuirlo de acuerdo con los términos de esa licencia.

*******************************************************************************

**5.3) Inicio TUTORIAL**

*******************************************************************************

**[6] PROBLEMAS Y SOLUCIONES]**

1er problema

Cuando ya tenemos instalado node red y cambiamos de red , no se inicia por estar en un red diferente.
/comando para iniciar node red / 
node-red-start   
	
Solución
Cuando estemos en la nueva red , en la consola comando de ubuntu ponemos el siguiente comando:

 sudo systemctl enable nodered.service

//sudo para iniciar como administrador 
 
El comando en si es que se inicie node red al iniciar o encender el equipo 
sin necesidad de  usar “ node-red-star”

Como dato ,los nodos que pusimos en el nodered, con la configuración  se quedan guardados

2do problema 
Teniendo los nodos creados en nodered y ponerle el topic los datos no llegaban
 
Solución
HiveMQ nos da dos posibilidades , la primera crea un servidor público , y que la información sea pública , la otra es que el servidor sea siendo público , pero la información privada , eso lo hacemos creando un usuario y contraseña en la opción “access management” .
Luego  añadimos nuestro usuario en “web client” , nos suscribimos a un topic , el mismo que tiene que estar en código arduino , ya en el node red , en nuestro topic tenemos que ir a seguridad y poner nuestro usuario y contraseña , el mismo que creamos en el access management y web client , con eso ya podemos recibir datos que nos llegue en el M5 STACK y visualizarlo en el nodo red.


[7] Anexo]
