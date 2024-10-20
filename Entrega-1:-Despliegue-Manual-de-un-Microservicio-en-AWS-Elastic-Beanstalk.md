# Documentación de la Entrega: Despliegue Manual de un Microservicio en AWS Elastic Beanstalk

En esta entrega, hemos desarrollado un microservicio para la gestión de listas negras de correos electrónicos y lo hemos desplegado manualmente en AWS Elastic Beanstalk. A continuación, documentamos los pasos seguidos para la configuración y despliegue del microservicio, junto con las estrategias de despliegue utilizadas y los resultados obtenidos.

## 1. Configuración y Despliegue en AWS Elastic Beanstalk

### 1.1 Configuración de AWS RDS
Para la persistencia de los datos del microservicio, hemos configurado una base de datos PostgreSQL en AWS RDS. Los pasos realizados incluyen:

1. **Creación de una instancia de RDS**:
   - Seleccionamos **PostgreSQL** como motor de base de datos.
   - Configuramos las credenciales de acceso.
   - Ajustamos las políticas de seguridad para permitir la conexión desde las instancias de AWS Elastic Beanstalk.
   
   ![Captura Configuración RDS](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/configuracion_rds.png)

### 1.2 Configuración del Proyecto en AWS Elastic Beanstalk
El siguiente paso fue desplegar el código del microservicio en AWS Elastic Beanstalk. El procedimiento incluyó:

1. **Creación de un entorno en Elastic Beanstalk**:
   - Elegimos el stack de **Python** como plataforma.
   - Subimos el código fuente de la aplicación.
   - Configuramos las variables de entorno necesarias, incluyendo las credenciales para conectar la aplicación con la base de datos en RDS.

2. **Autoescalado**:
   - Configuramos un grupo de auto scaling con un mínimo de 3 y un máximo de 6 instancias para soportar el tráfico de usuarios.
   
   ![Captura Configuración Elastic Beanstalk](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/configuracion_beanstalk.png)

## 2. Estrategias de Despliegue en AWS Elastic Beanstalk

Hemos ejecutado 4 estrategias de despliegue diferentes en AWS Elastic Beanstalk. Para cada estrategia, utilizamos un grupo de auto scaling con al menos 3 instancias. A continuación, detallamos los resultados obtenidos:

### 2.1 Estrategia "All-at-once"
- **Cantidad de instancias**: 3
- **Validación**: El despliegue se realizó en todas las instancias simultáneamente. Utilizamos la consola de Elastic Beanstalk para verificar el estado del despliegue.
- **Tiempo de despliegue**: 2 minutos y 30 segundos.
- **Instancias**: Se realizó sobre las instancias existentes.
  
   ![Captura All-at-once](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/all_at_once.png)

### 2.2 Estrategia "Rolling"
- **Cantidad de instancias**: 3
- **Validación**: El despliegue se realizó por lotes, asegurando que siempre haya al menos una instancia disponible para manejar el tráfico.
- **Tiempo de despliegue**: 3 minutos y 15 segundos.
- **Instancias**: Se realizó en las instancias iniciales, una a una.
  
   ![Captura Rolling](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/rolling.png)

### 2.3 Estrategia "Rolling with Additional Batch"
- **Cantidad de instancias**: 4 (una adicional)
- **Validación**: Similar a "Rolling", pero con una instancia adicional para minimizar el impacto en la disponibilidad durante el despliegue.
- **Tiempo de despliegue**: 3 minutos exactos.
- **Instancias**: Se utilizaron instancias adicionales.
  
   ![Captura Rolling with Additional Batch](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/rolling_additional_batch.png)

### 2.4 Estrategia "Immutable"
- **Cantidad de instancias**: 6
- **Validación**: Se crearon nuevas instancias para este despliegue, lo que garantizó que el sistema existente no se viera afectado durante el proceso.
- **Tiempo de despliegue**: 4 minutos y 40 segundos.
- **Instancias**: Se realizaron en nuevas instancias.
  
   ![Captura Immutable](https://github.com/lesmesl/MISW-4301-Cloud-Architecture/wiki/images/immutable.png)

## 3. Conclusiones

El microservicio de gestión de listas negras fue desplegado exitosamente en AWS Elastic Beanstalk. Todas las estrategias de despliegue fueron validadas y funcionaron según lo esperado. La estrategia **Immutable** fue la más segura, al crear nuevas instancias para el despliegue, mientras que **All-at-once** fue la más rápida, pero con mayor riesgo de interrupción temporal. 

Estas pruebas de despliegue demostraron que el entorno es robusto y capaz de manejar tanto el escalado automático como diferentes tipos de despliegues sin afectar la disponibilidad del servicio.