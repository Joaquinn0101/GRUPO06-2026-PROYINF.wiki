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

### HU 2 - Simulación de Préstamo

```mermaid
sequenceDiagram
    actor C as Cliente
    participant F as Frontend (UI)
    participant B as Backend (API del Sistema)
    participant M as Motor de Cálculo

    C->>F: Ingresa Monto y Plazo en el formulario
    C->>F: Hace clic en el botón "Simular"

    F->>B: POST /api/simulacion (monto, plazo)

    alt Datos de entrada son inválidos (fuera de límites)
        B-->>F: Respuesta de Error 400 ("Monto o plazo no válido")
        F->>C: Muestra mensaje de error claro
    else Datos de entrada son válidos
        B->>M: calcularCuota(monto, plazo)
        M-->>B: {cuotaMensual, costoTotal, tasaAnual}
        B-->>F: Respuesta Exitosa 200 (cuota, CTC, TAN)
        F->>C: Muestra la cuota mensual, Costo Total del Crédito y Tasa de Interés
        
        C->>F: Hace clic en el botón "Solicitar"
        F->>F: Redirige al formulario de solicitud formal
    end

```

### HU 3 - Pagar cuotas de préstamo digitalmente

```mermaid

sequenceDiagram
    actor C as Cliente
    participant D as Canal Digital
    participant S as Motor de Préstamos
    participant R as Motor de Reglas de Pago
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



### HU 4 - Ver Historial y Estado de Solicitudes

```mermaid

sequenceDiagram
    actor C as Cliente
    participant F as Frontend (UI)
    participant B as Backend (API)
    participant DB as Base de Datos

    C->>F: Accede al Panel de Usuario (ej. clic en "Mis Solicitudes")

    alt Sesión del cliente es Válida
        F->>B: GET /api/panel-usuario (con token de autenticación)
        
        par Consultas en Paralelo a la Base de Datos
            B->>DB: SELECT * FROM solicitudes WHERE cliente_id = ?
            DB-->>B: [solicitud1, solicitud2, ...]
        and
            B->>DB: SELECT * FROM ofertas_campana WHERE cliente_id = ?
            DB-->>B: [oferta_preaprobada]
        end

        B-->>F: 200 OK {solicitudes: [...], ofertas: [...]}

        note over F: El Frontend procesa los datos para construir la vista del panel.

        loop por cada solicitud en la lista recibida
            alt estado es 'Pendiente'
                F->>C: Muestra fila con fecha de envío y estado "En Evaluación"
            else estado es 'Aprobada' o 'Rechazada'
                F->>C: Muestra fila con fecha de decisión y cuota estimada
            end
        end

        opt Si existen ofertas de campaña
            F->>C: Muestra sección destacada con monto preaprobado
        end

    else Sesión del cliente es Inválida o ha Expirado
        F->>B: GET /api/panel-usuario (con token inválido)
        B-->>F: 401 Unauthorized
        F->>F: Redirige al Cliente a la página de Login
    end

```
### HU 5 - Ver Historial y Estado de Solicitudes

```mermaid
sequenceDiagram
    actor C as Cliente
    participant F as Frontend (UI)
    participant B as Backend (API)
    participant DB as Base de Datos

    note over C, DB: Flujo de Inicio de Sesión
    C->>F: Ingresa RUT y Clave
    C->>F: Clic en "Iniciar Sesión"
    F->>B: POST /api/login (rut, clave)
    
    B->>DB: Consultar usuario por RUT
    DB-->>B: Devuelve datos de usuario (incl. hash de clave)
    B->>B: Valida si la clave ingresada coincide con el hash
    
    alt Credenciales Correctas (Login OK)
        B->>B: Genera Token de Sesión (JWT)
        B-->>F: 200 OK {token: "jwt...", datosUsuario}
        F->>F: Almacena el token de forma segura (ej. cookie)
        F->>C: Redirige al Panel Personal (/panel-usuario)
        
    else Credenciales Incorrectas
        B-->>F: 401 Unauthorized ("RUT o clave inválida")
        F->>C: Muestra mensaje de error genérico
    end
    
    %% --- Separador de flujos ---

    note over C, DB: Flujo de Acceso a Ruta Protegida (Sesión Activa)
    C->>F: Accede a "Mis Solicitudes" (Ruta protegida)
    
    alt Sesión Válida (Token existe)
        F->>B: GET /api/mis-solicitudes (Header: Authorization: Bearer [token])
        B->>B: Valida firma y expiración del Token
        B->>DB: Consultar datos (usando cliente_id del token)
        DB-->>B: [Datos solicitados]
        B-->>F: 200 OK {datos: [...]}
        F->>C: Muestra la página "Mis Solicitudes"
        
    else Sesión Inválida (Token no existe o expiró)
        F->>B: GET /api/mis-solicitudes (Header sin token o token inválido)
        B-->>F: 401 Unauthorized
        F->>F: Limpia sesión/token inválido
        F->>C: Redirige a la página de Login
    end

```
