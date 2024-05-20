En el ámbito del desarrollo de software, la generación de datos de prueba es un componente crucial para asegurar la calidad y robustez de una aplicación. Existen diversas estrategias para crear estos datos, cada una con sus propias ventajas y desventajas. Los tres enfoques que se utilizaron fueron: el uso de un pool de datos a-priori, la generación de datos (pseudo) aleatorios dinámicos, y la creación de escenarios aleatorios. A continuación, se describen en detalle estas estrategias, explicando cómo se utilizaron y cuáles son sus principales características.

#### Pool de Datos A-priori:

Esta estrategia implica el uso de un conjunto predefinido de datos de prueba que se han preparado y validado antes de ejecutar las pruebas. Estos datos fueron cuidadosamente seleccionados para cubrir una amplia gama de escenarios posibles, incluyendo tanto casos normales como extremos.

**_Ventajas:_**
1. Control y Repetibilidad: Permite tener un control preciso sobre los datos utilizados en las pruebas, lo que facilita la repetición de pruebas y la comparación de resultados.
2. Cobertura Específica: Asegura que se prueban escenarios específicos que son relevantes para la aplicación.

**_Desventajas:_**
1. Limitación en la Variabilidad: Puede no cubrir todos los posibles casos de uso si el conjunto de datos no es suficientemente amplio.
2. Mantenimiento: Requiere mantenimiento y actualización conforme la aplicación evoluciona.
------------------
#### Pool de Datos (Pseudo) Aleatorio Dinámico:

En esta estrategia, los datos de prueba se generan de forma dinámica utilizando algoritmos que crean datos aleatorios o pseudaleatorios en el momento de la ejecución de las pruebas. Esto permitió generar una gran variedad de datos en cada ejecución.

**_Ventajas:_**
1. Alta Variabilidad: Genera una amplia gama de datos, lo que puede descubrir problemas no anticipados.
2. Escalabilidad: Facilita la creación de grandes volúmenes de datos de prueba sin necesidad de preparación manual.

_**Desventajas:**_
1. Inconsistencia: Los resultados pueden variar en cada ejecución, lo que puede dificultar la reproducibilidad de errores.
2. Validación Compleja: Asegurar que los datos generados son siempre válidos y relevantes puede ser complejo.
-----------
#### Escenario Aleatorio:

Esta estrategia implica la generación de escenarios de prueba completos de manera aleatoria. No solo se generaron los datos de entrada aleatoriamente, sino también las secuencias de acciones o eventos que ocurrienron durante la pruebas.

_**Ventajas:**_
1. Exploración de Escenarios No Previstos: Ayuda a descubrir interacciones y flujos de trabajo que no se habían considerado inicialmente.
2. Cobertura Amplia: Puede cubrir una gama muy amplia de situaciones debido a la naturaleza aleatoria de los escenarios.

_**Desventajas:**_
1. Dificultad en la Reproducción de Errores: Como los escenarios son aleatorios, reproducir un error específico puede ser difícil.
2. Complejidad en el Análisis: Analizar los resultados y determinar las causas de fallos puede ser más complicado.