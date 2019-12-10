
**Objetivo**
***
* Montaje de un sistema de Adquisición de señal analógico con su respectivo circuito de protección.

* Implementación del microcontrolador MC9S08QE128 y Code Warrior para la adquisición de la señal digital. .

* Implementación de un protocolo de comunicación para implementarse entre el microcontrolador y la PC. 
  
* Desarrollo de una interfaz Gráfica para visualizar la señal proveniente del microcontrolador.

**Resúmen**
***
Una señal proveniente de un generador de funciones, pasará por un circuito canal de adquisición de señal hasta llegar al DEMOQE 128 donde la señal analógica se convertirá en una señal digital de 12 bits, dicha señal sera transmitida por un protocolo de comunicación RS-232 donde se realizara el empaquetado y muestreo de la señal. Luego de esto, el muestreo se recibirá en una computadora y en ella, empleando una interfaz gráfica en Processing donde la señal de 12 bits muestreado se desempaquetera, se ordenara y graficará la señal.

**Especificaciones**
***
* Circuito regulador de 5V.
* Circuito amplificación y acondicionador de señal.
* Negador para las entradas de los canales digitales.
* Microcontrolador DEMOQE128 y el entorno de desarrollo de microcontrolador codewarrrior para el empaquetado de la señal.
* Interfaz grafica capaz de desempaquetar y graficar la señales de entrada. 
* 2 canales analogicas y 2 canales digitales.
* Se deben muestrear 12 bits a una frecuencia de muestreo de 1khz.


