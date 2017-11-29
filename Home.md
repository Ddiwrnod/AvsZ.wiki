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

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Img.JPG" align="left" width="300" ></a> 
El movimiento de los brazos se hará mediante la conversión de energía eléctrica en mecánica, se usaran motores que activen movimientos físicos en los brazos del robot. El ataque será con el movimiento de una espada en dirección frontal, la defensa, por su parte consiste en un escudo frontal que cubre las "zonas vulnerables" del robot.

## Desplazamiento

Para el desplazamiento se contará con un mecanismo de Tri-Track u oruga, el cual permite mayor tracción y estabilidad.

#  Funcionamiento  
* [Vídeo Final](https://youtu.be/39Gpva9QAyQ)
* [Vídeo prueba](https://youtu.be/KpjPSAowV44)

##  Procesamiento.

A partir de la Omega2+, se controlan los motores de desplazamiento y los brazos mecánicos del robot, empleando PWM (Con distinto ciclo útil) y comunicación serial, y se hace la recepción de ordenes por parte del mando. Utilizando el sistema embebido ChibiOS se realiza la implementación de los actuadores requeridos para el funcionamiento del robot.

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Flujo.png)

* Modulo Bluetooth HC-06
Es un transceptor inalámbrico, de bajo costo y bajo consumo de energía, que únicamente puede ser operado en modo esclavo. Se comunica con el lm32 por medio de UART.
![](https://github.com/Ddiwrnod/AvsZ/blob/master/bloqueBlue.png <width="400">)

## Driver PWM
![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwm.png)

* Motores de desplazamiento
![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwmMotor.jpg)
* Servo Motores
![](https://github.com/Ddiwrnod/AvsZ/blob/master/pwmServo.png)

## Driver Serial
![](https://github.com/Ddiwrnod/AvsZ/blob/master/serial.png)

* Modulo Bluetooth HC-06

![](https://github.com/Ddiwrnod/AvsZ/blob/master/bloqueBlue.png)

***

Diagrama de bloques interno del HC-06
