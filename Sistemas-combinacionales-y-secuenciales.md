# Sistemas combinacionales y secuenciales
## Introducción
Los sistemas digitales tienen interfaces de entrada y salida. Si es un sistema dinámico según las entradas se tiene un valor a la salida en un instante determinado. 

Hay dos tipos de sistemas digitales: 
*** Sistemas combinacionales:** Cada vez que cambia la entrada generan un nuevo valor de salida. No tienen memoria, no pueden recordar lo que ha pasado en el instante anterior. Es importante destacar que el tiempo que tardan en generarse la salidas no es instantaneo, depende del procesamiento. 

Ejemplo: **sumador combinacional de dos bits**

Se tienen dos dígitos de dos bits cada uno, y el resultado se muestra en tres bits. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/TablaVerdad2numeros_dosBits.PNG)


Ejemplo2: **multiplexor 4 a 1**

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Mux4a1.jpeg)

[mux4a1](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/multiplexor_4%20entrada_1_salida.vhd)

* Sistemas secuenciales:
