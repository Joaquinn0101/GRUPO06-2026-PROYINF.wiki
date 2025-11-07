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

*  Método: POST

* Ruta: /loans/register

* Autenticación: No requerida.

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