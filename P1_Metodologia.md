 A continuación se mostrara el diagrama de bloques empleado para el desarrollo del proyecto y se explicaran las respectiva etapas del mismo.

**Diagrama de Bloque**

***

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/Anteproyecto/Diagrama_de_bloque.jpg)

**Etapas**
***

**1. Señal de Entrada**

   La señal de entrada para ser empleada en los canales analógicos serán de 1V. Para los canales digitales se cambiara a CMOS y tendrán un valor de entrada de 4.5V.

***

**2. Protección y Acondicionamiento de Señal**

   Los Materiales empleados en esta etapa son los siguientes

**Materiales**

* Protoboard.

**Bolsa 1**
* 1 Diodo 1N5819.
* 1 Capacitor CD288 (50V).
* 1 LM2940.
* 1 CGW 104.
* 1 Led Verde.
* 1 Resistencia 330 ohms.

**Bolsa 2**
* 4 resistencias 1500 ohms.
* 4 resistencias 100 ohms.
* 4 resistencias 2200 ohms.
* 2 Capacitores.
* 4 zener.
* LM 324N.
* 7404 NA.

   La función de esta etapa es aislar y proteger limitando el voltaje de entrada entre 0-3V, que le sera suministrado al DEMOQE128 y así, evitar un posible daño del mismo ante un sobrevoltaje o sobrecorriente. Cada sub-etapa del circuito consta de lo siguiente:

   * **Regulador de voltaje a 5V**:
       
      El LM2940 permite limitar la entrada de voltaje de una señal DC a 5V. A continuación se muestra el esquemático: 

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/osciloscopio/lm2940.jpg)

   *  **Canal Analógico**:

      Con el LM324N se utilizará ´para las dos canales analógicos necesarios en el proyecto. Además en la salida del LM324N, se conectaron las resistencias de 330 ohmios y los zener para disminuir el voltaje de 5V a 3V que son necesarios para el funcionamiento del microcontrolador.

      A continuación, se muestra el esquemático del LM324N

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/osciloscopio/LM324n.jpg)

   * **Canal Digital**:

      Para esta etapa del circuito se emplearon dos entradas de las compuertas del inversor lógico 7404 NA. En la salida del mismo, se emplearon resistencias de 1500, 2200, 100 ohmios y diodos zener para disminuir el voltaje de salida de 5V a 3V necesarios para el correcto funcionamiento del microcontrolador.
      
       A continuación, se muestra el esquemático del 7404NA y la repectiva simulación en multisim:___COMPLETAR

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/osciloscopio/7404na.jpg)

***

**3.  Microcontrolador**

   Los materiales empleados fueron:

**Materiales**

* Microcontrolador MC9S08QE128 localizado en el DEMOQE128.
* Entorno de desarrollo CodeWarrior.

   Las señales obtenidas del circuito anterior tanto analógicas como digitales serán procesadas en esta etapa. Primero, las señales físicas antes mencionadas serán convertidas a digital con el conversor ADC que representara la amplitud del voltaje, esta señal convertida sera a complemento 2.
   
   Luego de convertir la señal con el ADC se procede a enviar dichos datos por el puerto serial RS-232 hasta la PC. Para ello, se emplea un protocolo de comunicación  ya que el microcontrolador envía paquetes de datos hasta un tamaño de 8 bits es decir 1 byte pero los datos obtenidos por cada canal son de 12 bits.
   
   Para el proyecto se utilizó un entramado de 5 bytes para contener la data provenientes de los 4 canales empleados (2 analógicos y 2 digitales). A continuación, se explicara mediante un ejemplo:

   La representación del entramado empleado sera de la siguiente manera: 
   
   m[0] = 1111 1111.

   m[1] = 000D1 xxxx.

   m[2] = xxxx xxxx.

   m[3] = 000D2 xxxx.

   m[4] = xxxx xxxx.

   Los m[] indican los 5 bytes donde se guardaron los datos para el envió por puerto serial.

   El primer byte m[0], son 0xFF e indicara el inicio del entramado.

   El segundo byte m[2], contiene los 4 bits mas significativos del canal analógico 1 (xxxx) es decir, los bits de la posición [11,8] del canal antes mencionado. El bit ubicado en la posición [12] se utilizará como identificador del canal digital 1. los bits restantes serán 0.

   El tercer byte m[3], contiene los 8 bits restantes del canal analógico 1 (xxxx xxxx) es decir, los bits de la posición [7,0].
    
   Para los bytes m[4] y m[5] se aplica lo mismo que los bytes m[2] y m[3] pero serán con los valores del canal analógico 2 y canal digital 2.
  
   En el código se explica con mayor detalle el procedimiento del entramado. Para observar y verificar el correcto funcionamiento del envió de datos por puerto serial, se utiliza el programa Realterm. 

   El ancho de banda para la frecuencia de muestreo para el envió de datos sera de 2Khz o 2000 muestras por segundo de manera. Esto tiene como finalidad que las frecuencia menores a 2 khz se puedan observar correctamente en la interfaz gráfica es decir, con una señal a 100 hz se observara 20 muestras en la interfaz.

   Por ultimo, para verificar que se cumple la tasa de muestreo, se configura un pin del micro de modo que se active cada vez que llegue a los 2000 muestreos por segundo.

   A continuación se muestra el esquemático de los pines empleados del DEMOQE128:

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/osciloscopio/Pines_DemoQE.jpg)
***

**4. Interfaz Gráfica** 

**Materiales**

* Processing.
   Las señales obtenidas, tanto analógicas como digitales serán mostradas en una interfaz gráfica realizada en Processing. Primero, se definieron las variables empleadas para el desempaquetado, graficación y colocación de imágenes. Se empelaron detectores de pulsación para los tiempo y voltaje usados en el osciloscopio. Luego se definió una función capaz de realizar la lectura de los datos provenientes del DEMOQE. Luego de dicha lectura, se realiza el desempaquetado de los datos recibidos por el puerto serial para los 4 canales que serán utilizados en el Osciloscopio de la interfaz.       