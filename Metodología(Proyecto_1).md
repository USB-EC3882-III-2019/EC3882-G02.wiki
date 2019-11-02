   A continuación se mostrara el diagrama de bloques empleado para el desarrollo del proyecto y se explicaran las respectiva etapas del mismo.

**Diagrama de Bloque**

***

![](https://github.com/USB-EC3882-III-2019/EC3882-G02/blob/master/docs/Anteproyecto/Diagrama_de_bloque.jpg)

**Etapas**
***

**1. Señal de Entrada**

   La señal de entrada sera proveniente de un generador de funciones y los valores seran de _____ COMPLETAR

***

**2. Proteccion y Acondicionamiento de Señal**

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
       
      El LM2940 permite limitar la entrada de voltaje de una señal DC a 5V. A continuación se muestra el esquematico y la simulación del mismo: INSERTAR IMAGEN
   *  **Canal Analógico**:

      Con el LM324N se utilizará ´para las dos canales analógicos necesarios en el proyecto. Además en la salida del LM324N, se conectaron las resistencias de 200 ohmios y los zener para disminuir el voltaje de 5V a 3V que son necesarios para el funcionamiento del microcontrolador.

      A continuación, se muestra el esquemático del LM324N y la repectiva simulación en multisim:


     

   
   
   









lkl

**Materiales**

* Microcontrolador MC9S08QE128.
* Entorno de desarrollo CodeWarrior.
* Entorno de dearrollo de interfaz gráfica Processing.






