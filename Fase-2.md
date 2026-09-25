## Temporización del proceso
La representación del proceso se realiza principalmente mediante bloques temporizadores tipo TON. Estos permiten establecer los tiempos de permanencia y desplazamiento utilizados tanto por la lógica de control como por la interfaz gráfica.
Los tiempos implementados son:

<img width="416" height="262" alt="image" src="https://github.com/user-attachments/assets/21aeffff-3ed0-4c74-9f4a-e68d2dc2ee4d" />

Los temporizadores se encuentran condicionados por SistemaActivo y por la ausencia de Emergencia. De esta manera, una condición de parada evita que continúe avanzando normalmente la secuencia temporizada.

<img width="1312" height="406" alt="image" src="https://github.com/user-attachments/assets/81066667-5f4d-4b95-a6f4-ad80462a1274" />

Figura 5. Temporización de las etapas de alimentación y desplazamiento individual del producto.

<img width="1293" height="416" alt="image" src="https://github.com/user-attachments/assets/a19a1691-95c7-4c9c-8a54-1ecdd3ae481c" />

Figura 6. Temporización correspondiente a caja completa y cambio de caja.

## Representación lógica del llenado de la caja

Durante Etapa2_Llenado, el temporizador T_Mandarina genera ciclos de 500 ms, utilizados para representar el ingreso progresivo de mandarinas a la caja.
Internamente se utiliza un bloque contador ascendente CTU, denominado Contador_Mandarinas, cuyo valor prefijado corresponde a 50. Cada ciclo completado incrementa el valor acumulado hasta alcanzar dicha cantidad. Al llegar a 50 ciclos, la salida Q del contador se activa y se produce la transición desde Etapa2_Llenado hacia Etapa3_CajaCompleta. El contador constituye un elemento interno necesario para estructurar la secuencia automática. En la interfaz HMI no se presenta como una medición proveniente de un sensor físico; su valor se utiliza principalmente para controlar y representar gráficamente el progreso de llenado de la caja.

<img width="1216" height="427" alt="image" src="https://github.com/user-attachments/assets/9fa014d1-69d9-4561-9c3e-595f31268c52" />

Figura 7. Lógica interna utilizada para representar el llenado progresivo de una caja.

## Cambio de caja y actualización del ciclo

Una vez alcanzada la condición de caja completa, el sistema mantiene esta condición durante el tiempo establecido en T_CajaCompleta.
Posteriormente se activa Etapa4_CambioCaja, habilitando el movimiento correspondiente a la Banda 3. Durante esta etapa, T_CambioCaja establece un tiempo de desplazamiento de 3 segundos. Al finalizar el cambio de caja se genera el reinicio del contador correspondiente al llenado, permitiendo que la nueva caja comience desde una condición vacía.

Posteriormente, Etapa5_Actualizar incrementa internamente la cantidad de cajas producidas y compara este valor con la meta establecida. Si la meta todavía no ha sido alcanzada, el proceso retorna a la etapa de llenado. En caso contrario, se activa Etapa6_Meta.

<img width="1214" height="382" alt="image" src="https://github.com/user-attachments/assets/e9016c4d-6963-4125-8776-61382f7c479b" />

Figura 8. Lógica de cambio de caja y actualización de la secuencia de producción.

## Desarrollo de la interfaz HMI

Para facilitar la supervisión del proceso se desarrolló una interfaz gráfica en CODESYS Visualization.

La interfaz representa los principales componentes del sistema físico:
- Banda 1 de alimentación.
- Rampa o zona de clasificación.
- Embudo.
- Banda 2 de transporte hacia la caja.
- Caja de almacenamiento.
- Banda 3 para retiro de la caja completa.
- Controles de Start, Reset y Emergencia.
- Indicadores de funcionamiento.
- Indicadores temporales del proceso.

El objetivo principal del HMI es representar visualmente la secuencia temporal que posteriormente puede relacionarse con el funcionamiento del prototipo físico.

<img width="1344" height="813" alt="image" src="https://github.com/user-attachments/assets/1fdbd07c-cd9f-467f-ba58-b1d37c323dce" />

Figura 9. Interfaz HMI desarrollada para supervisión del sistema automático de empaquetado.