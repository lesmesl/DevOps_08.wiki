# Proyecto 1 entrega 4 – Documento: Monitoreo Continuo (CM)

En esta cuarta entrega, se integró **New Relic** como herramienta de monitoreo continuo (CM) para garantizar la observabilidad y el desempeño del microservicio desplegado en **AWS Fargate**. El objetivo principal fue implementar configuraciones avanzadas de monitoreo y análisis en entornos de producción, evaluando métricas críticas como tiempos de respuesta, índice Apdex, y registros de errores, además de establecer alertas proactivas para la detección temprana de problemas. Este informe describe en detalle las configuraciones realizadas, los análisis de monitoreo y las conclusiones clave derivadas del proyecto.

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
- **Repositorio de código fuente en GitHub** bajo el usuario [a-rodriguez-c/DevOps_08](https://github.com/a-rodriguez-c/DevOps_08).


## 1. Configuración de New Relic

### 1.1 Creación de cuenta y claves de API

1. **Registro en New Relic**:
   - Se creó una cuenta en [New Relic](https://newrelic.com) para habilitar el monitoreo de aplicaciones.
   - Generamos una **API Key de Ingesta** y configuramos la clave de licencia `NEW_RELIC_LICENSE_KEY`.

### 1.2 Integración con el microservicio

1. **Instalación del agente de New Relic**:
   - Añadimos el agente de monitoreo al proyecto utilizando el comando:
     ```bash
     pip install newrelic
     ```

2. **Configuración en Docker**:
   - Modificamos el archivo `Dockerfile` para habilitar el monitoreo al iniciar el contenedor:
     ```dockerfile
     ENTRYPOINT ["newrelic-admin", "run-program", "gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
     ```

3. **Verificación de eventos**:
   - Validamos que los eventos se transmitieran correctamente desde el entorno de desarrollo y producción hacia New Relic.

---

## 2. Configuración del Pipeline CI/CD

### 2.1 Configuración de CodeBuild

- **Archivo `buildspec.yml`:** Automatiza la construcción y subida de imágenes Docker.


### 2.2 Configuración de CodeDeploy
- **Archivo `appspec.json`:**  Define las configuraciones para despliegues Blue/Green en AWS ECS.


## 3. Análisis de Monitoreo

##Resultados Finales

## Enlaces a Recursos
