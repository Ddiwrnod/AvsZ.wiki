Welcome to the AvsZ wiki!
<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-1.jpg" width="400" ></a> 

# Robots luchadores


Un robots teleoperado combate con sus contrincantes en un recinto cerrado luchando por descubrir cuál robot es el más fuerte y rápido. La pericia de sus jugadores, su rapidez mental y sus estrategias serán claves para decidir quien será el vencedor.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/encabezado.png)

## Operación de los robots

Cada robot, está diseñado para ser operado por medio de un control remoto, por medio de conexión Bluetooth, empleando la aplicación para Android "Arduino Bluetooth RC Car". Además de un sistema de protección (Escudo en el frente) y un sistema de ataque (Armas en los brazos), y se desplazará por el recinto mediante un sistema de orugas o Tri-track. La alimentación se realiza por medio de una batería recargable de 12 voltios.

## Esquema general del Robot.

Las principales partes con las que contará el robot serán:

* Sistema de procesamiento: Las piezas del proyecto se controlarán por medio de la tarjeta Omega2+ y el ST32.  
* Ataque y defensa: Se controlará por medio de dos brazos mecánicos, el movimiento se realizará por medio de servo-motores.
* Desplazamiento: El robot se desplaza en la zona de combate mediante un sistema de orugas.
* Control: Mediante un dispositivo Bluetooth, se tiene una interfaz a dispositivo móvil con la cual se controla el robot.  

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Montaje.jpeg)
![](https://github.com/Ddiwrnod/AvsZ/blob/master/control.png)

## Manual del controlador

Para controlar el sistema es necesario descargar la aplicación para sistemas Android "Arduino Bluetooth RC Car".
Una vez encendido el robot, es necesario conectarse al mismo por medio de Bluetooth, para esto, en el menú de configuraciones se escoge la opción "Connect to car" y se elije el dispositivo "HC-06", si la conexión se realizó correctamente el indicador de conexión aparecerá en color verde, en el caso contrario, será rojo.
* Para desplazar el robot, se pueden utilizar los comandos de desplazamiento frontal o lateral y combinaciones, la velocidad de desplazamiento se varía en la barra de control de velocidad.
* Para atacar, se utilizan los botones indicados.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Menu.png)


## Sistema de ataque y defensa

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/led.jpeg" align="left" width="300" ></a> 
El movimiento de los brazos se hará mediante la conversión de energía eléctrica en mecánica, se usaran motores que activen movimientos físicos en los brazos del robot. El ataque será con el movimiento de una espada en dirección frontal, la defensa, por su parte consiste en un escudo frontal que cubre las "zonas vulnerables" del robot.

## Desplazamiento

Para el desplazamiento se contará con un mecanismo de Tri-Track u oruga, el cual permite mayor tracción y estabilidad.

#  Funcionamiento  
* [Vídeo Final](https://youtu.be/39Gpva9QAyQ)
* [Vídeo prueba](https://youtu.be/KpjPSAowV44)

##  Procesamiento.

A partir de la Omega2+, se controlan los motores de desplazamiento y los brazos mecánicos del robot, empleando PWM (Con distinto ciclo útil) y comunicación serial, y se hace la recepción de ordenes por parte del mando. Utilizando el sistema embebido ChibiOS y el STM32 se realiza la implementación de los actuadores requeridos para el funcionamiento del robot.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Flujo.png)
<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/EmbebidosBloques.png" width="700" ></a> 

### Driver Serial

* **Modulo Bluetooth HC-06:**  Es un transceptor inalámbrico, de bajo costo y bajo consumo de energía, que únicamente puede ser operado en modo esclavo. Se comunica con el STM32 por medio de UART.

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/bloqueBlue.png" width="400" ></a>

Para implementar la comunicación con el módulo bluetooth descrito, se activó la librería de comunicación Serial, cuyo diagrama de estados se presenta a continuación.
![](https://github.com/Ddiwrnod/AvsZ/blob/master/serial.png)


### Driver PWM
Para controlar tanto los motores de desplazamiento como los servomotores de los brazos, es necesario utilizar la librería PWM, la cual permite definir tanto el ciclo útil como la frecuencia de las señales enviadas a cada motor.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwm.png)

Debido a las especificaciones técnicas de funcionamiento de los motores, es necesario implementar dos PWM con configuraciones diferentes.
* **Motores de desplazamiento:** En este caso se utilizó el driver LM298 para controlar los dos motores del sistema de desplazamiento. Para mantener el sistema estable se mantiene una frecuencia de ciclo de reloj de 10KHz y un periodo inicial de 10ms, que corresponderá con el máximo periodo alcanzable y que puede variar según la velocidad a la que se desee se desplace el robot. La siguiente imagen presenta un ejemplo de cómo el ciclo útil del PWM enviado se relaciona con la velocidad del motor. 

![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwmMotor.jpg) 

* **Servo Motores:** Ahora bien, los servomotores empleados tienen una especificación precisa para su funcionamiento, por lo cual se necesita una frecuencia de ciclo de reloj de 10MHz y un periodo de 20ms. Para controlar la posición se debe especificar el ciclo útil del servo de tal forma que: un ciclo útil entre 0.5 y 1ms corresponde a 0°, un ciclo útil entre 1 y 2ms corresponde a 90° y finalmente un ciclo útil entre 2 y 2.5ms corresponde a 180°.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwmServo.png)

