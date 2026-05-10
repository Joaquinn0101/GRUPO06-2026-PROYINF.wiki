# Patrones de Diseño

En esta sección se detallan los patrones de diseño aplicados en el desarrollo del sistema de préstamos bancarios. La elección de estos patrones busca cumplir con los principios de ingeniería de software, facilitando la extensibilidad y el mantenimiento del código.

## 1. Modelo-Vista-Controlador (MVC)
Este es el patrón arquitectónico central del proyecto. Se utiliza para separar la lógica de negocio de la interfaz de usuario y el manejo de datos.

* **Modelo:** Representa la estructura de los datos (Usuarios, Préstamos, Cuotas) y las reglas de negocio (cálculo de intereses).
* **Vista:** La interfaz web donde el cliente simula su crédito y el administrador gestiona las solicitudes.
* **Controlador:** Actúa como intermediario, procesando las solicitudes del usuario y actualizando el modelo o la vista según corresponda.

**Justificación:** Permite que el equipo trabaje en paralelo; por ejemplo, mientras se mejora la interfaz visual, la lógica de cálculo del préstamo permanece intacta.

---

## 2. Patrón State (Estado)
Dado que el flujo de una solicitud de préstamo es complejo y pasa por múltiples etapas, se implementó el patrón **State**.

* **Estados Definidos:** `Nueva`, `Pendiente` (En revisión manual), `Aprobada`, `Rechazada` y `Firmada`.
* **Funcionamiento:** El comportamiento de una solicitud cambia según su estado actual. Por ejemplo, una solicitud solo puede ser "Firmada" si previamente está en estado "Aprobada".

**Justificación:** Evita el uso excesivo de condicionales (`if/else`) anidados y centraliza la lógica de transición de las solicitudes, cumpliendo con la visión del tutor Carlos Arévalo de tener un proceso supervisado.



---

## 3. Patrón Singleton
Se utiliza principalmente en la gestión de la conexión a la base de datos o en el cargador de configuraciones globales del sistema.

* **Implementación:** Garantiza que solo exista una instancia de la conexión a la base de datos en toda la ejecución de la aplicación.

**Justificación:** Optimiza el uso de recursos del servidor al evitar la apertura innecesaria de múltiples conexiones simultáneas, asegurando la integridad de las transacciones de los préstamos.

---

## 4. Patrón Strategy (Opcional - Recomendado para el simulador)
Si el sistema maneja diferentes tipos de créditos (Consumo, Hipotecario, Automotriz) con distintas fórmulas de cálculo, este patrón es ideal.

* **Funcionamiento:** Define una familia de algoritmos de cálculo, encapsula cada uno y los hace intercambiables.

**Justificación:** Facilita la adición de nuevos tipos de préstamos en el futuro sin modificar el código existente del simulador principal.

---

## Resumen de Trazabilidad
| Patrón | Módulo Relacionado | Archivo/Clase de Referencia |
| :--- | :--- | :--- |
| **MVC** | Sistema Completo | `src/controllers/`, `src/models/` |
| **State** | Gestión de Solicitudes | `SolicitudState.java` (o similar) |
| **Singleton** | Persistencia de Datos | `DatabaseConnection.java` |