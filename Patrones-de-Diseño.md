# Justificación de Patrones y Trazabilidad 🛠️

En cumplimiento con los requerimientos técnicos, esta sección detalla los patrones de arquitectura y diseño implementados en el código fuente, referenciando explícitamente las clases participantes, sus responsabilidades y la trazabilidad con nuestras pruebas unitarias.

## 1. Patrones de Arquitectura y Diseño Aplicados

### Modelo-Vista-Controlador (MVC)
El proyecto estructura el código separando las responsabilidades de almacenamiento, reglas de negocio y visualización.
* **Clases Participantes:** Entidades en `src/models/` (como `Usuario` y `Prestamo`), gestores en `src/controllers/`, y archivos de presentación en `src/views/`.
* **Responsabilidad:** Los *Models* encapsulan los atributos de la base de datos, los *Controllers* actúan como intermediarios recibiendo el input del cliente, y las *Views* renderizan las pantallas del simulador y el panel de control.

### Patrón Facade (Controlador de Dominio)
Se implementó para simplificar la interacción del administrador con el sistema de aprobación, unificando operaciones complejas en una sola interfaz.
* **Clase Participante:** `PanelAdministrativo`.
* **Responsabilidad:** Expone métodos centralizados como `aprobar_solicitud` y `rechazar_solicitud`. Esta clase se encarga de orquestar el cambio de estado de la solicitud y notificar al sistema sin que la vista del administrador deba conocer la lógica interna de la base de datos.

### Patrón Strategy (Servicio de Recomendación)
Utilizado para encapsular la lógica de negocio relacionada con la evaluación de los perfiles financieros, permitiendo que el algoritmo pueda escalar o cambiar en el futuro sin afectar el resto del sistema.
* **Clase Participante:** `SistemaRecomendacion`.
* **Responsabilidad:** A través de su método `recomendar_prestamo`, procesa los antecedentes del usuario y aplica el algoritmo de evaluación de riesgo para determinar el monto y la viabilidad del crédito.

---
## 2. Trazabilidad de Pruebas Unitarias
Para garantizar la robustez del sistema y cumplir con los requisitos de calidad del Grupo 6, se implementó una suite de pruebas unitarias enfocada en la capa de negocio. La trazabilidad entre los scripts de prueba y las clases funcionales es la siguiente:

| Archivo de Prueba | Clase Testeada | Funcionalidad Validada |
| :--- | :--- | :--- |
| `test_recomendacion_endpoint.py` | `TestRecomendacionEndpoint` | Verifica que el endpoint `/loans/recommend` retorne monto y score correcto para un perfil financiero válido, y que rechace métodos HTTP incorrectos respondiendo con código 404. |
| `test_simulate_endpoint.py` | `TestSimulateEndpoint` | Valida que el endpoint `/loans/simulate` retorne score y probabilidad para datos válidos. Además evidencia un bug: al ingresar todos los valores en cero, el sistema retorna score 1 en lugar de 0. |


---
Los archivos .py están ubicados aqui: [Ver archivos](https://github.com/Joaquinn0101/GRUPO06-2026-PROYINF/tree/dev/tester)
---

<img width="827" height="646" alt="0adbadf8-e42a-41ce-a476-789ef7edbf48" src="https://github.com/user-attachments/assets/2a263894-5670-4ac8-9d98-5fdee0f28bc9" />

<img width="1091" height="477" alt="44baf419-a23e-471d-ada3-09ee0a407212" src="https://github.com/user-attachments/assets/42d500c2-91ac-4899-b62e-e99c54762902" />


