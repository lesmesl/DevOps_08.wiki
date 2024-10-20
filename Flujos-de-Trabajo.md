### Repositorio
| Nombre                        | Ubicación (URL)                                                                    | Propósito                                        |
|-------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------|
| **[DevOps_08](https://github.com/lesmesl/DevOps_08)**| https://github.com/lesmesl/DevOps_08| Backend para la aplicación web      |


### Flujo
El Flujo de trabajo propuesto para las iteraciones futuras será Gitflow.

![image](https://github.com/user-attachments/assets/df3e230f-b5e9-4465-a622-fbea2fa52b9f)


### Ramas
| Nombre rama             |Propósito   |
|-------------------------|------------|
| main                    | Rama principal del proyecto donde estará código fuente de la solución. |
|release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
| develop                 | Rama principal para integrar ramas temporales del proyecto donde estará código fuente de la solución. El Flujo de trabajo sera Gitflow. |
| ramas de feature        |  feature/numero-de-ticket-nombre-de-la-tarea formato a ser utilizado para cada rama de las historias de usuario a ser implementadas. Por ejemplo: feature/05-XXXXX. El nombre de cada rama debe ser escrito sin usar mayúsculas. Estas ramas serán temporales hasta que sean incluidas en la rama main. |
|ramas de bug             |  proveniente del master bugfix/numero-de-ticket-del-bug formato a ser utilizado para cada rama que resuelvan un bug. Por ejemplo: bugfix/10-revision-bug-XXXX. El nombre de cada rama debe ser escrito sin usar mayúsculas. Estas ramas serán temporales hasta que sean incluidas en la rama main.                                                      |


### Acuerdos
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).
| Acción                  | Quien      |Cuando      |Donde       |
|-------------------------|------------|------------|------------|
| Definición de trabajo | Cada desarrollador | En el tablero de trabajo se debe crear las tareas correspondientes que van a cubrir el desarrollo de cada entrega | Tablero de trabajo |
| Crear rama de feature  | Cada desarrollador | Cada desarrollador deberá crear una rama para su tarea asignada.  | Máquina local |
| Actualizar rama de feature  | Cada desarrollador | Cada desarrollador deberá actualizar su rama local con la rama principal antes de comenzar su trabajo. | Máquina local  |
| Crear rama de bug - (Solo si aplica)  | Cada desarrollador | Cada desarrollador deberá crear una rama de bug en caso de tener que resolver algún bug. | Máquina local |
| Actualizar rama de bug - (Solo si aplica) | Cada desarrollador | Cada desarrollador deberá actualizar su rama local con la rama principal antes de comenzar su trabajo con el bug. | Máquina local  |
| Realizar Commits | Cada desarrollador | Se debe realizar un commit por cada caso de prueba y se debe generar otro commit con la lógica que dicha prueba pase satisfactoriamente. | Máquina local |
| Publicar cambios | Cada desarrollador | Cuando se crea un commit se debe subir al repositorio remoto | Máquina local |
| Mezclar cambios | Cada desarrollador | Cuando se finaliza un desarrollo se debe crear una “pull request” para posteriormente integrar dichos cambios a develop.  El proceso de integración debe hacerse siguiendo la modalidad “squash and merge”. En caso tal se requiere de mezclar los cambios se realizaran de acuerdo a las necesidades del equipo para continuar con el desarrollo, resolviendo cualquier situación. | Máquina local |
| Desarrollo de Tareas Urgentes de acuerdo a capacidades | Equipo desarrollador | En caso de que se requiera el desarrollo urgente de una tarea, uno o dos desarrolladores se encargarán de esta. Se concentrarán exclusivamente en la tarea hasta su finalización. Una vez completada, se realizará una socialización con el resto del equipo para informar y discutir los detalles y resultados del desarrollo urgente. | Máquina local |
| Eliminar ramas | Cada desarrollador | Al finalizar el desarrollo de una historia de usuario y luego de ser aprobado e integrado en la rama principal, las ramas temporales remotas no deben ser eliminadas. | Máquina local |
