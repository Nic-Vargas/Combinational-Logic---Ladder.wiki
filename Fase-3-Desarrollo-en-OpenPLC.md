# 8. Implementación en OpenPLC

## 8.1 Replicación de la lógica Ladder

Una vez validado el funcionamiento del sistema en CODESYS, la lógica fue replicada en OpenPLC Editor.

Se conservaron las mismas variables y condiciones utilizadas en la implementación original:

- START.
- RESET.
- Sistema_Activo.
- B1.
- B2.
- B3.
- H1.
- H2.
- H3.
- H4.
- H5.

START utiliza una bobina SET sobre `Sistema_Activo`, mientras RESET utiliza una bobina RESET.

Posteriormente, `Sistema_Activo` se utiliza como condición de habilitación para todas las redes correspondientes a H1–H5.

La lógica implementada en OpenPLC mantiene, por tanto, el mismo comportamiento diseñado y validado previamente en CODESYS.

### Evidencia de programación en OpenPLC

> <img width="469" height="377" alt="image" src="https://github.com/user-attachments/assets/f73f0ac2-4471-4799-a830-bee2cb011097" /> 

– Ladder START y RESET en OpenPLC

> <img width="704" height="713" alt="image" src="https://github.com/user-attachments/assets/cf0f36ef-67a4-471c-8900-326141c52215" /> 

– Ladder H1, H2, H3 y H4 en OpenPLC

> <img width="682" height="271" alt="image" src="https://github.com/user-attachments/assets/cd81931f-b512-46cc-81fd-dd62f7312277" /> 

– Ladder de detección de error H5 en OpenPLC

**Figura 4.** Replicación de la lógica Ladder utilizando OpenPLC Editor.


## 8.2 Configuración para Arduino Uno

OpenPLC fue configurado utilizando un Arduino Uno como dispositivo objetivo.

La asignación establecida para las entradas fue:

| Variable | Dirección OpenPLC | Pin Arduino |
|---|---|---:|
| B1 | %IX0.0 | D2 |
| B2 | %IX0.1 | D3 |
| B3 | %IX0.2 | D4 |
| START | %IX0.3 | D5 |
| RESET | %IX0.4 | D6 |

La asignación de salidas fue:

| Variable | Dirección OpenPLC | Pin Arduino |
|---|---|---:|
| H1 | %QX0.0 | D8 |
| H2 | %QX0.1 | D10 |
| H3 | %QX0.2 | D9 |
| H4 | %QX0.3 | D11 |
| H5 | %QX0.4 | D12 |

La variable `Sistema_Activo` no posee una dirección física debido a que corresponde a una variable interna utilizada exclusivamente por la lógica de control.

### Evidencias de configuración

> <img width="1818" height="439" alt="image" src="https://github.com/user-attachments/assets/7ca8f8a4-d55d-43cc-b700-135a54b8f397" />

– Tabla de variables y direcciones en OpenPLC

> <img width="1453" height="810" alt="image" src="https://github.com/user-attachments/assets/793fbdaf-3107-48e4-98d0-59f72c5b2a3b" /> 

– Device Configuration / Arduino Uno / Pin Mapping]

**Figura 5.** Configuración de entradas y salidas para la implementación mediante Arduino Uno.


## 8.3 Compilación del programa

Después de configurar las variables, las direcciones y el dispositivo Arduino Uno, se realizó el proceso de compilación mediante la opción **Build only** de OpenPLC.

La compilación finalizó correctamente, confirmando que la estructura Ladder implementada es aceptada por OpenPLC para el dispositivo seleccionado.

La lógica final también fue exportada mediante el formato PLCopen XML con el objetivo de conservar la estructura del programa y facilitar su utilización durante las siguientes etapas del proyecto.

### Evidencia de compilación

> <img width="964" height="225" alt="image" src="https://github.com/user-attachments/assets/e4f026ff-ab1f-43cf-a951-3d6e7f8542b6" /> 

– OpenPLC mostrando “Compilation complete”

**Figura 6.** Compilación satisfactoria del programa desarrollado en OpenPLC.

# 9. Arquitectura general del sistema

El funcionamiento general puede representarse mediante el siguiente flujo:

START / RESET
      ↓
Sistema_Activo
      ↓
B1 + B2 + B3
      ↓
Lógica Ladder
      ↓
Clasificación del estado
      ↓
H1 / H2 / H3 / H4 / H5
      ↓
Visualización / Salidas físicas

En CODESYS, las salidas alimentan principalmente la representación mediante HMI.

En OpenPLC, las salidas fueron direccionadas hacia los pines digitales del Arduino Uno, preparando el sistema para su implementación física.
