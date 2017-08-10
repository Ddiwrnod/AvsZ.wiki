Welcome to the AvsZ wiki!

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-1.jpg" width="400" ></a> 

# Robots luchadores

Dos robots teleoperados combaten con sus armas entre sí en un recinto cerrado luchando por descubrir cuál robot es el más fuerte y rápido. La pericia de sus jugadores, su rapidez mental y sus estrategias serán claves para decidir quien será el vencedor.

## Operación de los robots

Cada robot será operado por medio de un control remoto, además, se podrá tener acceso en vivo de lo que este está viendo mediante cámaras ubicadas estratégicamente. De igual forma, las cámaras permitirán ver las zonas débiles del robot contrincante y la vida que queda en el robot propio. Cada uno contará con un sistema de protección y un sistema de ataque, y se desplazará por el recinto mediante un sistema de orugas o Tri-track. 

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-2.jpg" width="500" ></a>

## Esquema general del Robot.

Las principales partes con las que contará el robot serán:

* Sistema de procesamiento: Las piezas del proyecto se controlarán por medio de la tarjeta Omega2+.  
* Visión de robot: Será controlado por una o dos cámaras y un sensor infrarrojo, a partir de los cuales se obtendrá una 
imagen de la visión de la máquina propia y una proyección de los movimientos del oponente.
* Ataque y defensa: Se controlará por medio de dos brazos mecánicos, el movimiento se realizará por medio de servo-motores.
* Desplazamiento: El robot transitará en la zona de combate mediante un sistema de orugas.
* Conteo de vidas: Mediante golpes o detecciones en sensores piezo-eléctricos, el robot perderá vida, hasta 
llegar a apagarse.
* Control: Mediante la aplicabilidad Wifi de la Omega2+ o un dispositivo Bluetooth, se podrá tener una interfaz en un computador o dispositivo móvil con la cual se controle el robot.  

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/WhatsApp%20Image%202017-08-09%20at%206.47.53%20PM.jpeg" width="500" ></a> 


##  Procesamiento.

Se utilizará la Omega2+, la cual tendrá cómo función el control de los motores que controlarán el movimiento y los brazos mecánicos del robot, la recepción de ordenes por parte del mando, la recepción y envío de las señales dadas por los sensores piezo-eléctricos y el envío de los datos para el procesamiento de la imagen del enemigo.

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/WhatsApp%20Image%202017-08-09%20at%207.20.29%20PM.jpeg" width="200" ></a>

##  Visión de Robot.

Para la visión de robot se utilizarán dos cámaras con el fin de añadir algoritmos para detectar profundidad y detectar formas específicas que constituirán las zonas débiles del robot contrincante, con el fin de que el usuario sepa cuando y donde atacar, o poder defenderse de forma efectiva. Para ello se piensa enviar nubes de puntos mediante la Omega2+ y realizar el procesamiento de los mismos en una interfaz aparte en un computador o dispositivo Android.

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/WhatsApp%20Image%202017-08-09%20at%207.31.03%20PM.jpeg" ></a>

## Sistema de ataque y defensa

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Img.JPG" align="left" width="300" ></a> 
El movimiento de los brazos se hará mediante la conversión de energía eléctrica en mecánica, se usaran motores que activen movimientos físicos en los brazos del robot. El ataque será con el movimiento de una espada en dirección frontal, la defensa moverá un escudo cubriendo las "zonas vulnerables" del robot.
Los golpes directos a las zonas vulnerables afectarán la vida del robot, la cual irá disminuyendo dependiendo de este factor; el ganador será el robot que logre agotar la vida de su oponente.  

El sistema para cuantificar los daños se hará usando sensores en las llamadas "zonas vulnerables" y en el escudo, para esto se proponen 2 opciones de sensores:

### Sensor de efecto hall:
<a href="url"><img src="http://img.directindustry.es/images_di/photo-g/7340-4923359.jpg" align="left" width="50" ></a>
Las armas tendrían imanes en las puntas, lo que modificaría el campo magnético en los sensores, logrando así una medición del daño al robot.


### Sensor piezoeléctrico 

<a href="url"><img src="http://www.velleman.eu/images/products/19/tv4.jpg" align="left" width="60" ></a>
Con cada golpe se generarían leves variaciones de tensión, lo que permitiría medir el daño al robot.

## Desplazamiento

<a href="url"><img src= "https://cdn.thingiverse.com/renders/f0/68/a4/ff/13/05c1d66e4662581166093fdaceb88f4e_preview_card.jpg" align="left" width="200" ></a> Para el desplazamiento se contará con un mecanismo de Tri-Track u oruga impreso en 3D, el cual permite mayor tracción y estabilidad.