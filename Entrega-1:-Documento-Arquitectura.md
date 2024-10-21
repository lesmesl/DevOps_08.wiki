# Proyecto 1 Entrega 1 – Documento Arquitectura 

# Entrega 1: Arquitectura de la Aplicación: Microservicio de Gestión de Lista Negra de Emails

## Objetivo
* Documentar la estrategia de arquitectura para el microservicio de gestión de lista negra de correos electrónicos, asegurando una solución escalable, segura y eficiente.

## Descripción 
Detallamos a continuación la arquitectura propuesta para el desarrollo del microservicio encargado de gestionar una lista negra de correos electrónicos para una empresa multinacional, enfocándose en las vistas funcional y de despliegue.

## Información del Equipo de Desarrollo

| **Proyecto**        | Microservicio de Gestión de Lista Negra de Emails  |                     |                    |
|-----------------|---------------------|---------------------|---------------------------------|
| **Grupo**       |       Grupo DevOps_08     |                     |                                 |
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
- **Autenticación Token Estático:** Se utiliza autenticación mediante un token que se establece en el flujo, en . 
- **Persistencia en base de datos relacional:** Utilizar PostgreSQL como base de datos para almacenar los registros de la lista negra.

_Nota: El procesamiento de las solicitudes será gestionado de manera asíncrona para mejorar la capacidad de respuesta del sistema._

## **Diseño de la Arquitectura**
- Desarrollo de un backend REST para la aplicación web que soporte la escalabilidad y seguridad necesarias.
- Integración de tecnologías como Flask, SQLAlchemy, RESTful, Marshmallo, PostgreSQL, etc.

* **Arquitectura de la Aplicación**

* **Diagramas**

### [Diagrama de Componentes](https://github.com/user-attachments/assets/99d2f32b-658a-4a7b-9b1a-74bd982d9c1a)


