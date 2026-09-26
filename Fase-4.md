# Funcionamiento de la parada de emergencia

Se realizaron pruebas de funcionamiento de la condición de emergencia durante diferentes etapas del proceso, al activar el botón de emergencia desde el HMI:

1. Se activa la variable general Emergencia.
2. SistemaActivo pasa a estado inactivo.
3. Los motores dejan de operar.
4. Los temporizadores dejan de ejecutar normalmente la secuencia.
5. El proceso queda detenido.

Una vez liberado el botón de emergencia, el sistema no vuelve a arrancar automáticamente, para continuar la operación es necesario generar nuevamente una orden mediante el botón Start. Este comportamiento permite que la liberación de una emergencia no provoque por sí sola el movimiento inmediato del sistema.

<img width="1322" height="822" alt="image" src="https://github.com/user-attachments/assets/94ced186-e0ce-4cde-a298-128c36a27fc0" />

Figura 16. Estado del sistema durante la activación de la parada de emergencia.

<img width="480" height="709" alt="image" src="https://github.com/user-attachments/assets/4a0049ca-be9d-43c4-b25e-6fa82d8e8606" />

Figura 17. Validación de la detención lógica del sistema durante una condición de emergencia.

# Función de Reset

El botón Reset_HMI permite retornar el sistema a sus condiciones iniciales, durante el reinicio se desactivan las etapas activas, se restablecen las variables auxiliares correspondientes y se establece nuevamente Etapa0_Detenido, también se reinician los valores internos utilizados para controlar los ciclos de producción, dejando el sistema preparado para comenzar una nueva operación Las pruebas realizadas permitieron comprobar que el Reset puede utilizarse tanto después de completar el proceso como durante una ejecución, retornando el sistema a un estado inicial conocido.

<img width="1198" height="140" alt="image" src="https://github.com/user-attachments/assets/ab80846f-f11c-4e31-aacb-9f41ae796e37" />
<img width="1201" height="74" alt="image" src="https://github.com/user-attachments/assets/dbfac7aa-3f22-4a70-88f7-2179272ce8ff" />

Figura 18. Lógica utilizada para restablecer las condiciones iniciales del sistema.

# Pruebas de funcionamiento

Al pulsar Start, el sistema abandona el estado detenido, activa la etapa de alimentación e inicia la secuencia automática.

<img width="468" height="505" alt="image" src="https://github.com/user-attachments/assets/0317baa9-70a7-490e-ab25-05744a5ed6ec" />

### Prueba de temporización

Se verificó el cumplimiento de los tiempos programados para alimentación, desplazamiento individual, caja completa y cambio de caja.

<img width="326" height="90" alt="image" src="https://github.com/user-attachments/assets/778ca29d-861e-4b58-a09e-aabce00b7580" />
<img width="384" height="55" alt="image" src="https://github.com/user-attachments/assets/f6543833-f6c6-4479-867b-b439a755997d" />


Prueba de llenado

Se verificó el avance progresivo del llenado hasta completar los 50 ciclos establecidos internamente.

<img width="1248" height="775" alt="image" src="https://github.com/user-attachments/assets/1a5ceeb2-0058-4bf4-9b52-010d8cf7b6d3" />

### Prueba de cambio de caja

Una vez completado el llenado, la caja se desplaza de manera progresiva sobre la Banda 3 durante los 3 segundos establecidos.

<img width="1205" height="745" alt="image" src="https://github.com/user-attachments/assets/87cee660-8706-44e0-b07c-0612f46365c6" />

### Prueba de nuevo ciclo

Después de retirar la caja completa, se representa una nueva caja vacía y el proceso inicia nuevamente el llenado cuando la meta de producción todavía no ha sido alcanzada.

<img width="1210" height="806" alt="image" src="https://github.com/user-attachments/assets/552ca894-730c-4d59-b213-60214e731755" />

### Prueba de emergencia

Durante la operación se activó la emergencia, comprobando la detención del proceso. Al liberar la emergencia, el sistema permaneció detenido hasta recibir nuevamente una orden de Start.

<img width="1219" height="807" alt="image" src="https://github.com/user-attachments/assets/c02f6567-42fc-47ac-aa5c-69ff19ff5b14" />

### Prueba de Reset

Se activó Reset durante diferentes estados del proceso y se verificó el retorno a las condiciones iniciales.

<img width="503" height="601" alt="image" src="https://github.com/user-attachments/assets/22b67800-d5d1-4f30-ac28-ade4af4d987e" />

Figura 19. Validación funcional del sistema mediante simulación en CODESYS.

# Resultado de la implementación

La implementación realizada permitió representar satisfactoriamente en CODESYS la secuencia automática propuesta para el sistema de empaquetado de mandarinas, la lógica Ladder permite gestionar las diferentes etapas del proceso, temporizadores, llenado de cajas, cambio de caja, condiciones de inicio, Reset y parada de emergencia. Paralelamente, el programa desarrollado en Texto Estructurado permite relacionar los tiempos internos del PLC con el movimiento de los elementos gráficos del HMI, la interfaz desarrollada permite observar de manera intuitiva el desplazamiento del producto, el avance del llenado de las cajas, el cambio de caja y los tiempos asociados a cada etapa, la simulación constituye además una herramienta de validación previa a la implementación física, ya que permite comprobar la secuencia de control antes de asociar las entradas y salidas correspondientes al montaje real mediante OpenPLC.