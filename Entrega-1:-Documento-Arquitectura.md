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

### Diagrama de Componentes

* ![Diagrama de componentes Entrega 1](https://github.com/user-attachments/assets/99d2f32b-658a-4a7b-9b1a-74bd982d9c1a)
* [Diagrama de componentes Entrega 1](https://github.com/user-attachments/assets/99d2f32b-658a-4a7b-9b1a-74bd982d9c1a)

El diseño del diagrama de componentes se realiza teniendo en cuenta la arquitectura de una aplicación web **Flask** y se organiza en módulos que permiten una estructura escalable y mantenible. 

#### Componentes del Sistema

##### 1. Aplicación Flask
La **Aplicación Flask** es el núcleo de la solución. Este componente representa la instancia principal del framework **Flask** que actúa como punto de entrada para la ejecución de la aplicación. Aquí es donde se configuran los módulos, se gestionan las rutas y se establece la interacción con otros servicios y componentes.

- **Función**: Gestiona las peticiones HTTP entrantes y coordina la lógica del negocio dentro de la aplicación.
- **Interacción**: Está conectada directamente con los **Blueprints** para modularizar el código, y con la **Base de Datos** para el almacenamiento persistente de la información.

##### 2. Base de Datos
El componente de **Base de Datos** representa el servicio de almacenamiento persistente de los datos de la aplicación. En este caso, se utiliza un motor de base de datos SQL (por ejemplo, **PostgreSQL**) que es accedido a través del ORM **SQLAlchemy**, proporcionando una capa de abstracción entre la aplicación y la base de datos.

- **Función**: Almacenar y gestionar la información relevante a las listas negras de correos electrónicos, así como otros datos relacionados.
- **Interacción**: Directamente conectada a la **Aplicación Flask** para realizar operaciones de lectura y escritura de datos.

##### 3. Blueprints
El sistema está dividido en módulos manejados por **Blueprints**, lo que facilita la escalabilidad y el mantenimiento del código al dividir las funcionalidades en partes más pequeñas y manejables.

- **Función**: Organizar y gestionar las distintas rutas y vistas de la aplicación.
- **Interacción**: Los **Blueprints** interactúan con la **Aplicación Flask** y los otros componentes del sistema como **Models** para ejecutar la lógica de negocio.

##### 4. Commands
**Commands** son comandos personalizados que se añaden a la CLI de **Flask** para facilitar tareas administrativas o de mantenimiento. Estos comandos pueden ser usados para operaciones como la inicialización de la base de datos, migraciones, o el manejo de tareas en segundo plano.

- **Función**: Proporcionar comandos específicos para tareas administrativas relacionadas con la gestión del microservicio.
- **Interacción**: Están integrados con la **Aplicación Flask** y los **Models** para realizar operaciones de back-end que no requieren de interacción directa con el usuario.

##### 5. Models
El componente de **Models** define las clases que representan la estructura de los datos que se almacenan en la base de datos. Estos modelos se encargan de gestionar la lógica de negocio relacionada con los datos, tales como validaciones, relaciones entre entidades, y consultas complejas.

- **Función**: Proveer la capa de lógica de negocio para los datos, permitiendo gestionar entidades como listas negras de correos.
- **Interacción**: Los **Models** se integran con la **Base de Datos** a través de **SQLAlchemy** y con los **Blueprints** para realizar las operaciones CRUD necesarias.

#### Convenciones del Diagrama

##### Componentes (rectángulos)
Los rectángulos representan los distintos módulos o componentes independientes dentro de la arquitectura del microservicio. Cada uno de estos componentes se encarga de una parte específica de la funcionalidad, lo que facilita la organización y modularización del código.

##### Conectores (líneas)
Las líneas que conectan los componentes indican la relación y la interacción entre ellos. Cada línea muestra la dependencia entre los módulos, describiendo cómo uno depende de otro para ejecutar sus operaciones.

##### Colores Diferenciados
El uso de colores diferenciados ayuda a agrupar componentes lógicamente según su funcionalidad:
- **Azul**: Representa los componentes centrales de la aplicación (**Aplicación Flask** y **Base de Datos**).
- **Verde**: Representa módulos que ayudan a la modularización y administración de la aplicación (**Blueprints**, **Commands**).
- **Naranja**: Representa la lógica de negocio relacionada con los datos (**Models**).

##### Relación de Dependencias
Las líneas en el diagrama muestran las dependencias entre los distintos módulos del sistema, describiendo cómo se interrelacionan para cumplir los requerimientos funcionales del microservicio.

Este diseño modular basado en **Flask** proporciona una arquitectura escalable y mantenible para la gestión de listas negras de correos electrónicos. La separación en componentes como **Blueprints**, **Commands** y **Models** garantiza que el código esté organizado y sea fácil de extender o modificar en el futuro. La interacción clara entre los componentes asegura un flujo de trabajo eficiente y optimizado, alineado con los principios de microservicios modernos.

### Diagrama de Despliegue

* ![Diagrama de Despliegue](https://github.com/user-attachments/assets/9a771dea-e8b5-465e-8edb-bda8506544b7)
* [**Diagrama de Despliegue Entrega 1**](https://github.com/user-attachments/assets/9a771dea-e8b5-465e-8edb-bda8506544b7)

Se realiza el diagrama de despliegue del microservicio desarrollado para la gestión de listas negras de emails. El despliegue se realiza sobre la plataforma **AWS Elastic Beanstalk**, aprovechando servicios adicionales de **balanceo de carga**, **escalado automático**, y **almacenamiento en bases de datos relacionales (RDS)**.

El despliegue propuesto está diseñado se desarrolla para ser escalable y manejable en un entorno de producción, garantizando alta disponibilidad y resiliencia mediante estrategias de autoescalado y balanceo de tráfico.

#### Componentes del Despliegue

##### 1. Zona AWS (us-east-1)
El despliegue está ubicado en la región **us-east-1** de AWS, lo que permite aprovechar los servicios de baja latencia y alta disponibilidad en el este de los Estados Unidos. Esta zona ha sido seleccionada debido a su proximidad con los usuarios finales y la disponibilidad de recursos elásticos.

##### 2. Elastic Beanstalk
**Elastic Beanstalk** es la plataforma utilizada para gestionar el ciclo de vida de la aplicación. Nos permite desplegar y administrar la infraestructura subyacente sin necesidad de preocuparnos por la configuración de los servidores. Elastic Beanstalk automatiza tareas de aprovisionamiento, despliegue, monitoreo y escalado.

- **Función**: Gestiona el despliegue y escalado de la aplicación web (microservicio) de manera automatizada.
- **Beneficios**: Alta disponibilidad, integración con servicios nativos de AWS como RDS y Auto Scaling, y simplicidad en la gestión.

##### 3. Elastic Load Balancer (ELB)
El **Elastic Load Balancer** distribuye el tráfico entrante de manera equitativa entre las instancias de EC2 que alojan el microservicio. Esto garantiza que la carga de tráfico no se concentre en una sola instancia, mejorando la disponibilidad y el tiempo de respuesta de la aplicación.

- **Función**: Repartir las solicitudes de los usuarios hacia las diferentes instancias de EC2 activas.
- **Monitoreo**: El ELB monitoriza el estado de las instancias y redirige el tráfico lejos de las instancias que no están saludables.

##### 4. Instancias EC2 (App Servers)
El despliegue incluye tres instancias de **EC2** (App Servers), cada una alojando una copia del microservicio. Las instancias forman parte del grupo de Auto Scaling y se encuentran balanceadas por el ELB.

- **Instancias**:
  - **Web Server App-1**: Primera instancia de EC2 que aloja la aplicación.
  - **Web Server App-2**: Segunda instancia de EC2.
  - **Web Server App-3**: Tercera instancia de EC2.
- **Función**: Cada instancia sirve las solicitudes entrantes que son balanceadas por el ELB.
- **Tecnología**: Las instancias ejecutan el microservicio desarrollado en **Python/Flask** con acceso a la base de datos relacional (RDS).

##### 5. Grupo de Auto Scaling
El **Auto Scaling Group** gestiona automáticamente la cantidad de instancias EC2 activas en función de la demanda. Esto asegura que la capacidad del sistema se ajuste dinámicamente a los picos de tráfico, mejorando la eficiencia y reduciendo costos cuando la carga es baja.

- **Función**: Escalar horizontalmente las instancias EC2 para soportar la carga del tráfico.
- **Configuración**: El grupo está configurado para tener un mínimo de 1 instancia y un máximo de 6 instancias, con umbrales definidos en función del uso de CPU y la tasa de solicitudes.

### 6. RDS (Relational Database Service)
Para el almacenamiento persistente, usamos **AWS RDS** con el motor **PostgreSQL**. RDS permite el acceso eficiente a los datos de la lista negra de emails, con la capacidad de escalado vertical en función de las necesidades de almacenamiento y rendimiento.

- **Función**: Proveer almacenamiento relacional para los datos persistentes, como las listas negras de emails.
- **Conectividad**: Cada instancia EC2 se conecta a RDS para realizar consultas y transacciones relacionadas con la lista negra.

#### Descripción del Flujo de Trabajo

1. El **usuario** accede a la aplicación a través de una solicitud HTTP.
2. La solicitud llega al **Elastic Load Balancer (ELB)**, que distribuye el tráfico entre las diferentes instancias EC2 activas.
3. El **Auto Scaling Group** asegura que siempre haya suficientes instancias EC2 para manejar la carga de trabajo. Si la demanda aumenta, el grupo escalará automáticamente para añadir más instancias.
4. Las **instancias EC2** ejecutan el microservicio que procesa las solicitudes, ya sea agregando un email a la lista negra o verificando si un email está bloqueado.
5. Cada instancia EC2 interactúa con **RDS** para almacenar y recuperar información sobre los emails en la lista negra.
6. Finalmente, la respuesta es enviada de vuelta al usuario a través del ELB, garantizando un flujo eficiente de información.

#### Documentación en Postman de la API REST**
* [**Workspace de Colecciones Postman: Lista Negra API Postman + Documentacion**](https://www.postman.com/material-geoscientist-13340023/devops-08/collection/ex3pdbl/blacklist-service-api?action=share&creator=30444108)
* [**Código de Colecciones Postman: Blacklist.json**](https://github.com/lesmesl/DevOps_08/blob/main/Blacklist%20Service%20API.postman_collection.json)

#### Estrategias de Despliegue

En este proyecto se probaron cuatro estrategias de despliegue diferentes, todas ejecutadas en AWS Elastic Beanstalk:

  * [**Proyecto 1 entrega 1 - Manual de despliegue.pdf**](https://github.com/user-attachments/files/17454917/Proyecto.1.entrega.1.-.Manual.de.despliegue.pdf)
  * [**Proyecto 1 entrega 1 - API Postman documentación.pdf**](https://github.com/user-attachments/files/17454918/Proyecto.1.entrega.1.-.API.Postman.documentacion.pdf)
  * [**Proyecto 1 entrega 1 - Swagger documentación.pdf**](https://github.com/user-attachments/files/17454924/Proyecto.1.entrega.1.-.Swagger.documentacion.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 1 - política deployment rolling.pdf**](https://github.com/user-attachments/files/17454921/Proyecto.1.entrega.1.-.Documento.de.estrategia.1.-.politica.deployment.rolling.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 2 - política deployment all-at-once.pdf**](https://github.com/user-attachments/files/17454922/Proyecto.1.entrega.1.-.Documento.de.estrategia.2.-.politica.deployment.all-at-once.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 3 - política deployment rolling batch.pdf**](https://github.com/user-attachments/files/17454923/Proyecto.1.entrega.1.-.Documento.de.estrategia.3.-.politica.deployment.rolling.batch.pdf)
  * [**Proyecto 1 entrega 1 - Documento de estrategía 4 - política Deployment inmutable.pdf**](https://github.com/user-attachments/files/17455042/Proyecto.1.entrega.1.-.Documento.de.estrategia.4.-.politica.Deployment.inmutable.pdf)

## Gestión de Cambios 
| ID  | Tipo          | Cambio                                             | Impacto                                           | Decisión                                             |
|-----|---------------|----------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| C1  | Tecnología    | Implementación de la API REST para el microservicio.| Requiere diseño y desarrollo del backend RESTful. | Adoptar Flask para el desarrollo de la API REST.      |
| C2  | Rendimiento   | Optimización de consultas para la verificación de emails.| Reducción de tiempos de respuesta.              | Revisar y optimizar las consultas SQL.               |
| C3  | Escalabilidad | Adaptación de la API para soportar múltiples instancias.| Mejora en el manejo de la carga del servidor.   | Utilizar AWS Elastic Beanstalk para gestionar el auto scaling. |
| C4 | Infraestructura | Migración de la base de datos a un servicio gestionado. | Mayor flexibilidad y disponibilidad.            | Utilizar AWS RDS con PostgreSQL para la base de datos. |
| C5  | Despliegue    | Implementación de contenedores Docker para despliegue consistente.| Facilita la portabilidad y el despliegue

