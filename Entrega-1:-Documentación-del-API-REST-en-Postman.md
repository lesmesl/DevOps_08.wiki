# Entrega 1: Documentación del API REST en Postman 

# Documentación en Postman de la API REST para el Microservicio de Gestión de Lista Negra de Emails

En esta entrega, hemos desarrollado una API REST para gestionar la lista negra global de correos electrónicos de una compañía multinacional. La API permite realizar consultas y agregar correos electrónicos a la lista negra. Se estructuró siguiendo las especificaciones del esquema Postman y está diseñada para interactuar con el backend en la URL base `{{base_url}}`.

## Configuración de Postman

Para comenzar a utilizar la API, hemos proporcionado la [**Colección de Postman: Lista Negra API.postman_collection.json**](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/blob/main/lista_negra.postman_collection.json), que incluye las definiciones de los endpoints y ejemplos de solicitudes. Además, hemos creado un archivo de [**Environment**](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/blob/main/Environment%20backend%20Cloud.postman_environment.json) para gestionar variables como la URL base y el token de autenticación.

Consulte el [**Workspace de Colecciones Postman: Lista Negra API**](https://www.postman.com/workspace/lista-negra-api/workspace).

## Endpoints de la API

### Agregar Email a la Lista Negra
* **Agregar Email**: Permite agregar un correo electrónico a la lista negra global.
- **Método**: POST
- **URL**: `{{base_url}}/blacklists`
- **Cuerpo de la solicitud**:
  ```json
  {
    "email": "example@example.com",
    "app_uuid": "e41a3f68-e52c-4d12-8f99-e2a12e73f72a",
    "blocked_reason": "Reclamación de spam"
  }


* Autenticación: Bearer Token (usar el token obtenido al iniciar sesión).

### Consultar Email en la Lista Negra
* **Consultar Email**: Este endpoint permite verificar si un correo electrónico está en la lista negra.

* **Método: GET**
* **URL**: {{base_url}}/blacklists/{{email}}
* **Autenticación**: Bearer Token.

* **Autenticación de Usuario**
* **Iniciar Sesión**: Autentica al usuario y devuelve un token JWT.
* **Método: POST**
* **URL**: {{base_url}}/api/auth/login
* **Cuerpo de la solicitud:**
{
  "user": "usuario",
  "password": "contraseña"
}

* Al iniciar sesión, capturamos el token de la respuesta y lo asignamos a la variable de entorno token en Postman para su uso en futuras solicitudes.

### Pruebas con Postman
Todas las pruebas de la API se realizaron con Postman, utilizando el archivo de colección y el entorno configurado. Hemos validado la funcionalidad completa de los endpoints a través de pruebas automatizadas y manuales. Además, hemos documentado los casos de uso más importantes y proporcionamos los siguientes recursos para facilitar la configuración:

### Variables de Entorno
Utilizamos variables de entorno en Postman para facilitar las pruebas y permitir la reutilización de las mismas solicitudes en diferentes entornos (desarrollo, pruebas y producción). Las principales variables son:

### Pruebas y Validaciones

### Video de Demostración
Hemos creado un [video de demostración](https://www.youtube.com/watch?v=video_id) que muestra cómo utilizar los endpoints, realizar las pruebas en Postman y validar los resultados obtenidos de la API.

La API REST para la gestión de la lista negra de correos electrónicos fue desarrollada y probada exitosamente.
Todos los endpoints funcionan según lo esperado y están documentados en Postman.
Se utilizó JWT para la autenticación, garantizando la seguridad en las solicitudes que modifican la lista negra.
Las pruebas fueron validadas utilizando un entorno de desarrollo y una infraestructura desplegada en AWS Elastic Beanstalk.
