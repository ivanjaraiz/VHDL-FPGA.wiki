La DO-254 es una importante certificación para sistemas críticos en sector defensa y aviónica. 
Existen plantillas, planes y checklists para llevarla a cabo. 

Una de las empresas importantes sobre cómo aplicar la DO-254 es Afuzion. 
Por otro lado, HDL Design House es una compañía capacitada para la certificación en hardware complejo como son FPGAs, SoC, ect. Además es una compañía abalada por ARM. Tiene centros en Serbia y Crecia. 
 
# SOBRE DO-254: 
1. DAL C en DO-254 es similar a DAL C in DO-178C. 
Mucha gente piensa que la DO-254 es una copia de la DO-178C. True. 

2. DO-330 (una de las cuadro herramientas importantes) Tool Qual debe ser usado para DO-254. 

3. DAL A CEH (Complex Electronic Hardware) development is sobre el 10% mas cara que DAL B.
 
4. DO-254 provee una definición concisa de "Complejo" vs "Simple".
 
5. El testeo hardware por la DO-254 se debe repetir para el test de Sistema. 

6. La sintesís hardware y el place/route tools (partes muy importantes sobre el desarrollo hardware) esta normalmente cualificado. 

***

Título Oficial: Guía de diseño seguro para hardware electrónico en avión.  
*Diferente a DO-178, no especifica los criterios de los 71 objetivos, pero 
   * DAL A/B = WhiteBox  
   * DAL C/D = Black-box
* No hay una receta clara, es decir, se sugiere lo que hacer, pero no cómo. 
* Parte del ecosistema de desarrollo de aviónica inclue ARP-4754A&4741. 
* Via plans/checklists

***

## Ciclo de vida de diseño hardware DO-254

Para entender el ciclo de vida de un diseño hardware basado en la DO-254 se divide en varias secciones, las cuales se muestras a continuación. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/cicloVidaHardware.png)

Como se ve en el diagrama el proceso de diseño hardware se divide en cinco bloques, lo cuales se describen a continuación. 
Es importante destacar que pueden salir requisitos derivados de cada uno de los bloques. 

* En primer lugar se realiza la captura de requisitos. 
* En segundo lugar se realiza un diseño conceptual, con interfaces hardware. 
* En tercer lugar el diseño detallado. 
* En cuarto lugar la implementación. 
* y por último, la transición a producción (Fiable, consistente.. )

***
Reference al ecosistema de desarrollo en aviónica se muestra el siguiente diagrama de bloques: 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/EcosistemaAvionica.png)

Tenemos la arquitectura, en ella debemos preguntarnos: 
¿cuanta redundancia tenemos?
¿Cuanto hardware tenemos para monitorizar?
Es importante revisar todos los aspectos relacionados con la fiabilidad en niveles críticos. Tenemos diferentes niveles como son A, B, C ,D depedientes de la probabilidad de fallo. 

Por otro lado, tenemos ARP4754, que no lleva a la siguiente preguntas: 
¿Cúal es el sistema realizado? Lo que sería la caja negra. 

Este sistema tendra un software (DO-178C) y un hardware DO-254 dentro del sistema.  

Es importante destacar, los feedback loop necesarios. Lo cuales se marcan en rojo a continuación: 
 
![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/feedback.png)

Es importante destacar que después de una implementación software o hardware es necesario realizar evaluaciónes de seguridad para tener calidad, fiabilidad una buena integración del sistema y para ser honestos cumplir con el desarrollo del ecosistema. 


***

## Scope de DO-254

Dentro de una caja negra existen diferentes dispositivos complejos a nivel hardware y software. Respecto al nivel hardware se pueden dividir en dispositivos lógicos programables (PLD), ASIC, y FPGAs. Respecto a la parte software están lo procesadores donde se incluye los BSP, RTOS, AppSW, Drivers, MAth.. Dependiendo de la parte en cuestión se aplica la DO-254 o la DO-178C.

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/Scope_Do-254.png)

