Welcome to the AvsZ wiki!

![](https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-1.jpg)

<a href="url"><img src="https://github.com/Ddiwrnod/AvsZ/blob/master/Sin%20t%C3%ADtulo-1.jpg" width="130" ></a> 

# Robots luchadores

Dos robots teleoperados combaten con sus armas entre sí en un recinto cerrado luchando por ser el robot más fuerte y rápido. La pericia de sus jugadores, su rapidez mental y sus estrategias serán claves para decidir quien será el vencedor.

## Operación de los robots

Los robots serán operados con un control remoto bluetooth, y se podrá tener acceso en vivo de lo que está viendo nuestro robot





La robótica aplicada en el campo de El módulo de medición de pH sensa continuamente los niveles de pH de su acuario y muestra si el nivel es bajo, normal o alto en la pantalla. Cuando el nivel de pH se encuentra fuera del rango recomendado para sus peces, el módulo emitirá una alerta. Si no se encuentra en casa, puede acceder a la medida de pH por medio de la aplicación móvil del Autoaquarium.

## ¿Por qué es importante medir el nivel de pH de su acuario?

![](http://www.wiits-aqa.com/wp-content/uploads/2015/03/pH-ok1.png)



Debido a que un alto nivel de acidez o alcalinidad del agua provocaría graves daños a plantas y peces e incluso podría ocasionarles la muerte, realizar un monitoreo del nivel de pH del agua es de vital importancia. 

## ¿Cómo se realiza la medición de pH?


<a href="url"><img src="https://images-na.ssl-images-amazon.com/images/I/41IjFYWg4sL.jpg" align="left" width="130" ></a> 


El nivel de pH del agua se mide por medio de un sensor de pH continuo ubicado dentro de su pecera. Este sensor cambia su color de acuerdo al nivel de pH. 

Para conocer el nivel de pH de su acuario, usted debe comparar el color del círculo interno del sensor con los colores de referencia que se encuentran alrededor de él.

Cuando se encuentre fuera de casa, podrá conocer el valor de pH por medio de la aplicación móvil de Autoquarium. Si se detecta un nivel anormal en el acuario, se le enviará una alerta.

A continuación, se muestra el Autoquarium y el dispositivo de medición.

![](https://github.com/linavejarano/pH-y-teclado/blob/master/Montaje%20Final%201.jpeg)

![](https://github.com/linavejarano/pH-y-teclado/blob/master/Montaje%20Final%203.jpeg)

Para obtener una medición optima de pH, se le solicita al usuario acomodar el sensor de pHAlert alineado con el dispositivo de medición como se indica a continuación.

![](https://github.com/linavejarano/pH-y-teclado/blob/master/Montaje%20Final%202.jpeg)


# Especificaciones

## 1. Sistema de medición de pH

![](https://github.com/linavejarano/pH-y-teclado/blob/master/ph.png?raw=true)

## 2. Diagramas de caja negra

### 2.1. Cámara OV7670

![](https://github.com/linavejarano/pH-y-teclado/blob/master/ov7670.png)

![](https://github.com/linavejarano/pH-y-teclado/blob/master/pin_camara.png)

### 2.2. Diagrama del sistema

![](https://github.com/linavejarano/pH-y-teclado/blob/master/diagrama_sistema.png)
![](https://github.com/linavejarano/pH-y-teclado/blob/master/bloques_camara.png)

## 3. Máquina de estados

## 4. Diagrama de flujo del sistema

![](https://github.com/linavejarano/pH-y-teclado/blob/master/diagrama_pH.png)

## 5. Procesamiento de imagen


Para realizar el procesamiento del color de la imagen tomada, se realiza el promedio de los diferentes pixeles indicados dentro de la imagen, haciendo un promedio en cada una de las imágenes se evitan los posibles problemas a causa del exceso de luz o de sombra y se obtiene una aproximación al color lo suficientemente clara para decidir el rango de ph dentro de la pecera.

![](https://github.com/linavejarano/pH-y-teclado/blob/master/Foto.png)

### 5.3. Máquina de estados

![](https://github.com/linavejarano/pH-y-teclado/blob/master/estados_camara.png)

### 5.2. Algoritmo

![](https://github.com/linavejarano/pH-y-teclado/blob/master/compare_function.png)

## 6. Referencias

La cámara que se utiliza para medir el nivel de pH por medio de reconocimiento de imagen es la referencia Ov7670. Su datasheet puede ser consultado [aquí](http://www.voti.nl/docs/OV7670.pdf) y la guía de implementación  [aquí](http://www.haoyuelectronics.com/Attachment/OV7670%20+%20AL422B(FIFO)%20Camera%20Module(V2.0)/OV7670%20Implementation%20Guide%20(V1.0).pdf) adicionalmente se indican los pines necesarios para trabajar con la cámara.

![](https://github.com/linavejarano/pH-y-teclado/blob/master/camara.jpg)

![](https://github.com/linavejarano/pH-y-teclado/blob/master/pinout.jpg)


Se utiliza una imagen QVGA de 640x480 píxeles en formato YCbCr posteriormente convertido a por medio de las siguientes ecuaciones.

![](https://github.com/linavejarano/pH-y-teclado/blob/master/ecuaciones.png)

Es decir, el espacio de memoria necesario para procesar esta imagen, es de 480x640x3 = 921.6KBytes. Debido a las restricciones de la memoria interna del procesador, se trabajará con un periférico de memoria ram con capacidad suficiente para trabajar con la resolución especificada. 

# Memoria RAM
Para poder almacenar la información obtenida de la camara y recuperarla para realizar el procesamiento de la imagen se implementa una memoria RAM generica dentro del procesador a la cual se le puede leer y escribir [referencia](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-28:-Memoria-RAM). 

![](https://github.com/linavejarano/pH-y-teclado/blob/master/RAM.png)


Los parámetros necesarios para implementarla son:
* DW (Data width): Anchura de los datos (en bits)
* AW (Address width): Anchura de las direcciones (en bits)
* ROMFILE: Fichero con el contenido inicial precargado de la ram

Los puertos son:
* data_in: Entrada de datos, para escritura
* data_out: Salida de datos, en la lectura
* addr: Dirección de acceso, tanto para escritura como para lectura
* rw: Modo de acceso: lectura (rw = 1) o escritura (rw = 0)

![](https://github.com/linavejarano/pH-y-teclado/blob/master/ciclosram.png)



# Diagrama de bloques funcional interno de la Cámara OV7670

Para realizar configuraciones en las características de la cámara es necesario comunicarse con ella por medio del protocolo SCCB, como se ilustra en la imagen. Por otro lado, para enviar los comandos de tomar o almacenar fotos se activan los registros internos necesarios.
![](https://github.com/linavejarano/pH-y-teclado/blob/master/Camaraint.png)
## Serial camera control bus
![](https://github.com/linavejarano/pH-y-teclado/blob/master/SCCB.png)
Este protocolo consiste en un bus serial de tres conexiones,
*SCCB_E* [input] 
*SIO_C [input] 
*SIO_D [inout] 
![](https://github.com/linavejarano/pH-y-teclado/blob/master/SCCB1.png)
 

# Registros internos del periférico

![](https://github.com/linavejarano/pH-y-teclado/blob/master/reg_internos_camera1.png)


# Teclado

<a href="url"><img src="https://github.com/linavejarano/pH-y-teclado/blob/master/ABC_teclas3.png" width="600" ></a>

El teclado del Autoaquarium le permite configurar la frecuencia con la que desea que se alimenten sus peces, elegir el modo de funcionamiento de las luces regular el nivel de temperatura que desea y conectarse a la red Wi-fi doméstica. Cuando realice la configuración inicial del Autoaquiarium, una lista de redes disponibles se desplegará en la pantalla del sistema y usted podrá elegir y digitar la clave de su red para realizar la conexión.

Para utilizar adecuadamente el teclado, usted debe tener en cuenta las siguientes instrucciones:
* La función de cada tecla se muestra en la Figura anterior. Si por ejemplo, usted desea digitar la letra c, debe oprimir 3 veces el 1 del teclado. 
* Las teclas de desplazamiento hacia arriba, abajo, derecha e izquierda son A, B, C y D respectivamente.
* El # se utiliza para seleccionar las opciones del menú y el 0, para regresar al menú anterior.

# Especificaciones

## 1. Sistema

![](https://github.com/linavejarano/pH-y-teclado/blob/master/teclado_pantalla.png?raw=true)
![](https://github.com/linavejarano/pH-y-teclado/blob/master/arq1_teclado.jpeg)

## 2. Diagrama de caja negra

![](https://github.com/linavejarano/pH-y-teclado/blob/master/CajaNegraTeclado.jpeg)

## 3. Diagrama de flujo del sistema

![](https://github.com/linavejarano/pH-y-teclado/blob/master/diagrama_teclado.png)

![](https://github.com/linavejarano/pH-y-teclado/blob/master/flujo_keypad2.png)

## 4. Referencias

El teclado que se usa para realizar la configuración del Autoaquarium es un teclado membrana de 16 canales (4X4).

<img src="https://img.pccomponentes.com/articles/7/79678/teclado-matriz-4x4-botones-compatible-con-arduino-1.jpg" align="left" width="330">

<img src="http://blog.vidadesilicio.com.br/wp-content/uploads/2014/06/keypad.png" align="right" width="330">

![](https://github.com/linavejarano/pH-y-teclado/blob/master/pin_teclado.gif)

# Registros internos del periférico
![](https://github.com/linavejarano/pH-y-teclado/blob/master/reg_keypad_n.png)

***

# Diagrama de bloques del Soc LM32

![](https://github.com/linavejarano/pH-y-teclado/blob/master/Imagen12.png)

# Contáctenos

*Nelson Díaz Ocampo (ndiazo@unal.edu.co).

*Nathaly Elizabeth Ruiz Solano (neruizs@unal.edu.co).

*Lina María Vejarano Arboleda (lmvejaranoa@unal.edu.co).

![](https://raw.githubusercontent.com/linavejarano/pH-y-teclado/master/16.bmp)

(Imagen del grupo de trabajo tomada con la cámara OV7670)