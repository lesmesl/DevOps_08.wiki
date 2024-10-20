# Proyecto 1 Entrega 1 – Documento: Despliegue Manual de un Microservicio sobre un Servicio de Plataforma como Servicio (PaaS)

## Objetivos

- Desarrollar y desplegar un microservicio utilizando servidores de nube pública y servicios de control de versiones.
- Realizar el despliegue manual de una aplicación en la nube utilizando un proveedor sin servicios de CI/CD.

## Stack Tecnológico

- **Python 3.8 o superior**
- **Flask Framework 1.1.x**: Micro framework web para desarrollar la API.
- **Flask SQLAlchemy**: Extensión de Flask que agrega soporte para el ORM SQLAlchemy, que simplifica la interacción con la base de datos.
- **Flask RESTful**: Extensión para desarrollar API REST.
- **Flask Marshmallow**: Integra Marshmallow para la serialización de objetos.
- **Flask JWT Extended**: Para el uso de JSON Web Tokens.
- **Werkzeug**: Biblioteca WSGI completa.
- **PostgreSQL**: Motor de base de datos relacional.

## Alcance de la Entrega

Desarrollar un microservicio para gestionar una lista negra de correos electrónicos que permita:
1. **(45%) Servicio POST**: Agregar un email a la lista negra global.
   - Parámetros: email (string), app_uuid (UUID), blocked_reason (string, opcional, 255 caracteres máx.), IP y timestamp de la solicitud.
2. **(25%) Servicio GET**: Consultar si un email está en la lista negra global.
   - Parámetro: email (string).
   - Retorno: Booleano indicando si está en la lista negra y el motivo si aplica.

La autenticación se realiza mediante Bearer Token estático.

## Infraestructura Requerida

- Cuenta de **AWS** (propia o de AWS Academy).
- Servicios de **AWS Elastic Beanstalk** para desplegar la aplicación y **AWS RDS** para persistir la base de datos.

## Estrategia de Despliegue

1. **(10%) Documentación del Despliegue**:
   - Capturas del paso a paso de la configuración y despliegue sobre **AWS Elastic Beanstalk** y **AWS RDS**.

2. **(20%) Estrategias de Despliegue**:
   - Realizar 4 despliegues utilizando estrategias distintas en AWS Elastic Beanstalk que involucren más de una instancia (e.g., all-at-once, rolling, rolling with additional batch, immutable, traffic-splitting).
   - Documentar los resultados para cada estrategia, incluyendo:
     - **Cantidad de instancias**.
     - **Validación del despliegue**.
     - **Tiempo de despliegue**.
     - **Ejecución en nuevas o viejas instancias**.
     - **Capturas de pantalla** de la consola de AWS.
     - **Hallazgos**.

## Documentación del API REST

### 1. Endpoints:
   - **POST /blacklists**: Para agregar un email a la lista negra.
     - Parámetros: email (string), app_uuid (UUID), blocked_reason (string, opcional).
     - Autenticación: Bearer Token.
   - **GET /blacklists/{email}**: Para consultar si un email está en la lista negra.
     - Retorno: Booleano y motivo de bloqueo si aplica.
     - Autenticación: Bearer Token.
### 2. **Postman** para validar y documentación de los endpoints.
   - Se creo un workspace en Postman y documentar los endpoints.
   - Se publica la documentación y compartir el enlace en el informe final.

## Informe Final

El informe deberá contener:

1. Capturas de pantalla del despliegue en **AWS Elastic Beanstalk** y **AWS RDS**.
2. Explicación detallada de las 4 estrategias de despliegue en **AWS Elastic Beanstalk**.
3. Capturas de pantalla de la consola de AWS y los tiempos de despliegue.
4. Documentación de los endpoints de la API REST en **Postman**, incluyendo los escenarios de prueba.
5. Enlace a la colección de Postman.
