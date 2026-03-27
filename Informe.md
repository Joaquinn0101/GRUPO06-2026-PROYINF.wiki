## Autoevaluación SEMAT: Alphas Prioritarios y Medidas Operacionales

En esta sección se detallan los Alphas que el equipo ha identificado para el avance del proyecto, junto con las acciones concretas para alcanzar su siguiente estado de madurez.

### Alpha 1: Sistema del Software
* **Estado Actual:** Demostrable
* **Estado Objetivo:** Utilizable
* **Justificación:** Actualmente contamos con un prototipo funcional del frontend que demuestra las lógicas de simulación y pago. Es prioritario avanzar hacia un sistema que sea utilizable operando con datos persistentes y un backend robusto.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Configurar y levantar la base de datos junto con el backend utilizando contenedores Docker para estandarizar el entorno de desarrollo local de todos los integrantes del equipo.
* **Medida 2:** Conectar los formularios del frontend (simulador de préstamos y portal de pagos) con las API correspondientes para que las solicitudes queden registradas de forma persistente.
* **Medida 3:** Implementar los algoritmos de validación de saldos y autenticación de credenciales en el lado del servidor para garantizar la seguridad de la plataforma bancaria.

---

### Alpha 2: Trabajo [Prioritario]
* **Estado Actual:** Preparado
* **Estado Objetivo:** Iniciado
* **Justificación de Prioridad:** Para cumplir con los plazos del semestre, es necesario tener un control estricto de las tareas restantes, asegurando que la carga se distribuya equitativamente y el progreso sea visible para todos.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Desglosar las Historias de Usuario y las funcionalidades faltantes creando "Issues" individuales dentro de nuestro repositorio en GitHub, para tener un registro claro de lo que se debe programar.
* **Medida 2:** Utilizar el servidor de Discord del curso o nuestro chat grupal para realizar reportes de avance rápidos, dejando por escrito qué logró hacer cada integrante y si existe algún bloqueo técnico.
* **Medida 3:** Asignar un responsable directo y una fecha de entrega estimada a cada requerimiento documentado en GitHub, evitando así la dilución de responsabilidades y asegurando un avance continuo.

---

### Alpha 3: Requisitos [Prioritario]
* **Estado Actual:** Aceptable
* **Estado Objetivo:** Direccionado
* **Justificación de Prioridad:** El proyecto ha superado las fases de concepción y coherencia, y cuenta con un nivel de detalle que permite la implementación, pero aún no puede considerarse totalmente "Direccionado"

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Hacer una lista en un archivo de texto o en el GitHub con los pasos que debe seguir el usuario para usar el nuevo simulador (por ejemplo: 1. Ingresa sueldo, 2. Ingresa antigüedad, 3. Recibe oferta).

* **Medida 2:** Realizar una reunión de equipo para revisar las 6 Historias de Usuario actuales y decidir cuáles necesitan ajustes para cumplir con el nuevo desafío de 2026.

* **Medida 3:** Buscar y probar herramientas sencillas que nos sirvan para leer los datos de las liquidaciones de sueldo (captura digital) sin tener que escribirlos a mano.

---

### Alpha 4: Oportunidad (Área del Cliente)
* **Estado Actual:** Valor Establecido
* **Estado Objetivo:** Viable
* **Justificación de Prioridad:** La institución financiera enfrenta un escenario de rentabilidad decreciente y pérdida de participación de mercado frente a competidores que ofrecen aprobaciones en menos de 24 horas. El proyecto base de 2025-2 estableció el valor de la oportunidad al implementar con éxito un núcleo operativo 100% digital y funcional, confirmando que la solución tecnológica ataca directamente los altos costos de producción actuales.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Realizar un análisis técnico para validar la viabilidad de integrar el Modelo de Scoring con fuentes de datos externas (ej. DICOM o Equifax) para lograr la automatización de las evaluaciones. 

* **Medida 2:** Diseñar el nuevo modelo de datos para la "Simulación Predictiva", definiendo las variables críticas (remuneración, antigüedad laboral, deuda total) necesarias para que el sistema sugiera el monto óptimo.

* **Medida 3:** Evaluar y seleccionar una API de reconocimiento óptico (OCR) que permita la captura digital de antecedentes desde documentos formales, reduciendo el ingreso manual y los errores de digitación.

---

### Alpha 5: Equipo / (Team) [Prioritario]
* **Estado Actual:** Formado
* **Estado Objetivo:** Colaborando
* **Justificación:** El equipo ya tiene la experiencia de haber trabajado juntos en el semestre 2025-2. Sin embargo, para este nuevo semestre se ha incorporado un nuevo integrante, lo que sitúa al equipo en una fase de re-adaptación. El objetivo es lograr una colaboración donde el nuevo miembro se integre totalmente y todos estemos alineados con los objetivos de 2026-1.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Mostrarle al nuevo compañero cómo funciona el código que ya tenemos hecho y ayudarle a instalar los programas necesarios (como Docker) en su computador.

* **Medida 2:** Juntarnos por Discord o en la universidad para revisar que todos estemos avanzando al mismo ritmo y que nadie se quede atrasado con sus tareas.

