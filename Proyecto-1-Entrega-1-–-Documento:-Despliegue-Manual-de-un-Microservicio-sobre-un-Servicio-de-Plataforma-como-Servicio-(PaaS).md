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

### Preparación del Entorno

- **Lenguaje**: Python 3.8
- **Framework**: Flask 1.1.x
- **Base de datos**: PostgreSQL en AWS RDS
- **ORM**: Flask SQLAlchemy
- **Autenticación**: Flask JWT Extended para la gestión de JSON Web Tokens (JWT)


#### Entregables:
* **Microservicio desarrollado con funcionalidades básicas implementadas.**

* **Documentos Sustentación PDF Entrega 1**
  * [**Proyecto 1 entrega 1 - Manual de despliegue.pdf**](https://github.com/user-attachments/files/17454917/Proyecto.1.entrega.1.-.Manual.de.despliegue.pdf)
  * [**Proyecto 1 entrega 1 - API Postman documentación.pdf**](https://github.com/user-attachments/files/17454918/Proyecto.1.entrega.1.-.API.Postman.documentacion.pdf)
  * [**Proyecto 1 entrega 1 - Swagger documentación.pdf**](https://github.com/user-attachments/files/17454924/Proyecto.1.entrega.1.-.Swagger.documentacion.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 1 - política deployment rolling.pdf**](https://github.com/user-attachments/files/17454921/Proyecto.1.entrega.1.-.Documento.de.estrategia.1.-.politica.deployment.rolling.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 2 - política deployment all-at-once.pdf**](https://github.com/user-attachments/files/17454922/Proyecto.1.entrega.1.-.Documento.de.estrategia.2.-.politica.deployment.all-at-once.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 3 - política deployment rolling batch.pdf**](https://github.com/user-attachments/files/17454923/Proyecto.1.entrega.1.-.Documento.de.estrategia.3.-.politica.deployment.rolling.batch.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 4 - política Deployment inmutable.pdf**](https://github.com/user-attachments/files/17455042/Proyecto.1.entrega.1.-.Documento.de.estrategia.4.-.politica.Deployment.inmutable.pdf)
  *  [**Proyecto 1 entrega 1 - Repositorio documentación y video.pdf**](https://github.com/user-attachments/files/17454928/Proyecto.1.entrega.1.-.Respositorio.documentacion.y.video.pdf)

  * **Backend REST funcional para la gestión de la lista negra**
    - [**Código del Microservicio**](https://github.com/lesmesl/DevOps_08/tree/main/src)

  * **Documentación en Postman de la API REST**
    * [**Workspace de Colecciones Postman: Lista Negra API Postman + Documentacion**](https://www.postman.com/material-geoscientist-13340023/devops-08/collection/ex3pdbl/blacklist-service-api?action=share&creator=30444108)
    * [**Código de Colecciones Postman: Blacklist.json**](https://github.com/lesmesl/DevOps_08/blob/main/Blacklist%20Service%20API.postman_collection.json)

  * **Arquitectura de la Aplicación**
    * [**Página Wiki - Entrega 1 - Documento de Arquitectura**](https://github.com/lesmesl/DevOps_08/wiki/Entrega-1:-Documento-Arquitectura)

  * **Video Sustentación**
    - [**Video Sustentación del Proyecto Entrega 1 - API + Postman + Despliegue Manual AWS**](https://youtu.be/3lnxuC3pQtI)


- El microservicio fue desplegado exitosamente en AWS Elastic Beanstalk con conexión a AWS RDS para persistir los datos.
- Se implementaron múltiples estrategias de despliegue, observando diferentes tiempos y resultados según el método utilizado.
- La API fue documentada correctamente utilizando Postman y se realizaron pruebas de los endpoints para verificar su funcionalidad.




