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
3. - La autenticación se realiza mediante Bearer Token estático.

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

### 3. [**Código del Microservicio Desarrollado**](https://github.com/lesmesl/DevOps_08/tree/main/src): Ver Código de la aplicación desarrollada. 

## Proceso de Despliegue

### Preparación del Entorno

- **Lenguaje**: Python 3.8
- **Framework**: Flask 1.1.x
- **Base de datos**: PostgreSQL en AWS RDS
- **ORM**: Flask SQLAlchemy
- **Autenticación**: Flask JWT Extended para la gestión de JSON Web Tokens (JWT)

### Despliegue en AWS Elastic Beanstalk
 
Pasos a Pasos completo de Despligue - Ver PDF: 
   * [**Proyecto 1 entrega 1 – Documento.pdf - Manual de configuracion y despliegue en AWS**](https://github.com/user-attachments/files/17452459/tutorial-deployt-devops08.pdf)

1. **Creación del entorno en AWS Elastic Beanstalk**:
   - Se configuró un entorno utilizando AWS Elastic Beanstalk con soporte para Python.
   - Se creó un **grupo de auto scaling** con un mínimo de 3 instancias y un máximo de 6.
   - Se configuró **AWS RDS** como el servicio de base de datos, utilizando PostgreSQL.
   - Ejemplos de capturas de la configuración del entorno:
     * ![image](https://github.com/user-attachments/assets/2d704ce8-8229-4e93-92cf-2c675d071f27)
     * ![Autoscalin](https://github.com/user-attachments/assets/c80dae1c-6198-4c74-bd31-d51ee7feca8d)
     * ![Configuración del Entorno](https://github.com/user-attachments/assets/101cd3a6-2cd7-4059-b787-b95fc3b080ef)
     * ![Configuración del Entorno](https://github.com/user-attachments/assets/d009b629-06ed-40a7-8c99-1cb62ac1ffa7)
     * ![Configuración del Entorno](https://github.com/user-attachments/assets/87fa3c29-6bc1-4e12-b1ff-acd33012e3c0)

2. **Configuración de la base de datos (AWS RDS)**:
   - Se creó una instancia de PostgreSQL en AWS RDS.
   - Se configuraron las credenciales de acceso y las reglas de seguridad para que las instancias de Elastic Beanstalk pudieran acceder a la base de datos.
   - Ejemplo de Capturas de la configuración de RDS:
     * ![Inicio de Configuracion](https://github.com/user-attachments/assets/1d7760e5-2183-4791-a76a-d4708a09e525)
     * ![Configuración de AWS RDS](https://github.com/user-attachments/assets/f1ab0106-a498-4191-a789-44477a89f33c)



## Estrategia de Despliegue

1. **(10%) Documentación del Despliegue**:
   - Capturas del paso a paso de la configuración y despliegue sobre **AWS Elastic Beanstalk** y **AWS RDS**.
   * [**Proyecto 1 entrega 1 – Documento.pdf - Manual de configuracion y despliegue en AWS**](https://github.com/user-attachments/files/17452459/tutorial-deployt-devops08.pdf)

2. **(20%) Estrategias de Despliegue**:
   - Realizar 4 despliegues utilizando estrategias distintas en AWS Elastic Beanstalk que involucren más de una instancia (e.g., all-at-once, rolling, rolling with additional batch, immutable, traffic-splitting).


## Documentación del API REST

  * Documentación en Postman de la API REST
    * [**Link a Workspace de Colecciones Postman: Lista Negra API Postman + Documentacion**](https://www.postman.com/material-geoscientist-13340023/devops-08/collection/ex3pdbl/blacklist-service-api?action=share&creator=30444108)
    * [**Código de Colecciones Postman: Blacklist.json**](https://github.com/lesmesl/DevOps_08/blob/main/Blacklist%20Service%20API.postman_collection.json)
    * ![image](https://github.com/user-attachments/assets/4c43e806-3260-49d0-8e80-4f802fbfa404)
    * ![image](https://github.com/user-attachments/assets/020feaea-0203-442e-9595-dd64e6f3ed0d)


- Se creó un workspace en Postman para documentar y probar los endpoints.
- La documentación de los endpoints incluye ejemplos de solicitudes y respuestas.
- **Enlace a la colección de Postman**: [Documentación del API](https://www.postman.com/material-geoscientist-13340023/devops-08/collection/ex3pdbl/blacklist-service-api?action=share&creator=30444108)
- El microservicio fue desplegado exitosamente en AWS Elastic Beanstalk con conexión a AWS RDS para persistir los datos.
- Se implementaron múltiples estrategias de despliegue, observando diferentes tiempos y resultados según el método utilizado.
- La API fue documentada correctamente utilizando Postman y se realizaron pruebas de los endpoints para verificar su funcionalidad.




