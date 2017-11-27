Welcome to the AvsZ wiki!

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-1.jpg" width="400" ></a> 

# Robots luchadores

Dos robots teleoperados combaten con sus armas entre sí en un recinto cerrado luchando por descubrir cuál robot es el más fuerte y rápido. La pericia de sus jugadores, su rapidez mental y sus estrategias serán claves para decidir quien será el vencedor.

## Operación de los robots

Cada robot, está diseñado para ser operado por medio de un control remoto, por medio de conexión Bluetooth, empleando la aplicación para Android "Arduino Bluetooth RC Car". Además de un sistema de protección (Escudo en el frente) y un sistema de ataque (Armas en los brazos), y se desplazará por el recinto mediante un sistema de orugas o Tri-track. 

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Funcion.png" width="200" ></a>
## Esquema general del Robot.

Las principales partes con las que contará el robot serán:

* Sistema de procesamiento: Las piezas del proyecto se controlarán por medio de la tarjeta Omega2+.  
* Ataque y defensa: Se controlará por medio de dos brazos mecánicos, el movimiento se realizará por medio de servo-motores.
* Desplazamiento: El robot se desplaza en la zona de combate mediante un sistema de orugas.
* Conteo de vidas: Mediante golpes o detecciones en sensores piezo-eléctricos, el robot perderá vida, hasta llegar a apagarse.
* Control: Mediante un dispositivo Bluetooth, se tiene una interfaz a dispositivo móvil con la cual se controla el robot.  

<a href="url"><img src=https://github.com/Ddiwrnod/AvsZ/blob/master/Montaje.jpeg" align="left" width="500" ></a> 
<a href="url"><img src=https://github.com/Ddiwrnod/AvsZ/blob/master/control_logo.png" align="rigth" width="500" ></a> 



## Sistema de ataque y defensa

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Img.JPG" align="left" width="300" ></a> 
El movimiento de los brazos se hará mediante la conversión de energía eléctrica en mecánica, se usaran motores que activen movimientos físicos en los brazos del robot. El ataque será con el movimiento de una espada en dirección frontal, la defensa, por su parte consiste en un escudo frontal que cubre las "zonas vulnerables" del robot.
//Los golpes directos a las zonas vulnerables afectarán la vida del robot, la cual irá disminuyendo dependiendo de este factor; el ganador será el robot que logre agotar la vida de su oponente.  

El sistema para cuantificar los daños se hará usando sensores en las llamadas "zonas vulnerables" y en el escudo, para esto se proponen 2 opciones de sensores:


## Desplazamiento

<a href="url"><img src= "https://cdn.thingiverse.com/renders/f0/68/a4/ff/13/05c1d66e4662581166093fdaceb88f4e_preview_card.jpg" align="left" ></a> Para el desplazamiento se contará con un mecanismo de Tri-Track u oruga, el cual permite mayor tracción y estabilidad.

##  Funcionamiento

##  Procesamiento.

A partir de la Omega2+, se controlan los motores de desplazamiento y los brazos mecánicos del robot, empleando PWM (Con distinto ciclo útil) y comunicación serial, y se hace la recepción de ordenes por parte del mando. Utilizando el sistema embebido ChibiOS se realiza la implementación de los actuadores requeridos para el funcionamiento del robot.

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/WhatsApp%20Image%202017-08-09%20at%207.20.29%20PM.jpeg" width="400" ></a>