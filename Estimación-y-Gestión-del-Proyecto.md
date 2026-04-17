# 10. Estimación y Gestión del Proyecto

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

Para armar nuestro primer prototipo funcional (MVP) en este hito, decidimos enfocarnos en la **HU07: Panel de Administración y Revisión de Documentos**.

* **¿Por qué le dimos prioridad?**
  Básicamente porque es la base de todo el sistema. Antes de ponernos a programar cosas más complejas como el lector automático (OCR) o el simulador, necesitamos asegurar lo más urgente: que el ejecutivo del banco tenga una pantalla donde pueda revisar los documentos que sube el cliente y decidir si aprueba o rechaza el préstamo. Sin esta herramienta, el flujo simplemente se queda estancado y no hay préstamo.
