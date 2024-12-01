# Proyecto 1 entrega 4 – Documento: Monitoreo Continuo (CM)

En esta cuarta entrega, se integró **New Relic** como herramienta de monitoreo continuo (CM) para garantizar la observabilidad y el desempeño del microservicio desplegado en **AWS Fargate**. El objetivo principal fue implementar configuraciones avanzadas de monitoreo y análisis en entornos de producción, evaluando métricas críticas como tiempos de respuesta, índice Apdex, y registros de errores, además de establecer alertas proactivas para la detección temprana de problemas. 

## Objetivos

- **Configurar New Relic** como herramienta de monitoreo continuo en el microservicio desplegado en AWS Fargate.
- **Analizar las métricas de desempeño**, incluyendo tiempos de respuesta de servicios y bases de datos, monitoreo de Apdex y registro de errores.
- **Configurar alertas y alarmas** para detectar problemas en tiempo real y tomar decisiones basadas en datos.
- **Documentar y evaluar escenarios de prueba de estrés**, validando la robustez del sistema bajo carga.

## Stack Tecnológico

- **Python 3.8**
- **Flask Framework**
- **Docker**: Para la creación y gestión de contenedores.
- **AWS Fargate**: Plataforma para ejecutar contenedores sin gestionar servidores.
- **AWS Elastic Container Registry (ECR)**: Almacenamiento de imágenes Docker.
- **AWS CodeBuild**: Servicio de construcción y pruebas automatizadas.
- **AWS CodeDeploy**: Servicio de despliegue automatizado.
- **AWS CodePipeline**: Orquestador de los diferentes servicios para crear el pipeline CI/CD.
- **New Relic**: Herramienta de monitoreo y observabilidad.
- **GitHub**: Repositorio de código fuente.

## Alcance de la Entrega

