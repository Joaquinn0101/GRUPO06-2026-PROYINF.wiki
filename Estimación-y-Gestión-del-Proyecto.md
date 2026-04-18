# Estimacion y Gestion del Proyecto

El objetivo de esta sección es definir la escala de **Story Points** utilizada por el equipo y aplicarla para estimar el esfuerzo de las nuevas Historias de Usuario (HUs) definidas para este hito. Adicionalmente, se detalla la justificación de la HU priorizada para el MVP, su descomposición en tareas y el registro del trabajo realizado.

## 10.1. Estimación de Historias de Usuario

Para evaluar la complejidad, el esfuerzo y la incertidumbre técnica de los nuevos requisitos, el equipo utiliza una metodología de estimación relativa.

### 10.1.1. Escala de Estimación
Se utiliza la **Secuencia de Fibonacci (1, 2, 3, 5, 8)** como unidad de medida (Story Points). Se descarta el uso de horas cronológicas para priorizar el análisis del riesgo técnico, las integraciones con terceros y la complejidad lógica de cada requerimiento.

### 10.1.2. Aplicación de la Escala a las Nuevas HUs

| ID | Historia de Usuario | Story Points | Justificación Técnica |
| :--- | :--- | :---: | :--- |
| **HU10** | Oferta de Simulación Personalizada y Probabilidad de Aprobación | **8** | Alta complejidad en el diseño e implementación del algoritmo dinámico de pre-aprobación basado en antecedentes financieros. |
| **HU11** | Captura y Extracción Digital de Datos  | **8** | Alta incertidumbre técnica por la integración de API de visión y el manejo de excepciones (ej. documentos borrosos). |
| **HU08** | Validación de Identidad | **5** | Complejidad media requerida para la gestión de credenciales, seguridad y conexión al portal institucional externo. |
| **HU09** | Notificación Omnicanal de Vencimiento | **5** | Esfuerzo medio para la configuración de procesos automatizados y APIs de mensajería (WhatsApp/Mail). |
| **HU07** | Panel de Administración y Revisión de Documentos | **3** | Baja complejidad, centrada principalmente en control de acceso (roles), consultas a la base de datos y visualización de adjuntos. |

---

## 10.2. Desarrollo de Código (HU Seleccionada)

Para armar nuestro primer prototipo funcional (MVP) en este hito, decidimos enfocarnos en la **HU10: Oferta de Simulación Personalizada y Probabilidad de Aprobación**.

* **¿Por qué le dimos prioridad?**
  Básicamente porque es la funcionalidad que aporta más valor directo al cliente y hace que nuestro sistema destaque de un banco tradicional. En lugar de que el usuario mande solicitudes a ciegas y sea rechazado, el simulador actúa de forma proactiva: le dice de antemano qué monto y plazo son viables según su sueldo y deudas reales. Esto mejora radicalmente la experiencia del usuario (cero frustración) y, de paso, le ahorra al banco la carga de revisar solicitudes inviables.

* **Desglose de tareas:**
  Para lograr que este simulador dinámico funcione, dividimos el trabajo de la siguiente manera:
  1. Diseñar y maquetar la vista del simulador (Frontend) incorporando los *sliders* (deslizadores) para que el cliente ingrese su remuneración, antigüedad, deudas y modifique las cuotas.
  2. Desarrollar el motor matemático en el backend (el algoritmo) que calcula el riesgo y define la probabilidad de aprobación en base a esos parámetros financieros.
  3. Programar la conexión en tiempo real para que, cada vez que el usuario mueva un *slider* en la pantalla, el sistema recalcule y actualice dinámicamente el porcentaje de aprobación sin tener que recargar la página.
  4. Implementar la lógica para que el sistema despliegue automáticamente una "oferta sugerida óptima" si lo que pide el cliente inicialmente tiene baja probabilidad.

---

## 10.3. Registro de Trabajo

| Integrante | Rol / Tarea Principal | Tiempo (HH:MM) |
| :--- | :--- | :---: |
| **Byron Agurto** | Desarrollo Core: Algoritmo de probabilidad y lógica Backend | 06:00 |
| **Joaquín Torres** | Integración: Conexión dinámica Frontend-Backend y Endpoints | 04:30 |
| **Martín Layseca** | Frontend: Interfaz gráfica del simulador y actualización de diagramas | 03:30 |
| **Bianca León** | Gestión: Tablero de Alcance, control de calidad y estructura Wiki | 03:00 |
| **Diego Villanueva** | Requisitos: Levantamiento de HUs, criterios de aceptación y estimaciones | 02:30 |

> **Nota sobre la incorporación del código:** El desarrollo correspondiente al simulador interactivo de la HU10 ya fue codificado, testeado e integrado exitosamente en la rama principal (`main`/`dev`) de nuestro repositorio, formando el núcleo del MVP funcional de la plataforma.
