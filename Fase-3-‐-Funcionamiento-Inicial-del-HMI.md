## Desarrollo de la interfaz HMI

Para facilitar la supervisión del proceso se desarrolló una interfaz gráfica en CODESYS Visualización, la interfaz representa los principales componentes del sistema físico:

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

<img width="1220" height="841" alt="image" src="https://github.com/user-attachments/assets/4d3f8508-8655-43d5-8fc6-1f40b70b59b9" />

Figura 9. Interfaz HMI desarrollada para supervisión del sistema automático de empaquetado.

## Animación del desplazamiento de las mandarinas

Para representar gráficamente el desplazamiento de las mandarinas se implementó el programa Animacion_HMI mediante Texto Estructurado.
A diferencia de una animación independiente de la lógica del PLC, las posiciones gráficas se calculan utilizando el tiempo transcurrido ET de los temporizadores asociados al proceso. Durante la etapa inicial, la posición de la mandarina se modifica progresivamente para representar su desplazamiento por la Banda 1, la rampa de clasificación y la entrada al embudo. Posteriormente, durante el llenado, la animación representa el recorrido desde el embudo hasta la Banda 2 y finalmente hacia la caja.

Las posiciones fueron calibradas directamente sobre la visualización para hacer coincidir el movimiento del elemento gráfico con la geometría representada en el HMI, de esta manera existe una relación directa entre:

Tiempo de proceso → posición calculada → movimiento gráfico.

<img width="612" height="587" alt="image" src="https://github.com/user-attachments/assets/d1edd00c-11e6-4b3b-9ff5-7223ca6da930" />
<img width="489" height="777" alt="image" src="https://github.com/user-attachments/assets/429e4ca6-0953-4b2b-b0a9-d75672c0a95e" />
<img width="375" height="201" alt="image" src="https://github.com/user-attachments/assets/5603e686-a631-43ad-a9b2-a420c85bae74" />

Figura 10. Programa en Texto Estructurado utilizado para calcular la posición gráfica de los elementos móviles.

<img width="1259" height="761" alt="image" src="https://github.com/user-attachments/assets/6b9e504d-42f7-4c8e-993f-063a089a1fa3" />
<img width="1231" height="766" alt="image" src="https://github.com/user-attachments/assets/134288e5-a3c3-4b3f-ae06-9758555b0d24" />

Figura 11. Representación gráfica del recorrido de una mandarina durante la operación.

## Animación del cambio de caja

La caja ubicada al final de la Banda 2 también fue configurada como un elemento móvil dentro del HMI, cuando se activa Etapa4_CambioCaja, el valor ET de T_CambioCaja se utiliza para modificar progresivamente la posición horizontal de la caja. Para la visualización implementada se estableció un desplazamiento desde X = 0 píxeles hasta X = 350 píxeles durante un intervalo total de 3 segundos. La caja se desplaza de esta manera sobre la Banda 3 hasta alcanzar el extremo correspondiente a la salida del proceso, Al finalizar esta etapa, la posición gráfica retorna al punto inicial, representando la llegada de una nueva caja vacía para continuar con el siguiente ciclo de producción.

<img width="1248" height="775" alt="image" src="https://github.com/user-attachments/assets/b1151f7e-6995-4941-9512-f8a38a126b96" />

Figura 12. Animación del retiro de una caja completa mediante la Banda 3.

## Representación gráfica del nivel de llenado

Dentro de la caja se incorporó una barra de carga vinculada al valor interno del proceso de llenado, el valor mínimo de la barra corresponde a 0 y el máximo a 50. De esta manera, el elemento gráfico aumenta progresivamente a medida que se completan los ciclos de ingreso de mandarinas, cuando la caja alcanza la condición completa, la barra se encuentra totalmente llena. Además, tanto la caja como la barra utilizan la misma variable de desplazamiento horizontal, permitiendo que ambos elementos se desplacen simultáneamente durante la etapa de cambio de caja.

Después del reinicio interno del ciclo de llenado, la barra retorna a su condición inicial, representando gráficamente una nueva caja vacía, Esta representación permite visualizar el avance del llenado sin presentar el contador interno como si correspondiera directamente a un sensor físico.

<img width="1210" height="765" alt="image" src="https://github.com/user-attachments/assets/9eb6ab26-96df-474c-bce7-95cd2637b5f7" />

Figura 13. Representación visual del nivel de llenado de la caja.

<img width="1179" height="720" alt="image" src="https://github.com/user-attachments/assets/0e4141ef-b126-429c-a5ff-47494b7f233d" />

Figura 14. Estado gráfico de la caja al finalizar el proceso de llenado.

## Visualización de los tiempos del proceso

Debido a que la simulación se encuentra basada principalmente en temporización, se incorporó al HMI un panel que permite visualizar en tiempo real los valores transcurridos de los principales temporizadores.

Se muestran los siguientes parámetros:
- Alimentación y clasificación: 3 s.
- Ciclo de mandarina: 500 ms.
- Verificación de caja completa: 1 s.
- Cambio de caja: 3 s.

Los campos de texto se encuentran vinculados directamente al valor ET de cada temporizador, permitiendo observar su evolución durante la ejecución. Por ejemplo, para el proceso de alimentación se utiliza GVL.T_Alimentacion.ET, a visualización del tiempo transcurrido permite comprobar directamente la relación existente entre la lógica temporal y la animación gráfica presentada en pantalla.

<img width="384" height="55" alt="image" src="https://github.com/user-attachments/assets/be9aaae0-bb44-4650-8b08-edd5c5adcbeb" />
<img width="334" height="38" alt="image" src="https://github.com/user-attachments/assets/39d409d3-cedb-49ab-8717-94ad2154b9ac" />
<img width="326" height="90" alt="image" src="https://github.com/user-attachments/assets/8c48aeaf-163f-47dc-aae4-090b55a9f94a" />

Figura 15. Visualización en tiempo real de los tiempos transcurridos del proceso.