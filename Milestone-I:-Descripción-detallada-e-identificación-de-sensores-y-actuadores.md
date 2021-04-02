Realizamos reuniones durante Semana Santa para empezar a dar forma al proyecto. Aquí se recogen los apartados de la tarea _Descripción detallada e identificación de sensores y actuadores_ de forma simultánea.
***
## Identificación de los problemas a resolver y descripción de sensores y actuadores
Planteamos los problemas a resolver por distintas partes del proyecto
### Robot
* Intentaremos conectar el Arduino al ordenador por Bluetooth
  * @luc-39 se encarga del código en el Arduino. 
    * Para poder conectar el software de Arduino con la placa que se encontrará en el robot es necesario usar un módulo bluetooth HC-05 que se encontrará en la protoboard. Además será necesario hacer uso de la librería `SoftwareSerial.h`. 
    * El esquema aproximado de la protoboard con el módulo bluetooth HC-05 sería el siguiente: ![](https://www.geekfactory.mx/wp-content/uploads/2016/06/Programacion_inalambrica_de_Arduino_por_Bluetooth-768x578.jpg)
      > Anotación: Es necesario que la resistencia esté ya que del pin TX salen 5V y el módulo bluetooth HC-05 admite un voltaje más bajo, unos 3,3V.
    * Para poder configurar el módulo bluetooth se utilizan los comados 'AT':
      * 'AT+NAME'. Se define el nombre del dispositivo.
      * 'AT+PSWD'. Se define la contraseña (PIN) del módulo bluetooth para cuando nos queramos conectar con el bluetooth.
      * 'AT+UART'. Sirve para los parámetros de la comunicación, como la velocidad. 
      * 'AT+ROLE'. Se utiliza para indicar el rol del módulo: si es un 0 su rol es el de esclavo (recibe los datos del maestro) y si es un 1 su rol es el de maestro (envía los datos al esclavo).
      * 'AT+ORGL'. Restaura los valores de fábrica.
      * 'AT+RESET'. Vuelve al modo usuario. Sirve para salir del modo de configuración.
     * Estos comandos se pueden usar de dos formas:
       * 'COMANDO?'. Lectura del valor, no lo modifica.
       * 'COMANDO='. Asigna un valor al comando.
    * Para poder usar estos comandos es necesario primero que el módulo bluetooth esté en modo configuración. Para ello hay que presionar durante los cinco primeros segundos de encendido el botón que tiene el módulo bluetooth hasta que los leds estén parpadeando de forma lenta, si parpadean rápido quiere decir que se encuentra en modo usuario.
    * Una vez subido el programa del bluetooth a la placa Arduino es necesario abrir el monitor serial y verificar la configuración de este: habilitar autoscroll, habilitar Ambos NL & CR en los ajustes de línea y ajustar la velocidad a 9600 baudios. Una vez hecho esto se puede empezar a configurar el módulo bluetooth con los comando 'AT' escribiéndolos en el monitor serial. Una vez finalizado el proceso de configuración se introduce el comando 'AT+RESET' para salir al modo usuario y poder emparejarlo mediante bluetooth.
    * Programa básico del módulo bluetooth:
      > ![](https://github.com/aigora/twIA_2021-carmap_chikito/blob/master/Images/Programa%20m%C3%B3dulo%20bluetooth.PNG)

  * @Celia-t22 se encarga de la parte del código en el PC
Se intentará encontrar código en Internet que realice las funciones y un pequeño código de muestra que confirme el funcionamiento. No obstante, no se exige, ya que hay que definir si realmente es factible. No definimos sensores y actuadores para esta parte del proyecto de momento.
  * Queda realizar el control de motores, pero por motivos personales del grupo se pospone para cuando nos reagrupemos. Estos sí serán actuadores.
  * Se pueden incluir sensores como opto acopladores para monitorizar el giro de las ruedas.

>Para completar la información relacionada con el robot se utilizará el [pdf](https://moodle.upm.es/titulaciones/oficiales/pluginfile.php/9266173/mod_resource/content/1/Comunicaci%C3%B3n_Bluetooth_Arduino_PC.pdf) de moodle sobre la comunicación con Arduino y PC mediante bluetooth y la [página web](https://geekytheory.com/como-usar-arduino-y-cplusplus) sobre cómo usar Arduino y C++.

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

***
