# Validación mediante prototipo electrónico

Como etapa previa al montaje físico definitivo, se plantea utilizar un Arduino Uno y una protoboard para representar las entradas y salidas del proceso.

El prototipo estará compuesto por:

- 1 Arduino Uno.
- 1 protoboard.
- 3 interruptores para representar B1, B2 y B3.
- 1 pulsador START.
- 1 pulsador RESET.
- 5 LED para representar H1–H5.
- Resistencias limitadoras de corriente para los LED.
- Cableado de conexión.

Los LED permitirán identificar visualmente el estado determinado por la lógica de control.

### Correspondencia de los indicadores

- LED H1: nivel correcto.
- LED H2: nivel demasiado bajo.
- LED H3: nivel demasiado alto.
- LED H4: tanque vacío.
- LED H5: error de sensores.

### Evidencias del prototipo / simulación

<img width="899" height="1599" alt="WhatsApp Image 2026-10-01 at 20 29 47" src="https://github.com/user-attachments/assets/160ad838-dfbd-45e9-b3f7-9fb6ce0eaf00" /> 
<img width="1537" height="420" alt="image" src="https://github.com/user-attachments/assets/84191ee8-c0c1-4fa3-84f5-dd456b2d9d1b" />

<img width="1345" height="497" alt="image" src="https://github.com/user-attachments/assets/949f2558-bf11-4ee2-99e7-3a0137eebd13" />

<img width="1382" height="677" alt="image" src="https://github.com/user-attachments/assets/df201f62-d964-49ec-af3b-c499f0c8b789" />

<img width="1455" height="515" alt="image" src="https://github.com/user-attachments/assets/3188f8bd-b8e3-448b-9b44-118ebda17bf3" />

<img width="1333" height="554" alt="image" src="https://github.com/user-attachments/assets/c1a4048e-db89-4926-9133-b872bd819cac" />

**Figura 7.** Validación electrónica previa del sistema.


# Montaje físico

Después de validar la lógica y las conexiones, se realizará el montaje físico utilizando Arduino Uno, protoboard, interruptores, pulsadores, LED y resistencias.

El montaje físico deberá conservar el mismo direccionamiento establecido durante la configuración de OpenPLC.

### Evidencias del montaje físico

<img width="899" height="1599" alt="WhatsApp Image 2026-10-01 at 20 29 47" src="https://github.com/user-attachments/assets/2560d813-e637-4673-b062-2e09bb151fe6" />

<img width="427" height="228" alt="Captura de pantalla 2026-10-01 203238" src="https://github.com/user-attachments/assets/9b8291b9-80d1-4784-a257-28f16e20651a" />

<img width="1345" height="497" alt="Captura de pantalla 2026-10-01 203355" src="https://github.com/user-attachments/assets/a0843bdc-2d00-4e12-8442-ae091769a8ca" />

<img width="1333" height="554" alt="Captura de pantalla 2026-10-01 203519" src="https://github.com/user-attachments/assets/5f463cd2-073b-461a-a3f1-896de0d95410" />

<img width="1382" height="677" alt="Captura de pantalla 2026-10-01 203411" src="https://github.com/user-attachments/assets/4e66766e-850c-4b7d-8351-bb86b7f6b6a0" />

<img width="1518" height="618" alt="image" src="https://github.com/user-attachments/assets/82d42691-c62e-4d23-8e54-2d251a8735d3" />

<img width="1570" height="682" alt="image" src="https://github.com/user-attachments/assets/408fad62-ff60-473e-8b73-c5bc5cf9eb50" />

<img width="1345" height="497" alt="Captura de pantalla 2026-10-01 203355" src="https://github.com/user-attachments/assets/3d45dece-6ebf-4ef3-b62b-be5c5ff2f746" />

<img width="1455" height="515" alt="Captura de pantalla 2026-10-01 203438" src="https://github.com/user-attachments/assets/20051615-d29a-4486-9cb7-560a8952b555" />

