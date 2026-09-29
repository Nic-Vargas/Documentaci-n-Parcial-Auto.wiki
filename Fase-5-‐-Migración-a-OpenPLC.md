## Objetivo de la implementación
Después de validar mediante simulación en CODESYS la secuencia general del sistema automático de transporte y empaquetado de mandarinas, se realizó una segunda implementación orientada al funcionamiento del prototipo físico.

Para esta etapa se utilizó OpenPLC Editor como entorno de programación y un Arduino Uno como dispositivo encargado de ejecutar la lógica de control.
La estructura secuencial desarrollada previamente se conservó como base del funcionamiento. Sin embargo, fue necesario adaptar algunas condiciones de transición debido a que el proceso dejó de ser únicamente una representación virtual y comenzó a interactuar con elementos físicos.
En particular, las condiciones que en la simulación dependían de temporizadores fueron reemplazadas, cuando correspondía, por señales provenientes de sensores físicos, permitiendo que la secuencia responda al desplazamiento real de las mandarinas y de las cajas.

<img width="1639" height="973" alt="image" src="https://github.com/user-attachments/assets/aae0a375-8582-40c7-9588-8a2f581aa2a4" />

Figura 1. Proyecto del sistema automático de empaquetado de mandarinas implementado en OpenPLC Editor.

## Arquitectura general del prototipo

El sistema físico se implementó utilizando un Arduino Uno como controlador principal. Las entradas digitales permiten recibir información proveniente de los sensores y pulsadores, mientras que las salidas digitales y PWM permiten representar estados del proceso y controlar el movimiento de las bandas transportadoras.
Los principales componentes considerados por la lógica son:

- Arduino Uno.
- Tres bandas transportadoras.
- Dos sensores fotoeléctricos E18-D80NK.
- Pulsador de Start.
- Pulsador de Reset.
- Indicadores luminosos de funcionamiento.
- Drivers para el accionamiento de los motores.
- Motores asociados a las tres bandas transportadoras.
- Sistema físico de cajas y elementos utilizados para representar las mandarinas.

La lógica del PLC se ejecuta de manera cíclica en el Arduino, procesando las entradas, actualizando los estados internos del proceso y actuando posteriormente sobre las salidas correspondientes.

<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/881ed53d-0cdf-481a-be95-d7efbb28b42a" />

Figura 2. Montaje físico utilizado para la implementación del sistema de transporte y empaquetado.

## Asignación de entradas y salidas

Para establecer la comunicación entre la lógica desarrollada en OpenPLC y los elementos físicos conectados al Arduino se realizó un mapeo de entradas y salidas. La configuración utilizada fue la siguiente:

<img width="434" height="668" alt="image" src="https://github.com/user-attachments/assets/1a4263e6-2911-4aba-aaf7-820d2ca249d0" />

El pin digital 6 quedó disponible y no fue requerido para la implementación final.

<img width="1111" height="808" alt="image" src="https://github.com/user-attachments/assets/362c31ed-26a8-496a-ab4f-dd7f9d6e4330" />

Figura 3. Asignación de entradas y salidas físicas del Arduino Uno en OpenPLC.

## Detección de la caja

Para identificar físicamente la presencia de una caja se utilizó un sensor E18-D80NK conectado al pin digital 5 del Arduino y asociado a la dirección %IX0.3. En la implementación realizada, la señal del sensor se interpreta de manera que:

- Sensor_Caja = FALSE: el sensor detecta una caja.
- Sensor_Caja = TRUE: no existe una caja frente al sensor.

A partir de esta entrada se genera internamente la variable Caja_En_Posicion, utilizada por diferentes etapas de la secuencia. El sensor se posicionó lateralmente respecto a la Banda 3, en el lugar donde debe quedar ubicada la caja para recibir las mandarinas. De esta manera, la posición real de la caja se convierte en una condición de control y reemplaza parte de la temporización utilizada durante la simulación.