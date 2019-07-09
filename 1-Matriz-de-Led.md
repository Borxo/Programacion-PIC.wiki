## Introducción 
Si buscan por internet se encuentran millones de paginas donde se puede buscar información sobre las susodichas “Matriz de Led”, aun así, siempre se tienen las mismas dudas y los mismos códigos repartidos por la red. Por ello en este apartado se analizará desde cero este sistema y se creará el código desde cero. 
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/New%20Project_2-01.png)
## ¿Qué es una matriz de Led? 
Una matriz de led se trata de un conjunto de distintos LED que suelen tener una disposición tanto rectangular como cuadrada, los tamaños habituales son de 4X4, 8X8…etc. Muchos modelos comerciales permiten conectarles en cascada para conseguir una matriz mucho mas grande. 
Como se ha comentado anteriormente la matriz de led esta formada por un conjunto de diferente led, habitualmente del mismo color, donde el claveado se dividirá en columnas y filas.
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Tipo_Matriz_Led.png)
> Esto no afecta al funcionamiento de matriz, pero si hay que tenerlo encuentra tanto a la hora de montar la Matriz de Led, como en la programación del código que se va a utilizar.
## Multiplexación 
Lo que se busca conseguir con la Matriz de Led es encender unos leds y otros tenerles apagados, produciendo así la imagen que se desea. Llegados a este punto se preguntará ¿Cómo se puede seleccionar los leds se desean encender si todos están interconectados?, la clave esta en la multiplexación que se puede utilizar tanto en las columnas o en las filas de la Matriz. 

Multiplexación, permite seleccionar una fuente de datos y mandarla por un canal, en este caso se utilizará para activar cada una de las filas o columnas y dependiendo de los leds que se encuentren activados, consiguiendo así que se enciendan los led deseados.
  
Para realizar la multiplexación se debe realizar un desplazamiento de un bit a través de las columnas o filas, es decir, se mantendrá durante un breve periodo de tiempo activada una fila o columna de la matriz, mientras que por los otros terminales se mandaran la información del led que se quieren encender en esa fila o columna.  
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/Desplazamiento-01.png)

En la red se encuentra muchos circuitos realizados con driver especiales o con dispositivos combinacionales como el 74LS194, se trata de un registro desplazamiento universal, que permite rotar un bit por sus salidas al ritmo que le marca una señal de reloj. En este caso se va a realiza de una manera mucho mas sencilla, aunque conlleve el uso de algún componente más.
## Circuito de  multiplexación 
La misión como se ha comentado anteriormente es el desplazar un bit a lo largo de las filas o columna en forma de bucle. Para ello se realiza el siguiente circuito.

> ¡ATENCIÓN! Dependiendo de la distribución de los led se tendrá que elegir el tipo de transistor en el caso de que se quiere realizar el desplazamiento de un bit a nivel ALTO se elegirá un transistor NPN , si se desea el caso contrario se deberá utilizar transistores PNP.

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
## Codigo Matriz de led imagen estática. 
````C
//Palabras de configuración
// CONFIG1
#pragma config FOSC = INTOSC    // Oscillator Selection (INTOSC oscillator: I/O function on CLKIN pin)
#pragma config WDTE = OFF       // Watchdog Timer Enable (WDT disabled)
#pragma config PWRTE = OFF      // Power-up Timer Enable (PWRT disabled)
#pragma config MCLRE = OFF      // MCLR Pin Function Select (MCLR/VPP pin function is digital input)
#pragma config CP = OFF         // Flash Program Memory Code Protection (Program memory code protection is disabled)
#pragma config CPD = OFF        // Data Memory Code Protection (Data memory code protection is disabled)
#pragma config BOREN = OFF      // Brown-out Reset Enable (Brown-out Reset disabled)
#pragma config CLKOUTEN = OFF   // Clock Out Enable (CLKOUT function is disabled. I/O or oscillator function on the CLKOUT pin)
#pragma config IESO = OFF       // Internal/External Switchover (Internal/External Switchover mode is disabled)
#pragma config FCMEN = OFF      // Fail-Safe Clock Monitor Enable (Fail-Safe Clock Monitor is disabled)

// CONFIG2
#pragma config WRT = OFF        // Flash Memory Self-Write Protection (Write protection off)
#pragma config PLLEN = ON       // PLL Enable (4x PLL enabled)
#pragma config STVREN = ON      // Stack Overflow/Underflow Reset Enable (Stack Overflow or Underflow will cause a Reset)
#pragma config BORV = LO        // Brown-out Reset Voltage Selection (Brown-out Reset Voltage (Vbor), low trip point selected.)
#pragma config LVP = OFF        // Low-Voltage Programming Enable (High-voltage on MCLR/VPP must be used for programming)
````
En primer lugar, se colocarán en el código las palabras de configuración para el PIC, donde el valor mas importante para este código es FOSC en "INTOSC", donde se configurará que se utilice el oscilador interno del PIC y en cuanto al resto de las funciones no se utilizaran en este caso. 

