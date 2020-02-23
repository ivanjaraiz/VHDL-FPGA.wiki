Este proyecto se realiza en Vivado 2015.4. 
Lo fichero principales que componen el proyecto son:

Descripción hardware de sumador en vhdl  
* **adder.vhd**

Fichero de restricciones de diseño
* **adder.sdc**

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
La arquitectura está formada por el sumador de N bits. 
`architecture funcional of add_n is
	signal long_a, long_b, long_carry, long_s: std_logic_vector(n downto 0);
begin
	long_a <= '0'&a; long_b <= '0'&b;
	long_carry <= conv_std_logic_vector(0,n)&c_in;
	long_s <= long_a + long_b + long_carry;
	s <= long_s(n-1 downto 0);
	c_out <= long_s(n);
end funcional;`


Además se añade otra entidad. 
