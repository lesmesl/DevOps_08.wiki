# Proyecto 1 Entrega 3 – Documento: Entrega Continua (CD)

En esta tercera entrega del proyecto, hemos implementado el despliegue de nuestro microservicio de **Blacklist** utilizando **AWS Fargate** y configurado un pipeline de **Entrega Continua (CD)** mediante **AWS CodeBuild**, **AWS CodeDeploy** y **AWS CodePipeline**. El objetivo principal fue automatizar el proceso de despliegue, asegurando que los cambios en el código se reflejen automáticamente en el entorno de producción tras pasar por las etapas de integración y pruebas.

## Objetivos

- **Desplegar el microservicio en AWS Fargate**, una plataforma de contenedores gestionada que nos permite ejecutar aplicaciones en contenedores sin gestionar servidores.
- **Configurar un pipeline de Integración Continua (CI) y Entrega Continua (CD)** utilizando servicios de AWS, automatizando el proceso desde el commit hasta el despliegue.
- **Ejecutar y documentar pipelines exitosos y fallidos**, demostrando la eficacia de las pruebas automatizadas y la robustez del pipeline.

## Stack Tecnológico

- **Python 3.8**
- **Flask Framework**
- **Docker**: Para la creación y gestión de contenedores.
- **AWS Fargate**: Plataforma para ejecutar contenedores sin gestionar servidores.
- **AWS Elastic Container Registry (ECR)**: Almacenamiento de imágenes Docker.
- **AWS CodeBuild**: Servicio de construcción y pruebas automatizadas.
- **AWS CodeDeploy**: Servicio de despliegue automatizado.
- **AWS CodePipeline**: Orquestador de los diferentes servicios para crear el pipeline CI/CD.
- **GitHub**: Repositorio de código fuente.

## Alcance de la Entrega

