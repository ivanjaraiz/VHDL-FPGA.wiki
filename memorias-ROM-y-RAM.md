## ¿Qué es una memoria?
Es un módulo hardware para almacenar valores digitales y utilizarlo en el procesamiento de datos. 

Hay principalmente dos tipos de memoria en FPGA: 
*  ROM: memoria de solo lectura, Read Only Memory. 
*  RAM: memorias de lectura y escritura, Random Access Memory. 

Respecto al módulo ROM, tiene las siguientes señales: 
* Addr: bus 'n' lineas de direcciones para decidir a que posición vamos a acceder para poder leer. 
* dout: Salida de 'm' bus de ancho, que lee o nos presenta los datos que estamos leyendo. 

Respecto al módulo RAM, tenemos las siguientes señales: 
addr: lineas de direcciónes, con ancho 'n' bits. 
we: linea write enable para escribir dentro de la RAM. 
clk: para sincronizar las escrituras y lecturas. 
din: palabra de ancho 'm' que podemos escribir dentro de la memoria RAM. 
dout: tienen 'm' bits de salida, que es donde leeremos lo que tenemos almacenado dentro de la RAM. 


Cuando pensamos en la declaración de una memoria en vhdl y tenemos herramientas que nos permiten sintetizar la FPGA. 
Pensamos en que debe definirse como un array de tipo std_logic_vector. 

En vhdl se hace asi: 

**Type memoria is array (0 to p-1) of std_logic_vector (m-1 downto 0);**

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/memoria.PNG)

Una memoria tiene 'p' palabras de ancho 'm' y cada una de ellas contiene una colección de '0' y '1'

***
## Memorias ROM

Importante destacar que la lectura de la ROM es combinacional, es decir, no depende del reloj.  

[Implementacion_ROM](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/ROM_memory.vhd)


***
## MEMORIA RAM
Existen memorias RAM de doble puerto.

Las memorias RAM no tienen reset!

En la implementación que se hace la memoria es síncrona, es decir, con el flanco de subida de la señal de reloj se pone el dato. La lectura es Asíncrona, es decir, se lee nada más poner la dirección en el puerto de direcciones. 

La parte de lectura queda fuera del process!! es decir, es asíncrona. 

[implementacion_memoriaRAM](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/RAM_memory.vhd)
