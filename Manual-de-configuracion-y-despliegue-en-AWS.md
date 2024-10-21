# Guía de Despliegue - Microservicio en AWS Elastic Beanstalk

En el PDF a continuación visualiza toda la documentación del [**Proyecto 1 entrega 1 – Documento.pdf - Manual de configuracion y despliegue en AWS**](https://github.com/user-attachments/files/17452459/tutorial-deployt-devops08.pdf)

Este tutorial cubre los pasos necesarios para desplegar el microservicio de gestión de listas negras de correos electrónicos utilizando **AWS Elastic Beanstalk**. A continuación se documentan los pasos detallados, desde la configuración de los permisos necesarios hasta el despliegue de la aplicación en un entorno productivo.

## 1. Creación del Rol en IAM

Para desplegar la aplicación en **Elastic Beanstalk** usando **EC2**, necesitamos un rol con permisos adecuados:

1. Navega a la consola de **IAM** en AWS.
2. Selecciona la opción **Roles** y haz clic en **Crear rol**.
3. Asigna las **políticas de autorización** necesarias al rol (por ejemplo, acceso a EC2, S3, y RDS).
4. Dale un **nombre de identificación** al rol, como `beanstalk-ec2-role`.

Este rol se utilizará más adelante para darle acceso al entorno de Elastic Beanstalk.

---

## 2. Creación de la Aplicación en Elastic Beanstalk

1. Ve a la consola de **Elastic Beanstalk** y selecciona **Crear nueva aplicación**.
2. Asigna un **nombre** a la aplicación, que será utilizado para crear los entornos basados en esta.
3. Una vez creada la aplicación, selecciona **Crear nuevo entorno** y elige el tipo **Web Server**.
4. En la sección **Platform**, selecciona **Docker** como plataforma para la aplicación, dado que se está utilizando contenedores Docker para el despliegue.

Mantenemos la configuración dentro del **free tier** para esta entrega.

5. En la sección **Service Access**, selecciona el **rol IAM** que creaste en el paso anterior para asegurar que Elastic Beanstalk tenga los permisos adecuados.
6. Configura la capacidad del **Auto Scaling Group** para ajustar el número de instancias de EC2 según la demanda.
   
   - Define los límites de escalado (por ejemplo, mínimo 1 instancia y máximo 3).
7. Revisa la configuración y guarda los cambios para crear el entorno.

### Verificación:
- Una vez que el entorno ha sido creado exitosamente, espera a que el estado de **Health** cambie a **"Ok"**. 
- Luego, podrás acceder a la aplicación desde la **URL** del dominio proporcionado por Beanstalk.

---

## 3. Configuración de RDS (Base de Datos)

Para este proyecto, utilizamos **AWS RDS** con PostgreSQL como base de datos.

1. Ve a la consola de **RDS** y selecciona **Crear base de datos**.
2. Elige **PostgreSQL** como el motor de la base de datos.
3. Define las **credenciales** de acceso, como el nombre de usuario y la contraseña.
4. Asegúrate de habilitar la **IP pública** para que la instancia sea accesible desde Internet.
5. Mantén el puerto por defecto, **5432**, para PostgreSQL y utiliza la autenticación nativa de la base de datos.
6. Crea la base de datos.

### Reglas de Seguridad:
- Una vez creada la instancia, agrega las **reglas de entrada** al grupo de seguridad para permitir el tráfico en el puerto 5432 desde la IP pública.

---

## 4. Despliegue de la Aplicación a Elastic Beanstalk

1. Desde tu entorno local, navega a la carpeta del proyecto donde tienes el código fuente de la aplicación.
2. **Comprime** los archivos del proyecto en un archivo `.zip`.
   
   ```bash
   zip -r application.zip .


3. Ve a la consola de Elastic Beanstalk y selecciona el entorno creado previamente.
4. Haz clic en Upload and Deploy y selecciona el archivo .zip que acabas de crear para desplegar la aplicación.
5. El sistema te notificará cuando el despliegue haya sido completado exitosamente.

## Verificación
Una vez que el despliegue esté completo, accede a la URL del dominio proporcionado por Elastic Beanstalk para verificar que la aplicación esté funcionando correctamente.
