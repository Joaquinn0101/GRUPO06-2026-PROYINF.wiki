###  HU 1 - Solicitar préstamo y recibir respuesta

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Sistema de Préstamos Digitales
    participant V as Servicio de Validación de Datos
    participant E as Sistema de Evaluación de Riesgo
    participant F as Pasarela de Firma Digital
    participant N as Notificaciones

    C->>S: Ingresa solicitud de préstamo (datos personales, monto, plazo)
    S->>S: Registra solicitud
    S->>V: Envía datos para validación de reglas de admisibilidad
    V->>S: Responde validación (admisible o no)
    alt Solicitud válida
        S->>E: Envía datos para evaluación de riesgo (puntaje)
        E->>S: Devuelve puntaje de crédito
        S->>S: Decide aprobación/rechazo basado en puntaje
        alt Aprobada
            S->>N: Envía notificación de aceptación al Cliente
            N->>C: Notificación de aceptación
            S->>F: Envía solicitud de firma digital (contrato)
            F->>C: Solicita firma digital
        else Rechazada
            S->>N: Envía notificación de rechazo al Cliente
            N->>C: Notificación de rechazo y motivos
        end
    else Solicitud no válida
        S->>N: Notificación de rechazo por admisibilidad
        N->>C: Notificación de rechazo por reglas de admisibilidad
    end

```
----

### HU 2 - Evaluación de Riesgo del Préstamo utilizando el modelo de Scoring

```mermaid
sequenceDiagram
    actor C as Cliente/Solicitante
    participant S as Sistema de Préstamos Digitales
    participant E as Motor de Scoring
    participant R as Motor de Reglas de Riesgo
    participant X as DICOM/Equifax
    participant N as Notificaciones

    S->>E: ejecutarScoring(solicitudId, datos)
    par Consulta externa
        E->>X: consultarFinanciera(rut)
        X-->>E: reporte
    and Preparación de features
        E->>E: prepararFeatures(datos, docs)
    end
    E-->>S: puntaje

    S->>R: evaluar(puntaje, politicas)
    R-->>S: decision {estado, umbral, motivo}

    alt Aprobada
        S->>N: enviarAceptacion(cliente, puntaje)
        N-->>C: notificarAceptacion
        S->>S: habilitarPasoFirma
    else Rechazada
        S->>N: enviarRechazo(cliente, motivo)
        N-->>C: notificarRechazo
    end

```

### HU 3 - Pagar cuotas de préstamo digitalmente

```mermaid

sequenceDiagram
    %% Personas & Sistemas
    actor C as Cliente
    participant D as Canal Digital (Web/App)
    participant S as Core Créditos
    participant R as Motor de Reglas de Pago
    participant G as Pasarela de Pago (Transbank/WebPay/ServiPag)
    participant B as Banco/Emisor
    participant N as Notificaciones
    participant K as Conciliación/Backoffice
    participant CMB as Servicio de Comprobantes

    %% (A) Recordatorios previos al vencimiento
    S->>S: Detecta cuotas próximas a vencimiento
    S->>N: Genera recordatorios (monto, fecha límite, link de pago)
    N-->>C: Envía Correo/WhatsApp con enlace a D

    %% (B) Inicio de pago
    C->>D: Inicia flujo y selecciona cuota pendiente
    D->>S: solicitarDetalleCuota(cuotaId)
    S-->>D: detalleCuota {monto, vencimiento, estado}
    C->>D: Elige medio de pago (Transbank/WebPay/ServiPag)

    %% (C) Validaciones de negocio
    D->>R: validarPago(cuotaId, reglas)
    alt Reglas OK
        R-->>D: validacion=OK
        D->>G: crearTransaccion(monto, metadata: cuotaId, refPago)
        G-->>D: redirectURL / token
        D-->>C: Redirige a formulario de G
        C->>G: Ingresa datos y confirma
        G->>B: Autorizar/Procesar cargo
        B-->>G: Autorización (aprobada/rechazada)
        alt Autorizada
            G->>S: webhook notificaResultado(refPago=OK, cuotaId, authCode)
            S->>S: actualizarEstadoCuota(cuotaId=pagada)
            S->>CMB: emitirComprobante(cuotaId, refPago, authCode)
            CMB-->>S: comprobantePDF/folio
            S->>N: enviarComprobante(cliente, comprobante)
            N-->>C: Comprobante y confirmación
            S->>K: registrarParaConciliacion(refPago, monto, fecha)
        else Rechazada por emisor
            G->>S: webhook notificaResultado(refPago=FAIL, motivo)
            S->>N: notificarFallo(cliente, motivo y opciones)
            N-->>C: Falla de pago
        end
    else Reglas NO OK (p.ej. más de una futura)
        R-->>D: validacion=FAIL {motivo}
        D-->>C: Mostrar rechazo y motivo (no se permite la operación)
    end

    %% (D) Conciliación diaria
    loop Cierre diario
        K->>G: obtenerLiquidaciones(día)
        G-->>K: archivo de liquidación
        K->>S: conciliar(refPago, montos, estados)
        S-->>K: conciliado/pendiente
    end

```


