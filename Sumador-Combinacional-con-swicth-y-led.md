## Introducción

Este proyecto se realiza en Vivado 2015.4. 
Lo fichero principales que componen el proyecto son:

Descripción hardware de sumador en vhdl  
* **adder.vhd** : [código](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/adder.vhd)

Fichero de restricciones de diseño
* **adder.sdc** : [código](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/adder.sdc)

En este fichero de define lo siguiente: 
* Que puertos del diseño VHDL con que pines físicos de la FPGA se corresponden. 
* Que pin está el reloj y su frecuencia de trabajo. 

Pero este diseño, al ser un diseño combinacional no se trabaja con reloj. 

Por otro lado, el empaquetado de la FPGA es: csg324

El código de la pieza es: xc7a100tcsg324-1. El significado del código es: 

* xc7a:   familia
* 100:    tamaño (cuanta lógica tiene).
* csg324: empaquetado (incluye el número de pines del encapsulado, en este caso 324 pines)
* -1:     grado de velocidad. -3 es la más rápida , luego -2, -2L y por último -1. 


***
## Requisitos
* Vivado 2015.4
* ModelSim PE Student Edition 10.4a
* Notepad++
* git bash for windows. 

## Explicación del modelado hardware

La arquitectura está formada por el sumador de N bits. Además se añade otra entidad para conectar con la placa y poder interactuar con ella. Por un lado, se tiene 16 bits de entrada que irán a los switchs y 8 bits de salida que irán a los leds. Los carries se desprecian. El nombre de la entidad es adder_nexys4. 

En la implementación de la arquitectura, lo que corresponde al sumador es lo siguiente: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/parteSumador.PNG)

Para poder interacturar con la placa, es necesario conectar los puertos de la entidad con los elementos externos de la FPGA a través del fichero de restricciones. 
Para realizar la conexión, dentro de la arquitectura adder_nexys4 se genera la siguiente isntrucción: 

**add_8 : entity work.add_n(funcional) port map(sw(15 dowbto 8), sw(7 downto 0), '0', led, open);**

Para como se relaciona la entidad con los pines de la FPGA asignados a los leds y switches, se muestra la entidad: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/entidadSumadorCombinacional.PNG)

Los puertos de entrada serán los switches de la placa y los puertos de salida serán los leds de la placa. La relación es la siguiente: 

* sw(15 dowbto 8) // los conectamos al dato A de entrada
* sw(7 downto 0) // los conectamos al dato B de entrada
* '0' // el carrier de entrada es 0. 
* led // lo conectamos a dato s de salida
* open // el carrier de salida lo dejamos abierto. 

## Restricciones de diseño

Normalmente este fichero lo ofrece el fabricante de la placa, porque él es el que sabe que pines de la FPGA a 
conectado cada cosa.

Observando el fichero se puede ver que las restricciones de reloj están comentadas porque no se usan. 
En nuestro caso se tiene sw y led. Un ejemplo de conexión sería el siguiente: 

**set_property PACKAGE_PIN U9 [get_ports {sw[0]}]**

**set_property IOSTANDARD LVCMOS33 [get_ports {sw[0]}]**

Podemos ver que el sw[0] se conecta al pin U9. Y el estandar de corriente es el LVCMOS33

Y los led de salida, un ejemplo de conexión sería el siguiente: 

**##Bank = 34, Pin name = IO_L24P_T3_34, Sch name = LED2**

**set_property PACKAGE_PIN R8 [get_ports {led[2]}]**

**set_property IOSTANDARD LVCMOS33 [get_ports {led[2]}]**

Se puede observar que el led[2] se asigna al pin R8. Y el estandar de corriente es LVCMOS33.

Es importante destacar que como es un circuito combinacional el reloj no se necesita, por lo que se deja comentado. 

## Después de sintetizar
Realizada la síntesis, en Vivado, **Open Elaborated Design** para ver si realmente se implementa los que se espera. 

Se puede observar el diseño generado por la herramienta después de la síntesis: 

 ![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/dise%C3%B1o_elaborado_sumador.PNG)

## Mapeo de recursos en la FPGA: 
Inicialmente la herramienta posiciona el diseño en los recursos de la FPGA. La implementación de los recursos en la FPGA deben estar cerca unos de otros por temas integridad de señal. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Mapeo%20de%20recursos.PNG)

## Generado el Bitstream
Visualizar donde se han mapeado los recursos en la FPGA. 
Si se hace zoom se pueden ver los recursos lógicos!! 

## Hardware Manager
Aquí se debe tener la placa conectada y se programa el device con el fichero.bit