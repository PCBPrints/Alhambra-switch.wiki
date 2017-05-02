![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-01.jpg)

# Repositorio

[Github repo](https://github.com/PCBPrints/Alhambra-switch)

# Introducción

**Placa periférica** para la tarjeta [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki). Es un **interruptor** que envía un **0** (gnd) o un **1** (vcc) según la posición en la que se encuentre. El PCB de la placa es **imprimible** con una impresora 3D, de manera que podemos tener todas las que queramos. Sólo hay que comprar los componentes y soldarlos

![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-02.jpg)

La *Alhambra-switch* se enchufa a cualquiera de los **conectores macho de 3 pines** que tienen las 20 entradas/salidas de la [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)

![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-03.png)

El PCB está diseñado con la herramienta libre [FreeCAD](https://www.freecadweb.org/), y las fuentes están disponibles para que se puedan realizar las modificaciones que se quieran

## Esquema

![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-04.png)

Las señales **S**, **V**, **G** son las que se tienen acceso en los conectores macho de 3 pines de la Icezum Alhambra:
* **S**: Señal. Pin de la FPGA
* **V**: VCC. Alimentación de 5V
* **G**: GND. Masa

El switch conecta masa (G) con S cuando el interruptor está en posición 0, y la alimentación (VCC) con S cuando está en posición 1

## Listado de materiales

| Componente | Descripción |
|------------|--------------|
| [[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/slide-sw-spdt.png|width=300px]] | **Conmutador pequeño**, deslizante y pasante, de 2.54mm de paso
| [[https://github.com/PCBPrints/Alhambra-button/raw/master/wiki/Alhambra-button-component-02.png|width=300px]] | **Conector acodado de 3 pines**. Paso 2.54mm. Pasante

## Probando el switch

Para probar la Alhambra-switch, la conectamos al **pin D13** de la Icezum Alhambra

![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-05.jpg)

Abrimos este [ejemplo de prueba](https://github.com/PCBPrints/Alhambra-switch/raw/master/test/Alhambra-switch-test.ice) con el [Icestudio 0.3](https://github.com/FPGAwars/icestudio).  Es una prueba "hola mundo" en la que están los 4 leds impares encendidos. Cuando se desliza el switch se activan otros 4

![](https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-06.png)

Lo sintetizamos y descargamos en la Icezum Alhambra

## Montaje de la Alhambra Switch

El montaje es similar al del [PCB Imprimible Hola Mundo](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo#instrucciones-de-montaje), pero con otros componentes

### Paso 1: Materiales necesarios

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-01.jpg|width=500px]]

Conseguir todos los materiales necesarios:

* PCB de la Alhambra-switch, impreso en 3D
* Una chincheta
* Un micro interruptor deslizante, de 2.54mm de paso y dos posiciones
* Un conector acodado de 3 pines, de 2.54mm de paso

**Parámetros** usados en las pruebas de impresión de la placa:
* **Altura de capa**: 0.2mm
* **Velocidad**: 40mm/s (Al ser una pieza pequeña, mejor que vaya lento)
* **Laminador**: Cura 2.4.0
* **Impresora**: Prusa i3
* **Tiempo total de impresión**: 10 minutos

### Paso 2: Repasar los taladros con la chincheta

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-02.jpg|width=500px]]

Si observamos la **placa** impresa por la **parte inferior**, vemos la **canaleta** pero **no los taladros**. Esto es porque hay una capa muy fina de plástico (0.2mm) necesaria para que la canaleta se imprima bien. Usaremos una **chincheta** para **repasar estos taladros**

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-03.jpg|width=500px]]

Introducimos la **chicheta** por los **taladros de la parte superior** y presionamos ligeramente hasta que atraviese la capa de plástico y aparezca por la **parte inferior**

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-04.jpg|witdh=500px]]

Repetimos la operación con los **6 taladros** que hay. Todos se deben ver desde la parte inferior

