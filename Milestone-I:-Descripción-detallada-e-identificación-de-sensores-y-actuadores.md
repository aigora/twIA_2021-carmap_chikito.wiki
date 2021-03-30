Realizamos reuniones durante Semana Santa para empezar a dar forma al proyecto. Aquí se recogen los apartados de la tarea _Descripción detallada e identificación de sensores y actuadores_ de forma simultánea.
***
## Identificación de los problemas a resolver y descripción de sensores y actuadores
Planteamos los problemas a resolver por distintas partes del proyecto
### Robot
* Intentaremos conectar el Arduino al ordenador por Bluetooth
  * @luc-39 se encarga del código en el Arduino
  * @Celia-t22 se encarga de la parte del código en el PC
Se intentará encontrar código en Internet que realice las funciones y un pequeño código de muestra que confirme el funcionamiento. No obstante, no se exige, ya que hay que definir si realmente es factible. No definimos sensores y actuadores para esta parte del proyecto de momento.
  * Queda realizar el control de motores, pero por motivos personales del grupo se pospone para cuando nos reagrupemos. Estos sí serán actuadores.
  * Se pueden incluir sensores como opto acopladores para monitorizar el giro de las ruedas
### Mapeador
Tras una profunda lluvia de ideas se asignan las siguientes tareas:
* Añadir función que calcule ángulo entre 2 vectores en vector.* para @Fer014
* Maquetar una librería con propiedades del robot, de forma genérica, para alterarlas de forma más cómoda. Para @Fer014
* Empezar con la entrada de comandos desde el teclado, que realizará @luisrubio27 con ayuda de la librería `time.h`
  * Se crearán vectores que se añaden a un array
  * Estos vectores dependerán de la tecla; la dimensión del array, del tiempo presionado
    * _Sidenote_: Sólo las teclas asociadas al movimiento (posición) del robot responden continuamente al mantenerse presionadas; en este proceso entran los vectores de posición y el tiempo total en el que la tecla se mantiene pulsada.
Por tanto, los sensores serán el teclado del PC y el teclado de macros. No habrán actuadores _per se_, pero sí operaciones con los vectores y salida por la consola.

Queda constancia de dos ideas que por su complejidad se posponen a otro momento del desarrollo:
* Que el array de vectores sea dinámico 
* Que se escriban en un fichero (un tipo de actuador)
### Teclado de macros
* Coincidimos en que esta parte de momento tiene que ser sencilla, implementando solo entradas digitales (i.e. pulsadores) y que simulen botones del teclado. Desarrollándose por @amelie-nader-prieto.
* En el futuro se podrá utilizar un joystick para el control del robot, pero habrá que replantear el protocolo de comunicación
  * Sidenote: de momento se usa la `Keyboard.h` de Arduino, que a su vez utiliza la `HID.h`. Esto implica que simula las pulsaciones de un teclado comunicándose con el ordenador, es decir, la comunicación no permite enviar comandos complejos de momento.
Los sensores son los pulsadores del teclado y el actuador es la comunicación con el ordenador.
