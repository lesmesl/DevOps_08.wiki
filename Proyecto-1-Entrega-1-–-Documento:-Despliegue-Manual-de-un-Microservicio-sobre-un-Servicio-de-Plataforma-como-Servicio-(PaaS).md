# Proyecto 1 Entrega 1 – Documento: Despliegue Manual de un Microservicio sobre un Servicio de Plataforma como Servicio (PaaS)

Este proyecto tiene como objetivo desarrollar y desplegar un microservicio que gestiona una lista negra de correos electrónicos para una compañía multinacional. El microservicio permite que los sistemas internos puedan consultar y agregar correos electrónicos a una lista negra global de manera eficiente. Para esta entrega, el despliegue se realizó manualmente utilizando **AWS Elastic Beanstalk** y **AWS RDS** sin emplear servicios de CI/CD.


## Objetivos

- Desarrollar y desplegar un microservicio utilizando servidores de nube pública y servicios de control de versiones.
- Desarrollar un microservicio en Python utilizando el framework Flask.
- Desplegar el microservicio en AWS Elastic Beanstalk con conexión a una base de datos en AWS RDS.
- Realizar el despliegue manual de la aplicación sin utilizar servicios de CI/CD.
- Ejecutar varias estrategias de despliegue en Elastic Beanstalk y documentar los resultados.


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

## Requerimientos Funcionales

### 1. Servicio POST para agregar email a la lista negra global

- **Endpoint**: `/blacklists`
- **Método**: POST
- **Parámetros**:
  - `email` (String): Correo electrónico del cliente.
  - `app_uuid` (UUID): Identificador único de la aplicación cliente.
  - `blocked_reason` (String, opcional): Motivo del bloqueo (máximo 255 caracteres).
- **Autenticación**: Bearer Token.
- **Retorno**: Mensaje de confirmación en formato JSON indicando si la cuenta fue agregada exitosamente.

### 2. Servicio GET para consultar si un email está en la lista negra

- **Endpoint**: `/blacklists/{email}`
- **Método**: GET
- **Parámetros**: Ninguno.
- **Autenticación**: Bearer Token.
- **Retorno**: JSON con un valor booleano que indica si el email está en la lista negra, junto con el motivo del bloqueo si aplica.



## Proceso de Despliegue

### Preparación del Entorno

- **Lenguaje**: Python 3.8
- **Framework**: Flask 1.1.x
- **Base de datos**: PostgreSQL en AWS RDS
- **ORM**: Flask SQLAlchemy
- **Autenticación**: Flask JWT Extended para la gestión de JSON Web Tokens (JWT)

### Despliegue en AWS Elastic Beanstalk

1. **Creación del entorno en AWS Elastic Beanstalk**:
   - Se configuró un entorno utilizando AWS Elastic Beanstalk con soporte para Python.
   - Se creó un **grupo de auto scaling** con un mínimo de 3 instancias y un máximo de 6.
   - Se configuró **AWS RDS** como el servicio de base de datos, utilizando PostgreSQL.
   - Capturas de la configuración del entorno:
     ![Configuración del Entorno](url_de_la_imagen_configuracion_entorno)

2. **Configuración de la base de datos (AWS RDS)**:
   - Se creó una instancia de PostgreSQL en AWS RDS.
   - Se configuraron las credenciales de acceso y las reglas de seguridad para que las instancias de Elastic Beanstalk pudieran acceder a la base de datos.
   - Capturas de la configuración de RDS:
     ![Configuración de AWS RDS](url_de_la_imagen_configuracion_rds)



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

* Se implementaron las siguientes estrategias de despliegue en Elastic Beanstalk:

1. **All-at-once**:
   - Se utilizó el método **all-at-once** para desplegar todas las instancias simultáneamente.
   - **Tiempo total**: 2 minutos y 45 segundos.
   - **Resultado**: Despliegue exitoso en las instancias iniciales.
   - Capturas:
     ![All-at-once](url_de_la_imagen_all_at_once)

2. **Rolling**:
   - Despliegue realizado por lotes en diferentes instancias.
   - **Tiempo total**: 3 minutos y 30 segundos.
   - **Resultado**: Despliegue exitoso, se validó el estado de cada instancia durante el proceso.
   - Capturas:
     ![Rolling](url_de_la_imagen_rolling)

3. **Rolling with additional batch**:
   - Se utilizaron lotes adicionales para minimizar el tiempo de inactividad.
   - **Tiempo total**: 3 minutos exactos.
   - **Resultado**: Despliegue exitoso con menor impacto en el tiempo de inactividad.
   - Capturas:
     ![Rolling with additional batch](url_de_la_imagen_rolling_additional_batch)

4. **Immutable**:
   - Despliegue utilizando instancias nuevas para cada ciclo.
   - **Tiempo total**: 4 minutos y 20 segundos.
   - **Resultado**: Despliegue exitoso, generando nuevas instancias para evitar interrupciones.
   - Capturas:
     ![Immutable](url_de_la_imagen_immutable)

## Documentación del API REST

### 1. Endpoints:
   - **POST /blacklists**: Para agregar un email a la lista negra.
     - Parámetros: email (string), app_uuid (UUID), blocked_reason (string, opcional).
     - Autenticación: Bearer Token.
   - **GET /blacklists/{email}**: Para consultar si un email está en la lista negra.
     - Retorno: Booleano y motivo de bloqueo si aplica.
     - Autenticación: Bearer Token.
### 2. **Postman** para validar y documentación de los endpoints.
- Se creó un workspace en Postman para documentar y probar los endpoints.
- La documentación de los endpoints incluye ejemplos de solicitudes y respuestas.
- **Enlace a la colección de Postman**: [Documentación del API](url_de_documentacion_postman)

- El microservicio fue desplegado exitosamente en AWS Elastic Beanstalk con conexión a AWS RDS para persistir los datos.
- Se implementaron múltiples estrategias de despliegue, observando diferentes tiempos y resultados según el método utilizado.
- La API fue documentada correctamente utilizando Postman y se realizaron pruebas de los endpoints para verificar su funcionalidad.

## Informe Final

El informe deberá contener:

1. Capturas de pantalla del despliegue en **AWS Elastic Beanstalk** y **AWS RDS**.
2. Explicación detallada de las 4 estrategias de despliegue en **AWS Elastic Beanstalk**.
3. Capturas de pantalla de la consola de AWS y los tiempos de despliegue.
4. Documentación de los endpoints de la API REST en **Postman**, incluyendo los escenarios de prueba.
5. Enlace a la colección de Postman.
