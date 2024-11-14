# Proyecto 1 Entrega 3 – Documento: Entrega Continua (CD)

En esta tercera entrega del proyecto, hemos implementado el despliegue de nuestro microservicio de **Blacklist** utilizando **AWS Fargate** y configurado un pipeline de **Entrega Continua (CD)** mediante **AWS CodeBuild**, **AWS CodeDeploy** y **AWS CodePipeline**. El objetivo principal fue automatizar el proceso de despliegue, asegurando que los cambios en el código se reflejen automáticamente en el entorno de producción tras pasar por las etapas de integración y pruebas.

## Objetivos

- **Desplegar el microservicio en AWS Fargate**, una plataforma de contenedores gestionada que nos permite ejecutar aplicaciones en contenedores sin gestionar servidores.
- **Configurar un pipeline de Integración Continua (CI) y Entrega Continua (CD)** utilizando servicios de AWS, automatizando el proceso desde el commit hasta el despliegue.
- **Ejecutar y documentar pipelines exitosos y fallidos**, demostrando la eficacia de las pruebas automatizadas y la robustez del pipeline.

## Stack Tecnológico

- **Python 3.8**
- **Flask Framework 1.1.x**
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
- **Repositorio de código fuente en GitHub** bajo el usuario [lesmesl/DevOps_08](https://github.com/lesmesl/DevOps_08).

## Configuración del Despliegue del Microservicio en AWS Fargate

### Pasos Seguidos para Desplegar el Microservicio

1. ### **Preparación del Código Fuente**

   - **Actualización del Código**: Revisamos el código del microservicio para asegurar su correcto funcionamiento y compatibilidad con Docker.
   - **Añadido del `Dockerfile`**: Creamos un `Dockerfile` eficiente para construir la imagen Docker de la aplicación.
   - **Gestión de Dependencias**: Actualizamos el archivo `requirements.txt` con todas las dependencias necesarias.

2. ### **Construcción de la Imagen Docker**

   - **Construcción Local**: Ejecutamos el comando para construir la imagen localmente y verificar su correcto funcionamiento:

     ```bash
     docker build -t blacklist-service .
     ```

   - **Pruebas Locales**: Ejecutamos el contenedor localmente y probamos los endpoints para asegurar que la aplicación funciona dentro del contenedor.

3. ### **Creación del Repositorio en Amazon ECR**

   - **Creación del Repositorio**: En **AWS Elastic Container Registry (ECR)**, creamos un repositorio llamado `blacklist-service`.
   - **Autenticación con ECR**: Autenticamos Docker con ECR para poder subir la imagen:

     ```bash
     aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
     ```

   - **Etiquetado y Subida de la Imagen**: Etiquetamos la imagen y la subimos a ECR:

     ```bash
     docker tag blacklist-service:latest <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/blacklist-service:latest
     docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/blacklist-service:latest
     ```

4. ### **Configuración de AWS ECS y Fargate**

   - **Definición de la Tarea (Task Definition)**:

     - **Creación de la Definición de Tarea**: En **AWS Elastic Container Service (ECS)**, creamos una definición de tarea con los siguientes detalles:
       - **Nombre**: `blacklist-service-task`.
       - **Tipo de Lanzamiento**: Fargate.
       - **Contenedor**:
         - **Nombre**: `blacklist-service`.
         - **Imagen**: `<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/blacklist-service:latest`.
         - **Puertos**: Mapeo del puerto 80.
         - **Variables de Entorno**: Configuramos variables necesarias, como la conexión a la base de datos.

   - **Configuración del Clúster**:

     - **Creación del Clúster**: Creamos un clúster ECS llamado `blacklist-cluster` utilizando Fargate.

   - **Creación del Servicio**:

     - **Configuración del Servicio**: Creamos un servicio llamado `blacklist-service` dentro del clúster, especificando:
       - **Tipo de Servicio**: Replica.
       - **Número de Tareas**: 1.
       - **Balanceador de Carga**: Asociamos un **Application Load Balancer (ALB)** para distribuir el tráfico entrante.

5. ### **Configuración de Redes y Seguridad**

   - **VPC y Subredes**:

     - **Selección de VPC**: Utilizamos una VPC existente con subredes públicas en diferentes zonas de disponibilidad.
     - **Asignación de Subredes**: Seleccionamos subredes públicas para permitir acceso al servicio.

   - **Grupos de Seguridad**:

     - **Configuración de Reglas**: Creamos un grupo de seguridad que permite tráfico entrante en el puerto 80 (HTTP) desde cualquier dirección IP para pruebas.
     - **Políticas de Seguridad**: Aseguramos que el grupo de seguridad cumple con las políticas de la organización.

6. ### **Verificación del Despliegue**

   - **Obtención de la URL**: Obtenemos la URL del ALB asociado al servicio.
   - **Pruebas con Postman**:

     - **Solicitudes GET y POST**: Realizamos solicitudes a los endpoints del microservicio para agregar y consultar correos electrónicos en la lista negra.
     - **Validación de Respuestas**: Confirmamos que las respuestas son las esperadas y que el microservicio funciona correctamente.

### Configuraciones Específicas Realizadas

- **Variables de Entorno**:

  - Configuramos variables como `DATABASE_URL`, `JWT_SECRET_KEY`, y otras necesarias para el funcionamiento de la aplicación.

- **Roles de IAM**:

  - **`ecsTaskExecutionRole`**: Asignamos este rol con las políticas `AmazonECSTaskExecutionRolePolicy` y permisos personalizados para acceder a recursos necesarios.

- **Registro de Logs con CloudWatch**:

  - Configuramos la definición de tarea para enviar los logs de la aplicación a **AWS CloudWatch Logs**, facilitando el monitoreo y depuración.

### Desafíos Superados

- **Problemas de Autenticación con ECR**:

  - **Desafío**: Inicialmente, no podíamos autenticar Docker con ECR.
  - **Solución**: Actualizamos la AWS CLI a la última versión y verificamos los permisos de nuestro usuario IAM.

- **Configuración del Balanceador de Carga**:

  - **Desafío**: El ALB no redirigía correctamente el tráfico a las tareas de ECS.
  - **Solución**: Ajustamos las reglas de enrutamiento y configuramos correctamente los health checks en el ALB.

- **Permisos de Seguridad**:

  - **Desafío**: Las solicitudes HTTP eran bloqueadas por las reglas de seguridad.
  - **Solución**: Modificamos el grupo de seguridad para permitir tráfico entrante en el puerto 80 desde nuestras direcciones IP.

## Configuración del Pipeline con Entregas Continuas

### Integración con GitHub

- **Repositorio de Código Fuente**:

  - Utilizamos **GitHub** para alojar el código en el repositorio [lesmesl/DevOps_08](https://github.com/lesmesl/DevOps_08).

- **Configuración de Acceso**:

  - **Token de Acceso Personal**: Generamos un token con los permisos necesarios.
  - **Integración en AWS CodePipeline**: Configuramos el pipeline para conectarse a GitHub utilizando el token.

### AWS CodeBuild

- **Proyecto de Construcción**:

  - **Nombre**: `blacklist-service-build`.
  - **Fuente**: GitHub.
  - **Entorno de Construcción**: Imagen gestionada de AWS con soporte para Docker.
  - **Roles y Permisos**: Asignamos un rol con permisos para interactuar con ECR y ejecutar comandos de Docker.

- **Archivo `buildspec.yml`**:

  - **Ubicación**: Añadido en la raíz del repositorio.
  - **Contenido**:

    ```yaml
    version: 0.2
    phases:
      install:
        runtime-versions:
          python: 3.8
        commands:
          - echo "Instalando dependencias..."
          - pip install -r requirements.txt
      pre_build:
        commands:
          - echo "Iniciando sesión en ECR..."
          - aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
      build:
        commands:
          - echo "Ejecutando pruebas unitarias..."
          - python -m unittest discover tests
          - echo "Construyendo la imagen Docker..."
          - docker build -t blacklist-service .
          - docker tag blacklist-service:latest <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/blacklist-service:latest
      post_build:
        commands:
          - echo "Subiendo la imagen al repositorio ECR..."
          - docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/blacklist-service:latest
    ```

### AWS CodeDeploy y AWS CodePipeline

- **Configuración de CodeDeploy**:

  - **Aplicación**: Creamos una aplicación llamada `blacklist-service-app`.
  - **Grupo de Despliegue**: Apuntamos al clúster ECS y al servicio `blacklist-service`.

- **Archivo `appspec.yml`**:

  - **Ubicación**: Añadido en la raíz del repositorio.
  - **Contenido**:

    ```yaml
    version: 0.0
    Resources:
      - TargetService:
          Type: AWS::ECS::Service
          Properties:
            TaskDefinition: "blacklist-service-task"
            LoadBalancerInfo:
              ContainerName: "blacklist-service"
              ContainerPort: 80
    ```

- **Configuración de CodePipeline**:

  - **Etapas del Pipeline**:
    1. **Fuente**: GitHub.
    2. **Compilación**: CodeBuild (`blacklist-service-build`).
    3. **Despliegue**: CodeDeploy (`blacklist-service-app`).

  - **Configuración Adicional**:
    - **Notificaciones**: Configuramos notificaciones mediante **Amazon SNS** para alertar sobre el estado del pipeline.
    - **Aprobación Manual**: Añadimos una etapa opcional de aprobación manual antes del despliegue.

### Implementación de Integración Continua y Entregas Continuas

- **Automatización del Proceso**:

  - Cada vez que se realiza un commit en la rama `main` del repositorio de GitHub, el pipeline se desencadena automáticamente.

- **Pruebas Exitosas y Fallidas**:

  - **Pruebas Exitosas**:
    - Commits con código funcional pasan por todas las etapas del pipeline y se despliegan en AWS Fargate.
  - **Pruebas Fallidas**:
    - Introducimos errores deliberados en el código para provocar fallos en las pruebas unitarias.
    - El pipeline se detiene en la etapa de CodeBuild, y se notifica al equipo.

## Despliegues Ejecutados

### Evidencia de los Despliegues Realizados

#### Pipeline Exitoso

- **AWS CodePipeline**:

  - **Captura**:

    ![Pipeline Exitoso](https://github.com/lesmesl/DevOps_08/blob/main/documentacion/entrega3/pipeline_exitoso.png)

  - Muestra todas las etapas completadas exitosamente.

- **AWS CodeBuild**:

  - **Pruebas Unitarias**: Se ejecutaron correctamente.
  - **Construcción y Subida de Imagen**: La imagen Docker se construyó y subió a ECR sin problemas.
  - **Captura**:

    ![CodeBuild Exitoso](https://github.com/lesmesl/DevOps_08/blob/main/documentacion/entrega3/codebuild_exitoso.png)

- **AWS CodeDeploy**:

  - **Despliegue en Fargate**: Se completó sin errores.
  - **Captura**:

    ![CodeDeploy Exitoso](https://github.com/lesmesl/DevOps_08/blob/main/documentacion/entrega3/codedeploy_exitoso.png)

#### Pipeline Fallido

- **Introducción de Error**:

  - Modificamos una función para que una prueba unitaria falle.

- **AWS CodeBuild**:

  - **Resultado**: Las pruebas unitarias fallaron, deteniendo el pipeline.
  - **Captura**:

    ![CodeBuild Fallido](https://github.com/lesmesl/DevOps_08/blob/main/documentacion/entrega3/codebuild_fallido.png)

- **Notificación de Error**:

  - Se envió una notificación al equipo, evitando que código defectuoso fuera desplegado.

### Verificación del Funcionamiento de la Aplicación

- **Pruebas con Postman**:

  - **Endpoint de Agregar Email**:

    - **Solicitud**:

      ```http
      POST /blacklists HTTP/1.1
      Host: <ALB_URL>
      Content-Type: application/json
      Authorization: Bearer <TOKEN>

      {
        "email": "test@example.com",
        "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
        "blocked_reason": "Testing"
      }
      ```

    - **Respuesta Esperada**: Código 201 Created y detalles del registro creado.

  - **Endpoint de Consultar Email**:

    - **Solicitud**:

      ```http
      GET /blacklists/test@example.com HTTP/1.1
      Host: <ALB_URL>
      Authorization: Bearer <TOKEN>
      ```

    - **Respuesta Esperada**: Código 200 OK y estado del email en la lista negra.

  - **Captura**:

    ![Prueba con Postman](https://github.com/lesmesl/DevOps_08/blob/main/documentacion/entrega3/postman_test.png)

- **Monitoreo con CloudWatch Logs**:

  - Verificamos que los logs de la aplicación no mostraban errores y que las solicitudes eran procesadas correctamente.

## Enlaces a Recursos

- **Repositorio de Código Fuente**:

  - [lesmesl/DevOps_08](https://github.com/lesmesl/DevOps_08)

- **Documentación en Wiki**:

  - [Entrega 3 - Entrega Continua (CD)](https://github.com/lesmesl/DevOps_08/wiki/Entrega-3:-Entrega-Continua-(CD))

- **Documentación y Evidencias de la Entrega 3**:

  - [Capturas y Archivos](https://github.com/lesmesl/DevOps_08/tree/main/documentacion/entrega3)

- **Video de Sustentación**:

  - [Video Sustentación Entrega 3](https://youtu.be/your_video_link_here)


La implementación del despliegue en AWS Fargate y la configuración del pipeline de CI/CD nos ha permitido automatizar y agilizar el proceso de entrega de nuestro microservicio. Al integrar pruebas automatizadas y despliegues controlados, garantizamos la calidad del software y reducimos el riesgo de introducir errores en producción. Los desafíos encontrados durante esta entrega nos permitieron mejorar nuestras habilidades en la gestión de servicios en la nube y prácticas DevOps.

El pipeline configurado asegura que solo el código que pasa las pruebas unitarias y cumple con los estándares establecidos llega a producción. Esto incrementa la confiabilidad del sistema y facilita la colaboración dentro del equipo de desarrollo.


