Definimos las magnitudes que se deben medir y las acciones que resultan. _Esto es el último apartado de la tarea detallada en la [página anterior](https://github.com/aigora/twIA_2021-carmap_chikito/wiki/Milestone-I:-Descripci%C3%B3n-detallada-e-identificaci%C3%B3n-de-sensores-y-actuadores)._
***
Las entradas y salidas de datos se han redactado como una sucesión _lineal_ entre las distintas partes del proyecto.
### Teclado de Macros
* El HID o teclado de macros es donde se reciben inicialmente las señales a partir de las cuales el programa principal realizará sus procesos.
* Hemos concretado que el teclado funciona como un sensor para señales digitales y analógicas; pero lectura de estas últimas se aplazará por ahora.
* Los datos que entran en el teclado son señales digitales; su transmisión al programa principal se codificará con comandos de __Keyboard.h__.
* Se utiliza un controlador 32u4 para el teclado.

Tanto la lectura en teclado como la emisión del resultado al programa principal se realiza con operaciones por ahora __muy sencillas__ codificadas en el teclado. Dentro del mapeador estarán preparadas las bibliotecas y funciones más complejas que se ocupan de relacionar las señales recibidas del teclado con los comandos del robot (biblioteca de operaciones con vectores, biblioteca de propiedades del robot).
### Mapeador
* El programa recibe los datos digitales del teclado y realiza con ellos las funciones correspondientes.
* Se realizará un bucle switch/case con los comandos correspondientes a las teclas que realizan las funciones más básicas del robot (la tecla de encendido y de cambio de perfiles)
* A partir de las coordenadas se genera un _array_ de los vectores de posición del robot.
### Robot
* Las variables y/o constantes necesarias serán manejadas en la librería de propiedades del robot localizada en el mapeador.
    * En los inicios del proyecto se planteó crear una estructura asociada al robot (_template_ del robot) con únicamente tres variables distintas, pero decidimos posponer la definición de una estructura para otro momento.
* La conexión entre el robot y el ordenador será inalámbrica (_Bluetooth_).
* El robot funciona con una Arduino UNO Rev3 y la conexión Bluetooth con HC-05;

Coincidimos en que las especificaciones en el modo en que los valores obtenidos son almacenados y transmitidos entre las partes del proyecto, empleando ficheros y definiendo _arrays_ numéricos (matrices) y vectores de estructuras se deja para fases más avanzadas; sin embargo tenemos una idea de los datos que es crucial manejar en el programa para que este pueda realizar su objetivo.
* Posición en el espacio expresada en coordenadas cartesianas
    * Posición
    * Rotación: ángulo en radianes o vector dirección
* Velocidad de movimiento
    * Falta concretar las componentes y si habrá aceleración

Ahora bien, la salida se hace por un par de motores. Estos se controlan mediante dos circuitos integrados [LB1641](https://www.alldatasheet.com/datasheet-pdf/pdf/439406/SANYO/LB1641.html), unos drivers bidireccionales que se controlan mediante dos pines digitales cada uno.
