# Documentación de Pruebas Unitarias del Microservicio de Lista Negra

Las pruebas unitarias desarrolladas para el microservicio de Lista Negra garantizan que cada endpoint funcione correctamente y maneje adecuadamente tanto los casos exitosos como los escenarios de error. Las pruebas se han implementado utilizando `pytest` y cubren los endpoints de creación, consulta y verificación de salud del servicio.

## Configuración del Entorno de Pruebas y Ejecutar tests

Para ejecutar las pruebas unitarias del microservicio, sigue los pasos a continuación. Estos comandos te permitirán ejecutar las pruebas unitarias y verificar que el microservicio funciona correctamente.

1. Asegurate de tener instalado Python y el entorno activo en tu máquina.
2. Clona el repositorio del proyecto en tu máquina local.
3. Navega al directorio del reposotirio desde la terminal
4. Ejecuta el siguiente comando para instalar las dependencias del proyecto:

```bash
$ pip -m venv venv
$ source venv/bin/activate
$ pip install -r requirements.txt
```
5. Ejecuta el siguiente comando para ejecutar las pruebas unitarias del microservicio:

```bash
$ pytest --cov=src --cov-report=term-missing --cov-fail-under=70
```

## Estructura de las Pruebas

Las pruebas se encuentran en el directorio `src/tests` y están organizadas de la siguiente manera:

- `tests/blueprints/test_create.py`: Pruebas para el endpoint de creación (POST /blacklists).
- `tests/blueprints/test_get.py`: Pruebas para el endpoint de consulta (GET /blacklists/<email>).
- `tests/blueprints/test_ping.py`: Prueba para el endpoint de verificación de salud (GET /blacklists/ping).
- `tests/conftest.py`: Configuración de fixtures para las pruebas.

## Pruebas para el Endpoint de Creación (POST /blacklists)

### 1. Caso Exitoso: Creación de una Entrada en la Lista Negra

**Descripción:**

Verificamos que se pueda crear una entrada en la lista negra proporcionando datos válidos.

**Código de la Prueba:**

```python
def test_create_blacklist_entry_success(client):
    with patch('src.commands.create_blacklist.CreateBlacklist.execute') as mock_execute:
        mock_execute.return_value = {
            'message': 'Blacklist entry successfully registered.',
            'data': {
                'email': 'test@test.com',
                'app_uuid': '123e4567-e89b-12d3-a456-426614174000',
                'blocked_reason': 'Spamming',
                'ip_address': '0.0.0.0'
            }
        }

        response = client.post(
            "/blacklists",
            headers={"Authorization": "Bearer token-super-secreto"},
            json={
                "email": "test@test.com",
                "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
                "blocked_reason": "Spamming",
                "ip_address": "0.0.0.0"
            }
        )

        assert response.status_code == 201
        assert response.get_json() == mock_execute.return_value

```
**Resultado:**
* **Código de Estado:** `201`
* **Respuesta:** Detalles de la entrada creada en formato JSON.

* **Conclusión:** El endpoint permite crear entradas en la lista negra exitosamente cuando se proporcionan datos válidos.

### 2. Caso Fallido: Parámetros Inválidos


**Descripción:**

Comprobamos que el sistema responde correctamente cuando se envían parámetros inválidos.

**Código de la Prueba:**

```python
def test_create_blacklist_entry_invalid_params(client):
    with patch('src.commands.create_blacklist.CreateBlacklist.execute') as mock_execute:
        mock_execute.side_effect = InvalidParams('Invalid parameters.')

        response = client.post(
            "/blacklists",
            headers={"Authorization": "Bearer token-super-secreto"},
            json={
                "email": "invalid-email",
                "app_uuid": "invalid-uuid",
                "blocked_reason": "",
                "ip_address": "256.256.256.256"
            }
        )

        assert response.status_code == 400
        assert response.data.decode() == 'Invalid parameters.'

```

**Resultado:**

* **Código de Estado:** `400 Bad Request`
* **Respuesta:`` Mensaje de error indicando parámetros inválidos.
* Conclusión:**  El endpoint valida los parámetros de entrada y responde adecuadamente ante datos inválidos.

### 3. Caso Fallido: Email Ya Registrado en la Lista Negra

**Descripción:**

Verificamos que no se pueda duplicar una entrada en la lista negra para el mismo email.

**Código de la Prueba:**

```python
def test_create_blacklist_entry_already_blacklisted(client):
    with patch('src.commands.create_blacklist.CreateBlacklist.execute') as mock_execute:
        mock_execute.side_effect = EmailAlreadyBlacklisted('The email is already blacklisted.')

        response = client.post(
            "/blacklists",
            headers={"Authorization": "Bearer token-super-secreto"},
            json={
                "email": "test@test.com",
                "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
                "blocked_reason": "Duplicate",
                "ip_address": "0.0.0.0"
            }
        )

        assert response.status_code == 409
        assert response.data.decode() == 'The email is already blacklisted.'

```

**Resultado:**

