# Traza HTTP y evidencias — Práctica cooperativa UD1

Servidor: Spring Boot 4.0.5 en `http://localhost:8080` (captura local con
HTTPie 3.2.4, comando `http --verbose`; ver reproducción al final). No se
enviaron cookies, tokens ni cabecera `Authorization`; si existieran, se
redactarían como `<REDACTED>`.

## Slice HTTP: `GET /api/info` (endpoint nuevo)

Cliente usado: HTTPie 3.2.4 (`http --verbose GET http://localhost:8080/api/info`).
Petición enviada y respuesta recibida (salida literal de la captura):

```
GET /api/info HTTP/1.1
Accept-Encoding: gzip, deflate, zstd
Connection: keep-alive
User-Agent: HTTPie/3.2.4
Accept: application/json, */*;q=0.5
Content-Type: application/json
Host: localhost:8080

HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 18:51:57 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"application":"hello-server","purpose":"observe-server-execution"}
```

Explicación:

- **Método:** `GET`, porque solo se consulta información; no crea ni
  modifica nada (operación segura e idempotente en este ejemplo).
- **Ruta:** `/api/info`, identificando el recurso de información de la API.
- **Estado:** `200 OK`, la petición se atendió correctamente.
- **Cabeceras:** `Content-Type: application/json` anuncia que el cuerpo es
  JSON; `Content-Length: 67` indica su tamaño en bytes; `Date` marca cuándo
  respondió el servidor.
- **Cuerpo:** JSON con `application` = `hello-server` y `purpose` =
  `observe-server-execution`, el contrato mínimo pedido.

## Slice seguridad/error: error controlado (ruta inexistente)

Captura HTTPie (`http --verbose GET http://localhost:8080/ruta-inexistente`):

```
GET /ruta-inexistente HTTP/1.1
User-Agent: HTTPie/3.2.4
Accept: application/json, */*;q=0.5
Host: localhost:8080

HTTP/1.1 404
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 13 Dec 2026 18:51:57 GMT

{"timestamp":"2026-12-13T18:51:57.488Z","status":404,"error":"Not Found","path":"/ruta-inexistente"}
```

Y un límite por método no permitido (captura HTTPie):

```
POST /api/info HTTP/1.1
User-Agent: HTTPie/3.2.4
Host: localhost:8080

HTTP/1.1 405
Allow: GET
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sun, 13 Dec 2026 18:51:57 GMT

{"timestamp":"2026-12-13T18:51:57.597Z","status":405,"error":"Method Not Allowed","path":"/api/info"}
```

Medida justificada: la respuesta de error es JSON controlado y mínimo
(`status`, `error`, `path`, `timestamp`); no incluye traza de pila,
credenciales ni datos internos, y el `405` anuncia con `Allow: GET` qué
métodos acepta la ruta. Así un cliente (y un posible atacante) no obtiene
información interna del servidor a partir del error. Limitación honesta:
el starter **no** implementa autenticación, roles ni una API REST completa;
solo se exponen los tres endpoints mínimos (`/`, `/api/hello`, `/health`)
más el nuevo `/api/info`.

## Slice endpoint/TDD: evidencia rojo → verde

Test añadido antes de implementar la ruta (`HelloControllerTest.reportsInfo`:
espera `200`, `application/json`, `$.application = hello-server`,
`$.purpose = observe-server-execution`).

Paso rojo (`./mvnw test`, sin tocar producción; falla por comportamiento,
no por compilación):

```
HelloControllerTest.reportsInfo:38 Status expected:<200> but was:<404>
Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

Paso verde (tras el cambio mínimo en `HelloController`):

```
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Otros endpoints comprobados desde el cliente

| Petición | Estado | Cuerpo |
|---|---|---|
| `GET /` | 200 `text/html;charset=UTF-8` | HTML «Hola desde el servidor» |
| `GET /api/hello` | 200 `application/json` | `{"message":"Hola desde el servidor"}` |
| `GET /health` | 200 `application/json` | `{"status":"UP"}` |
| `GET /api/info` | 200 `application/json` | `{"application":"hello-server","purpose":"observe-server-execution"}` |
| `GET /ruta-inexistente` | 404 `application/json` | Error controlado (arriba) |
| `POST /api/info` | 405, `Allow: GET` | Error controlado (arriba) |

## Reproducir la captura con HTTPie

Con el servidor arrancado (`./mvnw spring-boot:run`):

```bash
http --verbose GET http://localhost:8080/api/info
http --verbose GET http://localhost:8080/ruta-inexistente
http --verbose POST http://localhost:8080/api/info
```

Y en Insomnia/Postman basta importar `docs/coleccion-cliente.http` o crear
peticiones `GET` a las rutas de la tabla anterior.