## Diagrama de flujo del sistema

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Embebidos.png)

## Explicación del Código

### halconf.h
Inicialmente de revisa que los drivers para los periféricos a utilizar estén habilitados al igual que sus subsistemas.
En el archivo halconf.h los drivers para los periféricos PAL, PWM, SERIAL deben estar habilitados.

***
```java
//@brief   Enables the PAL subsystem.

if !defined(HAL_USE_PAL) || defined(__DOXYGEN__)
define HAL_USE_PAL                 TRUE
endif

 //@brief   Enables the PWM subsystem.
 
if !defined(HAL_USE_PWM) || defined(__DOXYGEN__)
define HAL_USE_PWM                 TRUE 	
endif

//@brief   Enables the SERIAL subsystem.
 
if !defined(HAL_USE_SERIAL) || defined(__DOXYGEN__)
define HAL_USE_SERIAL              TRUE	
endif
```


***


### mcuconf.h
Se habilitan los subsistemas correspondientes al USART2, USART3 además de los TIM1 y TIM3 para el control tanto de los servomotores como de los motores de desplazamiento.

***
```java
// SERIAL driver system settings.
 
define STM32_SERIAL_USE_USART1             FALSE
define STM32_SERIAL_USE_USART2             TRUE			`
define STM32_SERIAL_USE_USART3             TRUE

// PWM driver system settings.
 
define STM32_PWM_USE_ADVANCED              FALSE
define STM32_PWM_USE_TIM1                  TRUE       //SERVO MOTORES
define STM32_PWM_USE_TIM2                  FALSE
define STM32_PWM_USE_TIM3                  TRUE       //MOTORES
```
***

### main.c
El archivo main.c tiene todo el programa a ejecutarse, como se presentó en el diagrama de flujo anterior. Inicialmente se incluyen todos los headers necesarios.
```java
#include "ch.h"
#include "hal.h"
#include "ch_test.h"
```

Se realiza la configuración de los PWM ha utilizar, con las especificaciones de frecuencia de ciclo de reloj y periodo que se mencionaron previamente.

```java
static PWMConfig pwmcfg = {
  10000,                                    /* 10kHz PWM clock frequency.   */
  10000,                                    /* Initial PWM period 10ms.       */
  NULL,
  {
   {PWM_OUTPUT_ACTIVE_HIGH, NULL},
   {PWM_OUTPUT_ACTIVE_HIGH, NULL},
   {PWM_OUTPUT_DISABLED, NULL},
   {PWM_OUTPUT_DISABLED, NULL}
  },
  0,
  0,
#if STM32_PWM_USE_ADVANCED
  0
#endif
};


