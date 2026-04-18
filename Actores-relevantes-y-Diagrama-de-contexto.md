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

```mermaid
flowchart TD
    %% Grupo de Usuarios
    subgraph Usuarios ["Capa de Interacción (Usuarios)"]
        Cliente(("Cliente\n(Persona Natural)"))
        Ejecutivo(("Ejecutivo\n(Validador)"))
    end

    %% Sistema Central
    subgraph Core ["Núcleo del Negocio"]
        Sistema[/"Sistema de Préstamos\nDigitales 2026"/]
    end

    %% Grupo de Seguridad e Identidad
    subgraph Seguridad ["Servicios de Identidad y Firma"]
        ClaveUnica[/"API Clave Única"/]
        Biometria[/"Servicio Biométrico"/]
        eCert[/"Entidad de Firma (FEA)"/]
    end

    %% Grupo de Datos y Operaciones
    subgraph Operaciones ["Servicios de Datos y Pagos"]
        BuroCredito[/"Buró de Crédito\n(Equifax/DICOM)"/]
        ServicioOCR[/"Servicio de Captura\nDigital (OCR)"/]
        BancoExt[/"Sistema Bancario\n(Transferencias)"/]
        Pasarelas[/"Portales de Pago\n(Webpay/Servipag)"/]
    end

    %% Interacciones Principales
    Cliente -- "1. Simula y Solicita" --> Sistema
    Sistema -- "2. Notifica Ofertas" --> Cliente
    
    %% Interacciones de Datos
    Sistema <--> BuroCredito
    Sistema <--> ServicioOCR
    
    %% Interacciones de Seguridad
    Sistema -- "3. Valida Identidad" --> ClaveUnica
    Sistema -- "4. Verifica Rostro" --> Biometria
    Sistema -- "5. Gestiona Firma" --> eCert
    eCert -.-> Cliente
    
    %% Interacciones del Ejecutivo (CORREGIDO)
    Ejecutivo -- "Audita firmas y\nrevisa fallos de OCR" --> Sistema
    Sistema -- "Deriva excepciones y\ncasos dudosos" --> Ejecutivo
    
    %% Interacciones de Dinero
    Sistema -- "6. Ordena Desembolso" --> BancoExt
    Pasarelas -- "Notifica Pagos" --> Sistema
    Cliente -- "Paga Cuota" --> Pasarelas

    %% Estilos Minimalistas y Seguros (Fondo blanco, texto negro)
    style Sistema fill:#ffffff,stroke:#0d47a1,stroke-width:4px,color:#000000
    style Usuarios fill:#ffffff,stroke:#1565c0,stroke-width:2px,color:#000000
    style Seguridad fill:#ffffff,stroke:#006064,stroke-width:2px,color:#000000
    style Operaciones fill:#ffffff,stroke:#424242,stroke-width:2px,color:#000000
```