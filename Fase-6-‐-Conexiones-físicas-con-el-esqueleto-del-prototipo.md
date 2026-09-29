## Detección y conteo de mandarinas

El conteo físico de mandarinas se realiza mediante un segundo sensor E18-D80NK conectado al pin digital 2 del Arduino y asociado a %IX0.0.
La variable correspondiente es "Sensor_Mandarina". El sensor permite identificar el paso individual de cada elemento durante la etapa de llenado. Esta señal se utiliza para generar Pulso_Mandarina, que posteriormente alimenta el contador ascendente Contador_Mandarinas, la utilización de esta señal permite reemplazar el ciclo temporal que se había utilizado en CODESYS para representar la llegada de mandarinas. Por tanto, en la implementación física el incremento del contador está asociado al paso real de un elemento frente al sensor. Cuando el contador alcanza el valor establecido en Mandarinas_Por_Caja, se genera la condición de caja llena y la secuencia avanza hacia la siguiente etapa.

<img width="418" height="382" alt="image" src="https://github.com/user-attachments/assets/fa8663d6-4296-40c3-928a-070a5601578d" />

Figura 7. Sensor fotoeléctrico utilizado para detectar el paso individual de las mandarinas.

## Control de las bandas transportadoras

El prototipo cuenta con tres bandas transportadoras, cada una asociada a una función específica:

Banda 1: alimentación inicial del producto.
Banda 2: transporte de las mandarinas hacia la zona de llenado.
Banda 3: posicionamiento y retiro de las cajas.

A nivel lógico se utilizan las variables:

Motor_Banda1
Motor_Banda2
Motor_Banda3

Para el accionamiento físico, estas órdenes se traducen en señales PWM mediante:

PWM_Banda1 → %QW0 → Pin 9
PWM_Banda2 → %QW1 → Pin 10
PWM_Banda3 → %QW2 → Pin 11

Las velocidades se establecieron mediante las variables Velocidad_Banda1, Velocidad_Banda2 y Velocidad_Banda3. En el proyecto se definió un valor inicial de 45000, dentro de una escala de control de 0 a 65535. Cuando una banda debe permanecer detenida, se utiliza Velocidad_Cero, cuyo valor corresponde a 0. Los motores no son accionados directamente desde los pines del Arduino. Las señales de control son entregadas a los drivers correspondientes, encargados del accionamiento de los motores.

<img width="631" height="484" alt="image" src="https://github.com/user-attachments/assets/eeb5bfc3-5421-4b37-ac19-700daf596323" />
<img width="399" height="145" alt="image" src="https://github.com/user-attachments/assets/7afd5054-d8e4-4b64-b43c-e699946af045" />

Figura 9. Generación de las señales PWM utilizadas para controlar las bandas transportadoras.

<img width="465" height="477" alt="image" src="https://github.com/user-attachments/assets/51a7c96b-8e3a-42ac-b90d-f0b8b2a1c53e" />

Figura 10. Etapa de potencia utilizada para el accionamiento físico de las bandas.

## Secuencia de funcionamiento del prototipo

Etapa 0 – Sistema detenido:  El sistema inicia en Etapa0_Detenido. En esta condición las bandas permanecen detenidas y el sistema espera una orden proveniente del pulsador Start.

Etapa 1 – Alimentación y posicionamiento:  Al recibir la orden de inicio se habilita SistemaActivo y comienza Etapa1_Alimentacion. En esta etapa se prepara el sistema para iniciar el llenado. La transición hacia la siguiente etapa depende de que exista una caja correctamente posicionada. Si todavía no existe una caja en la posición correspondiente, la Banda 3 puede intervenir para transportarla hasta el punto de llenado.

Etapa 2 – Llenado: Una vez detectada la caja, el sistema entra en Etapa2_Llenado. Durante esta etapa funcionan las bandas necesarias para transportar las mandarinas hacia la caja. Cada elemento detectado genera un pulso que incrementa el contador. El proceso continúa hasta alcanzar el valor definido en Mandarinas_Por_Caja.

<img width="440" height="547" alt="image" src="https://github.com/user-attachments/assets/4826eaf0-b0b7-4f1b-bcb6-dd73ecfc93c7" />

Figura 11. Funcionamiento físico del sistema durante la etapa de llenado.

Etapa 3 – Caja completa: Cuando el contador alcanza la cantidad establecida, se activa Etapa3_CajaCompleta. La condición también se representa mediante la salida CajaCompleta, asociada al LED amarillo conectado al pin 12. En esta etapa comienza el procedimiento para retirar la caja llena de la posición de llenado. A diferencia de la simulación, no es necesario asumir un tiempo fijo para determinar que la caja salió: la transición puede determinarse a partir del cambio de estado del sensor de caja.