- **Despliegue del microservicio en AWS Fargate**, accesible vía Postman.
- **Configuración de un pipeline de CI/CD** que integra AWS CodeBuild, AWS CodeDeploy y AWS CodePipeline.
- **Ejecución y documentación de pipelines exitosos y fallidos**, incluyendo evidencias y resultados de pruebas.
- **Repositorio de código fuente en GitHub** bajo el usuario [a-rodriguez-c/DevOps_08](https://github.com/a-rodriguez-c/DevOps_08).

## 1. Creación de Roles y Permisos

Para habilitar la interacción segura entre los servicios de AWS, configuramos los roles necesarios:

- **Rol para CodeDeploy - ECS:** Incluye los permisos esenciales para gestionar despliegues.
- **Permisos asignados:**
  - ElasticLoadBalancingFullAccess
  - AmazonECS_FullAccess

**Evidencia:**

![Rol Creado](https://github.com/user-attachments/assets/a0dde86e-14e2-4316-bf52-ed6cee28d26d)
![Rol Permisos](https://github.com/user-attachments/assets/48a75102-776a-4c21-b431-16d4fbabf2fc)

---

## 2. Creación de Imagen Docker y Carga en ECR

Configuramos un repositorio en **Amazon Elastic Container Registry (ECR)** para almacenar nuestras imágenes Docker.

### Pasos realizados:

1. **Repositorio ECR creado:**
   - Nombre: `devops_08`
   - URI: `522814723579.dkr.ecr.us-east-1.amazonaws.com/devops_08`

2. **Subida de imagen:**
   - Realizamos login en ECR desde la terminal.
   - Construimos la imagen Docker.
   - Aplicamos un tag y cargamos la imagen al repositorio.

**Evidencias:**

- Configuración del repositorio:
  ![Repositorio ECR](https://github.com/user-attachments/assets/8c172dd5-1826-4897-be10-67a69643e940)

- Proceso de subida:
  ![Cargue de Imagen](https://github.com/user-attachments/assets/5e4d05bb-21ba-417d-be52-607bad278708)

---

## 3. Configuración del Load Balancer y Target Groups

Utilizamos un **Application Load Balancer (ALB)** para distribuir el tráfico hacia los contenedores desplegados.

### Detalles de configuración:

- **Security Group:** Permite todo el tráfico entrante y saliente.
- **Listeners:** Configurados en los puertos 80 y 8080.
- **Target Groups:** Configurados con el tipo IP address para Fargate.

**Evidencias:**

- Configuración del ALB:
  ![ALB Configurado](https://github.com/user-attachments/assets/7c7f8976-b754-42fe-bf03-6eaaffddda1c)

---

## 4. Configuración en AWS Fargate: Cluster y Task Definition

En esta etapa, utilizamos **AWS Fargate** para administrar la infraestructura sin necesidad de gestionar servidores.

### Pasos realizados:

1. **Creación del Cluster:** Configurado con Fargate.
2. **Task Definition:**
   - Incluye la URI de la imagen Docker desde el repositorio ECR.
   - Configuración de CPU y memoria adaptada a los requisitos de la aplicación.
   - Se asignó el rol `ecsTaskExecutionRole` para permisos de ejecución.
3. **Despliegue del Servicio:**
   - Estrategia **Blue/Green Deployment**.
   - Integración con el Load Balancer y Target Groups creados previamente.

**Evidencias:**

- Cluster Fargate:
  ![Cluster Fargate](https://github.com/user-attachments/assets/a1a74ce5-083c-4d64-ba7e-75ed1653e713)

- Task Definition:
  ![Task Definition](https://github.com/user-attachments/assets/bd368e0e-11b8-4dd7-93d8-a07109a5b743)

- Servicio desplegado:
  ![Servicio ECS](https://github.com/user-attachments/assets/8316dc16-435a-4461-9cae-d8ab67ef556f)

---

## 5. Configuración de CodeBuild

Creamos un proyecto en **AWS CodeBuild** para compilar el código y generar imágenes Docker.

### Detalles de configuración:

- **Archivo `buildspec.yml`:** Define los pasos necesarios para construir y subir la imagen al repositorio ECR.
- **Entorno:** Basado en Ubuntu, compatible con las herramientas de Docker.

**Evidencias:**

- Contenido del archivo [`buildspec.yml`](https://github.com/a-rodriguez-c/DevOps_08/blob/main/buildspec.yml):
  ![Buildspec YAML](https://github.com/user-attachments/assets/67b7a049-042e-490d-931f-39caa4f828f6)

---

## 6. Configuración de CodePipeline

Implementamos un pipeline automatizado utilizando **AWS CodePipeline**, permitiendo un flujo continuo desde el código fuente hasta el despliegue.

### Componentes principales:

1. **Fuente:** Vinculado al repositorio de GitHub.
2. **Build:** Proyecto de CodeBuild configurado anteriormente.
3. **Despliegue:** Utilizando **Amazon ECS** con el clúster y servicio de Fargate.

### Resultados:

- Cada cambio en la rama principal del repositorio dispara automáticamente el pipeline y realiza el despliegue.

**Evidencias:**

- Configuración del pipeline:
  ![Pipeline Configurado](https://github.com/user-attachments/assets/590648fe-c4de-4e31-9ad1-1a8d3e5cf160)

---

## Resultados Finales

### Verificación del despliegue:

- **DNS del Load Balancer:** Comprobamos la accesibilidad y el estado de salud del servidor.
- **Estado en CodeDeploy:** Confirmamos que la aplicación está corriendo correctamente y el despliegue fue exitoso.

## Enlaces a Recursos
* **Microservicio Actualizado + Integración Continua + Entrega Continua**
  * **Documentos Sustentación PDF Entrega 3**
    * [**Proyecto 1 entrega 3 - Documento - AWS Fargate + Aws CodeBuild + AWS CodePipeline + AWS CodeDeploy.pdf**](https://github.com/user-attachments/files/17794431/Proyecto.1.Entrega.3.-.AWS.Fargate.-.AWS.CodeCommit.-.AWS.CodeBuild.-.AWS.CodePipeline.-.AWS.CodeDeploy.pdf)


  * **Backend REST funcional Blacklist + Integración Continua(IC) + Entrega Continua(CD)**
    - [**Página WIKI Proyecto Entrega 3 – Documento: Entrega Continua**](https://github.com/a-rodriguez-c/DevOps_08/wiki/Proyecto--1-entrega-3-%E2%80%93-Documento:-Entrega-Continua-(CD))
    - [**Código del Microservicio**](https://github.com/a-rodriguez-c/DevOps_08/tree/main/src)
    - [**Código de Tests - Pruebas unitarias**](https://github.com/a-rodriguez-c/DevOps_08/tree/main/src/tests)
    * [**Workspace de Colecciones Postman: Lista Negra API Postman Actualización**](https://blue-station-32150.postman.co/workspace/038a15bb-1801-4e03-a3ef-d92eb8e09b7e/collection/30632007-9b3d1715-a529-41fd-9c5a-cdce87c6e4f7)
    * [**Código de Colecciones Postman: Actualización**](https://github.com/a-rodriguez-c/DevOps_08/blob/main/Blacklist%20Service%20API.postman_collection.json)
 
 * **Configuracion de plataformas de contenedores - AWS Fargate**
    * **Aplicación en ejecución sobre AWS Fargate accesible vía Postman**
      * **URL del microservicio desplegado en AWS Fargate** 
        * **devops-08-load-balancer-158818589.us-east-1.elb.amazonaws.co** 
      * [**Evidencia del Deploy en AWS Fargate**](https://github.com/user-attachments/assets/c6b4389e-f4dd-4015-8e95-69e1df9dfbb5)
      * [**Evidencia de Pruebas Exitosas con Postman**](https://github.com/user-attachments/assets/8728be07-3bf3-4f1d-93f6-dfbf90d4760a)


  * **Configuracion del Pipeline de Integración Continua (CI) + Entrega Continua (CD)**
    * **Archivos de configuracion en el repositorio para construcción de artefactos - Integración continua - Despliegue continuo**
      * [**Archivo Buildspec.yml**](https://github.com/a-rodriguez-c/DevOps_08/blob/main/buildspec.yml) 
      * [**Archivo appspec.json**](https://github.com/a-rodriguez-c/DevOps_08/blob/main/appspec.json) 
      * [**Archivo taskdef.json**](https://github.com/a-rodriguez-c/DevOps_08/blob/main/taskdef.json)
      * [**Archivo configuracion de appspec.json y taskdef.json**](https://github.com/a-rodriguez-c/DevOps_08/blob/feature/ci_cd_fargate/imagedefinitions.json)
      * [**Archivo Dockerfile**](https://github.com/a-rodriguez-c/DevOps_08/blob/main/Dockerfile)

  * **Pipelines**
    * **Pipeline de Integración Continua Fallido**
      * [**IC Fallido**](https://github.com/user-attachments/assets/461d1feb-be1d-46c5-a55c-107008dfb979)
    * **Pipeline de Integración Continua Exitoso + Entrega Continua Exitoso**
      * [**IC Exitoso + CD Exitoso**](https://github.com/user-attachments/assets/19fe6459-2aa8-4011-b544-0f1c4922201e)
        * [**IC Exitoso**](https://github.com/user-attachments/assets/78213f91-440e-4780-82e1-4c75e58c6622)
        * [**IC Exitoso + CD Exitoso**](https://github.com/user-attachments/assets/d70faad3-ba9d-401b-aa38-91d80d693634)
    * **Pipeline de Integración Continua Exitoso + Entrega Continua Fallido**
      * [**IC Exitoso + CD Fallido**](https://github.com/user-attachments/assets/51ec8bd3-8fa6-425f-8600-d2ce3920181c)


  * **Video Sustentación**
    - [**Video Sustentación del Proyecto Entrega 3 - Entrega continua**](https://uniandes-my.sharepoint.com/:v:/g/personal/i_sinning_uniandes_edu_co/ESsjKZERFRZHplKRwGHg-DIB1JDjklQA3bnxvRgLpYPAkg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=rkh5xT)


La implementación del despliegue en AWS Fargate y la configuración del pipeline de CI/CD nos ha permitido automatizar y agilizar el proceso de entrega de nuestro microservicio. Al integrar pruebas automatizadas y despliegues controlados, garantizamos la calidad del software y reducimos el riesgo de introducir errores en producción. Los desafíos encontrados durante esta entrega nos permitieron mejorar nuestras habilidades en la gestión de servicios en la nube y prácticas DevOps.

El pipeline configurado asegura que solo el código que pasa las pruebas unitarias y cumple con los estándares establecidos llega a producción. Esto incrementa la confiabilidad del sistema y facilita la colaboración dentro del equipo de desarrollo.


