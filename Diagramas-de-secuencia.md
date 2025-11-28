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
### HU 5 - Acceso Seguro y Centralizado a la Información del Cliente

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'fontSize': '16px', 'fontFamily': 'arial'}}}%%
sequenceDiagram
    autonumber
    actor User as Cliente
    participant FE as Frontend (React/Vite)
    participant BE as Backend (Node/Express)
    participant DB as Base de Datos (PostgreSQL)

    %% CA 1: Registro de Identidad Única
    rect rgba(255, 255, 255, 0.1)
        note right of User: Fase 1: Registro de Cuenta
        User->>FE: Ingresa Datos (RUT, Nombre, Email, Pass)
        FE->>FE: normalizeRut(rut)
        FE->>BE: POST /loans/register {rut, email, pass...}
        activate BE
        BE->>BE: Zod: Valida y Limpia RUT
        BE->>BE: bcrypt: Hashea Contraseña
        BE->>DB: INSERT INTO users (rut, email, hash...)
        activate DB
        alt RUT o Email Duplicado
            DB-->>BE: Error (Constraint Violation)
            BE-->>FE: 409 Conflict
            FE-->>User: Muestra "Usuario ya registrado"
        else Éxito
            DB-->>BE: Retorna User ID
            BE->>BE: Genera Token JWT
            BE-->>FE: 201 Created {token, user_data}
        end
        deactivate DB
        deactivate BE
    end

    %% CA 2: Validación de Credenciales (Login)
    rect rgba(0, 255, 255, 0.05)
        note right of User: Fase 2: Autenticación (Login)
        User->>FE: Ingresa Credenciales (RUT, Pass)
        FE->>BE: POST /loans/login {rut, pass}
        activate BE
        BE->>BE: Zod: Limpia RUT
        BE->>DB: SELECT * FROM users WHERE rut = $1
        activate DB
        DB-->>BE: Retorna User Hash
        deactivate DB
        BE->>BE: bcrypt.compare(pass, hash)
        
        alt Credenciales Válidas
            BE->>BE: Genera Token JWT
            BE-->>FE: 200 OK {token, user_data}
            FE->>FE: AuthContext: Guarda Token (LocalStorage)
            FE->>User: Redirige a /dashboard
        else Credenciales Inválidas
            BE-->>FE: 401 Unauthorized
            FE-->>User: Muestra "RUT o Clave incorrecta"
        end
        deactivate BE
    end

    %% CA 3 & 4: Privacidad y Visualización (Dashboard)
    rect rgba(0, 255, 0, 0.05)
        note right of User: Fase 3: Acceso al Espacio Personal
        User->>FE: Intenta acceder a /dashboard
        
        alt Sin Token (CA 3)
            FE->>FE: ProtectedRoute: ¿Existe Token?
            FE-->>User: Redirige a /login
        else Con Token (CA 4)
            FE->>BE: GET /loans/dashboard (Header: Bearer Token)
            activate BE
            BE->>BE: jwt.verify(token)
            BE->>DB: SELECT * FROM loan_requests WHERE rut = user.rut
            activate DB
            DB-->>BE: Lista de Solicitudes
            deactivate DB
            BE-->>FE: 200 OK JSON {solicitudes, pagos}
            FE-->>User: Visualiza Historial y Estado
        end
        deactivate BE
    end
```

-------

## HU 6 - Visualización y descarga del contrato pre-aprobado
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'fontSize': '16px'}}}%%
sequenceDiagram
    actor C as Cliente
    participant FE as Frontend (React/Vite)
    participant BE as Backend (Node/Express)
    participant DB as Base de Datos (PostgreSQL)
    participant DOC as Motor de Documentos (PDF)

    Note over C, FE: Precondición: La solicitud está en estado "Aprobada"

    C->>FE: Hace clic en "Ver Borrador de Contrato"
    FE->>BE: GET /loans/contract/preview/:id

    rect rgb(30, 35, 40)
        Note right of BE: Recopilación de Datos
        BE->>DB: Consulta datos de solicitud y cliente
        DB-->>BE: Retorna: Datos Personales + Condiciones (Monto, Tasa)
    end

    rect rgb(45, 50, 60)
        Note right of BE: Generación de Archivo
        BE->>DOC: Envía datos para renderizar plantilla
        Note over DOC: Aplica marca de agua:<br/>"BORRADOR - SIN VALIDEZ LEGAL"
        DOC-->>BE: Retorna archivo PDF (Buffer/Stream)
    end

    alt Generación Exitosa
        BE-->>FE: 200 OK (Archivo PDF)
        FE-->>C: Descarga automática o abre visor PDF
        C->>C: Revisa términos (Monto, Tasa, Cuota)
    else Error en Generación
        BE-->>FE: 500 Internal Server Error
        FE-->>C: Muestra mensaje "No se pudo generar el documento"
    end

```
