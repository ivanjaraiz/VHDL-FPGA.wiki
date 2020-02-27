## TEST BENCH
Para comprobar que el circuito está bien diseñado es necesario simularlo para ver si se comporta como esperamos. 
Par eso se utiliza en banco de pruebas. 

Un Test-bench es un circuito en el que se instancia el componente a simular y se le conectan las señales correspondientes a las entradas y a las salidas. 

Se dan valores a apropiados a las señales de entrada mediante sentencias de asignación o procesos, y el simulador se encarga de calcular las salidas del cto. 

Un testbench se ejecuta solo en el Simulador, es decir, no se puede sintetizar, no es hw real. 

Esto no tiene puertos de entrada y salida. Se conecta el DUT y se estimula con señales. 

**Podemos incluso automatizar si las salidas son correctas o no **
 
Imaginar que tenemos un controlador de memoria. Pues podemos implementar dentro del test bench un test con la memoria que vamos a simular para comprobar que el controlador de memoria funciona correctamente. Es posible que los fabricante no den modelos en vhdl de alto nivel que se pueden usar para ver que los controladores se comportan correctamente. 

Los valores a aplicar pueden ser fijos, generados aleatorios o tomando ficheros. 


Ejemplo: **Test ALU 8 bits.** 

Sabemos que un TestBench tiene la entidad vacia y una arquitectura asociada a la entidad. 
Lo que se hace en la arquitectura es conectar la ALU y a los puertos de entrada y salida le conectamos 
señales.  Estas señales son del mismo tipo que los puerto de la ALU. 

Marcamos unos valores de 8 bits para sumar, y con la señal op le vamos marcando la operación a realizar. 
**Este tipo de TEST se puede usar para Módulos auxiliares. **

[implementacion_test_ALU](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/Test_ALU_8bits.vhd)


Ejemplo:  TEST de sistema secuencial,  
**Contador de 8 bits** 


[implementacion_contador_8bits](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/Test_contador_8bits.vhd)

En este banco de pruebas es fundamental manejar la señal de reloj y reset. 
La señal clk se inicializa a '0', luego aplicamos la instrucción la generar el reloj. 
Posteriormente, generamos la señal de enable. 
y luego generamos un reset de 10ns, y lluego se pone a 0. 