* **Código de Estado:**  `409`
* **Respuesta:** Mensaje indicando que el email ya está en la lista negra.
* **Conclusión:** El sistema evita duplicados y mantiene la integridad de los datos.

### 4. Caso Fallido: Autenticación Incorrecta

**Descripción:**

Probamos el comportamiento del sistema cuando se proporciona un token de autenticación inválido.

**Código de la Prueba:**

```python

def test_create_blacklist_email_invalid(client):
    response = client.post(
        "/blacklists",
        headers={"Authorization": "Bearer token-invalido"},
        json={
            "email": "test@test.com",
            "app_uuid": "123e4567-e89b-12d3-a456-426614174000",
            "blocked_reason": "Testing",
            "ip_address": "0.0.0.1"
        }
    )

    assert response.status_code == 401
```
**Resultado:**

* **Código de Estado:** `401 Unauthorized`
* **Respuesta:** Mensaje de error de autenticación.
* **Conclusión:** El endpoint requiere un token válido y rechaza solicitudes con tokens inválidos.

## Pruebas para el Endpoint de Consulta (GET /blacklists/<email>)

### 1. Caso Exitoso: Consulta de Email en la Lista Negra

**Descripción:**

Verificamos que se pueda obtener información de un email que está en la lista negra.

**Código de la Prueba:**

```python

def test_get_blacklist_info_success(client):
    with patch('src.commands.get_blacklist_info.GetBlacklistInfo.execute') as mock_execute:
        mock_execute.return_value = {
            'found': True,
            'reason': 'Spamming'
        }

        response = client.get(
            "/blacklists/test@test.com",
            headers={"Authorization": "Bearer token-super-secreto"}
        )

        assert response.status_code == 200
        assert response.get_json() == mock_execute.return_value


```


**Resultado:**

* **Código de Estado:** `200` 
* **Respuesta:** Información detallada de la razón por la cual el email está en la lista negra.
* **Conclusión:** El endpoint proporciona correctamente la información solicitada cuando el email está registrado.

### 2. Caso Fallido: Email No Encontrado

**Descripción:**

Probamos la respuesta del sistema cuando el email consultado no está en la lista negra.

**Código de la Prueba:** 

```python
def test_get_blacklist_info_not_found(client):
    with patch('src.commands.get_blacklist_info.GetBlacklistInfo.execute') as mock_execute:
        mock_execute.side_effect = EmailNotFound()

        response = client.get(
            "/blacklists/noexiste@test.com",
            headers={"Authorization": "Bearer token-super-secreto"}
        )

        assert response.status_code == 404

```

**Resultado:**

* **Código de Estado:** `404`
* **Respuesta:** Mensaje indicando que el email no se encontró en la lista negra.
* **Conclusión:** El sistema informa adecuadamente cuando un email no está registrado.

### 3. Caso Fallido: Formato de Email Inválido

**Descripción:**

Verificamos que el sistema valida el formato del email proporcionado.

**Código de la Prueba:**

```python

def test_get_blacklist_info_invalid_email(client):
    response = client.get(
        "/blacklists/invalid-email-format",
        headers={"Authorization": "Bearer token-super-secreto"}
    )

    assert response.status_code == 400
```

**Resultado:**

* **Código de Estado:** `400 Bad Request`
* **Respuesta:** Mensaje de error indicando formato inválido.
* **Conclusión:** El endpoint valida la sintaxis del email y rechaza formatos incorrectos.

### 4. Caso Fallido: Falta de Token de Autenticación

**Descripción:**

Probamos el comportamiento cuando no se proporciona el token de autenticación.

**Código de la Prueba:**

```python

def test_get_blacklist_info_missing_token(client):
    response = client.get("/blacklists/test@test.com")
    assert response.status_code == 401

```

**Resultado:**

* **Código de Estado:* `401 Unauthorized`
* **Respuesta:** Mensaje de error por falta de autenticación.
* **Conclusión:** El sistema exige autenticación para acceder a este endpoint.

### Prueba del Endpoint de Verificación de Salud (GET /blacklists/ping)

**Descripción:**

Verificamos que el servicio esté activo y responda correctamente al realizar una solicitud de ping.

**Código de la Prueba:**

```python

def test_ping_health_check(client):
    response = client.get("/blacklists/ping")
    assert response.status_code == 200
    assert response.data == b"pong"

```

**Resultado:**

* Código de Estado: `200 OK`
* Respuesta: Texto plano `"pong"`.
* Conclusión:El endpoint de verificación de salud del microservicio funciona correctamente, indicando que el servicio está operativo.

## Cobertura de Código

Ejecutamos las pruebas con cobertura para asegurarnos de que el código crítico esté siendo probado.

**Comando Utilizado:**

```bash

pytest --cov=src --cov-report=term-missing --cov-fail-under=70

```

**Resultado de Cobertura:**

*![Cobertura de Codigo](https://github.com/user-attachments/assets/34e44942-0916-4f98-80a3-5ab9ab1f2b19)


La cobertura de código está por encima del umbral mínimo requerido del 70%, asegurando que la mayoría del código ha sido probado.