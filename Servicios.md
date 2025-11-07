# Servicios (Documentación de API)
La API de la plataforma de préstamos está diseñada para manejar el escenario principal del prototipo: el flujo de un cliente, desde su registro hasta la consulta de sus productos.

La API tiene el prefijo base /loans.

La utilización de la API sigue este contexto:

1. **Registro**: Un usuario nuevo crea su cuenta (POST /loans/register).

2. **Autenticación**: El usuario inicia sesión y recibe un token JWT (POST /loans/login).

3. **Solicitud**: El usuario (o un visitante) puede pedir un préstamo (POST /loans/apply).

4. **Consulta (Protegida)**: El usuario, ya autenticado, usa su token JWT para consultar su dashboard personal, ver sus préstamos y acceder a sus pagos (GET /loans/dashboard).

A continuación, se detalla la especificación técnica de cada servicio (endpoint).

## Rutas de Autenticación (Públicas):
Estas rutas se usan para el registro e inicio de sesión de usuarios.

### 1. Registrar Usuario
Crea una nueva cuenta de usuario en la base de datos.

* **Método:** POST
* **Ruta:** /loans/register
* **Autenticación:** No requerida.

#### Request Body (JSON):

    {
        "rut": "11111111-1",
        "full_name": "Nombre Completo del Usuario",
        "email": "usuario@correo.com"
        "password": "miClaveSecreta123"
    }

#### **Respuesta Exitosa (201 Created)**: Devuelve el token JWT para la sesión y el ID del usuario creado.

    {
        "token": "eyJhbGciOi...[JWT_TOKEN]...",
        "user_id": 1,
        "message": "Registro exitoso."
    }

#### **Respuestas de Error:**
*  400 (Bad Request): Si la validación de Zod falla (ej. RUT inválido, clave corta).

   {"error": "validation_error", "issues": [...]}

* 409 (Conflict): Si el RUT o el Email ya existen.

   {"error": "El RUT o Email ya se encuentra registrado."}

### 2. Iniciar Sesión (Login)
Autentica a un usuario usando su RUT y contraseña.

* **Método:** POST
* **Ruta:** /loans/login
* **Autenticación:** No requerida.

#### Request Body (JSON):
    {
        "rut": "11111111-1",
        "password": "miClaveSecreta123"
    }
#### **Respuesta Exitosa (200 OK):** Devuelve un nuevo token JWT para la sesión. 
    {
        "token": "eyJhbGciOi...[JWT_TOKEN]...",
        "user_id": 1,
        "full_name": "Nombre Completo del Usuario"
    }

#### **Respuestas de Error:**
* **400 (Bad Request):** Si la validación de Zod falla.
* **401 (Unauthorized):** Si el RUT no existe o la contraseña es incorrecta.

    { "error": "RUT o clave inválida." }

## Rutas de Préstamos y Dashboard:

### 1. Aplicar a un Préstamo
Envía una nueva solicitud de préstamo. El backend la recibe, calcula el scoring y la aprueba/rechaza inmediatamente.

* **Método:** POST
* **Ruta:** /loans/apply
* **Autenticación:** No requerida.

#### Request Body (JSON):
    {
        "rut": "12345678-5",
        "full_name": "Cliente Solicitante",
        "email": "cliente@correo.com",
        "phone": "+56912345678",
        "amount": 500000,
        "term_months": 12,
        "income": 750000
    }

#### **Respuesta Exitosa (201 Created):** Devuelve el ID de la solicitud, el estado final y el puntaje.
    {
        "id": 101,
        "status": "aprobada",
        "scoring": 75
    }
#### **Respuestas de Error:**
* **400 (Bad Request):** Si la validación de Zod falla (ej. RUT inválido, monto negativo).

    { "error": "validation_error", "issues": [...] }

### 2. Consultar Estado de Préstamo
Obtiene el estado y scoring de una solicitud de préstamo específica.

* **Método:** GET

* **Ruta:** /loans/:id/status

* **Autenticación:** No requerida.

* **Parámetro de URL:** :id (El ID numérico de la solicitud de préstamo).

Ejemplo: /loans/101/status 

#### Respuesta Exitosa (200 OK):
    {
        "id": 101,
        "status": "aprobada",
        "scoring": 75
    }
#### **Respuestas de Error:**
* **404 (Not Found):** Si no se encuentra un préstamo con ese id .

    { "error": "not_found" }

