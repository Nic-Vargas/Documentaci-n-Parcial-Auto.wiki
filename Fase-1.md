## Objetivo de la implementación

Se desarrolló en CODESYS la lógica de control y supervisión para un sistema automático de transporte y empaquetado de mandarinas. El proceso simulado contempla la alimentación del producto, su desplazamiento por las bandas transportadoras, el paso por la zona de clasificación y el embudo, el llenado de una caja, la detección lógica de caja completa y el posterior desplazamiento de esta para permitir el inicio de un nuevo ciclo.
Debido a que durante esta etapa se realiza una representación virtual del proceso, el desplazamiento de las mandarinas se modeló principalmente mediante tiempos de operación, permitiendo relacionar directamente la secuencia de control con la animación presentada en la interfaz HMI.
La programación principal se desarrolló mediante Diagrama de Contactos (Ladder Diagram – LD), mientras que para la animación gráfica del producto y de las cajas se utilizó un programa complementario en Texto Estructurado (Structured Text – ST).

<img width="340" height="379" alt="image" src="https://github.com/user-attachments/assets/43136f88-a9f4-45ad-9fe7-e9ed78421e0e" />

Figura 1. Estructura general del proyecto y programas implementados en CODESYS.

## Definición de variables globales

Para facilitar la comunicación entre la lógica Ladder, el programa de animación y la interfaz HMI, se implementó una lista de variables globales (GVL).
Entre las principales variables utilizadas se encuentran las correspondientes a los comandos del operador, estados generales del sistema, etapas del proceso, actuadores, temporizadores y variables auxiliares para la animación.

Los comandos principales utilizados desde el HMI son:
- Start_HMI: orden de inicio o reanudación del proceso.
- Reset_HMI: reinicio general del sistema.
- Emergencia_HMI: activación de la condición de emergencia.
Adicionalmente, SistemaActivo permite determinar si la secuencia automática se encuentra habilitada, mientras que Emergencia representa el estado general de emergencia utilizado dentro de la lógica de control.

El proceso fue dividido mediante las variables:
- Etapa0_Detenido
- Etapa1_Alimentacion
- Etapa2_Llenado
- Etapa3_CajaCompleta
- Etapa4_CambioCaja
- Etapa5_Actualizar
- Etapa6_Meta

Esta división permite conocer y controlar de manera independiente el estado actual del proceso.

<img width="346" height="687" alt="image" src="https://github.com/user-attachments/assets/1b742df6-0a67-4e0b-80f9-488a37356687" />
<img width="332" height="471" alt="image" src="https://github.com/user-attachments/assets/4b183046-604e-453b-bbce-772a0125f3e0" />


Figura 2. Variables globales utilizadas para la lógica de control, temporización y visualización.

## Control de inicio, reinicio y emergencia

La primera sección de la lógica Ladder corresponde a la habilitación general del sistema.
Cuando se recibe una orden mediante Start_HMI y no existe una condición de emergencia, se realiza el SET de SistemaActivo, permitiendo el inicio o la continuación de la secuencia automática.

Por otra parte, la activación de Reset_HMI o de una emergencia realiza el RESET de SistemaActivo, deteniendo el funcionamiento general del proceso.
La condición de emergencia tiene prioridad sobre la operación normal. Cuando Emergencia_HMI es activada, se establece Emergencia, se deshabilita SistemaActivo y se detienen los actuadores y temporizadores asociados al proceso.

Una característica importante implementada es que la liberación de la emergencia no genera un rearranque automático. Después de retirar la emergencia, el sistema permanece detenido hasta recibir nuevamente una orden mediante Start_HMI. De esta manera se evita que el proceso vuelva a ponerse en funcionamiento inmediatamente después de desaparecer la condición de emergencia.

<img width="1242" height="324" alt="image" src="https://github.com/user-attachments/assets/8bf6032d-56e2-42fe-b20f-aea8e0097c1f" />

Figura 3. Lógica de habilitación, reinicio y parada por emergencia del sistema.

## Secuencia de operación

El funcionamiento automático se estructuró mediante una secuencia de etapas implementadas utilizando bobinas SET y RESET. Cada etapa representa una condición específica del proceso y las transiciones se producen cuando se cumplen los tiempos o condiciones definidos.
La secuencia general implementada es:
Detenido → Alimentación → Llenado → Caja completa → Cambio de caja → Actualización → Nuevo llenado o Meta alcanzada.
El estado inicial corresponde a Etapa0_Detenido. Después de recibir la orden de inicio, el sistema pasa a Etapa1_Alimentacion.
Una vez completado el tiempo correspondiente a esta etapa, se activa Etapa2_Llenado, en la cual se representa el ingreso sucesivo de mandarinas a la caja.

Al completarse la cantidad interna establecida para una caja, se activa Etapa3_CajaCompleta. Posteriormente se ejecuta Etapa4_CambioCaja, responsable de representar la salida de la caja llena. Finalmente, Etapa5_Actualizar actualiza el ciclo de producción y determina si debe comenzar el llenado de una nueva caja o pasar a Etapa6_Meta.

<img width="1322" height="669" alt="image" src="https://github.com/user-attachments/assets/0367015d-4ba3-449b-8f00-d5f7c78e2a88" />
<img width="1313" height="735" alt="image" src="https://github.com/user-attachments/assets/160dac12-b4df-4ff6-b235-0ed330de9d66" />
<img width="1207" height="678" alt="image" src="https://github.com/user-attachments/assets/805b478c-dc51-4877-99dd-08c0a8fb87d4" />

Figura 4. Secuencia automática implementada mediante etapas SET/RESET.