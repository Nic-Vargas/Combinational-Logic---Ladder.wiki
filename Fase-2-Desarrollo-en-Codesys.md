# 7. Implementación en CODESYS

## 7.1 Programación Ladder

La primera implementación funcional se desarrolló utilizando CODESYS y lenguaje Ladder Diagram (LD).

La programación se estructuró mediante redes independientes para:

1. Activación del sistema mediante START.
2. Reinicio mediante RESET.
3. Condición H1 – Nivel correcto.
4. Condición H2 – Nivel demasiado bajo.
5. Condición H3 – Nivel demasiado alto.
6. Condición H4 – Tanque vacío.
7. Condición H5 – Error de sensores.

La variable `SistemaActivo` fue incorporada como condición inicial en las redes correspondientes a H1–H5. De esta manera, la lógica de los sensores solamente puede producir una salida cuando el sistema ha sido previamente habilitado.

### Evidencia de la programación Ladder

> **<img width="781" height="745" alt="image" src="https://github.com/user-attachments/assets/cec87250-6e12-467c-8708-f88c3595e7ab" />**

**Figura 2.** Implementación de la lógica de control mediante Ladder en CODESYS.


## 7.2 Desarrollo de la interfaz HMI

Además de la programación Ladder, se desarrolló una interfaz HMI para facilitar la interacción y visualización del comportamiento del sistema.

La interfaz incorpora:

- Interruptor B1.
- Interruptor B2.
- Interruptor B3.
- Pulsador START.
- Pulsador RESET.
- Indicador H1 – Nivel correcto.
- Indicador H2 – Nivel demasiado bajo.
- Indicador H3 – Nivel demasiado alto.
- Indicador H4 – Tanque vacío.
- Indicador H5 – Error.
- Representación gráfica del tanque.
- Escala visual del nivel.
- Mensaje de error de sensores.

Para representar gráficamente el nivel se utilizó la variable:

`GVL.NivelTanque`

Dependiendo de la condición detectada, esta variable modifica la representación gráfica del líquido dentro del tanque.

Cuando se detecta una combinación inválida y H5 se activa, el nivel visual se lleva a cero y se presenta el mensaje:

**ERROR DE SENSORES**

Esto evita representar un nivel anterior cuando la información suministrada por los sensores no es físicamente coherente.

Asimismo, cuando se presiona RESET, `SistemaActivo` pasa a FALSE, las salidas se deshabilitan y `NivelTanque` vuelve a cero.


## 7.3 Validación funcional en CODESYS

Las pruebas realizadas permitieron verificar el siguiente comportamiento:

- Antes de pulsar START, los sensores no generan ninguna salida.
- START habilita el funcionamiento del sistema.
- Una vez habilitado, B1, B2 y B3 pueden modificarse libremente.
- Las combinaciones válidas producen el estado correspondiente del tanque.
- Las combinaciones inválidas activan H5.
- El nivel gráfico cambia según el estado detectado.
- En caso de error, el tanque visual vuelve a cero.
- RESET deshabilita todas las salidas.
- RESET devuelve la representación gráfica del tanque a cero.
- Después de RESET es necesario volver a pulsar START para habilitar nuevamente el sistema.

### Evidencias de funcionamiento en CODESYS

> <img width="856" height="638" alt="image" src="https://github.com/user-attachments/assets/48ccac45-5cee-4576-a26e-5f8cc9ea5669" /> 

– HMI con sistema detenido antes de START

> <img width="810" height="633" alt="image" src="https://github.com/user-attachments/assets/fd1a66d5-84d1-40f2-b579-22029b28de1a" /> 

– HMI mostrando nivel demasiado bajo H2

> <img width="835" height="637" alt="image" src="https://github.com/user-attachments/assets/887f30b6-8258-4ab2-b306-3e2a69e71708" /> 

– HMI mostrando nivel correcto H1

> <img width="817" height="650" alt="image" src="https://github.com/user-attachments/assets/3ae5a224-0635-4871-aa4e-636421840d27" /> 

– HMI mostrando nivel demasiado alto H3

> <img width="913" height="636" alt="image" src="https://github.com/user-attachments/assets/4396d268-28ce-41a4-82b7-03ce8d85926b" /> 

– HMI mostrando tanque vacío H4

> <img width="860" height="623" alt="image" src="https://github.com/user-attachments/assets/cfb36af4-0fba-4ebc-bc17-2a94a6ec354a" /> 

– HMI mostrando H5 y mensaje ERROR DE SENSORES

> <img width="837" height="643" alt="image" src="https://github.com/user-attachments/assets/4d131de1-a805-4ee7-8b31-4b6a447d7fd3" /> 

– Estado del sistema después de RESET

**Figura 3.** Pruebas funcionales realizadas mediante la interfaz HMI desarrollada en CODESYS.
