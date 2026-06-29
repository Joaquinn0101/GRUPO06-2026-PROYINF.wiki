# Inspección de Código con SonarQube

**Nota:** Resultado de la evaluación de *quality issues* haciendo uso de SonarQube.
La imagen versionada se encuentra en la carpeta `inspections/`.

## Quality Issues Detectados

A continuación, se documentan los resultados de la inspección estática, describiendo dos *quality issues* detectados y sus severidades.

### 1. Uso de función global

* **Línea:** 21
* **Archivo:** `Proyecto/backend/calculadora.js`
* **Tipo:** Code Smell
* **Severidad:** Minor
* **Esfuerzo estimado:** 2 min

**Descripción:**
SonarCloud detecta un problema de consistencia al utilizar la función global `parseFloat` en lugar del método estático de la clase `Number`.

### 2. Uso de función global

* **Línea:** 29
* **Archivo:** `Proyecto/backend/calculadora.js`
* **Tipo:** Code Smell
* **Severidad:** Minor
* **Esfuerzo estimado:** 2 min

**Descripción:**
De manera idéntica al primer issue, se detecta el uso repetido de la función global `parseFloat` en la línea 29 del mismo archivo, perpetuando la falta de consistencia.

## Recomendaciones y Plan de Acción

En respuesta a las recomendaciones hechas por la aplicación:

* **Recomendación de SonarCloud:** Reemplazar las llamadas de `parseFloat` por el método estático `Number.parseFloat`.
* **Decisión:** Ambas recomendaciones se consideran y serán abordadas en la mejora del código.
* **Justificación:** Se decide integrar esta solución, ya que la corrección requiere un esfuerzo mínimo, 4 minutos en total, y mejora la consistencia del backend sin alterar la lógica de los cálculos de la calculadora.


<img width="1192" height="392" alt="Inspections_screenshot" src="https://github.com/user-attachments/assets/5bf5b207-b4bb-493f-96cb-e27256115fed" />