// PWM-SERVOS configuration function.
static PWMConfig pwmcfg2 = {
  1000000,                                    /* 1MHz PWM clock frequency.   */
  20000,                                      /* Initial PWM period 20mS.     */
  NULL,
  {
   {PWM_OUTPUT_ACTIVE_HIGH, NULL},
   {PWM_OUTPUT_ACTIVE_HIGH, NULL},
   {PWM_OUTPUT_DISABLED, NULL},
   {PWM_OUTPUT_DISABLED, NULL}
  },
  0,
  0,
#if STM32_PWM_USE_ADVANCED
  0
#endif
};
```

Se inicia la estructura principal del programa y se hace el llamado a las funciones que inicializan el HAL, el OS, los puertos seriales y la configuración del board.

```java
int main(void) {

  halInit();
  chSysInit();
  boardInit();

  sdStart(&SD3, NULL);     // USART1 --> PA9(TX), PA10(RX) : Interno
  sdStart(&SD2, NULL);     // USART2 --> PA2(TX), PA3(RX) : SEN 3 and SEN 4, Bluetooth.

```
Se activan los drivers del PWMD3 y del PWMD1 con la estructura de configuración iniciada previamente y se configuran los pines GPIOA6, GPIOA7, GPIOA8 y GPIOA9 como output para PWM. Además se inicializa la variable de control n.

```java
  uint8_t n;                  // Variable de control PWM.
  pwmStart(&PWMD1, &pwmcfg2);
  pwmStart(&PWMD3, &pwmcfg);

  pwmEnablePeriodicNotification(&PWMD1);
  pwmEnablePeriodicNotification(&PWMD3);

//  PWM Control
  palSetPad(GPIOA, 6);	      // PWM1 --> PA6: SEN7
  palSetPad(GPIOA, 7);        // PWM2 --> PA7: SEN8
  palSetPad(GPIOA, 8);        // PMM1-Servo --> PA8: SERV_1
  palSetPad(GPIOA, 9);        // PWM2-Servo --> PA9: SERV_2

  palSetPadMode(GPIOA, 6, PAL_MODE_STM32_ALTERNATE_PUSHPULL);
  palSetPadMode(GPIOA, 7, PAL_MODE_STM32_ALTERNATE_PUSHPULL);
  palSetPadMode(GPIOA, 8, PAL_MODE_STM32_ALTERNATE_PUSHPULL);
  palSetPadMode(GPIOA, 9, PAL_MODE_STM32_ALTERNATE_PUSHPULL);
  chThdSleepMilliseconds(2);

```

Finalmente, se especifica el switch case a partir del valor recibido por medio del serial almacenado en la variable n, en cada caso, se indica la función necesaria para habilitar o configurar el PWM como se desea.

```java
while (true) {

    n = sdGet(&SD2);
    sdPut(&SD2, n); 

    chprintf((BaseChannel *)&SD3, "\r\n");
    chprintf((BaseChannel *)&SD3, "Boton presionado: %u\r\n", n);
    chThdSleepMilliseconds(2);

  switch(n) {
   //Adelante
   case 70  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(1);
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(1);
      break; 
   //Izquierda
   case 76  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Atras
   case 66  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Derecha
   case 82  :
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Adelante - Izquierda
   case 71  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Adelante - Derecha
   case 73  :
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Atras - Izquierda
   case 72  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   //Atras - Derecha
   case 74  :
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 5000));
        chThdSleepMilliseconds(5);
      break; 
   
   
   //Control cambio de velocidad   
   case 48  :
        pwmChangePeriod(&PWMD3, 10000);
        chThdSleepMilliseconds(5);
      break; 
   case 49  :
        pwmChangePeriod(&PWMD3, 9000);
        chThdSleepMilliseconds(5);
      break;
   case 50  :
        pwmChangePeriod(&PWMD3, 8000);
        chThdSleepMilliseconds(5);
      break;	
   case 51  :
        pwmChangePeriod(&PWMD3, 7000);
        chThdSleepMilliseconds(5);
      break;
   case 52  :
        pwmChangePeriod(&PWMD3, 6000);
        chThdSleepMilliseconds(5);
   case 53  :
        pwmChangePeriod(&PWMD3, 5500);
        chThdSleepMilliseconds(5);
      break;
   case 54  :
        pwmChangePeriod(&PWMD3, 5000);
        chThdSleepMilliseconds(5);
   case 55  :
        pwmChangePeriod(&PWMD3, 4500);
        chThdSleepMilliseconds(5);
      break;
   case 56  :
        pwmChangePeriod(&PWMD3, 4000);
        chThdSleepMilliseconds(5);
   case 57  :
        pwmChangePeriod(&PWMD3, 3500);
        chThdSleepMilliseconds(5);
      break;
   case 113  :
        pwmChangePeriod(&PWMD3, 1000);
        chThdSleepMilliseconds(5);
   //STOP
   case 83  :
        pwmEnableChannel(&PWMD3, 0, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 0));
        pwmEnableChannel(&PWMD3, 1, PWM_PERCENTAGE_TO_WIDTH(&PWMD3, 0));
        chThdSleepMilliseconds(1);

   // Control Servos 
  
    case 87  :
        pwmEnableChannel(&PWMD1, 0, 1000);
        chThdSleepMilliseconds(5);
      break; 

    case 119  :
        pwmEnableChannel(&PWMD1, 0, 2000);
        chThdSleepMilliseconds(5);
      break;

    case 85  :
        pwmEnableChannel(&PWMD1, 1, 1000);
        chThdSleepMilliseconds(5);
      break; 

    case 117 :
        pwmEnableChannel(&PWMD1, 1, 2000);
        chThdSleepMilliseconds(5);
      break; 

    default : 
    chprintf((BaseChannel *)&SD3, "\r\n" );
    chprintf((BaseChannel *)&SD3, "Tecla no valida \r\n");
      break;
   }
 
  }
  return 0;
}
```