Etapa 4 – Cambio de caja: Después de retirar la caja completa, Etapa4_CambioCaja mantiene el movimiento necesario para transportar una nueva caja. La Banda 3 continúa funcionando hasta que el sensor detecta nuevamente una caja en la posición correcta. Al producirse esta detección se considera finalizado el cambio de caja.

<img width="452" height="666" alt="image" src="https://github.com/user-attachments/assets/03b6c41e-ed3a-4ae2-8d37-0f53b4763980" />

Figura 12. Cambio automático de caja realizado mediante la Banda 3 y el sensor de posición.

Etapa 5 – Actualización: Una vez realizado el cambio de caja se activa Etapa5_Actualizar.Esta etapa incrementa CajasProducidas y utiliza Actualizacion_Hecha para evitar que una misma caja sea registrada más de una vez.Posteriormente se compara la cantidad de cajas producidas con Meta_Cajas. Si CajasProducidas < Meta_Cajas el sistema continúa con un nuevo ciclo. Si: CajasProducidas >= Meta_Cajas se activa la etapa final.

Etapa 6 – Meta alcanzada: Cuando se cumple la meta establecida se activa Etapa6_Meta. Esta condición se representa físicamente mediante Meta_Alcanzada, asociada al LED azul conectado al pin 13. El indicador permite visualizar que el número de cajas establecido para la prueba fue completado.

<img width="303" height="526" alt="image" src="https://github.com/user-attachments/assets/1dfb7c07-561c-4948-91f0-18044f4915e5" />

Figura 13. Indicación física correspondiente al cumplimiento de la meta de producción.

## Indicadores de estado

Para facilitar la supervisión del prototipo se incorporaron diferentes indicadores luminosos.

Piloto de funcionamiento: Piloto_Funcionamiento se encuentra asociado al pin 7 y permite identificar que el sistema se encuentra habilitado.
Piloto de anomalía:  Piloto_Anomalia se encuentra asociado al pin 8.

En esta implementación se utiliza para indicar una condición en la cual falta la caja durante la etapa de llenado, permitiendo identificar visualmente una situación que impide continuar normalmente con el proceso.

Caja completa: CajaCompleta, asociada al pin 12, permite indicar que se alcanzó la cantidad programada para la caja actual.
Meta alcanzada: Meta_Alcanzada, asociada al pin 13, indica que el sistema completó la cantidad de cajas establecida como meta.

<img width="349" height="371" alt="image" src="https://github.com/user-attachments/assets/a4106da4-94e7-45c3-86f9-9aeecc5dca7c" />
<img width="303" height="526" alt="image" src="https://github.com/user-attachments/assets/c01d586e-a0a0-48f5-9910-77ec3a24b557" />

Figura 14. Indicadores luminosos utilizados para representar los principales estados del sistema.

## Start y Reset físicos

La operación del prototipo se realiza mediante dos pulsadores.

- El pulsador Start está conectado al pin 3 (%IX0.1) y permite habilitar el funcionamiento del sistema.
- El pulsador Reset está conectado al pin 4 (%IX0.2) y permite detener y restablecer el proceso.

En esta adaptación física no se implementó una entrada independiente de emergencia como la utilizada en la simulación de CODESYS. La función de Reset se utiliza para detener el funcionamiento y devolver las condiciones internas necesarias para comenzar nuevamente el proceso. 

<img width="416" height="216" alt="image" src="https://github.com/user-attachments/assets/adfd566d-f77a-43b9-a229-e1b949dc8a79" />

Figura 15. Elementos físicos utilizados para iniciar y reiniciar el sistema.

## Resultado de la implementación

La implementación en OpenPLC permitió trasladar la secuencia previamente desarrollada a un sistema físico controlado mediante Arduino Uno, la incorporación de sensores permitió reemplazar varias condiciones temporales de la simulación por eventos asociados directamente al comportamiento real del proceso. De esta manera, el sistema puede detectar el paso de las mandarinas, determinar la presencia de una caja, controlar el llenado, retirar una caja completa y posicionar una nueva para continuar el ciclo, el control PWM permitió además integrar el movimiento de las tres bandas transportadoras mediante los drivers de los motores, mientras que los indicadores luminosos facilitaron la identificación de los principales estados de operación.

Finalmente, las pruebas realizadas sobre el prototipo permitieron comprobar el funcionamiento integrado de entradas, lógica de control, secuencia automática, sensores, actuadores e indicadores, obteniendo una representación física funcional del proceso automático de transporte y empaquetado planteado.