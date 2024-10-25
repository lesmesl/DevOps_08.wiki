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
* Caso exitoso.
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

### Pipeline Exitoso

**Descripción:**

Realizamos un commit con código que pasa todas las pruebas unitarias. El pipeline se ejecutó automáticamente y el build fue exitoso.

**Hallazgos:**
* Las pruebas unitarias se ejecutaron correctamente.
* La cobertura de código superó el 70%.
* Se generó el artefacto artifact.zip.

**Capturas de Pantalla:**



* **AWS CodePipeline:** Muestra todas las etapas completadas exitosamente.


* **AWS CodeBuild:** Muestra los registros de la ejecución de las pruebas y la generación del artefacto.


**Observaciones:**

El pipeline cumple con su propósito de validar automáticamente el código en cada commit, asegurando la calidad y confiabilidad del software.

### Pipeline Fallido

**Descripción:**

Introducimos un error intencional en una función para provocar que una prueba unitaria falle. Al hacer commit, el pipeline se ejecutó y el build falló como se esperaba.

**Hallazgos:**

* El build se detuvo durante la fase de construcción debido a pruebas fallidas.
* Se notificó el fallo, evitando que código defectuoso avance en el proceso.


**Capturas de Pantalla:**

* **AWS CodePipeline:** Muestra el fallo en la etapa de Build.
* **AWS CodeBuild:**  Muestra los registros detallados del error en las pruebas unitarias.


* **Observaciones:**

El pipeline detectó eficazmente el error y previno la integración de código con defectos, demostrando la importancia de las pruebas automatizadas en el CI.

### Conclusiones

* La implementación del pipeline de Integración Continua ha permitido:

* Automatizar la validación del código: Las pruebas unitarias se ejecutan en cada commit, asegurando que los cambios no introducen errores.

* Mejorar la calidad del software: Al detectar problemas de manera temprana, podemos corregirlos antes de que afecten a ambientes productivos.

* Facilitar la colaboración en el equipo: Todos los miembros están al tanto del estado del código y pueden confiar en la estabilidad de la rama master.

**Desafíos enfrentados:**

Configuración de variables de entorno: Fue necesario manejar adecuadamente las variables sensibles y asegurarse de que estuvieran disponibles durante el build.

Integración con servicios de AWS: Aprender y configurar correctamente AWS CodeBuild y CodePipeline requirió investigación y pruebas.

**Aprendizajes:**

La importancia de un buen diseño de pruebas unitarias que cubran tanto casos exitosos como fallidos.
Cómo los pipelines de CI/CD fortalecen las prácticas DevOps y mejoran la eficiencia del desarrollo.



## Enlaces a Recursos
[Repositorio en GitHub]()
[Documentación de AWS CodeBuild]()
[Documentación de AWS CodePipeline]()