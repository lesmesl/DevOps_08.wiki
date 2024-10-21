# Blacklist Service API - Documentación


Blacklist Service API es un microservicio que permite gestionar una lista negra global de correos electrónicos. Este servicio facilita a los sistemas internos la consulta sobre si un email está en la lista negra y la capacidad de agregar nuevos emails. Además, maneja adecuadamente los errores relacionados con la autenticación y el formato de los correos electrónicos. La API está diseñada bajo un modelo RESTful, exponiendo múltiples endpoints para su integración con otros sistemas.

## Arquitectura:
Este microservicio sigue los principios de microservicios modernos, proporcionando un API centralizado y autónomo. La autenticación se realiza mediante Bearer Tokens, lo que asegura que solo los sistemas autorizados pueden acceder y modificar la lista negra. La información se persiste en una base de datos relacional, recomendándose el uso de AWS RDS para una gestión escalable y segura.

### Ver soportes de Documentación: 

    * [**Workspace de Colecciones Postman: Lista Negra API Postman + Documentacion](https://www.postman.com/material-geoscientist-13340023/devops-08/collection/ex3pdbl/blacklist-service-api?action=share&creator=30444108)
    * [**Código de Colecciones Postman: Blacklist.json**](https://github.com/lesmesl/DevOps_08/blob/main/Blacklist%20Service%20API.postman_collection.json)

## Autenticación:
Exceptuando el endpoint de Health Check, todas las solicitudes requieren un Bearer Token. Para las pruebas, se utilizan los siguientes tokens:

- Token válido: `token-super-secreto`
- Token inválido: `error`

El token debe ser incluido en el encabezado **Authorization** de las solicitudes, por ejemplo:
`Authorization: Bearer token-super-secreto`

## Endpoints Documentados:

### Health Check (GET)

- **Descripción**: Verifica si el servicio de listas negras está operativo.
- **Endpoint**: `http://localhost:3000/blacklists/ping`
- **Método**: GET
- **Autenticación**: No requerida.
- **Parámetros**: Ninguno.

#### Respuesta esperada:
- **200 OK**: El servicio está en funcionamiento.

#### Ejemplo de Respuesta: pong


---

### Reset Database (POST)

- **Descripción**: Permite restablecer la base de datos de la lista negra a su estado inicial. Es una operación crítica que debe usarse con cuidado, ya que eliminará todos los registros actuales de la lista negra.
- **Endpoint**: `http://localhost:3000/blacklists/reset`
- **Método**: POST
- **Autenticación**: Requiere Bearer Token.
- **Parámetros**: Ninguno.

#### Respuesta esperada:
- **200 OK**: Base de datos restablecida.

#### Ejemplo de Respuesta Exitosa:
```json
{
    "msg": "Todos los datos fueron eliminados"
}
```
* Ejemplo de Respuesta de Error: 401 Unauthorized: Token is missing or invalid.
```json
{
    "msg": "Token is missing or invalid"
}
```

### Agregar Email a la Lista Negra (POST)

* Descripción: Crea una nueva entrada en la lista negra proporcionando un correo electrónico y otros detalles.
* Endpoint: http://localhost:3000/blacklists
* Método: POST
* Autenticación: Requiere Bearer Token.

* Parámetros:
  * email (String): Email del cliente a agregar.
  * app_uuid (String): UUID de la aplicación que realiza la solicitud.
  * blocked_reason (String): Motivo por el cual el email es agregado (opcional, máx. 255 caracteres).

* Respuesta esperada:
  * 201 Created: Email añadido exitosamente.
  * 409 Conflict: El email ya está en la lista negra.
  * 400 Bad Request: Formato inválido del email o parámetros faltantes.

* Ejemplo de Cuerpo de Solicitud:

```json
{
  "email": "testemail@example.com",
  "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
  "blocked_reason": "Suspicious activity"
}
```

* Ejemplo de Respuesta Exitosa:
```json
{
    "message": "Blacklist entry successfully registered."
}
```
### Consultar Email en Lista Negra (GET)
* Descripción: Obtiene detalles de un correo electrónico en la lista negra.
Endpoint: http://localhost:3000/blacklists/testemail@example.com
* Método: GET
* Autenticación: Requiere Bearer Token.
* Parámetros: Ninguno.
* Respuesta esperada:
  * 200 OK: Email encontrado en la lista negra.
* Ejemplo de Respuesta Exitosa:
```json
{
    "found": true,
    "reason": "Suspicious activity"
}
```
* Ejemplo de Respuesta de Error: 401 Unauthorized: Token is missing or invalid
```json
{
    "message": "Token is missing or invalid!"
}
```
### Agregar Email Duplicado a la Lista Negra (POST)
* Descripción: Intenta agregar un correo electrónico que ya ha sido añadido previamente a la lista negra.
* Endpoint: http://localhost:3000/blacklists
* Método: POST
* Autenticación: Requiere Bearer Token.
* Respuesta esperada: 409 Conflict: El email ya existe en la lista negra.
* Ejemplo de Respuesta de Error:
`The email is already blacklisted`

### Email con Formato Inválido (POST)
* Descripción: Intenta agregar un email con un formato inválido a la lista negra global.
* Endpoint: http://localhost:3000/blacklists
* Método: POST
* Autenticación: Requiere Bearer Token.
* Cuerpo de la Solicitud (Formato inválido):
```json
{
  "email": "example.com",
  "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
  "blocked_reason": "Suspicious activity"
}
```
* Respuesta esperada: 400 Bad Request: El email enviado no tiene un formato válido.
* Ejemplo de Respuesta de Error: Invalid parameters

### Consultar Email No Existente en Lista Negra (GET)
* Descripción: Consulta si un email no registrado está en la lista negra.
* Endpoint: http://localhost:3000/blacklists/noexist@example.com
* Método: GET
* Autenticación: Requiere Bearer Token.
* Respuesta esperada: 200 OK: Email no encontrado en la lista negra.
* Ejemplo de Respuesta Exitosa:
```json
{
    "found": false,
    "reason": "El correo electrónico no se encuentra en la lista negra."
}
```

### Email con Formato Inválido en Consulta (GET)
* Descripción: Intenta consultar un email con un formato inválido en la lista negra.
* Endpoint: http://localhost:3000/blacklists/example.com
* Método: GET
* Autenticación: Requiere Bearer Token.
* Respuesta esperada: 500 INTERNAL SERVER ERROR
* Ejemplo de Respuesta de Error:
```json
{
    "email": "Not a valid email address."
}
```