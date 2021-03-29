Definimos las magnitudes que se deben medir y las acciones que resultan. Esto es el último apartado de la tarea detallada en [la página anterior](https://github.com/aigora/twIA_2021-carmap_chikito/wiki/Milestone-I:-Descripci%C3%B3n-detallada-e-identificaci%C3%B3n-de-sensores-y-actuadores).
***
### Teclado de Macros
* Hemos concretado que el teclado funciona como un sensor para señales digitales y analógicas; pero lectura de estas últimas se ignorará por ahora.
* Los datos que entran en el teclado son señales digitales; su transmisión al programa principal se codificará con comandos de __Keyboard.h__.
### Mapeador
* El programa recibe los datos digitales del teclado y realiza con ellos las funciones correspondientes.
* Se realizará un bucle switch/case con los comandos correspondientes a las teclas que realizan las funciones más básicas del robot (la tecla de encendido y de cambio de perfiles)
* A partir de las coordenadas se genera un _array_ de los vectores de posición del robot.
### Robot
* Las variables y/o constantes necesarias serán manejadas en la librería de propiedades del robot.
    * En los inicios del proyecto se planteó crear una estructura asociada al robot con únicamente tres variables distintas, pero decidimos posponer la definición de una estructura para otro momento.

Coincidimos en que las especificaciones en el modo en que los valores obtenidos son almacenados y transmitidos entre las partes del proyecto, empleando ficheros y definiendo _arrays_ numéricos (matrices) y vectores de estructuras se deja para fases más avanzadas; sin embargo tenemos una idea de los datos que es crucial manejar en el programa para que este pueda realizar su objetivo;
- Posición en el espacio expresada en coordenadas polares;
    - Posición
    - Ángulo en radianes
- Velocidad de movimiento
    - Falta concretar las componentes y si habrá aceleración