* **Medida 3:** Hacer una reunión corta para que el nuevo integrante nos dé su opinión sobre cómo mejorar el diseño de las nuevas pantallas del simulador y el OCR.

---

### Alpha 6: Interesados (Stakeholders)
* **Estado Actual:** Involucrados
* **Estado Objetivo:** En Acuerdo 
* **Justificación:** La institución bancaria ya definió las reglas de negocio para 2026-1. Nuestro desafío ahora es asegurar que el usuario final comprenda cómo utilizar las nuevas funciones (subir liquidaciones y recibir ofertas automáticas) de forma fluida y sin confusiones en el proceso digital.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Vamos a recorrer el sistema como si fuéramos un cliente real, desde que entra a la web hasta que ve su oferta final. El objetivo es detectar cualquier paso confuso o error de navegación que le quite rapidez al proceso.

* **Medida 2:** Vamos a escribir mensajes cortos y claros en la pantalla de carga para que el usuario sepa exactamente qué foto o PDF de su liquidación debe subir. Esto evita que el sistema falle por subir documentos equivocados.

* **Medida 3:** Vamos a aprovechar que tenemos un integrante nuevo en el equipo para que use el simulador sin que le expliquemos nada. Su primera impresión es importante para encontrar detalles que nosotros ya no vemos por estar familiarizados con el código.

---

### Alpha 7: Forma de Trabajo
* **Estado Actual:** En Uso
* **Estado Objetivo:** Ajustada
* **Justificación:** Actualmente, la forma de trabajo se encuentra En Uso, demostrando capacidad operativa y adaptabilidad ante cambios de escala. Para evolucionar hacia un estado Ajustado, el equipo se enfocará en estandarizar los criterios de finalización de tareas y optimizar los canales de comunicación, asegurando que el proceso sea eficiente y escalable para el resto del desarrollo.

**Medidas concretas y operacionales a implementar:**
* **Medida 1:** Destinar un espacio de tiempo (por ejemplo, el inicio de cada semana) para limpiar código redundante, optimizar consultas a la base de datos o mejorar la estructura de componentes en React.

* **Medida 2:** Implementar un paso obligatorio antes de cerrar un Issue en GitHub: al menos un compañero distinto al autor debe revisar el código y dar su aprobación.

* **Medida 3:** Asegurar que todos los integrantes del equipo utilicen la misma configuración de contenedores Docker para ejecutar el proyecto (React, Vite, Node).

---
## Revisión de Requisitos y Estado de Avance

| ID | Requisito (HU) | Estado actual | Evidencia | Comentario (Continuidad 2026) |
| :--- | :--- | :--- | :--- | :--- |
| **HU01** | Solicitud de Préstamo Digital | **Implementado** | Funcionalidad completa | El flujo de registro y respuesta de admisibilidad funciona. **Nuevo Desafío:** Reemplazar el ingreso manual por **Captura Digital (OCR)** de documentos. |
| **HU02** | Simulación de Préstamo | **Implementado** | Funcionalidad completa | El cálculo de cuotas manual es exitoso. **Nuevo Desafío:** Implementar **Modalidad Sugerida** con recomendación de monto óptimo. |
| **HU03** | Pago de cuotas | **Parcialmente implementado** | Lógica en base de datos (>50%) | Se visualizan cuotas pero falta la conexión real a pasarelas. **Nuevo Desafío:** Aplicar **Reglas de Pago** (máx. 1 cuota futura) e integración externa. |
| **HU04** | Ver Historial y Estado | **Implementado** | Dashboard funcional | El cliente ve sus solicitudes. **Nuevo Desafío:** Mostrar la **Probabilidad de Aprobación** generada por el nuevo motor de scoring. |
| **HU05** | Gestión de Identidad | **Parcialmente implementado** | Login seguro (>80%) | La autenticación base funciona. **Nuevo Desafío:** Integrar **Validación Biométrica** y **Clave Única** para cumplir con el estándar 2026. |
| **HU06** | Visualización de Contrato PDF | **Parcialmente implementado** | Identificación de aprobados (>60%) | La lógica de selección existe. **Nuevo Desafío:** Lograr la generación dinámica del PDF final y habilitar la **Firma Digital**. |

---



## Análisis del cumplimiento de los objetivos

Al contrastar los objetivos definidos al inicio del proyecto en el semestre 2025-2 con el estado actual de nuestro sistema, podemos concluir que el prototipo responde adecuadamente al propósito principal: digitalizar y facilitar las operaciones bancarias clave para los clientes. Como se evidencia en el prototipo funcional, el sistema ya permite simular préstamos con cálculos precisos, gestionar solicitudes formales, firmar contratos digitalmente y realizar el pago de cuotas de manera simulada. Si bien existen aspectos técnicos por perfeccionar en el lado del servidor, el núcleo del modelo de negocio planteado en los requisitos ha sido implementado con éxito y demuestra ser una solución viable e intuitiva para el usuario final.












<img width="812" height="522" alt="alphas" src="https://github.com/user-attachments/assets/807dc997-e77c-4e56-af68-8a19697404c9" />



