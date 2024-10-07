# Integrantes
* Juan Sebastián Pardo Parra - Ingeniería Informática - 242707 
* Juanita Sarmiento Cortes - Ingeniería Informática - 244029
* Juan Manuel Parrado Gomez - Ingeniería Informática - 236761

# Contenido
1. [Introducción](https://github.com/juanitasarco/Parcial-II/wiki#introducci%C3%B3n)
2. [Validación del diseño en CoDeSys](https://github.com/juanitasarco/Parcial-II/wiki#validaci%C3%B3n-del-dise%C3%B1o-en-codesys)
3. [Validación del diseño en OpenPLC](https://github.com/juanitasarco/Parcial-II/wiki#validaci%C3%B3n-del-dise%C3%B1o-en-openplc)
4. [Prototipado del proceso](https://github.com/juanitasarco/Parcial-II/wiki#prototipado-del-proceso)


# Introducción
AgroSurcos S.A., una empresa agrícola líder en el municipio de Chía, enfrenta el desafío de garantizar la sostenibilidad de sus operaciones en un contexto de creciente escasez hídrica. Actualmente, el proceso de riego por surcos, esencial para el cultivo de hortalizas, se basa en un sistema manual que presenta limitaciones en términos de eficiencia y precisión.

Ante este panorama, AgroSurcos S.A. ha encomendado a nuestro equipo la tarea de diseñar e implementar un sistema de riego automatizado. El objetivo principal es optimizar el uso del agua, reduciendo el consumo en un 20% y mejorando la eficiencia del proceso. A través de la integración de PLC, sensores y actuadores, se busca lograr un control preciso del flujo de agua, garantizando que los cultivos reciban la cantidad exacta requerida en cada momento.

Este informe técnico detalla el diseño, implementación y puesta en marcha de la solución automatizada, incluyendo la selección de componentes, la programación del PLC en lenguaje LADDER y el desarrollo de una interfaz HMI intuitiva en CODESYS. Además, se presentan los resultados obtenidos en términos de ahorro de agua, aumento de la productividad y mejora de la calidad de los cultivos.

# Validación del diseño en CoDeSys
## Análisis del problema
En este sistema, estamos gestionando el flujo de agua en un entorno que involucra el nivel de un río y la apertura/cierre de puertas controladas por motores. El sistema cuenta con 4 entradas y 2 salidas, las cuales interactúan para asegurar que las puertas se abran o cierren de manera adecuada según las condiciones del entorno. A continuación, detallamos las entradas y salidas del sistema:

**Entradas**
* Botón de Acción: Es la entrada manual que permite al operador iniciar el proceso. Este botón funciona como una señal de activación que puede desencadenar el ciclo de control del sistema.

* Sensor de Surco A: Detecta si el agua ha alcanzado un cierto nivel en un surco. Este sensor ayuda a determinar si es necesario abrir o cerrar las puertas para controlar el flujo de agua.

* Sensor de Surco B: El sensor del surco B tiene una función similar al sensor A, pero está ubicado en otro surco del sistema. Detecta la presencia o ausencia de agua en ese área. La comparación entre los sensores A y B puede ser utilizada para realizar ajustes en las puertas y asegurar que el agua se distribuya de manera equilibrada entre ambos surcos.

* Nivel del Río: El sensor de nivel del río es una entrada clave en el sistema. Si el sensor se encuentra activado, se permite la operación del sistema de compuertas, mientras que si el nivel es inferior, se evita la operación para proteger el sistema y asegurar un flujo adecuado.

**Salidas**
* Motor para Apertura de compuerta A: Este motor controla la apertura de la puerta en el canal A. Si las condiciones lo permiten, es decir, si el nivel del río es suficiente y el sensor de surco esta desactivado, el motor se activará para abrir la puerta. Su operación está condicionada por las entradas descritas anteriormente, lo que garantiza que la puerta solo se abra cuando es seguro y necesario.

* Motor para Apertura de compuerta B: Similar al motor de la puerta A, este motor controla la apertura de la puerta en el canal B. Funciona bajo las mismas condiciones lógicas.

## Lógica del Sistema

La lógica del sistema implica un temporizador encaragado del lleando de los surcos, funcionando únicamente con base al tiempo. Sin embargo, cuando se presentan cambios como el nivel del rio o de los surcos el sistema se cierra automáticamente.


## Diseño del Diagrama Ladder en CoDeSys

En el diseño del diagrama Ladder, se consideraron tanto las variables de entrada y salida previamente definidas como el uso de variables internas para gestionar la lógica de control.
Se implementaron variables internas, tales como:
* Variables de control de temporización: Estas variables internas gestionaron el tiempo que los motores permanecen encendidos al abrir o cerrar las compuertas.
* Variables de estado: Controlaron las condiciones lógicas para verificar si los sensores de los surcos y el nivel del río cumplían con los requisitos para activar las compuertas.

**Implementación de Temporizadores**

Para asegurar que los motores de las puertas funcionaran por un tiempo determinado y no de manera indefinida, se empleó un Timer de tipo TP (Temporizador de Pulso). Este temporizador tiene dos entradas principales:

**IN:** La condición que activa el temporizador, en este caso, vinculada al Botón de Acción o a la señal proveniente del sensor de nivel del río.
**TP:** Define el tiempo durante el cual los motores deben funcionar para abrir o cerrar las compuertas, asegurando que estas operaciones se realicen de manera controlada.

El temporizador TP se configuró para generar un pulso que activara los motores durante el tiempo establecido. Si durante ese tiempo no se cumplen las condiciones (por ejemplo, el nivel del río baja o los surcos no detectan agua), el sistema detiene el funcionamiento de los motores automáticamente al expirar el tiempo.

![image](https://github.com/user-attachments/assets/494807af-883b-4cde-84f3-6ff2345935a6)

El resultado para el diagrama Ladder en CoDeSys presenta el desarrollo de la solución basado en tiempo.

## HMI en CoDeSys

Posteriormente, esta lógica fue integrada en un HMI (Human-Machine Interface), donde se implementaron elementos gráficos como indicadores de luz, botones y interruptores de palanca. Estos componentes permitieron una simulación interactiva del sistema, demostrando el funcionamiento del control de las compuertas y el comportamiento de los motores, brindando una interfaz visual intuitiva para el monitoreo y operación del sistema.

![image](https://github.com/user-attachments/assets/6535f348-bd0d-499d-a38b-ddf6697940ac)

# Validación del diseño en OpenPLC
## Lógica del Sistema
Para este proyecto, reutilizamos las variables que habíamos diseñado previamente en el proceso de validación con CodeSys. Luego, las vinculamos con los pines respectivos del Arduino Mega, que representan nuestros sensores y actuadores. Fue necesario agregar variables adicionales para gestionar los tiempos de los motores y garantizar el correcto funcionamiento del flujo del sistema. Estas variables no son entradas o salidas físicas del sistema, pero son útiles para cambiar estados entre líneas de código. 

![image](https://github.com/user-attachments/assets/317dc352-f242-4b59-b60d-17ee9fabe8bb)

La migración de CodeSys a OpenPLC fue bastante sencilla porque, desde la primera implementación, la programación en Ladder se orientó a que funcionara en los actuadores. Esto facilitó mucho el proceso. 

Sin embargo, notamos algunas diferencias en el funcionamiento de los bloques TON y TP entre CodeSys y OpenPLC. Para lograr que funcionaran correctamente, tuvimos que investigar en foros, videos en otros idiomas y otros recursos, ya que no encontramos una documentación oficial clara sobre estas herramientas. A pesar de esto, logramos entender su funcionamiento e implementarlos en nuestro programa. 

### Enlaces útiles: 

* [Timers and Counters | OpenPLC | PLC](https://youtube.com/) (YouTube) 

* [Instrucción TON o Timer On Delay - Programación en PLC](https://germanmadrid.com/) (German Madrid) 

* [Timers in PLC Programming](https://plcacademy.com/) (PLC Academy)

### Desafíos y Soluciones 

Uno de los retos fue implementar un contador de tiempo para calcular la cantidad de agua utilizada en el riego. Si bien logramos que el contador fuera funcional, no pudimos extraer esta variable tipo INT como salida del PLC. En el planteamiento inicial, queríamos visualizar esta información en un display LCD, pero debido a las restricciones de solo poder usar OpenPLC, esto no fue posible. 

A pesar de esta limitación, el tiempo de riego se está registrando. En una implementación real, podríamos usar este valor en un código externo para calcular la cantidad de agua usando la ecuación de caudal volumétrico, y luego mostrarlo en una pantalla o HMI. 

### Validación 

La validación de la implementación se realizó en la interfaz de simulación de OpenPLC. Forzando las entradas a valores verdaderos y falsos, pudimos verificar que nuestra solución funcionaba correctamente en todos los posibles escenarios. También hicimos algunos ajustes durante la simulación, como cambiar una variable a flanco de bajada, ya que se comportaba de forma diferente a lo que esperábamos. Finalmente, con estos ajustes, llegamos a esta solución final. 

![LadderOpenPLC](https://github.com/user-attachments/assets/c0b45f7d-2a35-44eb-8c47-2e792f8236cf)

### Cálculo del flujo de agua para el ahorro 

Para calcular cuánta agua pasa por el canal cuando la exclusa está abierta, seguimos estos pasos: 

1. Velocidad de salida del agua: La velocidad de salida del agua depende de la altura h1h_1h1​ entre el nivel del agua en el tanque y la salida la exclusa. Se usa la fórmula derivada de Bernoulli: 

![f1](https://github.com/user-attachments/assets/a5df74ec-0e7c-49d5-b0b2-a266d2fd64a1)

Donde: 
* g es la gravedad (9.81 m/s²). 

* h1​ es la altura del nivel del agua respecto a la salida. 

2. Caudal volumétrico QQQ: El caudal volumétrico (cantidad de agua que fluye por la el caudal) está dado por: 

![f2](https://github.com/user-attachments/assets/b1cfabd4-2ba2-4221-8ae5-70359f8bf6b6)

Donde: 
* D es el diámetro del caudal. 
* v2 es la velocidad de salida calculada antes. 

3. Volumen de agua en el tiempo ttt: El volumen de agua que pasa en un tiempo determinado se calcula multiplicando el caudal QQQ por el tiempo que la exclusa permanece abierta: 

![f3](https://github.com/user-attachments/assets/199d4dbd-7b5e-40f8-a1b5-a513cc1af011)

### Consideraciones 

La presión atmosférica a 2550 m sobre el nivel del mar es más baja (~75,000 Pa), pero como el rio está abierto y el agua fluye libremente hacia afuera, la presión no cambia mucho entre el rio y la salida. 

El flujo es constante debido a la diferencia de altura y el efecto sifón, donde la gravedad domina el movimiento del agua. 

# Prototipado del proceso
## Diseño
Comenzamos haciendo un diseño inicial para el prototipado en una maqueta, considerando las variables para el tanque, los sensores que íbamos a usar, la posición y el diseño de las compuertas que los motores subirían y bajarían, basado en lo que diseñamos en OpenPLC. 

Primero, investigamos los sensores para medir los niveles en los surcos y en el río. Durante esta investigación, evaluamos diferentes formas de obtener señales del comportamiento del agua. Encontramos un método de electroconducción a través del agua, pero lo descartamos rápidamente porque no era seguro aplicar corriente a un fluido que se usará para riego, además de ser una práctica peligrosa. Luego, pensamos en usar un sensor ultrasónico de Arduino para medir la distancia entre el tope del río y el nivel actual del agua, activando la señal cuando el nivel bajara 80 cm. Sin embargo, integrar este sensor con OpenPLC resultó ser imposible, incluso después de varios intentos y pruebas. 

Finalmente, dimos con los sensores flotadores, que probamos en el laboratorio justo antes de la presentación para entender su funcionamiento e implementarlos correctamente. Este tipo de sensor fue ideal para detectar los niveles tanto en el río como en los surcos, ya que funciona como un interruptor que permite o corta el paso de corriente según la posición del flotador, que sube y baja con el nivel del agua. 

![Flotador](https://github.com/user-attachments/assets/4b755537-4fbe-459b-9d96-ba75b3b85784)

Con los sensores resueltos, el siguiente reto fue diseñar las compuertas. El mayor desafío fue asegurarnos de que no tuvieran fugas, ya que una compuerta que filtra agua no sirve de mucho. Además, conectar los motores a las compuertas sin interrumpir el flujo del agua ni obstruirla fue un dilema. Pensando en esto, comenzamos a diseñar una compuerta desde cero, basándonos en un diseño de compuerta real. Como se puede ver en la siguiente imagen la compuerta real utiliza un mecanismo de rosca o sinfín en la parte superior, y esta fue la clave para nuestra solución. 

![Compuertas](https://github.com/user-attachments/assets/1df09379-746b-4213-b45b-d5cf8ca5f475)

Diseñamos un sistema en el que una tuerca y un tornillo funcionan como el sinfín, bajando y subiendo las compuertas con el movimiento del tornillo. Cortamos la punta de los motores para que encajaran con el tornillo, y los pegamos con SuperBonder, lo que permitió que al girar los motores, las compuertas se movieran sin problemas. Además, el tiempo de subida y bajada de las compuertas lo calculamos durante la implementación, ajustándolo manualmente mientras probábamos el sistema en diferentes condiciones.

## Implementación

Con los desafíos de diseño resueltos, comenzamos la implementación utilizando Arduino. Conectamos los sensores flotadores a las entradas y añadimos un pulldown para evitar picos de corriente, junto con un botón de riego. Para la salida, aunque la lógica de los motores funcionaba, la potencia del Arduino no era suficiente para mover los motores por sí solo. Además, enviar la señal de reversa a los motores también fue un problema. 

Para solucionar estos inconvenientes, agregamos un controlador de motores L298N. Este controlador permite manejar motores de corriente continua controlando tanto la dirección como la velocidad. El L298N recibe las señales lógicas de 1 y 0 enviadas desde el Arduino para controlar la dirección del motor (avanzar o retroceder) y alimenta los motores con 12V para proporcionar la potencia necesaria para mover las compuertas con más fuerza. En este caso, usamos la fuente de 12V que construimos previamente en la materia de circuitos y electrónica. 

L298N Datasheet (PDF) 

## Retos y desafíos

Uno de los mayores retos fue controlar las fugas. Las compuertas no solo debían ser eficientes en mover el agua, sino que también debían evitar que se escapara por las juntas. Solucionamos esto utilizando cinta teflón para los sellos y silicona de fugas de baño, que resultó ser muy eficaz para evitar las fugas de agua en las áreas más críticas. 

Otro desafío fue ajustar los motores. Los motores necesitaban cierta flexibilidad para moverse y evitar trabarse, pero si tenían demasiada holgura, el tornillo que movía la compuerta se descarrilaba. Ajustamos el diseño de las monturas de los motores hasta encontrar el equilibrio correcto. 

El tiempo de subida y bajada de las compuertas fue otro reto que solucionamos ajustando el sistema a lo largo de la implementación. Hicimos varias pruebas, subiendo y bajando las compuertas, y ajustando los tiempos hasta obtener un comportamiento adecuado para nuestro sistema. 

## Resultado final

El resultado final del prototipo nos permitió adquirir habilidades nuevas en plomería, ya que tuvimos que gestionar las fugas de agua y probar distintas soluciones a los problemas que encontrábamos. Desde el uso de silicona para sellar hasta probar soluciones más extremas como usar una batería de taladro para darle más potencia a los motores en ciertas pruebas. 

Para acceder al video ingersar [aquí](https://www.canva.com/design/DAGS6HjEJOQ/tJLa937aK_RNrn8vYtImRQ/watch?utm_content=DAGS6HjEJOQ&utm_campaign=designshare&utm_medium=link&utm_source=editor).
