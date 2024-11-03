# Proyecto 1 Entrega 2 – Documento – Integración Continua (CI)

En esta segunda entrega del proyecto, hemos implementado un pipeline de Integración Continua (CI) para nuestro microservicio de Lista Negra. El objetivo es mejorar la confiabilidad de los desarrollos y garantizar que los cambios en el código sean verificados automáticamente mediante pruebas unitarias.

## Objetivos
* Configurar un pipeline de Integración Continua utilizando AWS CodeBuild y AWS CodePipeline.
* Ejecutar y documentar pipelines exitosos y fallidos.
* Asegurar que las pruebas unitarias se ejecuten automáticamente en cada commit a la rama master.
* Configuración del Pipeline de Integración Continua


## Desarrollo de Pruebas Unitarias
Hemos desarrollado pruebas unitarias para cada uno de los endpoints de nuestra API. Las pruebas se encuentran en el directorio src/tests y están implementadas utilizando pytest. Cubren tanto casos exitosos como fallidos, incluyendo:

### Creación de entradas en la lista negra (POST /blacklists):
* Creación de registro en lista negra.
* Parámetros inválidos.
* Email ya registrado.
* Autenticación incorrecta.

### Consulta de información de la lista negra (GET /blacklists/<email>):
* Email encontrado.
* Email no encontrado.
* Formato de email inválido.
* Falta de token de autenticación.

### Verificación de salud del servicio (GET /blacklists/ping):
* Respuesta exitosa.


## Configuración de AWS CodeBuild

Hemos creado un proyecto en AWS CodeBuild para automatizar el proceso de construcción y pruebas: 

* **`Archivo buildspec.yml:`** Definimos las fases de instalación, pre-construcción, construcción y post-construcción.

* **Variables de entorno:** Configuramos las variables necesarias para la ejecución de la aplicación y las pruebas.

* **Dependencias:** Utilizamos pipenv para gestionar las dependencias del proyecto.

* **Ejecución de pruebas:** Las pruebas se ejecutan durante la fase de construcción, y el build falla si las pruebas no pasan o si la cobertura está por debajo del 70%.

### Configuración de AWS CodePipeline

Configuramos un pipeline en AWS CodePipeline para automatizar la ejecución del build en cada commit:

* **Fuente:** Conectamos el repositorio de GitHub y configuramos la rama master como desencadenante.

* **Build:** Integramos el proyecto de AWS CodeBuild previamente configurado.

* **Despliegue:** No se ha configurado una etapa de despliegue, ya que esta entrega se enfoca en la Integración Continua.

## Ejecución de Pipelines

* **Documentos Sustentación PDF Entrega 2**
  * [**Proyecto 1 entrega 2 - Documento - AWS CodeBuild.pdf**](https://github.com/user-attachments/files/17609382/Proyecto.1_Entrega.2_Documento_DeployDevops08_-_AWS_CodeBuild_PDF.con.Proceso.Exitoso_Fallido.pdf)
  * [**Proyecto 1 entrega 2 - Documento - AWS CodePipeline.pdf**](https://github.com/user-attachments/files/17604157/Proyecto.1_Entrega.2_Documento_DeployDevops08.-.AWS.CodePipeline.pdf)


### Pipeline Exitoso

**Descripción:**

Realizamos un commit con código que pasa todas las pruebas unitarias. El pipeline se ejecutó automáticamente y el build fue exitoso.

**Hallazgos:**
* Las pruebas unitarias se ejecutaron correctamente.
* La cobertura de código superó el 70%.
* Se generó el artefacto artifact.zip.

**Capturas de Pantalla:**

* ![Captura de Proceso](https://github.com/user-attachments/assets/f263aa58-8dd1-4111-abb0-f2da6ff59002)


* **AWS CodePipeline:** Muestra todas las etapas completadas exitosamente.
   * [**Proyecto 1_Entrega 2_Documento_DeployDevops08 - AWS CodePipeline.pdf**](https://github.com/user-attachments/files/17609284/Proyecto.1_Entrega.2_Documento_DeployDevops08.-.AWS.CodePipeline.pdf)
   * ![Codepipeline](https://github.com/user-attachments/assets/56c20de1-887c-411c-a97d-18aa857a3dc7)
   * ![Proyecto 1_Entrega 2_Documento_Imagen de CodePipeline Exitoso](https://github.com/user-attachments/assets/e5fe2fde-48ac-43ea-8a73-db1c5f06ebdd)

* **AWS CodeBuild:**
    * [Proyecto 1_Entrega 2_Documento_DeployDevops08_-_AWS_CodeBuild_PDF](https://github.com/user-attachments/files/17609207/Proyecto.1_Entrega.2_Documento_DeployDevops08_-_AWS_CodeBuild_PDF.con.Proceso.Exitoso_Fallido.pdf)
    * Muestra los registros de la ejecución de las pruebas y la generación del artefacto.
    * ![image](https://github.com/user-attachments/assets/d2c9c270-c778-487d-93e0-e235ea5bba8a)
    * [BuildExitoso](https://github.com/user-attachments/assets/31cecbea-c2cb-4e1d-9cf8-84e1ced2a358)

**Observaciones:**

El pipeline cumple con su propósito de validar automáticamente el código en cada commit, asegurando la calidad y confiabilidad del software.

### Pipeline Fallido

**Descripción:**

Introducimos un error intencional en una función para provocar que una prueba unitaria falle. Al hacer commit, el pipeline se ejecutó y el build falló como se esperaba.

**Hallazgos:**

* El build se detuvo durante la fase de construcción debido a pruebas fallidas.
* Se notificó el fallo, evitando que código defectuoso avance en el proceso.


**Capturas de Pantalla:**
  * ![BuildFallando](https://github.com/user-attachments/assets/d8728443-7c7c-4728-b649-b329d33e1382)
  * [**BuildFallido**](https://github.com/user-attachments/assets/505f7134-172c-45ae-9631-c71b0ed892b6)

  * **AWS CodePipeline:** Muestra el fallo en la etapa de Build.
  * **AWS CodeBuild:**  Muestra los registros detallados del error en las pruebas unitarias.
    * [**Proyecto 1_Entrega 2_Documento_DeployDevops08_-_AWS_CodeBuild_PDF**](https://github.com/user-attachments/files/17609207/Proyecto.1_Entrega.2_Documento_DeployDevops08_-_AWS_CodeBuild_PDF.con.Proceso.Exitoso_Fallido.pdf)


* **Observaciones:**

El pipeline detectó eficazmente el error y previno la integración de código con defectos, demostrando la importancia de las pruebas automatizadas en el CI.

## Enlaces a Recursos

- [**README**](https://github.com/lesmesl/DevOps_08/blob/main/README.md)
- [**WIKI**](https://github.com/lesmesl/DevOps_08/wiki)
- [**Diseño de Arquitectura**](https://github.com/lesmesl/DevOps_08/wiki/Entrega-1:-Documento-Arquitectura)
- [**Código General de Aplicación**](https://github.com/lesmesl/DevOps_08/tree/main/src)
- [**Sustentaciones en Video**](https://github.com/lesmesl/DevOps_08/wiki/Sustentaciones-en-Video-%E2%80%90-Entregas)

