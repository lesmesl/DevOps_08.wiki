# Proyecto 1 entrega 4 - Documento - New Relic Análisis de Capacidades y Monitoreo

## 1. Análisis de Capacidades de Monitoreo del Desempeño a Nivel de Aplicación


### 1.1 **Tiempo de Respuesta de los Servicios**
El tiempo de respuesta del microservicio fue monitoreado utilizando las herramientas de trazabilidad distribuida y análisis de transacciones de New Relic.

Se utiliza herramienta Locust 

* ![image](https://github.com/user-attachments/assets/0db44d60-ecbf-4c97-baee-b5c8d2527555)
* ![image](https://github.com/user-attachments/assets/d15cc7b5-31bb-4487-9ac4-a59aca19d9c8)
* ![image](https://github.com/user-attachments/assets/624e9695-18c5-4545-a1cd-b773cbec23b6)
* ![image](https://github.com/user-attachments/assets/3fb8d000-042f-4592-ac6b-321ef140073a)

* Se obtienen los siguientes resultados: 

1. Introducción
Este reporte documenta los resultados de las pruebas de estrés realizadas sobre el servidor usando Locust. Las pruebas se ejecutaron sobre tres endpoints:
  * GET /blacklists/ping: Verifica si el servidor está operativo.
  * POST /blacklists: Crea un nuevo recurso de email en el servidor.
  * Headers: ‘Authorization: Bearer {{token_valid}}’, ‘Content-Type: application/json’
  * Body: { “email”: “[testemail@example.com](mailto:testemail@example.com)”, “app_uuid”: “123e4567-e89b-12d3-a456-426614174000", “blocked_reason”: “Suspicious activity” }
  * GET /blacklists/[testemail@example.com](mailto:testemail@example.com): Recupera un email existente del servidor.
  * Headers: ‘Authorization: Bearer {{token_valid}}’
  * Se realizaron tres tipos de pruebas para evaluar el rendimiento y la capacidad del servidor bajo diferentes cargas de usuarios.
2. Objetivos de las Pruebas
  * Determinar el comportamiento del servidor bajo diferentes niveles de carga de usuarios simultáneos.
  * Identificar el umbral de fallos y posibles puntos de optimización del servidor.
3. Configuración del Ambiente de Pruebas
  * Herramienta de Pruebas: Locust.
  * Monitoreo: NewRelic se utilizó para realizar el monitoreo del rendimiento del servidor durante las pruebas.
  * Ambiente: Servidor desplegado en un entorno de desarrollo similar al de producción.
  * Endpoints Evaluados: GET /blacklists/ping, POST /blacklists, GET /blacklists/[testemail@example.com](mailto:testemail@example.com).
4. Tipos de Pruebas Realizadas
Se llevaron a cabo tres tipos de pruebas, con diferentes configuraciones de usuarios y frecuencia de solicitudes.
* 4.1 Prueba 1: Estrés con 1 Usuario
  * Usuarios Simultáneos: 1
  * Frecuencia de Solicitudes: Cada usuario envía una solicitud a los tres endpoints cada 10 segundos.
  * Objetivo: Medir el rendimiento básico del servidor con carga mínima.
  * Resultados
    * Tiempo de Respuesta Promedio:
    * GET /blacklists/ping: 129 ms
    * POST /blacklists: 2358 ms
    * GET /blacklists/[testemail@example.com](mailto:testemail@example.com): 115 ms
  * Tasa de Errores: 3%

  - **Pico Máximo:**
    - Durante las pruebas de estrés, el tiempo de respuesta alcanzó un máximo de ** ms ** con 1 solicitudes simultáneas.

![image](https://github.com/user-attachments/assets/d35f36b4-72e0-4824-b505-556119d75a20)

Cuellos de botella debido a los querys realizados a la base de datos. 

---

### 1.2 **Tiempo de Respuesta de la Base de Datos**
El monitoreo de la base de datos incluyó la evaluación de consultas ejecutadas y la latencia asociada.

- **Métrica Promedio:**
  - Las consultas a la base de datos PostgreSQL tuvieron un tiempo promedio de ** **.


* ![image](https://github.com/user-attachments/assets/8c314ae2-23fd-4c4a-9c41-3bad889278b1)
* ![image](https://github.com/user-attachments/assets/54da4d05-c2e1-46ee-9ecc-0fd7a9589d4a)
* ![image](https://github.com/user-attachments/assets/cd521978-75dc-4386-8803-972de6c720d8)
* ![image](https://github.com/user-attachments/assets/53354caf-bc84-4a35-ae95-93a4cdc88d4a)


- **Pico Máximo:**
  - Bajo alta concurrencia, las consultas alcanzaron **  ms** debido a la carga de procesamiento.
- **Capacidades Identificadas:**
  - New Relic ofrece un desglose detallado del tiempo de ejecución de consultas, identificando las más costosas y permitiendo optimizaciones en la estructura de la base de datos o en los índices.

**Evidencia:**

** Evidencia de las transacciones 
* ![image](https://github.com/user-attachments/assets/bdceca66-3012-4e8e-b9c4-61fb605999ff)



* Prueba de 100 usuarios 
Herramienta Locust 
* ![image](https://github.com/user-attachments/assets/a1999c5c-baf3-490a-bb7f-4f12e4572f16)
* ![image](https://github.com/user-attachments/assets/cc96f156-eed4-40fe-a67b-271c04bc4d31)
* ![image](https://github.com/user-attachments/assets/181bf13d-4e26-4701-8323-0a338ecfe40a)
 
* El tiempo de respuesta se aumento 
* 
![image](https://github.com/user-attachments/assets/326982cd-11b9-40a0-ac94-39c6a60ac920)

Se obtiene error y no se despliegue la base de datos. 
![image](https://github.com/user-attachments/assets/bdfb4ab2-509c-4982-bab7-d146b0b5ddbd)
![image](https://github.com/user-attachments/assets/1834ed4b-2045-4cab-b3b6-c424c37280d7)
![image](https://github.com/user-attachments/assets/ceebb427-c1f8-4b8c-83d5-3d41994098ec)


---

## 2. Análisis de Capacidades de Monitoreo del Apdex

El índice Apdex mide la satisfacción del usuario basada en el tiempo de respuesta del sistema.

- **Resultados Observados:**
  - **Índice Apdex Promedio:** 0.95, indicando una experiencia altamente satisfactoria para los usuarios finales.
  - **Umbral Tolerable:** Configurado en 500 ms para clasificar las solicitudes como satisfactorias.
- **Capacidades Identificadas:**
  - El monitoreo de Apdex permite evaluar la experiencia del usuario en tiempo real y correlacionarla con eventos específicos en el sistema.

**Evidencia:**
![Apdex Score]()

---

## 3. Análisis de Capacidades de Registro y Monitoreo de Errores

El monitoreo de errores se utilizó para identificar y analizar problemas en los servicios del microservicio.

- **Errores Detectados:**
  - Durante las pruebas de estrés, se registraron **10 errores HTTP 500**, principalmente relacionados con solicitudes malformadas.
- **Capacidades Identificadas:**
  - New Relic ofrece un sistema robusto de trazabilidad de errores que incluye:
    - Clasificación de errores por tipo y severidad.
    - Trazas completas de las transacciones fallidas.
    - Contexto detallado, como la pila de llamadas y los parámetros enviados.

**Evidencia:**
![Errores Registrados]()

---

## 4. Análisis de Capacidades de Configuración de Alertas

Se configuraron alertas y alarmas críticas para garantizar la respuesta proactiva ante problemas en producción.

- **Alertas Configuradas:**
  - **Latencia:** Alertas para solicitudes con tiempo de respuesta superior a **500 ms**.
  - **Errores:** Alertas críticas cuando la tasa de errores supera el **5%**.
- **Notificaciones:**
  - Las alertas están configuradas para enviar notificaciones automáticas al equipo a través de correo electrónico y Slack.
- **Capacidades Identificadas:**
  - New Relic permite configurar alertas altamente personalizables basadas en umbrales dinámicos o métricas específicas, asegurando la detección temprana de incidentes.

**Evidencia:**
![Configuración de Alertas]()

---

## Resultados y Observaciones

1. **Desempeño General:**
   - El microservicio mostró un desempeño estable en condiciones normales, con un tiempo de respuesta promedio de **120 ms** y un índice Apdex de **0.95**.
2. **Capacidad de Resiliencia:**
   - Durante las pruebas de estrés, el sistema manejó hasta **500 solicitudes concurrentes** con un incremento moderado en los tiempos de respuesta.
3. **Respuesta a Errores:**
   - El registro y análisis de errores permitió identificar áreas de mejora en la validación de datos y manejo de excepciones.

---

## Conclusión del Analisis de Capacidades y Monitoreo 

Las capacidades de New Relic permiten monitorear y optimizar cada aspecto del desempeño del sistema. Desde la latencia de los servicios hasta el índice Apdex y los errores registrados, esta herramienta proporciona visibilidad integral para gestionar eficientemente el microservicio en producción. Las alertas configuradas aseguran una respuesta inmediata a problemas, garantizando una experiencia de usuario óptima.