````C
//Velocidad del oscilador interno//
#define _XTAL_FREQ 4000000

//Librerias//
#include <xc.h>

//Variables//
volatile int fila =0; 
volatile int i=0;
const unsigned int Simbolo[] = 
{   // B0,  B1,  B2,  B3,  B4
      0x19,0x16,0x0D,0x16,0x19, //Corazón.
};
void interrupt linea (void) //Interrupción para multiplexación. 
{
    TMR2IF=0; //Borra el flag
    switch (fila)
    {
        case 0: 
            PORTB=0b11111110;
            PORTA=Simbolo[i];
            break;
        case 1: 
            PORTB=0b11111101;
            PORTA=Simbolo[i+1];
            break;
        case 2: 
            PORTB=0b11111011;
            PORTA=Simbolo[i+2];
            break;
        case 3: 
            PORTB=0b11110111;
            PORTA=Simbolo[i+3];
            break;
        case 4: 
            PORTB=0b11101111;
            PORTA=Simbolo[i+4];
            break;
     }if (++fila==5)fila=0; 
}
void main (void)
{   
    //Configuración de los puertos//
    TRISA=0x00;                 //Configuración Puerto A como salidas.
    TRISB=0x00;                 //Configuración Puerto A como salidas.
    
    //Configuración del Timer e interrupción//
    T2CON=0b01111110;           //Configuración del Timer2, Preescaler 16, Posescaler 16.
    PR2=198;                    //Valor del desbordamiento del Timer2.
    PEIE=1;TMR2IE=1;GIE=1;      //Habilitación de la interrupción.
    
    //Oscilador//
    OSCCON=0b01101000;          //4Mhz
    
    while(1)
    {
        //No se utiliza ya que se procesa todo en la interrupción.
    }
}
````
Después se declaran las variables que se van a utilizar, las primeras variables declaradas como “Volatile” son las utilizadas para la interrupción, al declararlas de tal forma hace que se almacenen en un lugar concreto de la memoria y cuando el microcontrolador haga la optimización de la memoria las ignora y las deja en el mismo lugar, esto se hace así para evitar que cuando salte la interrupción no cree mas variables o no las encuentre. Después el array “Símbolo []”, se utiliza como hoja de datos para mostrar en la matriz, cada numero en Hexadecimal corresponde a los led que se deben encender en cada columna cuando se realice la multiplexación.
 
A continuación, se encuentra la función de interrupción que salta cada vez que se desborda el Timer2, en primer lugar, se debe borrar el flag “TMR2IF” para hacer que vuelva a saltar la interrupción y después se encuentra el código que rota el bit por los pines del puerto B y coloca los led que se deben encender en cada columna. Cada vez que se sale de la interrupción incrementa la variable fila y permite ir saltando por los casos del Switch, para la rotación del bit se ha utilizado un formato binario donde se elige los valores que van a tener el puerto B en cada caso “PORTB=0b11111110” , en cuanto a la colocación de lo led, se pasa el valor del array “Símbolo[]” al puerto A, pero en cada caso se le suma el valor de la posición de la columna del array, haciendo que escoja el valor correcto para cada caso. 

Dentro de la función main , se configura en primer lugar los puertos A y B como salidas, el Timer2 se configura para que empiece a contar en este caso con un prescaler y posescaler de 16, a través del registro “PR2” permitirá elegir al usuario la velocidad en la cual se realiza la interrupción haciendo que vaya más rápido o lento la multiplexación. 

Se habilitan las interrupciones para que salten cuando se desborda el Timer2 y se configura el oscilador interno a 4Mhz, haciendo que cada ciclo de instrucción dure 1us.

Descarga:

[Codigo_ Matriz_Simbolo](https://github.com/Borxo/Programacion-PIC/blob/master/Codigos/Matriz%20de%20led/Matriz_Simbolo.c)

[Circuito Simulación (Proteus 8.7)](https://github.com/Borxo/Programacion-PIC/blob/master/Circuitos%20Simulaci%C3%B3n/Matriz%20de%20Led/1_Circuito_Matriz_Simbolo.pdsprj)
## Proyecto en Fisico
![](https://github.com/Borxo/Programacion-PIC/blob/master/Imagenes/D-yceHkXkAc3unW.jpg)