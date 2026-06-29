# Pruebas de Carga y Rendimiento (Apache JMeter)

Para evaluar la capacidad de respuesta y estabilidad de la arquitectura del simulador bancario bajo condiciones de estrés, se diseñó un Plan de Pruebas de Performance utilizando **Apache JMeter**, de acuerdo con los requerimientos del Hito 5.

## 1. Diseño del Plan de Pruebas
Se plantearon tres escenarios de carga enfocados en las Historias de Usuario (HUs) más críticas del sistema, evaluando tanto la lógica de negocio como la concurrencia en la base de datos.

| Prueba | Historia de Usuario | Endpoint | Condiciones de Carga (Stress) | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Prueba 1** | HU #2 (Simulación de Préstamo) | `POST /loans/simulate` | 100 usuarios concurrentes enviando datos financieros en un *ramp-up* de 30 segundos. | La API debe procesar el *scoring* matemático y responder en **< 1 segundo**. | **Ejecutada** |
| **Prueba 2** | HU #1 (Solicitar Préstamo) | `POST /loans/apply` | 50 usuarios concurrentes enviando formularios de solicitud simultáneamente en 15 segundos. | Registro exitoso en DB sin bloqueos. Tiempo de respuesta **< 2 segundos** (Código 201). | Planificada |
| **Prueba 3** | HU #8 (Validación de Identidad) | `POST /loans/login` | Bombardeo de 200 peticiones de inicio de sesión en un lapso de 60 segundos. | Generación de JWT y validación de *hash* en **< 1.5 segundos** por usuario. | Planificada |

---

## 2. Ejecución de la Prueba
De acuerdo con las instrucciones, se procedió a ejecutar la **Prueba 1** aislando el servicio de simulación matemática. 

* **Configuración del entorno:** Backend levantado localmente mediante contenedores Docker (`docker compose up --build`).
* **Datos de prueba (Payload):** Se inyectó un objeto JSON con las variables `income`, `amount`, `term`, `seniority` y `existing_debt`.
* **Métrica de evaluación:** Response Time Graph.

*(Nota: La evidencia gráfica ha sido versionada en el repositorio bajo la carpeta `loadtests/`)*.

<img width="1432" height="677" alt="ResponseTime_Prueba1_HU2_Simulador" src="https://github.com/user-attachments/assets/f7759d7e-4830-4cb0-9738-6055a71c0078" />


---

## 3. Análisis de Resultados

Tras someter el endpoint al bombardeo de **100 hilos concurrentes**, se observó lo siguiente:

1. **Cumplimiento del objetivo:** **Se alcanzó holgadamente el resultado esperado.** La meta referencial era que el sistema respondiera en menos de 1 segundo (1000 milisegundos). 
2. **Rendimiento real:** Como se evidencia en el gráfico de *Response Time*, el 100% de las peticiones fueron procesadas con éxito (HTTP 200 OK). El tiempo máximo de latencia alcanzó un *peak* de apenas **16 milisegundos**, manteniéndose la gran mayoría de las transacciones entre los 2 y 14 ms.
3. **Conclusión Arquitectónica:** El procesador manejó el estrés del cálculo matemático (Scoring y Probabilidad) de manera óptima. La decisión de aislar esta lógica a nivel de backend demuestra que la aplicación es altamente estable y no presenta cuellos de botella bajo la concurrencia definida.