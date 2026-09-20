
# Sistema de monitoreo y control de nivel de un tanque químico

## 1. Introducción

El presente proyecto tiene como propósito diseñar e implementar un sistema de monitoreo de nivel para un tanque químico mediante lógica de control en lenguaje Ladder. El sistema utiliza tres señales digitales de entrada, denominadas B1, B2 y B3, que representan sensores ubicados en diferentes niveles del tanque.

A partir de la combinación de estas señales, el controlador determina el estado del tanque y activa una salida específica para indicar una condición de nivel correcto, nivel demasiado bajo, nivel demasiado alto, tanque vacío o una combinación inválida de sensores.

El desarrollo se realizó progresivamente, iniciando con el análisis manual de la lógica y su representación en papel. Posteriormente, la solución fue implementada y validada en CODESYS, donde también se desarrolló una interfaz HMI para representar gráficamente el comportamiento del tanque.

Una vez comprobado su funcionamiento, la misma lógica fue replicada en OpenPLC y configurada para su posterior implementación sobre un Arduino Uno. Como etapa final, se plantea validar el circuito mediante un prototipo electrónico y posteriormente realizar el montaje físico.


## 2. Objetivo

Diseñar e implementar un sistema de control lógico capaz de interpretar las señales provenientes de tres sensores de nivel y determinar automáticamente el estado de un tanque químico, proporcionando indicaciones visuales para las condiciones normales, niveles anormales, tanque vacío y combinaciones inválidas de sensores.

Adicionalmente, se busca comprobar la posibilidad de trasladar una misma solución de automatización entre diferentes plataformas de programación y control, conservando su comportamiento lógico.


## 3. Descripción general del sistema

El sistema está compuesto por tres entradas digitales principales:

- **B1:** sensor de nivel inferior.
- **B2:** sensor de nivel intermedio.
- **B3:** sensor de nivel superior.

La combinación de estas entradas determina cuál de las siguientes condiciones se encuentra presente:

- **H1:** nivel correcto.
- **H2:** nivel demasiado bajo.
- **H3:** nivel demasiado alto.
- **H4:** tanque vacío.
- **H5:** error o combinación inválida de sensores.

Adicionalmente, se incorporaron dos entradas de operación:

- **START:** habilita el funcionamiento del sistema.
- **RESET:** deshabilita y reinicia el sistema.

Para conservar el estado de funcionamiento después de pulsar START, se utiliza una variable interna denominada:

`Sistema_Activo`

Esta variable actúa como habilitación general de la lógica de monitoreo.


## 4. Entradas y salidas

| Variable | Tipo | Descripción |
|---|---|---|
| B1 | Entrada BOOL | Sensor de nivel inferior |
| B2 | Entrada BOOL | Sensor de nivel intermedio |
| B3 | Entrada BOOL | Sensor de nivel superior |
| START | Entrada BOOL | Pulsador de inicio del sistema |
| RESET | Entrada BOOL | Pulsador de reinicio/parada |
| H1 | Salida BOOL | Indicador de nivel correcto |
| H2 | Salida BOOL | Indicador de nivel demasiado bajo |
| H3 | Salida BOOL | Indicador de nivel demasiado alto |
| H4 | Salida BOOL | Indicador de tanque vacío |
| H5 | Salida BOOL | Indicador de error de sensores |
| Sistema_Activo | Variable interna BOOL | Estado de habilitación del sistema |


## 5. Desarrollo inicial de la lógica

Antes de implementar el sistema en software, se realizó el análisis de las diferentes combinaciones posibles de los sensores B1, B2 y B3.

Debido a la disposición progresiva de los sensores dentro del tanque, no todas las combinaciones son físicamente coherentes. Por ejemplo, no sería posible detectar líquido en un sensor superior sin que los sensores ubicados por debajo también detecten presencia de líquido.

A partir de este análisis se identificaron cuatro condiciones válidas de nivel y cuatro combinaciones inválidas.

### Tabla de estados

| B1 | B2 | B3 | Salida | Estado |
|---:|---:|---:|---|---|
| 0 | 0 | 0 | H4 | Tanque vacío |
| 1 | 0 | 0 | H2 | Nivel demasiado bajo |
| 1 | 1 | 0 | H1 | Nivel correcto |
| 1 | 1 | 1 | H3 | Nivel demasiado alto |
| 0 | 1 | 0 | H5 | Error |
| 0 | 0 | 1 | H5 | Error |
| 0 | 1 | 1 | H5 | Error |
| 1 | 0 | 1 | H5 | Error |

Las condiciones anteriores solamente son evaluadas cuando el sistema se encuentra habilitado mediante START.

### Ecuaciones lógicas

La lógica final puede expresarse mediante las siguientes ecuaciones:

H1 = Sistema_Activo AND NOT B3 AND B2 AND B1

H2 = Sistema_Activo AND NOT B3 AND NOT B2 AND B1

H3 = Sistema_Activo AND B3 AND B2 AND B1

H4 = Sistema_Activo AND NOT B3 AND NOT B2 AND NOT B1

H5 = Sistema_Activo AND ((B2 AND NOT B1) OR (B3 AND NOT B2))

### Evidencias del desarrollo manual

> **[<img width="1280" height="598" alt="image" src="https://github.com/user-attachments/assets/1c945c9a-f875-4c82-9d27-c33395d491db" /> – Desarrollo inicial realizado en papel]**

> **[<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/1077a34a-56fb-4612-a2f3-7d1796005452" /> – Tabla de verdad / análisis de combinaciones]**

> **[<img width="1280" height="767" alt="image" src="https://github.com/user-attachments/assets/9b198ffb-0975-40c2-ae96-edc8121e4e69" /> – Diseño inicial de la lógica Ladder realizado en papel, si aplica]**

**Figura 1.** Desarrollo manual y análisis inicial de la lógica del sistema.


## 6. Implementación del sistema START/RESET

Para mejorar el funcionamiento del sistema se incorporó una lógica de habilitación mediante dos pulsadores.

El pulsador START realiza un SET sobre la variable `Sistema_Activo`. De esta manera, una pulsación momentánea es suficiente para habilitar permanentemente el monitoreo.

El pulsador RESET realiza un RESET sobre la misma variable, llevando nuevamente el sistema al estado de reposo.

Conceptualmente:

START → SET → Sistema_Activo

RESET → RESET → Sistema_Activo

Cuando `Sistema_Activo = FALSE`, ninguna de las salidas H1–H5 puede activarse.

Cuando `Sistema_Activo = TRUE`, el sistema comienza a evaluar continuamente las entradas B1, B2 y B3.

Este mecanismo permite separar el estado de operación del sistema de las señales provenientes de los sensores.
