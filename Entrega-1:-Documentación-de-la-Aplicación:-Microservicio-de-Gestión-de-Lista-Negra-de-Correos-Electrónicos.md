# Documentación de la Aplicación: Microservicio de Gestión de Lista Negra de Correos Electrónicos

Este documento detalla el desarrollo e implementación de los servicios REST expuestos por el microservicio de gestión de listas negras de correos electrónicos. El microservicio permite a la empresa administrar una lista negra global de correos electrónicos, proporcionando la capacidad de agregar y consultar emails bloqueados.

## 1. Desarrollo de la Aplicación

Para la implementación del microservicio, se han desarrollado los siguientes servicios REST:

### 1.1 Servicio POST para agregar un email a la lista negra global (45%)

Este servicio permite agregar un correo electrónico a la lista negra global de la empresa.

- **Método**: POST
- **Endpoint**: `/blacklists`
- **Descripción**: Permite agregar un correo electrónico a la lista negra global.
- **Parámetros**:
  - `email` (String): El correo electrónico a agregar.
  - `app_uuid` (String): El identificador único de la aplicación cliente (UUID).
  - `blocked_reason` (String): El motivo por el cual se agrega el email a la lista negra (opcional, máximo 255 caracteres).
  - Internamente, el servicio registra la dirección IP desde donde se hace la solicitud y la fecha/hora de la misma.
- **Retorno**: `application/json` - Un mensaje de confirmación que indica si el correo fue agregado correctamente.
- **Autenticación**: Bearer Token.

#### Ejemplo de solicitud:

```bash
POST /blacklists
{
  "email": "ejemplo@correo.com",
  "app_uuid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "blocked_reason": "Reclamación de spam"
}
```

#### Ejemplo de respuesta:
```json
{
  "message": "Email agregado correctamente a la lista negra"
}
```

1.2 Servicio GET para consultar si un email está en la lista negra (25%)
Este servicio permite consultar si un correo electrónico se encuentra en la lista negra global.

Método: GET
Endpoint: /blacklists/<string:email>
Descripción: Permite saber si un correo electrónico está en la lista negra global y el motivo por el cual fue agregado (si aplica).
Parámetros: Ninguno.
Retorno: application/json - Un valor booleano que indica si el correo está en la lista negra y el motivo por el cual fue bloqueado.
Autenticación: Bearer Token.
Ejemplo de solicitud:
GET /blacklists/ejemplo@correo.com

{
  "email": "ejemplo@correo.com",
  "is_blacklisted": true,
  "blocked_reason": "Reclamación de spam"
}




## 2. Diseño del API REST

El microservicio desarrollado expone dos endpoints REST (POST y GET) para la gestión de la lista negra de correos electrónicos. A continuación se resumen los endpoints implementados:

### Endpoint: `/blacklists`

- **Método**: POST
- **Descripción**: Permite agregar un correo electrónico a la lista negra global de la organización.
- **Retorno**: `application/json` - Un mensaje de confirmación sobre el estado de la operación.
- **Parámetros del endpoint**:
  - `email` (String): El correo electrónico a agregar.
  - `app_uuid` (String): El UUID de la aplicación cliente.
  - `blocked_reason` (String): El motivo del bloqueo (opcional).
- **Autenticación**: Bearer Token.

### Endpoint: `/blacklists/<string:email>`

- **Método**: GET
- **Descripción**: Permite consultar si un correo electrónico está en la lista negra global, y en caso afirmativo, devuelve el motivo del bloqueo.
- **Retorno**: `application/json` - Un valor booleano que indica si el correo está en la lista negra y el motivo del bloqueo.
- **Parámetros del endpoint**: Ninguno.
- **Autenticación**: Bearer Token.

---

## 3. Seguridad y Autenticación

Para garantizar la seguridad de los servicios, todos los endpoints están protegidos mediante **Bearer Tokens**. Durante el desarrollo de esta iteración del producto, el token se define de forma estática para facilitar las pruebas. Esto asegura que solo usuarios autenticados puedan realizar operaciones sobre la lista negra global de correos.

---

## 4. Persistencia de Datos

Toda la información relacionada con los correos electrónicos en la lista negra, junto con la IP de origen y la fecha/hora de la solicitud, se almacena en una base de datos relacional. Para este proyecto, utilizamos **AWS RDS** con **PostgreSQL** como motor de base de datos.

---

## 5. Escenarios de Prueba

Dado que esta entrega no incluye el diseño de una interfaz de usuario, todos los servicios han sido validados mediante el uso de **Postman**. Se crearon escenarios de prueba que simulan las operaciones principales de la API. Los detalles de las pruebas se encuentran en la siguiente documentación:

- [**Documentación en Postman**](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/Postman-Documentacion)

---

## 6. Conclusiones

Este microservicio constituye la primera iteración del sistema de gestión de listas negras de correos electrónicos de la empresa. El sistema actualmente permite agregar y consultar correos electrónicos en la lista negra de manera eficiente y segura. La implementación futura incluirá funcionalidades adicionales relacionadas con la gestión de usuarios y auditoría avanzada.
