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
    actor C as Cliente
    participant D as Canal Digital
    participant S as Motor de Préstamos
    participant R as Motor de Reglas de pago
    participant G as Pasarela tipo Transbank/WebPay/ServiPag
    participant N as Notificaciones

    S->>N: Recordatorios (monto, fecha, link)
    N-->>C: Aviso de pago

    C->>D: Selecciona cuota y medio
    D->>S: detalleCuota(cuotaId)
    S-->>D: {monto, vencimiento, estado}
    D->>R: validar(cuotaId)
    alt OK
        D->>G: crearTransaccion(monto, ref)
        G-->>S: webhook(resultado, ref)
        alt Aprobada
            S->>S: marcarPagada(cuotaId)
            S->>N: enviarComprobante
            N-->>C: Comprobante
        else Rechazada
            S->>N: notificarFallo
            N-->>C: Motivo
        end
    else No permitido
        R-->>D: motivo
        D-->>C: Mostrar motivo
    end

```


