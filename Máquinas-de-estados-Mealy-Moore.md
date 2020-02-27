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

**Detector de secuencia 011 con dos procesos**

El detector de secuencia recibe una entrada de datos X, que es la que se evalua si cumple o no la secuencia que estamos buscando. Cuando se cumpla, la salida se activa. Además tenemos como entradas una señal de sincronización y una señal de reset para colocarse en el instante inicial o estado conocido. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Detector_Secuencia_011.png)

Para la implementación se usará una máquina de estados, con estados S0, S1 y S2. Cuando esta inicia, se hace reset, arranca en el estado 0. Y cuando vienen entrada, dependiendo del valor se queda en estado S0 o pasa a estado S1. 

* Si la entrada X vale '0' del estado S0 pasa al estado S1 y la salida vale '0' (transición 0/0). Si estando en el estado S0 recibe en X un '1' se queda en el estado S0 y la salida vale '0'. 

* Si está el estado S1 y recibe desde X un '0' se queda en el mismo estado, y la salida vale '0'. Si recibe en la entrada X un '1' pasa al estado S2 y la salida vale '0'. 

* Si está en el estado S2 y recibe entrada X '0' pasa al estado S1 y la salida vale '0'. Y si está en el estado S2 y recibe entrada '1' acaba de detectar la secuencia, entonces genera un valor de salida Y '1', notificando que ha detectado la secuencia y pasa al estado inicial S0. 


El código VHDL que tiene dos procesos, se encargará, por una parte de la actualización del estado, que es el proceso asociado a los cambios de estado y relacionados con la memoria (registro). 

A continuación se muestra el diagrama conceptual de la máquina: 
![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/MapaConceptual_MaquinaMealy.png)

A continuación el código vhdl: [Detector_Secuencia_mealy](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/detector_secuencia_011_mealy.vhd)


***
## Detector de secuencia 011 con máquina de moore

En este caso la máquina se implementa con 3 procesos. 
Por un lado, se tiene el diagrama de estados de la máquina del detector de secuencia, a continuación se muestra: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/DetectorDeSecuenciaMaquiaMoore.PNG)

Los estados tienen asociada directamente la salida al estado y las transiciones dependen del valor de la entrada. 
En este caso, se tiene un estado más, luego se modela adecuadamente dentro del código vhdl. 

La entidad es la misma que en caso de la máquina de mealy, tiene misma entradas y salidas. 

Se tienen tres procesos: 
* El primer proceso es síncrono, depende de clk y reset. 
* El segundo proceso depende de la entrada y el estado presente. 
* El tercer proceso depende, exclusivamente del estado presente. 

Se declara un tipo enumerado llamado estados, que contiene S0, S1, S2 y S3. 
La señales ns, ps se declaran igual. 

La implementación se adjunta aquí: [detector](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/BloquesLogicos/detector_secuencia_011_moore.vhd)


***
## Simulación máquina de estados Mealy con ModelSim. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Simulaci%C3%B3nMaquinaMealy.PNG)

Importante, la posición de los paramétros en el DUT del testbench debe ser la misma que la entidad. Para que coicida la señal con el nombre de la señal. 