* ![Diagrama de componentes Entrega 1](https://github.com/user-attachments/assets/99d2f32b-658a-4a7b-9b1a-74bd982d9c1a)
* [Diagrama de componentes Entrega 1](https://github.com/user-attachments/assets/99d2f32b-658a-4a7b-9b1a-74bd982d9c1a)

* [Vista de Despliegue](https://github.com/user-attachments/assets/9a771dea-e8b5-465e-8edb-bda8506544b7): 
el diagrama de despliegue del microservicio desarrollado para la gestión de listas negras de emails. El despliegue se realiza sobre la plataforma **AWS Elastic Beanstalk**, aprovechando servicios adicionales de **balanceo de carga**, **escalado automático**, y **almacenamiento en bases de datos relacionales (RDS)**.

El despliegue propuesto está diseñado para ser escalable y manejable en un entorno de producción, garantizando alta disponibilidad y resiliencia mediante estrategias de autoescalado y balanceo de tráfico.

---

### Diagrama de Despliegue

* ![Diagrama de Despliegue](https://github.com/user-attachments/assets/9a771dea-e8b5-465e-8edb-bda8506544b7)
* [**Diagrama de Despliegue Entrega 1**](https://github.com/user-attachments/assets/9a771dea-e8b5-465e-8edb-bda8506544b7)

## Componentes del Despliegue

### 1. Zona AWS (us-east-1)
El despliegue está ubicado en la región **us-east-1** de AWS, lo que permite aprovechar los servicios de baja latencia y alta disponibilidad en el este de los Estados Unidos. Esta zona ha sido seleccionada debido a su proximidad con los usuarios finales y la disponibilidad de recursos elásticos.

### 2. Elastic Beanstalk
**Elastic Beanstalk** es la plataforma utilizada para gestionar el ciclo de vida de la aplicación. Nos permite desplegar y administrar la infraestructura subyacente sin necesidad de preocuparnos por la configuración de los servidores. Elastic Beanstalk automatiza tareas de aprovisionamiento, despliegue, monitoreo y escalado.

- **Función**: Gestiona el despliegue y escalado de la aplicación web (microservicio) de manera automatizada.
- **Beneficios**: Alta disponibilidad, integración con servicios nativos de AWS como RDS y Auto Scaling, y simplicidad en la gestión.

### 3. Elastic Load Balancer (ELB)
El **Elastic Load Balancer** distribuye el tráfico entrante de manera equitativa entre las instancias de EC2 que alojan el microservicio. Esto garantiza que la carga de tráfico no se concentre en una sola instancia, mejorando la disponibilidad y el tiempo de respuesta de la aplicación.

- **Función**: Repartir las solicitudes de los usuarios hacia las diferentes instancias de EC2 activas.
- **Monitoreo**: El ELB monitoriza el estado de las instancias y redirige el tráfico lejos de las instancias que no están saludables.

### 4. Instancias EC2 (App Servers)
El despliegue incluye tres instancias de **EC2** (App Servers), cada una alojando una copia del microservicio. Las instancias forman parte del grupo de Auto Scaling y se encuentran balanceadas por el ELB.

- **Instancias**:
  - **Web Server App-1**: Primera instancia de EC2 que aloja la aplicación.
  - **Web Server App-2**: Segunda instancia de EC2.
  - **Web Server App-3**: Tercera instancia de EC2.
- **Función**: Cada instancia sirve las solicitudes entrantes que son balanceadas por el ELB.
- **Tecnología**: Las instancias ejecutan el microservicio desarrollado en **Python/Flask** con acceso a la base de datos relacional (RDS).

### 5. Grupo de Auto Scaling
El **Auto Scaling Group** gestiona automáticamente la cantidad de instancias EC2 activas en función de la demanda. Esto asegura que la capacidad del sistema se ajuste dinámicamente a los picos de tráfico, mejorando la eficiencia y reduciendo costos cuando la carga es baja.

- **Función**: Escalar horizontalmente las instancias EC2 para soportar la carga del tráfico.
- **Configuración**: El grupo está configurado para tener un mínimo de 1 instancia y un máximo de 6 instancias, con umbrales definidos en función del uso de CPU y la tasa de solicitudes.

### 6. RDS (Relational Database Service)
Para el almacenamiento persistente, usamos **AWS RDS** con el motor **PostgreSQL**. RDS permite el acceso eficiente a los datos de la lista negra de emails, con la capacidad de escalado vertical en función de las necesidades de almacenamiento y rendimiento.

- **Función**: Proveer almacenamiento relacional para los datos persistentes, como las listas negras de emails.
- **Conectividad**: Cada instancia EC2 se conecta a RDS para realizar consultas y transacciones relacionadas con la lista negra.

---

## Descripción del Flujo de Trabajo

1. El **usuario** accede a la aplicación a través de una solicitud HTTP.
2. La solicitud llega al **Elastic Load Balancer (ELB)**, que distribuye el tráfico entre las diferentes instancias EC2 activas.
3. El **Auto Scaling Group** asegura que siempre haya suficientes instancias EC2 para manejar la carga de trabajo. Si la demanda aumenta, el grupo escalará automáticamente para añadir más instancias.
4. Las **instancias EC2** ejecutan el microservicio que procesa las solicitudes, ya sea agregando un email a la lista negra o verificando si un email está bloqueado.
5. Cada instancia EC2 interactúa con **RDS** para almacenar y recuperar información sobre los emails en la lista negra.
6. Finalmente, la respuesta es enviada de vuelta al usuario a través del ELB, garantizando un flujo eficiente de información.

---

## Estrategias de Despliegue

En este proyecto se probaron cuatro estrategias de despliegue diferentes, todas ejecutadas en AWS Elastic Beanstalk:

1. **All-at-Once**: Se desplegaron todas las instancias simultáneamente. Este método es rápido pero puede generar tiempo de inactividad si una instancia falla.
2. **Rolling**: Las instancias fueron actualizadas en grupos pequeños, minimizando el tiempo de inactividad.
3. **Rolling with Additional Batch**: Similar al despliegue rolling, pero se lanzaron instancias adicionales para asegurar capacidad continua durante la actualización.
4. **Inmutable**: Se crearon nuevas instancias EC2 para el despliegue. Una vez comprobada su estabilidad, las instancias anteriores fueron eliminadas.


##  Desarrollo e Implementación


## Despliegue y Sustentación



## Gestión de Cambios 
| ID  | Tipo          | Cambio                                             | Impacto                                           | Decisión                                             |
|-----|---------------|----------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| C1  | Tecnología    | Implementación de la API REST para el microservicio.| Requiere diseño y desarrollo del backend RESTful. | Adoptar Flask para el desarrollo de la API REST.      |
| C2  | Rendimiento   | Optimización de consultas para la verificación de emails.| Reducción de tiempos de respuesta.              | Revisar y optimizar las consultas SQL.               |
| C3  | Escalabilidad | Adaptación de la API para soportar múltiples instancias.| Mejora en el manejo de la carga del servidor.   | Utilizar AWS Elastic Beanstalk para gestionar el auto scaling. |
| C4 | Infraestructura | Migración de la base de datos a un servicio gestionado. | Mayor flexibilidad y disponibilidad.            | Utilizar AWS RDS con PostgreSQL para la base de datos. |
| C5  | Despliegue    | Implementación de contenedores Docker para despliegue consistente.| Facilita la portabilidad y el desplieg

