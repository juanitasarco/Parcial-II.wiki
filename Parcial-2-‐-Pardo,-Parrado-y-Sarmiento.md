# Parcial 2 - Automatización

Juan Sebastian Pardo, Juan Manuel Parddao y Juanita Sarmiento

AgroSurcos S.A., una empresa agrícola líder en el municipio de Chía, enfrenta el desafío de garantizar la sostenibilidad de sus operaciones en un contexto de creciente escasez hídrica. Actualmente, el proceso de riego por surcos, esencial para el cultivo de hortalizas, se basa en un sistema manual que presenta limitaciones en términos de eficiencia y precisión.

Ante este panorama, AgroSurcos S.A. ha encomendado a nuestro equipo la tarea de diseñar e implementar un sistema de riego automatizado. El objetivo principal es optimizar el uso del agua, reduciendo el consumo en un 20% y mejorando la eficiencia del proceso. A través de la integración de PLC, sensores y actuadores, se busca lograr un control preciso del flujo de agua, garantizando que los cultivos reciban la cantidad exacta requerida en cada momento.

Este informe técnico detalla el diseño, implementación y puesta en marcha de la solución automatizada, incluyendo la selección de componentes, la programación del PLC en lenguaje LADDER y el desarrollo de una interfaz HMI intuitiva en CODESYS. Además, se presentan los resultados obtenidos en términos de ahorro de agua, aumento de la productividad y mejora de la calidad de los cultivos.

## Diseño
### Análisis del problema
En este sistema, estamos gestionando el flujo de agua en un entorno que involucra el nivel de un río y la apertura/cierre de puertas controladas por motores. El sistema cuenta con 4 entradas y 2 salidas, las cuales interactúan para asegurar que las puertas se abran o cierren de manera adecuada según las condiciones del entorno. A continuación, detallamos las entradas y salidas del sistema:

**Entradas**
* Botón de Acción: Es la entrada manual que permite al operador iniciar el proceso. Este botón funciona como una señal de activación que puede desencadenar el ciclo de control del sistema.

* Sensor de Surco A: Detecta si el agua ha alcanzado un cierto nivel en un surco. Este sensor ayuda a determinar si es necesario abrir o cerrar las puertas para controlar el flujo de agua.

* Sensor de Surco B: El sensor del surco B tiene una función similar al sensor A, pero está ubicado en otro surco del sistema. Detecta la presencia o ausencia de agua en ese área. La comparación entre los sensores A y B puede ser utilizada para realizar ajustes en las puertas y asegurar que el agua se distribuya de manera equilibrada entre ambos surcos.

* Nivel del Río: El sensor de nivel del río es una entrada clave en el sistema. Si el sensor se encuentra activado, se permite la operación del sistema de compuertas, mientras que si el nivel es inferior, se evita la operación para proteger el sistema y asegurar un flujo adecuado.

**Salidas**
* Motor para Apertura de compuerta A: Este motor controla la apertura de la puerta en el canal A. Si las condiciones lo permiten, es decir, si el nivel del río es suficiente y el sensor de surco esta desactivado, el motor se activará para abrir la puerta. Su operación está condicionada por las entradas descritas anteriormente, lo que garantiza que la puerta solo se abra cuando es seguro y necesario.

* Motor para Apertura de compuerta B: Similar al motor de la puerta A, este motor controla la apertura de la puerta en el canal B. Funciona bajo las mismas condiciones lógicas.

### Lógica del Sistema

La lógica del sistema implica una toma de decisiones basada en la información proporcionada por los sensores de los surcos A y B, el nivel del río y la intervención manual a través del botón de acción. Solo cuando las condiciones sean apropiadas y el nivel de agua sea seguro, los motores para abrir las puertas A y B se activarán. Esto evita situaciones de riesgo como inundaciones o flujos descontrolados en caso de que el nivel del río sea bajo o no se detecte agua en los surcos.

Este análisis permite optimizar el control del flujo de agua en base a las condiciones ambientales y la supervisión humana, garantizando seguridad y eficiencia.

## Desarrollo del Sistema

Para el control de las compuertas que regulan el flujo de agua según el nivel del río, se diseñó y programó un diagrama Ladder en el software OpenPLC. Este enfoque permitió implementar de manera clara y eficiente la lógica de control basada en las entradas y salidas del sistema.

### Diseño del Diagrama Ladder en OpenPLC y en CoDeSys

En el diseño del diagrama Ladder, se consideraron tanto las variables de entrada y salida previamente definidas como el uso de variables internas para gestionar la lógica de control.
Se implementaron variables internas, tales como:
* Variables de control de temporización: Estas variables internas gestionaron el tiempo que los motores permanecen encendidos al abrir o cerrar las compuertas.
* Variables de estado: Controlaron las condiciones lógicas para verificar si los sensores de los surcos y el nivel del río cumplían con los requisitos para activar las compuertas.

**Implementación de Temporizadores**

Para asegurar que los motores de las puertas funcionaran por un tiempo determinado y no de manera indefinida, se empleó un Timer de tipo TP (Temporizador de Pulso). Este temporizador tiene dos entradas principales:

**IN:** La condición que activa el temporizador, en este caso, vinculada al Botón de Acción o a la señal proveniente del sensor de nivel del río.
**TP:** Define el tiempo durante el cual los motores deben funcionar para abrir o cerrar las compuertas, asegurando que estas operaciones se realicen de manera controlada.

El temporizador TP se configuró para generar un pulso que activara los motores durante el tiempo establecido. Si durante ese tiempo no se cumplen las condiciones (por ejemplo, el nivel del río baja o los surcos no detectan agua), el sistema detiene el funcionamiento de los motores automáticamente al expirar el tiempo.

## HMI en CoDeSys

Posteriormente, esta lógica fue integrada en un HMI (Human-Machine Interface), donde se implementaron elementos gráficos como indicadores de luz, botones y interruptores de palanca. Estos componentes permitieron una simulación interactiva del sistema, demostrando el funcionamiento del control de las compuertas y el comportamiento de los motores, brindando una interfaz visual intuitiva para el monitoreo y operación del sistema.

![image](https://github.com/user-attachments/assets/6535f348-bd0d-499d-a38b-ddf6697940ac)


