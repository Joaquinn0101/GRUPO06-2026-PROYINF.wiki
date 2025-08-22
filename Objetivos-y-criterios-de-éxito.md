# Objetivos y criterios de éxito

## Objetivo general
Diseñar e implementar un **servicio 100% digital y escalable** para Préstamos de Consumo del segmento Personas Naturales, que **recupere participación de mercado** y **mejore la eficiencia** operativa y la **satisfacción** del cliente (autoatención Web/App).  

## Contexto
- Participación y rentabilidad a la baja por **costos altos** y **procesos lentos**.
- Estrategia: **transformación digital** del producto de préstamos y sus procesos críticos.  

## Modelo Scoring
Se refiere a la identificación y búsqueda de la base de los antecedentes financieros del cliente, y basada en una calificación de 1-100, donde 100 es la calificación más alta y con un estado financiero limpio del cliente, y 0 es la calificación más baja con un estado financiero bajo por parte del cliente.

## Alcance del Hito:
1. **Campaña de manera opcional:** scoring masivo y oferta preaprobada por monto.
2. **Simulación y sistema de cobranza:** configuración simple y completa (monto, plazo, tasa, costos) que empuje a **Solicitar**.
3. **Solicitud:** captura de datos + carga de documentos; validación de **Reglas de Admisibilidad**.
4. **Evaluación de riesgo:** **Modelo de Scoring**, luego las **Reglas de Evaluación** y, finalmente la toma decisión por parte del equipo financiero.
5. **Firma de documentos:** autenticación (Biometría/Clave Única) y **Firma Digital Avanzada** (eCert); envío por mail y resguardo digital.
6. **Activación:** alta de la operación en el **Core** una vez validados los pasos previos.
7. **Desembolso en cualquier momento:** transferencia online 24/7 a cuenta del cliente.
8. **Cobranza & Notificaciones:** avisos proactivos por canales digitales (web, app, whatsapp, mail).
9. **Pago de cuotas:** portales (Transbank/Servipag/otros), con **Reglas de Pago** (ej. no pago de más de 1 cuota futura) y confirmación al Core.

## Criterios de éxito (SLA/NPS/CSAT)
- **SLA aprobación**: ≤ **24 horas** (después de la solicitud dicha y aprobada por el equipo).
- **SLA desembolso**: ≤ **1 hora** desde activación.
- **Conversión** De la Simulación hecha y dada con la solicitud, este debe ser mayor o igual que la decisión tomada.
- **NPS/CSAT** digital ≥ **Z**. (Se entiende por NPS como el puntaje o fidelidad que posee el cliente en términos financieros, mientras que el CSAT se entiende como la satisfacción del cliente)

## Reglas y recursos clave
- **Reglas**: Admisibilidad, Evaluación de Riesgo, Pagos.
- **Servicios externos**: Biometría, Clave Única, Firma Digital Avanzada, Burós (DICOM/Equifax), Webpay/Transbank/Servipag, mensajería (SMS/Email/WhatsApp).
