```mermaid
sequenceDiagram
    actor C as Cliente/Solicitante
    participant B as Canal Web/App
    participant S as Orquestador Solicitudes
    participant E as Motor de Scoring
    participant R as Reglas de Riesgo
    participant X as DICOM/Equifax
    participant N as Notificaciones

    C->>B: enviarSolicitudCompleta(datos, documentos)
    B->>S: recepcionarSolicitud(datos, documentos)
    S-->>B: ok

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
