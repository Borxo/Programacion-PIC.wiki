## Introducción 
Si buscan por internet se encuentran millones de paginas donde se puede buscar información sobre las susodichas “Matriz de Led”, aun así, siempre se tienen las mismas dudas y los mismos códigos repartidos por la red. Por ello en este apartado se analizará desde cero este sistema y se creará el código desde cero. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/New%20Project_2-01.png)
## ¿Qué es una matriz de Led? 
Una matriz de led se trata de un conjunto de distintos LED que suelen tener una disposición tanto rectangular como cuadrada, los tamaños habituales son de 4X4, 8X8…etc. Muchos modelos comerciales permiten conectarles en cascada para conseguir una matriz mucho mas grande. 
Como se ha comentado anteriormente la matriz de led esta formada por un conjunto de diferente led, habitualmente del mismo color, donde el claveado se dividirá en columnas y filas.
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Tipo_Matriz_Led.png)
**Esto no afecta al funcionamiento de matriz, pero si hay que tenerlo encuentra tanto a la hora de montar la Matriz de Led, como en la programación del código que se va a utilizar.**
## Multiplexación 
Lo que se busca conseguir con la Matriz de Led es encender unos leds y otros tenerles apagados, produciendo así la imagen que se desea. Llegados a este punto se preguntará ¿Cómo se puede seleccionar los leds se desean encender si todos están interconectados?, la clave esta en la multiplexación que se puede utilizar tanto en las columnas o en las filas de la Matriz. 

Multiplexación, permite seleccionar una fuente de datos y mandarla por un canal, en este caso se utilizará para activar cada una de las filas o columnas y dependiendo de los leds que se encuentren activados, consiguiendo así que se enciendan los led deseados.
  
Para realizar la multiplexación se debe realizar un desplazamiento de un bit a través de las columnas o filas, es decir, se mantendrá durante un breve periodo de tiempo activada una fila o columna de la matriz, mientras que por los otros terminales se mandaran la información del led que se quieren encender en esa fila o columna.  
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Desplazamiento-01.png)

En la red se encuentra muchos circuitos realizados con driver especiales o con dispositivos combinacionales como el 74LS194, se trata de un registro desplazamiento universal, que permite rotar un bit por sus salidas al ritmo que le marca una señal de reloj. En este caso se va a realiza de una manera mucho mas sencilla, aunque conlleve el uso de algún componente más.
## Circuito de  multiplexación 
La misión como se ha comentado anteriormente es el desplazar un bit a lo largo de las filas o columna en forma de bucle. Para ello se realiza el siguiente circuito.

**¡ATENCIÓN! Dependiendo de la distribución de los led se tendrá que elegir el tipo de transistor en el caso de que se quiere realizar el desplazamiento de un bit a nivel ALTO se elegirá un transistor NPN , si se desea el caso contrario se deberá utilizar transistores PNP.**

![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Transistores-04-01.png)

Transistor PNP, se conectará el pin del microcontrolador a la base del transistor, a través de una resistencia de un 1K Ohm, el emisor se conectará a Vcc y por último se conectará el colector al pin de la matriz. Cuando en la base se encuentra una tensión mayor de 0V, no permite el paso de tensión entre el emisor y colector del transistor, si por el contrario se suministrara en la base una tensión de 0V o menor permite el paso de la tensión entre el emisor y el colector. 

![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/pnp.png)

En cuanto a los transistores NPN se conecta se conectará la base al microcontrolador por medio de una resistencia de 1K Ohm, en este caso se conectará el colector al pin de la Matriz de Led y emisor a GND. Cuando en la base tiene una tensión de 0V no deja pasar la tensión que se encuentra en el colector al emisor y por el contrario si se suministra los 5V permite el paso de tensión del colector al emisor. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/npn-01.png)
## Mostrar una imagen 
Para visualizar un carácter, un dibujo o cualquier símbolo que se quiera se debe planificar como se va a mostrar en la matriz. Como se ha comentado en el apartado anterior de la multiplexación, por un lado, se realiza el desplazamiento de un bit en bucle y por el otro se introducen los datos que se quieren mostrar. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/planificacion.png)
En primer lugar, hay que tener muy claro por donde debe empezar la secuencia, por lo que la primera fila y columna será el “0,0” el punto de partida. Por lo que cuando se active la Columna 0, los terminales de las filas se introducirá los datos necesarios para que se enciendan solo los leds que el usuario a marcado que se enciendan, esto se realiza en cada columna de la matriz cíclicamente permitiendo visualizar la imagen final
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/GIF-CORAZON.gif)
Al final lo que se consigue es un parpadeo continuo del led, la cual a una velocidad muy baja no se podría aprecias la imagen que se esta mostrando, pero a una velocidad muy alta donde el ojo humano es incapaz de apreciar ese parpadeo parecerá que la imagen esta fija. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/GIF-CORAZON_rapido.gif)
## Circuito Matriz de Led 
El diseño de una matriz de led es muy sencillo, con paciencia, poco dinero y tiempo que se emplee puede llegar a hacerse de manera prototipo. En este caso se va a realizar una matriz de 5X5, la cual consta de 5 columnas y 5 filas. Se va a utilizar una “Perfboard” que se trata de una PCB con un estampado generalmente en cuadricula, donde se podrán soldar los leds y unos pines que se utilizarán como conectores para el resto del circuito. La dificultad de la utilización de estas placas es que el usuario debe crear las pistas, ya sea por medio de líneas de estaño o por cables rígidos. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/PCB_Mesa%20de%20trabajo%201.png)

El esquema que se va a seguir es una colocación de los leds formando el cuadrado, en primer lugar, se soldaran con líneas de estaño los ánodos de los leds que formando así las columnas y después con ayuda de un cable rígido se soldaran los cátodos de los led formando así las filas. Por ultimo se sueldan a los extremos dos tiras de led de 5 pines cada una, donde una tira se conectarán las columnas y al otro las filas. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Soldar_Mesa%20de%20trabajo%201.png)

Con ayuda de un multímetro se podrá comprobar si se han realizado bien las conexiones y que no haya ningún cortocircuito.
## Circuto Final
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/circuito-01-01.png)
Se va a utilizar el PIC16F1936, el cual consta de 3 puertos completos, donde se utilizarán dos ellos para conectar a la matriz de led. Se han escogido los transistores PNP, porque permite el funcionamiento de la matriz a nivel bajo, permitiendo así que se puedan utilizar para otros circuitos en un futuro, los cuales no den la corriente necesaria para poder encender los led. 

Como se puede observar los transistores se han conectado como se describió en apartados anteriores, conectando la base a los pines del Puerto B del PIC, el emisor de 5V y el colector se ha conectado a las columnas de la matriz, esta parte del circuito es la encarga de la rotación del bit en este caso a nivel bajo de derecha a izquierda.

En cuanto a las filas se han conectado unas resistencias de 330 ohm y estas a su vez conectadas a los pines del Puerto A, siendo el encargado de la colocación de los led en cada columna, estos también funcionan a nivel bajo. 