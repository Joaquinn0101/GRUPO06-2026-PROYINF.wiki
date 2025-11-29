# Resultados Finales del Proyecto

## 1. Matriz de Trazabilidad y Estado de Funcionalidades

En cumplimiento con los requisitos de entrega, se presenta la matriz de trazabilidad que relaciona las funcionalidades principales del sistema con las Historias de Usuario (HU) implementadas, detallando su estado actual de desarrollo.

Todas las Historias de Usuario (HU1 a HU6) fueron incorporadas en el código del proyecto, logrando un avance superior al 50% en aquellas que requerían integraciones complejas externas.

| Funcionalidad Principal | HU01 (Solicitud) | HU02 (Simulación) | HU03 (Pagos) | HU04 (Historial) | HU05 (Acceso) | HU06 (Contratos) | Estado de Implementación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Simulación de Crédito** | | **X** | | | | | **Completada** |
| **Evaluación de Riesgo y Solicitud** | **X** | **X** | | | | | **Completada** |
| **Dashboard y Estado de Solicitudes** | | | **X** | **X** | | | **Completada** |
| **Autenticación Segura (Login)** | | | | **X** | **X** | | **En Progreso** (>80%) |
| **Gestión y Visualización de Contratos** | | | | | | **X** | **En Progreso** (>60%) |
| **Plataforma de Pagos Digitales** | | | **X** | | | | **En Progreso** (>50%) |

### Detalle del Progreso por Historia de Usuario:
* **HU1 (Solicitud):** Completada. El sistema captura la información del cliente, ejecuta el motor de reglas y entrega una respuesta de admisibilidad (Aprobada/Rechazada) correctamente.
* **HU2 (Simulación):** Completada. La interfaz de simulación es funcional, permitiendo al usuario calcular cuotas mensuales basado en montos y plazos variables.
* **HU3 (Pagos):** Idea aplicada (>50%). La estructura de base de datos y la lógica para registrar pagos existen; la interfaz de conexión con pasarelas externas está en desarrollo.
* **HU4 (Historial):** Completada. El Dashboard permite al cliente visualizar el estado de sus solicitudes en tiempo real.
* **HU5 (Acceso):** Idea aplicada (>80%). El sistema cuenta con una interfaz de inicio de sesión segura y centralizada, validando credenciales contra la base de datos.
* **HU6 (Descarga Contrato):** Idea aplicada (>60%). La funcionalidad para identificar solicitudes aprobadas y ofrecer la opción de descarga está implementada; la generación dinámica del PDF final está en fase de integración.

---

## 2. Evaluación del Proyecto

**¿Fue un éxito el proyecto?**

**Sí, consideramos que el proyecto ha sido un éxito.**

A pesar de que ciertas funcionalidades avanzadas (como la descarga física del PDF o la transacción final de pago) se encuentran en fases de integración final, el proyecto cumple con los objetivos críticos definidos:

1.  **Núcleo Operativo Funcional:** El flujo principal del negocio (Simular -> Solicitar -> Evaluar -> Visualizar Resultado) está 100% operativo y probado.
2.  **Arquitectura Desplegada:** Logramos levantar exitosamente el entorno utilizando **Docker**, orquestando la comunicación entre el Frontend y el Backend sin fallos de conectividad.
3.  **Cobertura de Requisitos:** Se abordaron las 6 Historias de Usuario planificadas, asegurando que ninguna funcionalidad crítica quedara fuera del código base.
4.  **Experiencia de Usuario:** Se entregó una interfaz coherente que permite la auto-atención del cliente, reduciendo la dependencia de procesos manuales.

---

## 3. Factores que influyeron en el resultado

Analizando el desarrollo del semestre, identificamos los siguientes puntos clave:

### Facilidadores (Aspectos Positivos)
* **Uso de Contenedores (Docker):** Estandarizar el entorno de desarrollo con `docker-compose` fue crucial para evitar problemas de compatibilidad entre los equipos de los integrantes y acelerar el despliegue.
* **Definición de HUs:** La estructuración temprana de las Historias de Usuario con Criterios de Aceptación claros (Gherkin) nos permitió programar el Backend con objetivos precisos, evitando re-trabajos.

### Desafíos (Obstáculos Superados)
* **Complejidad de Integraciones:** La generación dinámica de documentos y la seguridad presentaron una curva de aprendizaje mayor a la esperada, lo que consumió tiempo valioso del sprint final.
* **Gestión del Tiempo:** La coordinación para integrar el Frontend y Backend en las últimas semanas fue un reto, priorizando la estabilidad del flujo principal (Solicitud) sobre los detalles estéticos de las funcionalidades secundarias.

---

## 4. Presentación Final

A continuación, presentamos el video demostrativo donde se recorre el flujo implementado en el sistema:

[Video del proyecto](https://www.youtube.com/watch?v=xremdMxI9Yk)