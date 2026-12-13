# Plantilla de equipo — práctica cooperativa UD1

Este repositorio es el punto de partida técnico para la práctica. La
[descripción completa, criterios y rúbrica](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md)
prevalece si alguna instrucción de este fichero queda desactualizada.

Este repositorio es una plantilla pública. El profesorado crea desde ella un
repositorio privado por equipo y añade a sus integrantes; el equipo trabaja y
entrega en ese repositorio privado, no en la plantilla pública. En GitHub, el
equipo no debe pulsar «Use this template» para trabajar directamente sobre la
plantilla común.

## 1. Completar al crear el repositorio

- **Equipo:** nombre o identificador acordado.
- **Integrantes y usuario GitHub:** completar la tabla.
- **Responsabilidades/slices:** identificar quién se responsabiliza de cada
  evidencia; el trabajo puede revisarse en equipo.

| Integrante | Usuario GitHub | Slice o responsabilidad |
|---|---|---|
| Propietario/a del repositorio | `@nenooodev` | Integración, endpoint/TDD, HTTP y seguridad/error (ver `docs/traza-http.md`) |
| Integrante 2 | _pendiente de asignar por el equipo_ | Revisión de la traza HTTP |
| Integrante 3 | _pendiente de asignar por el equipo_ | Revisión de seguridad/error |
| Integrante 4 (si procede) | _pendiente de asignar por el equipo_ | Revisión y defensa |

> Completar los usuarios reales del equipo antes de la entrega en Moodle;
> no se inventan datos personales en este repositorio.

No añadas contraseñas, tokens, cookies reales, datos personales ni rutas
locales del equipo.

## 2. Preparar y comprobar la línea base

Requisitos: JDK 25, Git y acceso inicial a Maven Central. Abre una terminal en
la raíz del repositorio:

```bash
java -version
./mvnw --version
./mvnw test
```

En Windows, ejecuta `mvnw.cmd --version` y `mvnw.cmd test`. La plantilla debe
pasar primero las tres pruebas existentes. En esta fase no se modifica aún la
aplicación: confirma que el entorno y las pruebas de partida funcionan.

## 3. Repartir y construir evidencias

### Slice HTTP

- Capturar una petición y su respuesta con HTTPie o Insomnia/Postman.
- Explicar método, ruta, estado, cabeceras y cuerpo.
- Redactar cualquier cookie, token o valor `Authorization` como
  `<REDACTED>`.

### Slice endpoint y TDD

- Añadir un test para `GET /api/info` **antes** de implementar la ruta.
- El contrato mínimo del endpoint es JSON con `application` igual a
  `hello-server` y `purpose` igual a `observe-server-execution`.
- Ejecutar el test nuevo: debe fallar porque la ruta aún no está implementada,
  no por un error de compilación.
- Añadir el cambio mínimo y volver a ejecutar `./mvnw test`.
- Conservar evidencia textual breve del paso rojo y del paso verde.

### Slice seguridad/error

- Probar una ruta inexistente o documentar un error/límite controlado.
- Justificar una medida HTTP relacionada con la respuesta o la traza.
- No afirmar que el starter implemente autenticación, roles o una API REST
  completa.

## 4. Trabajo en Git y revisión

1. Crear issues pequeños para los slices y asignar responsables.
2. Trabajar en ramas o commits que permitan identificar las contribuciones.
3. Revisar cambios de otros integrantes antes de integrar.
4. Usar el issue de entrega como checklist y cerrar solo lo que esté demostrado.

Se incluyen formularios iniciales de issue en `.github/ISSUE_TEMPLATE/`.
Etiquetas sugeridas para organizar el trabajo: `hito`, `pruebas`, `seguridad`
y `documentacion`.

## 5. Entrega y defensa

- README del equipo actualizado con integrantes, slices, comandos y resultado
  de las pruebas.
- Issue de entrega con enlaces y checklist completado.
- Traza HTTP y cualquier colección/instrucción de cliente necesaria.
- Cada integrante entrega **individualmente en Moodle el enlace al mismo
  repositorio** y puede explicar su slice en la defensa de grupo.
- Aplicar la política de IA indicada en la tarea y las normas de UD1; no usar
  IA generativa para resolver o redactar esta actividad.

## 6. Resultado del equipo (evidencia)

- **Línea base (sin modificar la aplicación):** `java -version` → Temurin
  25.0.4.1; `./mvnw --version` → Apache Maven 3.9.11; `./mvnw test` →
  `Tests run: 3, Failures: 0, Errors: 0` (`BUILD SUCCESS`).
- **Slice HTTP / traza:** captura real de `GET /api/info` (200,
  `application/json`, cuerpo con `application`/`purpose`), explicada en
  [`docs/traza-http.md`](docs/traza-http.md), junto a los demás endpoints.
- **Slice endpoint y TDD:** test `reportsInfo` añadido antes de la ruta.
  Rojo: `Status expected:<200> but was:<404>` (`Tests run: 4, Failures: 1`,
  `BUILD FAILURE`, sin error de compilación). Verde tras el cambio mínimo:
  `Tests run: 4, Failures: 0` (`BUILD SUCCESS`). Detalle en
  `docs/traza-http.md`.
- **Slice seguridad/error:** `GET /ruta-inexistente` → `404` JSON controlado
  sin traza ni secretos; `POST /api/info` → `405` con `Allow: GET`. El
  starter no implementa autenticación, roles ni una API REST completa.
- **Cliente:** colección en [`docs/coleccion-cliente.http`](docs/coleccion-cliente.http)
  e instrucciones HTTPie en `docs/traza-http.md`.
- **Git:** trabajo en la rama `feat/ud1-api-info`, un commit por bloque con
  Conventional Commits (`test(ud1): …`, `feat(ud1): …`, `docs(ud1): …`) y PR
  a `main`. Issue de entrega con la checklist enlazado desde la PR.
- **Declaración de uso de IA:** pendiente, responsabilidad del alumnado
  (sin cambios en este repositorio).
- **Pruebas finales:** `./mvnw test` → `Tests run: 4, Failures: 0,
  Errors: 0, Skipped: 0`, `BUILD SUCCESS`.

## Alcance del starter

Incluye Spring Boot 4.0.5, JDK 25, Maven Wrapper, un controlador mínimo con
HTML, JSON y `/health`, y tres pruebas verdes. No incluye la solución de
`/api/info`, la práctica resuelta, respuestas de cuestionarios ni datos de
alumnado. CRUD, persistencia, OpenAPI y autenticación completa quedan fuera de
este ejercicio de UD1.
