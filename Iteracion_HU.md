## 4. Iteración de Historias de Usuario (HUs)

A partir de la evaluación de arquitectura mediante ATAM y la priorización de los *concerns* de Modificabilidad, Disponibilidad y Seguridad, se procedió a revisar y actualizar las Historias de Usuario (HUs) actuales del proyecto. 

Las HUs modificadas serán registradas en la plataforma (GitHub) como nuevas versiones o actualizaciones en sus respectivos *issues*, manteniendo la trazabilidad.

### HUs Modificadas / Reformuladas

**1. HU #2: Simulación de Préstamo & HU #10: Oferta de Simulación Personalizada**
* **Decisión:** Modificar.
* **Qué se modificó:** Se actualizaron las tareas técnicas y criterios de aceptación para exigir que la lógica de cálculo (tasas de interés, plazos, probabilidad) se implemente utilizando el patrón de diseño *Strategy* u otra abstracción similar, separando estrictamente la capa matemática de la interfaz de usuario.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Modificabilidad**. Se requiere reducir el acoplamiento del sistema. Las fórmulas financieras y normativas bancarias cambian con el tiempo; aislar esta lógica previene que futuros cambios afecten el funcionamiento del resto de la aplicación.

**2. HU #1: Solicitar préstamo y recibir respuesta & HU #3: Pagar cuotas de préstamo digitalmente**
* **Decisión:** Modificar.
* **Qué se modificó:** Se agregaron criterios de aceptación relacionados con el registro en bitácora (*logging*) de cada paso de la transacción y el guardado temporal del estado de la sesión del usuario.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Disponibilidad**. Al tratarse de procesos transaccionales críticos de dinero, el sistema debe ser capaz de recuperarse de fallas (caída de red, error de software) sin que el usuario pierda los datos ingresados en su solicitud o el registro de su pago.

**3. HU #8: Validación de Identidad & HU #5: Acceso Seguro y Centralizado a la Información del Cliente**
* **Decisión:** Reformular.
* **Qué se modificó:** Se amplió el alcance de la historia de usuario. Ya no solo abarca el inicio de sesión en la interfaz gráfica, sino que ahora exige una validación de autorización basada en roles (ej. Cliente vs. Ejecutivo) en cada petición que se envíe al *backend*.
* **Justificación (Rationale):** Hallazgo arquitectónico de **Seguridad**. Al manejar datos financieros sensibles, la validación puramente visual es insuficiente. Se debe garantizar la autorización a nivel de servidor para aumentar la resistencia del sistema frente a ataques o accesos no autorizados.

### HUs Mantenidas

**HU #4, HU #6, HU #7, HU #9, HU #11**
* **Decisión:** Mantener.
* **Justificación:** Se determina que estas historias de usuario (como "Ver Historial", "Panel de Administración", "Notificación Omnicanal") mantienen un alcance que no interfiere negativamente con los riesgos arquitectónicos detectados en la evaluación actual y superaron satisfactoriamente las pruebas de la iteración anterior. Continuarán su desarrollo normal en estado *IN PROGRESS* o *TO DO*.