- **Configuración de New Relic** para el monitoreo continuo del microservicio en producción.
- **Despliegue del microservicio en AWS Fargate** utilizando un pipeline automatizado de CI/CD.
- **Análisis de métricas de desempeño**, Apdex, registro de errores y alertas en New Relic.
- **Pruebas de estrés en el ambiente cloud** para evaluar el comportamiento del sistema bajo alta concurrencia.
- **Repositorio de código fuente en GitHub** bajo el usuario [lesmesl/DevOps_08](https://github.com/lesmesl/DevOps_08).

## Proceso de Implementación

### Integración con New Relic
La integración con New Relic permitió monitorear el desempeño del sistema de manera continua. Las actividades incluyeron:
- **Creación y configuración inicial:**  
  Configuración de la cuenta y generación de la API Key para integrar con Python.
- **Adaptación del entorno local y del repositorio:**  
  - Incorporación de `newrelic` en el archivo `requirements.txt`.
  - Modificación del `Dockerfile` para incluir las variables de configuración y el archivo `newrelic.ini`.
  - Validación local utilizando `docker-compose`.

![image](https://github.com/user-attachments/assets/038fd13c-f69e-488a-86a7-f4488e1ca865)


### Despliegue en AWS Fargate
El despliegue de los microservicios en AWS Fargate se realizó siguiendo buenas prácticas de DevOps:
- **Carga de imágenes al ECR:**  
  - Creación de las imágenes Docker y etiquetado.
  - Subida al Amazon Elastic Container Registry (ECR).
- **Configuración de balanceador de carga (Application Load Balancer):**  
  - Creación de `Target Groups` y configuración de listeners en los puertos 80 y 8080.
  - Definición de reglas de tráfico y grupos de seguridad para un flujo seguro.

### Configuración del Cluster y Servicios en ECS
Se estableció un entorno robusto para la ejecución de tareas:
- **Creación de un cluster Fargate:**  
  - Configuración de CPU, memoria y roles de ejecución.
- **Definición de servicios y despliegue Blue/Green:**  
  - Implementación de estrategias para garantizar despliegues seguros y sin interrupciones.
  - Asociación del servicio con el balanceador de carga y los `Target Groups`.

![image](https://github.com/user-attachments/assets/b1166416-38eb-45cb-9ff4-fa3d4922e9f5)


### **Pipeline CI + CM**
* ![image](https://github.com/user-attachments/assets/7e186adc-4de7-4bd9-9c1a-5e1a9186d1e1)


### Configuración de Monitoreo Continuo
Con New Relic, se estableció un monitoreo detallado:
- **Alertas personalizadas:**  
  - Umbrales configurados para tiempos de respuesta, tasas de error y desempeño general.
- **Seguimiento de logs y métricas:**  
  - Validación en tiempo real desde la URL del balanceador de carga.
  - Visualización de datos procesados en la plataforma de New Relic.

![image](https://github.com/user-attachments/assets/d4373630-91ce-46cd-924d-c0a5759805d2)



# Análisis de Monitoreo - Resultados Finales y Reporte de Pruebas de Estrés 

## Introducción
Este reporte documenta los resultados de las pruebas de estrés realizadas sobre el servidor usando Locust. Las pruebas se ejecutaron sobre tres endpoints:

- **GET /blacklists/ping:** Verifica si el servidor está operativo.
- **POST /blacklists:** Crea un nuevo recurso de email en el servidor.
  - Headers: `Authorization: Bearer {{token_valid}}`, `Content-Type: application/json`
  - Body:
    ```json
    {
      "email": "testemail@example.com",
      "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
      "blocked_reason": "Suspicious activity"
    }
    ```
- **GET /blacklists/testemail@example.com:** Recupera un email existente del servidor.
  - Headers: `Authorization: Bearer {{token_valid}}`

## Objetivos de las Pruebas
- Determinar el comportamiento del servidor bajo diferentes niveles de carga de usuarios simultáneos.
- Identificar el umbral de fallos y posibles puntos de optimización del servidor.

## Configuración del Ambiente de Pruebas
- **Herramienta de Pruebas:** Locust.
- **Monitoreo:** NewRelic se utilizó para realizar el monitoreo del rendimiento del servidor durante las pruebas.
- **Ambiente:** Servidor desplegado en un entorno de desarrollo similar al de producción.
- **Endpoints Evaluados:** 
  - `GET /blacklists/ping`
  - `POST /blacklists`
  - `GET /blacklists/testemail@example.com`

## Tipos de Pruebas Realizadas
Se llevaron a cabo tres tipos de pruebas, con diferentes configuraciones de usuarios y frecuencia de solicitudes.

### Prueba 1: Estrés con 1 Usuario

* ![image](https://github.com/user-attachments/assets/8660d23b-c5e4-4eda-b0d6-5c15d57a64b0)

* ![image](https://github.com/user-attachments/assets/dc39e986-2be9-46ea-a45f-abdf06b0f1ad)

- **Usuarios Simultáneos:** 1
- **Frecuencia de Solicitudes:** Cada usuario envía una solicitud a los tres endpoints cada 10 segundos.
- **Objetivo:** Medir el rendimiento básico del servidor con carga mínima.
- **Resultados:**
  - Tiempo de Respuesta Promedio:
    - `GET /blacklists/ping`: 129 ms
    - `POST /blacklists`: 2358 ms
    - `GET /blacklists/testemail@example.com`: 115 ms
  - **Tasa de Errores:** 3%
  - **Observaciones:** El servidor respondió consistentemente, aunque se observaron algunos fallos en el endpoint `POST /blacklists`.
* ![image](https://github.com/user-attachments/assets/7ad790b1-b951-4ae4-be55-2d6c777c232b)

### Prueba 2: Estrés con 100 Usuarios

* ![image](https://github.com/user-attachments/assets/e2e16cbf-4434-46e4-bbea-8d43fd8ac265)
* ![image](https://github.com/user-attachments/assets/20d5e08f-2263-4d0b-83a6-e4c5cc03cb05)

- **Usuarios Simultáneos:** 100
- **Frecuencia de Solicitudes:** Cada usuario envía una solicitud a los tres endpoints cada 10 segundos.
- **Objetivo:** Evaluar el rendimiento del servidor con una carga moderada.
- **Resultados:**
  - Tiempo de Respuesta Promedio:
    - `GET /blacklists/ping`: 118.73 ms
    - `POST /blacklists`: 154.64 ms
    - `GET /blacklists/testemail@example.com`: 127.91 ms
  - **Tasa de Errores:** 2%
  - **Observaciones:** Se observaron algunas demoras en las respuestas del endpoint `POST /blacklists`, lo cual podría indicar un cuello de botella.
* ![image](https://github.com/user-attachments/assets/e2b9cad1-2e15-43d2-8c19-b5ddc52b1867)

### Prueba 3: Estrés con 1000 Usuarios
* ![image](https://github.com/user-attachments/assets/33a716d6-02ba-47c0-bc48-16318eb6aded)

- **Usuarios Simultáneos:** 1000
- **Frecuencia de Solicitudes:** Cada usuario envía una solicitud a los tres endpoints cada 10 segundos.
- **Objetivo:** Evaluar el comportamiento del servidor bajo una carga extrema.
- **Resultados:**
  - Tiempo de Respuesta Promedio:
    - `GET /blacklists/ping`: 28592.15 ms
    - `POST /blacklists`: 9256.82 ms
    - `GET /blacklists/testemail@example.com`: 10525.66 ms
  - **Tasa de Errores:** 65%
  - **Observaciones:** Con esta carga, se presentaron múltiples fallos en los tres endpoints, especialmente en `POST /blacklists`, lo que sugiere que el servidor no puede manejar adecuadamente un número tan elevado de solicitudes simultáneas.

* ![image](https://github.com/user-attachments/assets/bce2d449-5ce2-42a5-8e50-397acdd48c12)

## Preguntas Clave del Reporte

### Tiempo de Respuesta de los Servicios
Los tiempos de respuesta promedio variaron considerablemente en función de la carga:
- **1 Usuario:** Tiempos razonables (129 ms para `GET /blacklists/ping`).
- **1000 Usuarios:** Incremento dramático, alcanzando hasta 28592 ms en `GET /blacklists/ping`.

### Tiempo de Respuesta de la Base de Datos
Las operaciones `select` y `commit` fueron las más costosas:
- Promedios:
  - `select`: 7.99 ms
  - `commit`: 5.92 ms
- Estos tiempos aumentaron con el incremento de la carga, sugiriendo un cuello de botella.

### Monitoreo del Apdex
- **1 y 100 Usuarios:** Apdex alto, indicando buena satisfacción del usuario final.
- **1000 Usuarios:** Apdex decayó significativamente debido a los altos tiempos de respuesta y fallos en el servicio.

### Registro de Errores en los Servicios
- **1000 Usuarios:** Tasa de errores del 65%, principalmente en el endpoint `POST /blacklists`.

### Configuración de Alertas/Alarmas
Se recomienda configurar alertas basadas en:
- Tiempo de respuesta promedio superior a 5000 ms.
- Tasa de errores superior al 5% en cualquier endpoint.
- Apdex por debajo de 0.8.
- Incremento en el tiempo de respuesta de operaciones de base de datos (`select` y `commit`) por encima de 20 ms.


## Enlaces a Recursos
