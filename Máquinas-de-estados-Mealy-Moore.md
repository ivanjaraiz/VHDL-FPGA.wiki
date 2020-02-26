## Introducción

Una máquina de estados finitos FSM es un sistema secuencial definido por un conjunto de estados y todas las transiciones entre ellos asociadas a las señales de entrada. 
El estado se almacena en un elemento de memoria, denominado registro, con n bits. 
Una máquina de estados esta formada por tres elementos fundamentales:
 
* Registro, que almacena el estado de la máquina. 
* Circuito combinacional, que genera el próximo estado de la máquina FSM. 
* Un circuito combinacional, que genera las salidas de la FSM. 

Las máquinas de estados finitos se clasifican en: 
* Máquinas de Mealy. (General) : La salida depende del estado actual y de la entrada. 
 Dos señales fundamentales son el clk y reset. 

Ejemplo: 
Se tiene un estado Sx y un estado Sy, y asociado a ellos se tiene una transición Entrada/Salida.
**El estado Sx se pasa al estado Sy cuando cambia la entrada. Y cuando cambie la entrada se genera una nueva salida.   **
Entonces, la parte importante de esta máquina es que **la salida depende del estado actual y de la entrada**, es decir, la entrada depende directamente de la próxima salida. 

* Máquinas de Moore. (Mas particular): No existe la conexión directa entre la entrada y la salida. Es decir, la salida depende exclusivamente de estado presente de la máquina. Obviamente de manera indirecta si depende de la entrada, pero no de manera directa 

En esta máquina el estado Sx le corresponde la salida Zx, porque la salida depende exclusivamente del estado. 
La transiciones de estado depende del la entradas correspondientes. La salida depende exclusivamente del estado actual. 

**Detector de secuencia 001 con dos procesos**

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Detector_Secuencia_011.png)






