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

Para armar nuestro primer prototipo funcional (MVP) en este hito, decidimos enfocarnos en la **HU07: Panel de Administración y Revisión de Documentos**.

* **¿Por qué le dimos prioridad?**
  Básicamente porque es la base de todo el sistema. Antes de ponernos a programar cosas más complejas como el lector automático (OCR) o el simulador, necesitamos asegurar lo más urgente: que el ejecutivo del banco tenga una pantalla donde pueda revisar los documentos que sube el cliente y decidir si aprueba o rechaza el préstamo. Sin esta herramienta, el flujo simplemente se queda estancado y no hay préstamo.

* **Desglose de tareas:**
  Para lograr que esta historia funcione, dividimos el trabajo de la siguiente manera:
  1. Armar la pantalla principal (Dashboard) visual que usará el ejecutivo.
  2. Hacer la conexión en el backend para consultar y mostrar la lista de solicitudes que están pendientes.
  3. Programar la lógica de los botones "Aprobar" y "Rechazar" para que guarden la decisión final en la base de datos.
  4. Agregar un visor en la misma pantalla para que el ejecutivo pueda leer los PDFs o fotos que sube el cliente sin tener que descargarlos.
---

## 10.3. Registro de Trabajo

| Integrante | Rol / Tarea Principal | Tiempo (HH:MM) |
| :--- | :--- | :---: |
| **Byron Agurto** | Desarrollo Core: Implementación lógica de aprobación y DB | 05:30 |
| **Joaquín Torres** | Backend: Endpoints de consulta y gestión de solicitudes | 04:30 |
| **Bianca León** | Gestión: Tablero de Alcance y Estructuración de la Wiki | 03:00 |
| **Diego Villanueva** | Requisitos: Definición de HUs, Criterios y Estimaciones | 02:30 |
| **Martín Layseca** | Artefactos: Actualización de Diagramas y Modelo de Dominio | 02:30 |

> **Nota sobre la incorporación del código:** El desarrollo correspondiente a la HU07 ya fue codificado, testeado e integrado exitosamente en la rama principal de nuestro repositorio, formando parte del MVP funcional de la plataforma.
