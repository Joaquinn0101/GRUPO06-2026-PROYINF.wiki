# Actores relevantes y Diagrama de contexto 

### **Cliente**: Persona natural que busca financiamiento.

Justificación: Es el actor central que interactúa con la plataforma para simular bajo la nueva modalidad inteligente, subir documentos para OCR y realizar la firma biométrica.


### **Ejecutivo de Negocios**: Usuario interno del banco.

Justificación: Utiliza el panel de control para revisar los respaldos digitalizados por el sistema y gestionar aprobaciones manuales o excepciones que el motor automático no resuelva.


### **Buró de Crédito (Equifax / DICOM)**: Proveedor externo de información financiera.

Justificación: Provee la data necesaria para que el simulador inteligente calcule la probabilidad de aprobación y sugiera un monto óptimo basado en el historial real.

### **Servicio de Captura Digital (OCR)**: Sistema tecnológico de procesamiento de imágenes.

Justificación: Encargado de escanear y extraer automáticamente la información de cédulas, liquidaciones y certificados, reduciendo el ingreso manual de datos y errores de digitación.

### **Clave Única (Estado de Chile)**: Sistema de autenticación ciudadana.

Justificación: Actúa como primer factor de validación de identidad obligatorio antes de proceder a la firma de los documentos legales.

### **Servicio de Validación Biométrica**: Proveedor de identidad digital.

Justificación: Realiza la captura facial para asegurar la integridad y consistencia del proceso, evitando fraudes de suplantación de identidad.

### **Entidad Certificadora (eCert Chile)**: Autoridad de registro y firma.

Justificación: Provee la infraestructura para la Firma Electrónica Avanzada (FEA) del contrato y pagaré, otorgando validez legal al préstamo.

### **Portales de Pago (Webpay / Servipag / Onepay)**: Plataformas de recaudación externas.

Justificación: Facilitan el pago de cuotas del préstamo bajo las reglas definidas por la institución (como límites de pago de cuotas futuras).

## Justificación de la Actualización de Actores

La estructura de actores se ha modificado respecto al semestre anterior para alinearse con el plan de transformación digital 100% escalable definido para el periodo 2026. Las razones fundamentales son:


Optimización de SLAs: La incorporación de los servicios de OCR y Buró de Crédito en etapas tempranas responde al objetivo de reducir el tiempo de aprobación de una semana a menos de 24 horas mediante la automatización de la captura y evaluación.


Seguridad de Grado Bancario: Se añaden la Biometría Facial y la Clave Única como actores críticos para cumplir con los estándares de validación de identidad necesarios para la firma de contratos digitales.


Autogestión Inteligente: La interacción proactiva con el sistema de Scoring permite que el actor Cliente reciba recomendaciones dinámicas en lugar de solo cálculos estáticos, mejorando la satisfacción y la tasa de aprobación.

## Diagrama de contexto
<img width="8192" height="2943" alt="Diagrama de contexto - hito2_2026" src="https://github.com/user-attachments/assets/e766c0e2-a866-4b67-9886-779e0513527e" />