<img width="1333" height="554" alt="Captura de pantalla 2026-10-01 203519" src="https://github.com/user-attachments/assets/e343b379-d390-4f1d-a3ec-632efdf3d10c" />

**Figura 8.** Implementación y validación del prototipo físico.


# Resultados

La implementación desarrollada permitió completar satisfactoriamente las diferentes etapas planteadas para el sistema de monitoreo de nivel del tanque, desde el diseño de la lógica de control hasta su validación sobre el prototipo físico. Inicialmente, las pruebas realizadas en CODESYS permitieron comprobar el comportamiento de las diferentes combinaciones de los sensores B1, B2 y B3, así como la identificación de los estados correspondientes mediante los indicadores H1, H2, H3, H4 y H5. También se verificó el funcionamiento de los comandos START y RESET y la representación del proceso mediante la interfaz HMI, posteriormente, la lógica fue implementada en OpenPLC y adaptada para su ejecución sobre un Arduino Uno. Para ello se realizó el mapeo de las entradas y salidas digitales y se cargó el programa directamente sobre el microcontrolador.

Finalmente, se construyó y probó el montaje físico. Durante las pruebas se evaluaron las ocho combinaciones posibles de las tres entradas B1, B2 y B3, comprobando que las salidas físicas obtenidas coincidieran con los estados previamente establecidos y con el comportamiento observado durante las simulaciones. Los resultados obtenidos fueron satisfactorios: las ocho combinaciones respondieron correctamente, incluyendo las condiciones válidas de nivel y las combinaciones identificadas como estados inconsistentes mediante el indicador H5, también se comprobó físicamente el mecanismo de habilitación del sistema. START permite iniciar la operación y habilitar la evaluación de los sensores, mientras que RESET devuelve el sistema a su condición inicial de funcionamiento, de esta manera, se obtuvo correspondencia entre las tres etapas de validación realizadas previamente.

El comportamiento observado en el prototipo físico correspondió con la lógica previamente validada, permitiendo comprobar satisfactoriamente la solución desarrollada.


# 15. Conclusiones

El desarrollo del sistema permitió comprobar de manera práctica la aplicación del lenguaje Ladder en la implementación de una lógica combinacional orientada al monitoreo de nivel de un tanque. La metodología utilizada permitió avanzar progresivamente desde la lógica de control hasta su implementación física. La simulación inicial en CODESYS facilitó la verificación de las ocho combinaciones posibles de los sensores B1, B2 y B3, así como el comportamiento de las salidas H1, H2, H3, H4 y H5 antes de realizar la implementación sobre hardware, la incorporación de los comandos START y RESET permitió complementar la lógica combinacional con un mecanismo de habilitación y reinicio del sistema. Las pruebas realizadas sobre el prototipo confirmaron que ambos comandos responden correctamente y permiten controlar el estado general de operación. La implementación posterior mediante OpenPLC permitió trasladar la lógica previamente validada a un Arduino Uno mediante el mapeo de entradas y salidas digitales. Las pruebas físicas demostraron que las respuestas obtenidas coinciden con las condiciones previamente observadas durante la simulación, asimismo, la salida H5 permitió representar satisfactoriamente las combinaciones consideradas inconsistentes dentro del modelo de funcionamiento del tanque, proporcionando una indicación visual ante estados que no corresponden con las condiciones normales definidas para los sensores.

La validación de las ocho combinaciones posibles confirmó que existe correspondencia entre la lógica programada, la simulación y el comportamiento de las entradas y salidas físicas. Por lo tanto, el prototipo desarrollado cumplió satisfactoriamente con el funcionamiento esperado y permitió comprobar la integración entre **diseño lógico, programación Ladder, simulación, interfaz HMI, OpenPLC, Arduino Uno y montaje físico**. El resultado final demuestra que la validación previa mediante herramientas de simulación permitió reducir errores durante la implementación física y facilitó la comprobación progresiva de cada una de las funciones del sistema.