Alimentación, tarjetas de circuites, montaje (assembly), software and hardware como son los Silicon, es decir, el hardware físico. Sabemos que en DAL-A/B tenemos caja blanca sobre el Silicon, es decir, el hardware complejo donde hay que tener en cuenta todas las entradas y salidas. Tenemos que ver cuales son los test a realizar. Se necesitan procesos para realizar las pruebas al hardware. 

***

## ¿Qué es el diseño conceptual?
Para responder a esta pregunta hay que tener en cuenta los requisitos hardware, y el diseño detallado, ya que el diseño conceptual es una relación de ambos, es decir, **HW Rqmts & Detailed Design = Conceptual Design**

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/dise%C3%B1o_conceptual.png)

Se necesita revisar los requisitos, diseño , concepto y detalles del diseño.
Es importante decir que se necesitan los requisitos para realizar el diseño. Los requisitos son los inputs del proceso. 

Para la evaluación de procesos en DO-254 tener en cuenta dos cosas: 
* Asegurar que los ingenieros tengan Plans, Standards, Checklist correctas. 
* Asegurar que los proyectos cumplen los Plans, Standards, Checklist con DO-254. 

***

## La Ruta para realizar la ingeniería optima con DO-254

Inicialmente hay una fase de planificación, la cual se divide en: 
1. Evaluación de seguridad y Requisitos.
2. Inicialización de QA/PA.
3. Requisitos de Sistema.  (IBM Rationals DOORs) BlackBox  4751,4754
4. Planes de desarrollo, Standards , checklist. 
5. Desarrollo de trazabilidad (TRAC software) (Requisitos de seguridad, de sistema)
6. Implementación CM (Congiguration Managment)

**7. SOI#1**

8. HW Rqmts --- Verificación&Validación
9. Diseño Conceptual --- Verificación&Validación 
10. Detalles de diseño --- Verificación&Validación
11. Código & Lógica --- Verificación&Validación

**12. SOI#2**

13. Integración --- Verificación&Validación. 

**14. SOI#3**

15. Revisión de conformidad. 

**16. SOI#4**

17. Certificación. 


***
**Tres procesos clave DO-254**
* Procesos de planificación (Inicial). 
* Procesos de desarrollo (después de la planificación). diseño conceptual, diseño detallado, implementación. 
* Procesos de correcciones (continuos a través del proceso). Validación, verificación. 

![](https://github.com/ivanjaraiz/VHDL-FPGA/blob/master/Imagenes/procesos_clave_do254.png)


**Ejemplo: Revisión de lógica "Criterios de transición". **

1. Código fuente de lógica (vhdl, verilog) (Vivado, Quartus)
2. Checklist de revisión de lógica (testbench y herramientas.. ) (ModelSim, ghdl, Vivado Simulator)
3. Lógica estandar. (Síntesis)
4. Diseño hardware. (References Design Xilinx en Doc.Navigator and others..)
5. Requisitos hardware.(IBM Rationals DOORs)
6. Matriz de trazabilidad de requisitos. (excel en Sa..)

**TRANSICIÓN**

1. Checklist completada
2. Acciones en items&Defects. 


***
## Pirámide de verificación

* Análisis     (+)
* Test       (++)
* Revisiones (+++)

De manera que se tiene: 

Verificación = Revisión + Tests&Análisis

***

**¿Qué se revisa?**

* Planes y Estandares. 
* Requisitos. 
* Diseño Conceptual y Detallado. 
* Lógica
* Test/Resultados. 
* Trazabilidad. 
* Reporte de problemas y correciones. 
* Ect. 

***

**¿Que se testea?**

* Implementación vs Especificación. 
  - Requisitos. 
  - Hardware CEH Logic (DAL A & DAL B). En estas certificaciones se prueba todo. 

***

**Mejores prácticas y verificación DO-254 **





