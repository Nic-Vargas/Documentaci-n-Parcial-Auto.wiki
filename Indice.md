## Descripción general

En este proyecto se desarrolló y validó una propuesta de automatización para un sistema de transporte y empaquetado de mandarinas, representando de manera secuencial las diferentes etapas del proceso, la solución contempla el transporte del producto mediante bandas, su recorrido por las diferentes secciones del sistema, el llenado progresivo de cajas, el retiro de una caja una vez completado el proceso y la preparación del sistema para continuar con un nuevo ciclo el desarrollo se aborda progresivamente mediante diseño de la lógica de control, simulación en CODESYS, desarrollo de una interfaz HMI, validación funcional y posterior implementación sobre el prototipo físico.

La documentación presentada en esta Wiki recopila las decisiones de diseño, implementación, pruebas y evidencias obtenidas durante el desarrollo.
Integrantes, roles y contribuciones. El desarrollo del proyecto se realizó de manera colaborativa. Las actividades fueron distribuidas entre los integrantes, manteniendo participación conjunta en la integración, pruebas y validación final de la solución.

Nicolás Vargas Wilches
Rol: Desarrollo lógica Ladder y creación del HMI según lo acordado en la reunión previa

Tomas Londoño
Rol: Transcripción del sistema Ladder a OpenPLC y desarrollo de la maquetación física

Nota: Aunque se establecieron responsabilidades principales para organizar el trabajo, la integración y validación de la solución fueron realizadas de manera colaborativa por los integrantes del equipo.

## Contenido de la documentación: 

La Wiki se encuentra organizada de acuerdo con las principales etapas desarrolladas durante el proyecto.

**Fase 1 ‐ Maquetación y estructuración del cuerpo del proyecto**  Descripción del problema de automatización, identificación de las etapas del proceso y planteamiento de la estrategia utilizada para controlar el sistema.

**Fase 2 ‐ Temporizadores e inicio desarrollo HMI** Desarrollo de la lógica de control mediante Ladder Diagram (LD), incluyendo estados de operación, temporizadores, control secuencial, condiciones de inicio, Reset y parada de emergencia.

**Fase 3 ‐ Funcionamiento Inicial del HMI** Diseño de la interfaz para representar visualmente el funcionamiento del proceso, incluyendo el recorrido de las mandarinas, llenado de las cajas, desplazamiento de cajas completas e indicadores temporales.

**Fase 4 ‐ Pruebas finales y Funcionamiento completo** Pruebas realizadas en CODESYS para verificar la secuencia de funcionamiento, temporización, llenado, cambio de caja, Reset y comportamiento ante una parada de emergencia.

**5. Implementación en OpenPLC y prototipo físico:** Adaptación de la lógica desarrollada y validada previamente para su integración con las entradas, salidas y elementos utilizados en el prototipo físico.

**6. Evidencias y resultados:** Registro de las pruebas realizadas y evidencias del funcionamiento de la solución desarrollada.

**7. Declaración de uso de herramientas de Inteligencia Artificial:** Descripción de las herramientas de IA consultadas, las consultas realizadas y el procedimiento utilizado por el equipo para evaluar y validar las recomendaciones obtenidas.

## Declaración de uso de Inteligencia Artificial

Durante el desarrollo de la actividad se utilizaron herramientas de Inteligencia Artificial como recurso de consulta y apoyo técnico.

Herramienta consultada: ChatGPT – OpenAI y ClaudeAI

**Finalidad de la consulta**

La herramienta fue utilizada como apoyo para explorar alternativas conceptuales relacionadas con la automatización del proceso, incluyendo posibles bloques, estructuras y recursos disponibles para implementar una solución mediante Ladder en CODESYS. Las recomendaciones obtenidas fueron consideradas como alternativas de diseño y posteriormente evaluadas por el equipo antes de su incorporación a la solución.

**Consultas realizadas**

Para garantizar la transparencia sobre el uso de la herramienta, se proporciona a continuación el registro correspondiente:

https://chatgpt.com/share/6ab7c79c-9b70-83e9-baa1-bda4d29b2d10
https://claude.ai/share/05e32139-ed43-4cd7-aa8a-0adcb6352623

**Validación de la información proporcionada por la IA**

Las respuestas proporcionadas por la herramienta de Inteligencia Artificial no fueron asumidas directamente como una solución definitiva. Las recomendaciones fueron analizadas por el equipo y contrastadas con los recursos disponibles en el entorno de programación. Las alternativas seleccionadas fueron posteriormente implementadas y verificadas mediante compilación y simulación en CODESYS, observando el comportamiento de las variables, temporizadores, estados y elementos asociados al proceso, a validación funcional permitió determinar qué elementos resultaban apropiados para la solución desarrollada y realizar los ajustes necesarios antes de avanzar hacia la implementación sobre el prototipo físico.

**Aplicación en la solución**

Las consultas realizadas sirvieron como referencia para evaluar recursos típicos de automatización, tales como temporizadores, contadores, memorias de estado y comparadores, entre otras alternativas disponibles en programación Ladder, la selección, configuración, integración y validación de los elementos utilizados en la solución se realizó posteriormente durante el proceso de desarrollo y pruebas.