# Sistemas combinacionales y secuenciales
## Introducción
Los sistemas digitales tienen interfaces de entrada y salida. Si es un sistema dinámico según las entradas se tiene un valor a la salida en un instante determinado. 

Hay dos tipos de sistemas digitales: 

* Sistemas combinacionales: Cada vez que cambia la entrada generan un nuevo valor de salida. No tienen memoria, no pueden recordar lo que ha pasado en el instante anterior. Es importante destacar que el tiempo que tardan en generarse la salidas no es instantaneo, depende del procesamiento. 

Ejemplo: **sumador combinacional de dos bits**

Se tienen dos dígitos de dos bits cada uno, y el resultado se muestra en tres bits. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/TablaVerdad2numeros_dosBits.PNG)


Ejemplo2: **multiplexor 4 a 1**

La primera pregunta que nos podemos hacer es  ¿Qué es un multiplexor?
En electrónica digital un multiplexor equivale a un conmutador. Este consta de los siguientes interfaces: 
* 4 entradas de datos. 
* 1 entrada de selección de dos bits. 
* 1 entrada de habilitación. 
* 1 salida 

A continuación se muestra un diagrama de bloques: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Mux4a1.jpeg)

Desde aquí podemos ver el modelado vhdl del componente: 
[mux4a1](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/multiplexor_4%20entrada_1_salida.vhd)

* Sistemas secuenciales:
En un sistema secuencial la salida depende del valor a las entradas pero en un tiempo determinado. En este caso si hay memoria y se tiene en cuentas los instantes anteriores.
Un sistema típico es FSM,es decir, máquina de estados finita.  

La señal de reloj, clk, se utiliza para sincronizar el resto de señales del sistema. Características importantes de esta señal son: 
* Flanco de subida
* Flanco de bajada
* Ciclo de reloj. 
* Pulso de nivel alto/bajo. 
* Nivel alto/bajo

También se necesita reiniciar el sistema (reset, clear, rst... ). Al reinciar el sistema partimos de un valor conocido. 

 Ejemplo: **Sumador secuencial de 2 bits**

En este caso se tiene en cuenta el acarreo de entrada y salida. Por lo que se debe almacenar un bit. 
Además, se necesita una señal de reset, de manera que Cin=0 cuando se pulse reset. 

A continuación se muestras un diagrama de bloques del sistema: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/contador4bits.png)
Para ver el código pulsar aquí: 
[contador4bits](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/contador4bits.vhd)