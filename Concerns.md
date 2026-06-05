## 1. Evaluación de Arquitectura (ATAM)

Basándonos en el análisis de atributos de calidad para la arquitectura de software, hemos identificado 3 *concerns* (preocupaciones) fundamentales para nuestro sistema de préstamos bancarios.

### A. Modificabilidad (Modifiability)

La modificabilidad es sistemáticamente el atributo de calidad más demandado en la industria.

* **Concern:** Reducir el acoplamiento (*Reduce coupling*) y facilitar el agregado o modificación de funcionalidad (*Add or modify functionality*).

* **Impacto en Arquitectura:** En el sector financiero, las normativas y fórmulas (como las tasas de interés) cambian con frecuencia. Este *concern* exige que nuestra lógica de cálculo en Java esté estrictamente desacoplada de la interfaz de usuario y de la persistencia de datos, permitiendo anticipar cambios en el software.

### B. Disponibilidad (Availability)

* **Concern:** Detectar fallas (*Detect faults*) y recuperarse de ellas (*Recover from faults*).

* **Impacto en Arquitectura:** La mayoría de los escenarios de disponibilidad se centran en mantener la capacidad operativa frente a fallas. En nuestro sistema, si ocurre un error de software o desconexión durante la simulación de un préstamo, no se debe perder el estado de la solicitud. La arquitectura debe incorporar manejo de excepciones robusto y auditoría de transacciones (*Transaction auditing and logging*).

### C. Seguridad (Security)

* **Concern:** Autorización (*Authorization*) y resistencia a ataques (*Resist attack*).

* **Impacto en Arquitectura:** Al manejar datos financieros sensibles, las decisiones arquitectónicas deben forzar controles de acceso basados en roles (cliente vs. ejecutivo) y validación estricta de entradas en todas las capas del sistema.

---

## 2. Análisis del Diseño Actual y Brechas

* **Modificabilidad:** Actualmente, el diseño utiliza el paradigma orientado a objetos para encapsular la calculadora de préstamos. **Cambio necesario:** Para cumplir plenamente con la reducción de acoplamiento, se propone refactorizar implementando el patrón *Strategy*, permitiendo intercambiar lógicas de cálculo de forma dinámica.

* **Disponibilidad:** El código actual maneja excepciones básicas en Java. **Cambio necesario:** Se debe implementar un sistema centralizado de *logging* y un almacenamiento temporal del estado de la sesión para evitar pérdida de datos del cliente ante caídas inesperadas.

* **Seguridad:** Las vistas están separadas, pero falta robustez. **Cambio necesario:** Implementar un *middleware* o filtro de autorización que valide los permisos de la sesión antes de ejecutar cualquier cálculo o asignación de crédito.

---

## 3. Trade-offs y Riesgos Asociados

* **Trade-off 1 (Seguridad vs. Rendimiento):** Implementar múltiples capas de validación y autorización mejora la resistencia a ataques, pero sacrifica la latencia del sistema (*Latency*).

  * **Riesgo:** Un aumento en el tiempo de respuesta podría afectar negativamente la experiencia del usuario final al cotizar préstamos.

* **Trade-off 2 (Modificabilidad vs. Simplicidad):** Diseñar para la extensibilidad (*Designing for extensibility*) requiere patrones de diseño más abstractos.

  * **Riesgo:** Aumenta la complejidad técnica del código, lo que eleva la curva de aprendizaje para los desarrolladores y el tiempo necesario para implementar nuevas funciones.