### Paso 3: Insertar el conector de 3 pines

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-05.jpg|witdh=500px]]

Meter el conector acodado de 3 pines. Los 3 pines asomarán por la parte inferior

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-06.jpg|width=500px]]

Para que sea más fácil poner los cables, y evitar que se salga, estañeamos las tres pines

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-07.jpg|width=500px]]

### Paso 5: Insertar el interruptor

**Colocamos el interruptor** como se muestra en la foto

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-08.jpg|width=500px]]

**Doblamos las patas inferiores** para que apunten como se indica en la foto. Usamos unos alicates de punta fina

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-09.jpg|width=500px]]

**Estañeamos las patas** para que sea más fácil soldar los cables en el siguiente paso, y para que el interruptor no se mueva

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-10.jpg|width=500px]]

### Paso 6: Realizar las conexiones

Para hacer las conexiones podemos utilizar **cables finos** o **patas de resistencias cortadas**. Empezamos conectando la señal **S**, que se suelda a la pata central del interruptor

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-11.jpg|width=500px]]

Seguimos soldando la señal **G**, que une el otro extremo del conector con la pata delantera del interruptor

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-12.jpg|width=500px]]

Por último soldamos la señal **V**. Es necesario usar un cable porque tiene que pasar por encima del cable anterior, y de esta forma no se producen cortocircuitos

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-13.jpg|width=500px]]

### Paso 7: ¡Placa lista!

¡Ya tenemos la placa Lista para probar! Conectarla a la Icezum Alhambra. Seguir [las instrucciones para probarla](https://github.com/PCBPrints/Alhambra-switch/wiki#probando-el-switch)

[[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-mouting-14.jpg|width=500px]]


## Descargas

| Fichero       | Descripción |
| ------------- |-------------|
| [Alhambra-switch.fcstd](https://github.com/PCBPrints/Alhambra-switch/raw/master/Alhambra-switch.fcstd) | PCB. Fichero fuente en **FreeCAD**  |
| [Alhambra-switch.stl](https://github.com/PCBPrints/Alhambra-switch/raw/master/stl/Alhambra-switch.stl) | PCB. Fichero para imprimir. **STL** |
| [Alhambra-switch.step](https://github.com/PCBPrints/Alhambra-switch/raw/master/step/Alhambra-switch.step) |  PCB. Fichero en **STEP** |
| [Alhambra-switch-test.ice](https://github.com/PCBPrints/Alhambra-switch/raw/master/test/Alhambra-switch-test.ice) | Ejemplo de pruebas1 : Con el botón apretado se encienden los leds 0 a 3. Al soltarse se iluminan del 4 al 7 |

## Fotos

| [Album de fotos en Google](https://goo.gl/photos/j1AjSFNDYqhZvCAN7)   |           |
|------------|----------|
| [[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-07.jpg|width=300px]]     | [[https://github.com/PCBPrints/Alhambra-switch/raw/master/wiki/Alhambra-switch-08.jpg|width=300px]] | 

## Autor
[Juan González Gómez](https://github.com/Obijuan) (Obijuan)
## Licencia

![](https://github.com/FPGAwars/alhambra-led/raw/master/wiki/attribution-share-alike-creative-commons-license.png)

Licensed under a  [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

## Enlaces
* [Pieza en Youmagine](https://github.com/PCBPrints/Alhambra-button/wiki)
* [Freecad](http://www.freecadweb.org/)
* [PCB imprimible "hola mundo"](https://github.com/Obijuan/3D-parts/wiki/PCB-Led-hola-mundo)
* [PCBprint Alhambra-led](https://github.com/FPGAwars/alhambra-led/wiki)
* [PCBprint Alhambra-button](https://github.com/PCBPrints/Alhambra-button/wiki)
* [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Icestudio](https://github.com/FPGAwars/icestudio)
* [Scadboard](https://scadboard.wordpress.com/)

## Noticias
* **02/Mayo/2017**: Documentada la Alhambra-switch en la wiki



