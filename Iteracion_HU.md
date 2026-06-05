## 4. Iteración de Historias de Usuario (HUs)

A partir de los resultados de las pruebas del Hito 3 y de la evaluación de arquitectura (ATAM) realizada en el punto anterior, el equipo revisó las 11 Historias de Usuario actualmente documentadas en el repositorio. 

Se determinó **mantener** el alcance funcional y el objetivo principal de todas las HUs, ya que cubren correctamente los requerimientos del cliente y superaron las validaciones funcionales. Sin embargo, en cumplimiento con el análisis arquitectónico, se **modificaron** internamente los Criterios de Aceptación y las tareas técnicas de tres HUs críticas para mitigar los riesgos de Modificabilidad, Disponibilidad y Seguridad.

Las modificaciones implementadas y su justificación (*rationale*) son las siguientes[cite: 1]:

### HUs Modificadas (Actualización de Criterios de Aceptación)

**1. HU #2: Simulación de Préstamo**
* **Decisión:** Modificar.
* **Qué se modificó:** Se agregaron criterios de aceptación técnicos que exigen que la lógica matemática del simulador (tasas, cuotas) se implemente utilizando patrones de diseño (ej. *Strategy*) que aíslen estos cálculos de la interfaz.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Modificabilidad**. Las reglas financieras cambian con frecuencia; desacoplar esta lógica previene que futuras modificaciones rompan la aplicación y facilita la mantenibilidad del código.

**2. HU #1: Solicitar préstamo y recibir respuesta**
* **Decisión:** Modificar.
* **Qué se modificó:** Se incluyeron tareas para añadir un sistema de *logging* (bitácora) y el guardado temporal del estado de la solicitud en el *backend*.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Disponibilidad**. Al procesar una solicitud de crédito, el sistema debe ser capaz de recuperarse de una falla de red o error de software sin que el cliente pierda los datos de su solicitud en curso.

**3. HU #8: Validación de Identidad**
* **Decisión:** Modificar.
* **Qué se modificó:** Se amplió la historia para incluir una validación estricta de roles (autorización) en las peticiones del lado del servidor, no solo restringiendo el acceso visual en el *frontend*.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Seguridad**. La aplicación maneja información financiera confidencial. Se requiere una capa adicional de autorización para asegurar la resistencia del sistema ante posibles accesos malintencionados o manipulación de datos.

### HUs Mantenidas

* **HUs #3, #4, #5, #6, #7, #9, #10 y #11**
* **Decisión:** Mantener sin modificaciones.
* **Justificación (Rationale):** Tras revisar los requerimientos de la evaluación arquitectónica, se concluye que el alcance actual de estas HUs no entra en conflicto con los riesgos priorizados y no presentan defectos de calidad pendientes del Hito 3. Continuarán su flujo de desarrollo normal.