# Sistema Automatizado de Monitoreo de Nivel de un Tanque

## Descripción del proyecto

Este proyecto presenta el diseño, simulación, implementación y validación de un sistema automatizado para el monitoreo del nivel de un tanque mediante tres entradas digitales que representan sensores ubicados en diferentes niveles. A partir de las combinaciones de los sensores B1, B2 y B3, el sistema determina el estado correspondiente del tanque y activa diferentes indicadores de salida. Adicionalmente, la lógica permite identificar combinaciones inconsistentes de los sensores, proporcionando una señal de anomalía cuando se presenta una condición que no corresponde con el comportamiento esperado del sistema, el desarrollo se realizó progresivamente, comenzando con el análisis lógico del problema y continuando con la implementación en CODESYS, la migración de la solución a OpenPLC y, finalmente, la construcción y validación del prototipo físico mediante Arduino Uno.

## Objetivo

Diseñar e implementar un sistema de monitoreo de nivel basado en tres entradas digitales, utilizando lenguaje Ladder para interpretar las diferentes combinaciones posibles y generar las salidas correspondientes al estado del tanque, l a solución debe permitir validar inicialmente el funcionamiento mediante simulación y posteriormente comprobar su comportamiento sobre un prototipo físico.

# Estructura de la documentación

La documentación se encuentra organizada en cuatro fases que representan la evolución del desarrollo.

### Fase 1 – Desarrollo lógico del modelo

En esta sección se presenta el análisis inicial del problema, la identificación de las entradas y salidas y la definición de las combinaciones posibles de los tres sensores. La tabla de verdad constituye la base para posteriormente construir la lógica Ladder.

**[Fase 1 - Desarrollo Lógica del modelo](ENLACE-DE-LA-PAGINA)**

### Fase 2 – Desarrollo en CODESYS

Se presenta la implementación de la lógica mediante lenguaje Ladder en CODESYS. Esta fase incluye la creación de variables, construcción del programa, mecanismo START/RESET, simulación de las diferentes combinaciones y desarrollo de una interfaz HMI para representar visualmente los estados del tanque.

**[Fase 2 Desarrollo en Codesys](ENLACE-DE-LA-PAGINA)**

### Fase 3 – Desarrollo en OpenPLC

Después de validar la solución mediante CODESYS, la lógica se implementó en OpenPLC con el propósito de llevarla posteriormente a un controlador físico. Esta sección presenta la adaptación del programa, declaración de variables, asignación de entradas y salidas y configuración del Arduino Uno.

**[Fase 3 Desarrollo en OpenPLC](ENLACE-DE-LA-PAGINA)**


### Fase 4 – Implementación del prototipo real

La etapa final corresponde a la construcción y validación del montaje físico. La lógica desarrollada en OpenPLC fue cargada en un Arduino Uno y conectada a los elementos físicos utilizados para representar las entradas y salidas del sistema, se realizaron pruebas sobre las ocho combinaciones posibles de B1, B2 y B3, comprobando la correspondencia entre el comportamiento esperado, la simulación y el prototipo físico.

**[Fase 4 - Implementacion prototipo real](ENLACE-DE-LA-PAGINA)**

# Declaración de uso de Inteligencia Artificial

Durante el desarrollo de la actividad se utilizó **ChatGPT** como herramienta de consulta y apoyo conceptual, su utilización estuvo orientada principalmente a explorar alternativas, conceptos y recursos de programación Ladder que podían resultar útiles para abordar el problema. Las sugerencias obtenidas fueron analizadas por el equipo antes de ser utilizadas. La selección e implementación de las alternativas se realizó durante el desarrollo de la actividad y su funcionamiento fue comprobado posteriormente mediante simulación y pruebas sobre el prototipo.

## Herramienta consultada

**ChatGPT – OpenAI**

## Finalidad de la consulta

La herramienta fue utilizada para:

- Explorar estrategias generales para abordar el problema.
- Consultar recursos habituales de programación Ladder.
- Comparar posibles alternativas de implementación.
- Identificar aspectos que posteriormente debían comprobarse mediante simulación.

La implementación y validación de la solución se realizó durante el desarrollo práctico de la actividad.

## Consultas realizadas

### Promt 1 – Análisis inicial

> Estoy desarrollando una actividad académica de automatización industrial relacionada con el monitoreo del nivel de un tanque.
>
> El sistema debe utilizar tres entradas digitales que representan sensores ubicados en diferentes niveles del tanque. Dependiendo de la combinación de estados de estos sensores, el sistema debe identificar diferentes condiciones de nivel y también reconocer combinaciones que puedan considerarse inconsistentes o anómalas.
>
> La solución será desarrollada utilizando lenguaje Ladder y posteriormente será simulada antes de realizar una implementación física.
>
> Quiero utilizar la IA únicamente como apoyo para explorar alternativas y obtener ideas que me permitan desarrollar posteriormente mi propia solución.
>
> ¿Qué conceptos o estrategias generales de automatización debería considerar para abordar este problema? No desarrolles el programa Ladder completo ni proporciones una solución terminada.

### Promt 2 – Recursos Ladder

> Teniendo en cuenta el sistema de monitoreo de nivel del tanque descrito anteriormente, quiero explorar qué elementos típicos de programación Ladder podrían ser útiles para desarrollar la solución.
>
> ¿Qué bloques, estructuras o recursos podría considerar? Por ejemplo, contactos normalmente abiertos o cerrados, bobinas, memorias SET/RESET u otros elementos que consideres apropiados.
>
> Para cada sugerencia, explícame brevemente:
>
> - qué función cumple;
> - en qué parte del problema podría resultar útil;
> - qué alternativas existen para resolver esa misma necesidad;
> - qué debería validar mediante simulación antes de utilizarlo en un prototipo físico.
>
> No desarrolles el programa completo ni proporciones una solución Ladder terminada. Busco únicamente recomendaciones conceptuales que pueda evaluar, implementar y validar por mi cuenta.


## Validación de la información obtenida mediante IA

Las recomendaciones proporcionadas por la herramienta no fueron consideradas automáticamente como una solución válida, las alternativas fueron evaluadas por el equipo y posteriormente comprobadas mediante el desarrollo práctico.

La validación se realizó progresivamente mediante:

1. Construcción de la tabla de verdad.
2. Implementación de la lógica Ladder.
3. Simulación de las ocho combinaciones posibles.
4. Comprobación de las salidas correspondientes.
5. Validación mediante el HMI desarrollado en CODESYS.
6. Implementación equivalente en OpenPLC.
7. Pruebas sobre Arduino Uno.
8. Validación final mediante el prototipo físico.

La correspondencia entre los resultados obtenidos durante las diferentes etapas permitió verificar el funcionamiento de la solución implementada.
