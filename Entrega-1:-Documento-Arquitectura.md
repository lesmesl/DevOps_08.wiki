# Proyecto 1 Entrega 1 – Documento Arquitectura 

# Entrega 1: Arquitectura de la Aplicación: Microservicio de Gestión de Lista Negra de Emails

## Objetivo
* Documentar la estrategia de arquitectura para el microservicio de gestión de lista negra de correos electrónicos, asegurando una solución escalable, segura y eficiente.

## Descripción 
Este documento detalla la arquitectura propuesta para el desarrollo del microservicio encargado de gestionar una lista negra de correos electrónicos para una empresa multinacional, enfocándose en las vistas funcional y de despliegue.

## Información del Equipo de Desarrollo

| **Proyecto**        | Microservicio de Gestión de Lista Negra de Emails  |                     |                    |
|-----------------|---------------------|---------------------|---------------------------------|
| **Grupo**       |       Grupo 18      |                     |                                 |
| **Integrantes** | **Nombre**          | **Rol**             |                                 |
|                 | Anderson Rodriguez  | Desarrollador        |ja.rodriguezc12@uniandes.edu.co |
|                 | Nicolas Calero      | Desarrollador        |ne.calero@uniandes.edu.co|
|                 | Irina Sinning       | Desarrollador        |i.sinning@uniandes.edu.co      |
|                 | Camilo Lesmes       | Desarrollador        |c.lesmesl@uniandes.edu.co      |


## Contexto del Problema
Una compañía multinacional ha tenido problemas legales por la mala gestión de sus listas negras de correos electrónicos. Para mejorar este proceso, se requiere desarrollar un microservicio que centralice la gestión de una lista negra global de emails. Este microservicio permitirá que los sistemas internos puedan consultar y agregar emails a la lista negra global. La solución debe ser escalable, segura y eficiente para soportar cientos de miles de consultas simultáneas.

- [Wiki del Proyecto](https://github.com/lesmesl/DevOps_08/wiki )
- [Readme](https://github.com/lesmesl/DevOps_08/blob/main/README.md )

## Requerimientos
###  **Objetivos de Negocio:**
  - Centralizar la gestión de la lista negra de correos electrónicos para múltiples aplicaciones internas.
  - Proveer una API para la consulta y actualización de la lista negra global.
  - Asegurar que el sistema sea capaz de manejar un alto volumen de solicitudes simultáneas.
  - Mejorar la seguridad y auditoría del sistema para evitar problemas legales futuros.
  
### **Funciones Técnicas Clave:**

- **Servicio POST para agregar emails a la lista negra:** Permite agregar un correo electrónico a la lista negra global.
- **Servicio GET para consultar emails en la lista negra:** Permite consultar si un correo electrónico está en la lista negra global.
- **Autenticación JWT:** Se utiliza autenticación mediante JSON Web Tokens (JWT) para proteger los endpoints.
- **Persistencia en base de datos relacional:** Utilizar PostgreSQL como base de datos para almacenar los registros de la lista negra.

_Nota: El procesamiento de las solicitudes será gestionado de manera asíncrona para mejorar la capacidad de respuesta del sistema._

## [Diseño de la Arquitectura](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/Entrega-1:-Arquitectura-de-la-Aplicación)
- Desarrollo de un backend REST para la aplicación web que soporte la escalabilidad y seguridad necesarias.
- Integración de tecnologías como Flask, SQLAlchemy, RESTful, Marshmallow, JWT, PostgreSQL, etc.

* **Arquitectura de la Aplicación**
    * [**Página Wiki E1- Arquitectura de la Aplicación**]()
    * [**Proyecto 1 Entrega 1 – Documento Arquitectura.pdf**]()
    * [**Video de demostración del Proyecto - API + Estrategias de Despliegue**]()

* **Diagramas**
   * [Vista Funcional](): 
<img width="1054" alt="vista_funcional" src="  ">

   * [Vista de Despliegue](): 
<img width="668" alt="vista_despliegue" src=" ">


##  Desarrollo e Implementación



  * **Despliegue en AWS Elastic Beanstalk con soporte para múltiples instancias**.
    * [**Página WIKI Entrega 1: Estrategias de Despliegue**]()
    * [**Código para el Despliegue**]()
    * [**Video de demostración del Proyecto - Estrategias de Despliegue**]()
  
  * **Documentación en Postman de la API REST**
    * [**Página WIKI Entrega 1: Documentación en Postman**]()
    * [**Workspace de Colecciones Postman: Lista Negra API**]()
    * [**Código de Colecciones Postman: Lista Negra **]()
    * [**Código de Environment**]()
    * [**Video de demostración del Proyecto - API + Pruebas en Postman**]()


## Despliegue y Sustentación
* [Manual de configuración del entorno de desarrollo y despliegue]()
* [Video Sustentación 1 – 2: Proyecto 1 Entrega 1 – Documento: Despliegue Manual de un Microservicio sobre un Servicio de Plataforma como Servicio (PaaS)]()


## Gestión de Cambios 
| ID  | Tipo          | Cambio                                             | Impacto                                           | Decisión                                             |
|-----|---------------|----------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| C1  | Tecnología    | Implementación de la API REST para el microservicio.| Requiere diseño y desarrollo del backend RESTful. | Adoptar Flask para el desarrollo de la API REST.      |
| C2  | Seguridad     | Implementación de autenticación JWT para la API.    | Requiere manejo seguro de tokens en el cliente.   | Utilizar Flask-JWT-Extended para la gestión de JWT.  |
| C3  | Rendimiento   | Optimización de consultas para la verificación de emails.| Reducción de tiempos de respuesta.              | Revisar y optimizar las consultas SQL.               |
| C4  | Escalabilidad | Adaptación de la API para soportar múltiples instancias.| Mejora en el manejo de la carga del servidor.   | Utilizar AWS Elastic Beanstalk para gestionar el auto scaling. |
| C5  | Infraestructura | Migración de la base de datos a un servicio gestionado. | Mayor flexibilidad y disponibilidad.            | Utilizar AWS RDS con PostgreSQL para la base de datos. |
| C6  | Despliegue    | Implementación de contenedores Docker para despliegue consistente.| Facilita la portabilidad y el desplieg

