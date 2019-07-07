## Introducción 
Si buscan por internet se encuentran millones de paginas donde se puede buscar información sobre las susodichas “Matriz de Led”, aun así, siempre se tienen las mismas dudas y los mismos códigos repartidos por la red. Por ello en este apartado se analizará desde cero este sistema y se creará el código desde cero. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/kit-matriz-led-max7219.jpg)
## ¿Qué es una matriz de Led? 
Una matriz de led se trata de un conjunto de distintos LED que suelen tener una disposición tanto rectangular como cuadrada, los tamaños habituales son de 4X4, 8X8…etc. Muchos modelos comerciales permiten conectarles en cascada para conseguir una matriz mucho mas grande. 
Como se ha comentado anteriormente la matriz de led esta formada por un conjunto de diferente led, habitualmente del mismo color, donde el claveado se dividirá en columnas y filas.
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Tipo_Matriz_Led.png)
**Esto no afecta al funcionamiento de matriz, pero si hay que tenerlo encuentra tanto a la hora de montar la Matriz de Led, como en la programación del código que se va a utilizar. **
## Funcionamiento 
Lo que se busca conseguir con la Matriz de Led es encender unos leds y otros tenerles apagados, produciendo así la imagen que se desea. Llegados a este punto se preguntará ¿Cómo se puede seleccionar los leds se desean encender si todos están interconectados?, la clave esta en la multiplexación que se puede utilizar tanto en las columnas o en las filas de la Matriz. 