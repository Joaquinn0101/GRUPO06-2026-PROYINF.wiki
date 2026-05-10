# Arquitectura del Sistema

Esta sección describe la organización técnica y estructural del sistema de préstamos bancarios. El diseño se basa en una **Arquitectura en Capas** y sigue el patrón **Modelo-Vista-Controlador (MVC)** para garantizar la escalabilidad y el desacoplamiento de componentes.


## Historia de Usuario 10:
## 1. Visión General
El sistema está diseñado bajo un modelo de tres capas principales, lo que permite separar la interfaz de usuario de la lógica de procesamiento de créditos y la gestión de datos.

### Modelo de Capas:
* **Capa de Presentación (Frontend):** Desarrollada para ser intuitiva, permite la interacción del cliente (simulación/solicitud) y del administrador (revisión de documentos).
* **Capa de Negocio (Backend):** Contiene el motor de cálculo de tasas, la validación de requisitos y la máquina de estados que gestiona las solicitudes en estado "Pendiente".
* **Capa de Persistencia (Base de Datos):** Encargada del almacenamiento seguro de perfiles de usuario, historiales de préstamos y documentos adjuntos.

## 2. Estructura del Proyecto
Basado en el entorno de desarrollo actual, el repositorio se organiza de la siguiente manera para facilitar la trazabilidad:

* `/src`: Contiene el código fuente del backend y lógica de negocio.
* `/templates` o `/public`: Archivos de la capa de presentación.
* `/tests`: Scripts de validación y pruebas unitarias (como `test_recomendacion.py`) que aseguran la integridad de los cálculos de préstamos.
* `/docs`: Documentación técnica y versiones del informe en LaTeX.

---

## 3. Justificación de Decisiones Técnicas
* **Patrón MVC:** Se eligió para facilitar el trabajo en paralelo de los miembros del **Grupo 6**, permitiendo que los cambios en la interfaz no afecten la lógica de cálculo del banco.
* **Validación de Capas:** La implementación de pruebas unitarias independientes permite verificar la lógica de aprobación de créditos sin necesidad de levantar toda la infraestructura del frontend.

<img width="1091" height="477" alt="44baf419-a23e-471d-ada3-09ee0a407212" src="https://github.com/user-attachments/assets/1ccad8fc-a9f5-4735-93f4-61d3b8082875" />