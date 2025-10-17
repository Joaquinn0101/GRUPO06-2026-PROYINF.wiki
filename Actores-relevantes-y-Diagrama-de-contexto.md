# Actores relevantes y Diagrama de contexto 

### 1. Cliente
Persona que interactúa con la WEB/APP para simular, solicitar, aportar antecedentes, recibir la evaluación, firmar contratos, obtener el desembolso y realizar pagos de cuotas.

### 2. Actores externos principales
- **Banco del Cliente**: Recibe la orden de desembolso y transfiere los fondos al solicitante.
- **Pasarelas de Pago (Webpay, Servipag, etc.)**: Procesan los pagos de cuotas y notifican al sistema.
- **Entidad Certificadora**: Realiza la firma digital avanzada de los contratos.
- **Clave Única**: Autentica la identidad del cliente.
- **DICOM / Equifax**: Proveen información crediticia y financiera para la evaluación de riesgo.

### 3. Actores internos
- **Analista de Crédito**: Usuario interno de la Institución. Supervisa y/o interviene en la fase de Evaluación de Riesgo para aprobar o rechazar manualmente las solicitudes que el modelo de Scoring no pudo resolver automáticamente.

## Diagrama de contexto

<img width="1016" height="608" alt="Captura de pantalla 2025-10-16 210412" src="https://github.com/user-attachments/assets/0fd03b8a-60aa-442c-a86b-6ba116c88486" />

