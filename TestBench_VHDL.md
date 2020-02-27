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













