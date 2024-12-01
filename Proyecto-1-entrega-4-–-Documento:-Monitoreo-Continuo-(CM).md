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


## 1. Configuración de New Relic


## 2. Configuración del Pipeline CI/CD

### 2.1 Configuración de CodeBuild

### 2.2 Configuración de CodeDeploy + AWS Fargate


## 3. Análisis de Monitoreo

##Resultados Finales

# Reporte de Pruebas de Estrés 

## 1. Introducción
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

## 2. Objetivos de las Pruebas
- Determinar el comportamiento del servidor bajo diferentes niveles de carga de usuarios simultáneos.
- Identificar el umbral de fallos y posibles puntos de optimización del servidor.

## 3. Configuración del Ambiente de Pruebas
- **Herramienta de Pruebas:** Locust.
- **Monitoreo:** NewRelic se utilizó para realizar el monitoreo del rendimiento del servidor durante las pruebas.
- **Ambiente:** Servidor desplegado en un entorno de desarrollo similar al de producción.
- **Endpoints Evaluados:** 
  - `GET /blacklists/ping`
  - `POST /blacklists`
  - `GET /blacklists/testemail@example.com`

## 4. Tipos de Pruebas Realizadas
Se llevaron a cabo tres tipos de pruebas, con diferentes configuraciones de usuarios y frecuencia de solicitudes.

### 4.1. Prueba 1: Estrés con 1 Usuario

![image](https://github.com/user-attachments/assets/8660d23b-c5e4-4eda-b0d6-5c15d57a64b0)

![image](https://github.com/user-attachments/assets/dc39e986-2be9-46ea-a45f-abdf06b0f1ad)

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
![image](https://github.com/user-attachments/assets/7ad790b1-b951-4ae4-be55-2d6c777c232b)

### 4.2. Prueba 2: Estrés con 100 Usuarios

![image](https://github.com/user-attachments/assets/e2e16cbf-4434-46e4-bbea-8d43fd8ac265)
![image](https://github.com/user-attachments/assets/20d5e08f-2263-4d0b-83a6-e4c5cc03cb05)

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
![image](https://github.com/user-attachments/assets/e2b9cad1-2e15-43d2-8c19-b5ddc52b1867)

### 4.3. Prueba 3: Estrés con 1000 Usuarios
![image](https://github.com/user-attachments/assets/33a716d6-02ba-47c0-bc48-16318eb6aded)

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
![image](https://github.com/user-attachments/assets/bce2d449-5ce2-42a5-8e50-397acdd48c12)

## 5. Preguntas Clave del Reporte

### 5.1. Tiempo de Respuesta de los Servicios
Los tiempos de respuesta promedio variaron considerablemente en función de la carga:
- **1 Usuario:** Tiempos razonables (129 ms para `GET /blacklists/ping`).
- **1000 Usuarios:** Incremento dramático, alcanzando hasta 28592 ms en `GET /blacklists/ping`.

### 5.2. Tiempo de Respuesta de la Base de Datos
Las operaciones `select` y `commit` fueron las más costosas:
- Promedios:
  - `select`: 7.99 ms
  - `commit`: 5.92 ms
- Estos tiempos aumentaron con el incremento de la carga, sugiriendo un cuello de botella.

### 5.3. Monitoreo del Apdex
- **1 y 100 Usuarios:** Apdex alto, indicando buena satisfacción del usuario final.
- **1000 Usuarios:** Apdex decayó significativamente debido a los altos tiempos de respuesta y fallos en el servicio.

### 5.4. Registro de Errores en los Servicios
- **1000 Usuarios:** Tasa de errores del 65%, principalmente en el endpoint `POST /blacklists`.

### 5.5. Configuración de Alertas/Alarmas
Se recomienda configurar alertas basadas en:
- Tiempo de respuesta promedio superior a 5000 ms.
- Tasa de errores superior al 5% en cualquier endpoint.
- Apdex por debajo de 0.8.
- Incremento en el tiempo de respuesta de operaciones de base de datos (`select` y `commit`) por encima de 20 ms.


## Enlaces a Recursos
