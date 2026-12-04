# Improvements

## Block A — Backend

### §APP1 Esqueleto Spring Boot

Proyecto Maven en `backend/` con Maven Wrapper (`mvnw` en LF), Java 21 y Spring Boot 3.
Dependencias iniciales: web, validation, actuator. Paquete base `com.vilt.minos`.
Entregable: `./mvnw verify` pasa y `GET /actuator/health` responde UP. Sin base de datos
todavía: el datasource llega con la tarea de Flyway.

### §APP3 Datasource y Flyway

Añadir `spring-boot-starter-data-jpa`, driver PostgreSQL y `flyway-core` +
`flyway-database-postgresql`. Configuración por variables de entorno con valores por
defecto para el compose local (puerto 5433). `ddl-auto=validate`: el esquema solo lo
cambia Flyway. Migración `V1__baseline.sql` vacía o con extensiones necesarias. Test de
integración con Testcontainers que arranca el contexto y aplica las migraciones.

### §APP4 Modelo de documento y categoría

Migración `V2__documentos_categorias.sql`: tabla `categoria` (id, código único, nombre,
activa) y tabla `documento` (id UUID, nombre original, tipo MIME, tamaño, ruta o
contenido, email del remitente, comentario, estado RECIBIDO/CLASIFICADO, categoria_id
nullable, fechas de alta y clasificación, clasificado_por). Entidades JPA, repositorios
y datos semilla de categorías en una migración aparte. Tests de repositorio con
Testcontainers.

### §APP5 Errores ProblemDetail y CORS

`@RestControllerAdvice` que devuelve RFC 9457 (`ProblemDetail`) para validación (400 con
lista de campos), no encontrado (404), conflicto (409) y error genérico (500 sin
trazas). CORS con orígenes permitidos por configuración (`app.cors.allowed-origins`),
por defecto `http://localhost:5173`. Tests MockMvc de cada caso.

### §APP6 GET categorías públicas

`GET /api/public/categories` devuelve las categorías activas (código y nombre) ordenadas
por nombre. DTO propio, nunca la entidad. Sin autenticación. Test MockMvc y de servicio.

### §APP7 POST documento público

`POST /api/public/documents` multipart: fichero + email + comentario + categoría
sugerida opcional. Validar tamaño máximo y tipos MIME permitidos por configuración.
Guardar el binario en un directorio configurable (volumen en Docker) y los metadatos en
`documento` con estado RECIBIDO. Responde 201 con id y `Location`. Tests de validación,
de tipo no permitido y de fichero demasiado grande.

### §APP9 Seguridad OAuth2 resource server

`spring-boot-starter-oauth2-resource-server` con `issuer-uri` del realm `minos`.
`/api/public/**` y `/actuator/health` abiertos; `/api/admin/**` exige rol `admin`,
mapeado desde `realm_access.roles` con un converter propio. Sesión stateless y CSRF
desactivado solo para la API. Tests con `jwt()` de spring-security-test para 401, 403 y
200.

### §APP10 CRUD categorías admin

`/api/admin/categories`: listar todas (también inactivas), crear, renombrar y
activar/desactivar. Código único (409 si se repite). No se borra una categoría con
documentos: se desactiva. Tests MockMvc con JWT de rol admin.

### §APP11 Listado y descarga admin

`GET /api/admin/documents` paginado y ordenable, con filtros por estado, categoría y
rango de fechas. `GET /api/admin/documents/{id}` con el detalle y `GET .../{id}/content`
para descargar el fichero con su tipo MIME. Tests de paginación, filtros y 404.

### §APP12 Clasificar documento

`PUT /api/admin/documents/{id}/classification` con `categoryCode`. Pasa el documento a
CLASIFICADO y registra fecha y usuario (claim `preferred_username` del token).
Reclasificar está permitido y sobrescribe. Categoría inactiva o inexistente: 400. Tests
de servicio y MockMvc.

### §APP13 Contrato OpenAPI

springdoc-openapi con Swagger UI en `/swagger-ui.html` y el JSON en `/v3/api-docs`,
agrupado en `public` y `admin`. Esquema de seguridad OAuth2 apuntando a Keycloak para
probar los endpoints admin desde Swagger. Test que comprueba que el documento OpenAPI se
genera.

## Block B — Frontend

### §APP14 Esqueleto React

Proyecto en `frontend/` con Vite + React + TypeScript, ESLint y Prettier, React Router
con rutas `/` (formulario) y `/admin/*`, y un cliente HTTP con la URL base de la API en
variable `VITE_API_URL`. Proxy de Vite a `localhost:8080` para desarrollo. Entregable:
`npm run build` y `npm run lint` pasan.

### §APP15 Formulario público

Página `/` con email, comentario, selector de categoría sugerida (de APP6) y fichero.
Validación en cliente equivalente a la del servidor (tamaño, tipo, email). Envío
multipart a APP7, estado de carga, mensaje de éxito con el id recibido y errores
ProblemDetail mostrados por campo. Tests con Vitest y Testing Library.

### §APP16 Login Keycloak en admin

Integración OIDC con `keycloak-js` (o `react-oidc-context`) y PKCE contra el cliente
`minos-admin-web`. Rutas `/admin/*` protegidas que redirigen al login, comprobación del
rol `admin`, refresco del token y cabecera `Authorization: Bearer` en el cliente HTTP.
Botón de cerrar sesión y nombre del usuario en la cabecera.

### §APP17 Listado de documentos admin

Página `/admin/documents` con tabla paginada, filtros por estado, categoría y fechas en
la URL (para compartir enlaces), detalle del documento y descarga del fichero usando el
token. Estados vacío, cargando y error.

### §APP18 Clasificar desde admin

Desde el detalle o la fila del listado, selector de categorías activas y acción de
clasificar o reclasificar contra APP12. Actualización optimista del listado y mensaje de
confirmación; errores 400 mostrados junto al selector.

### §APP19 Gestión de categorías admin

Página `/admin/categories` con listado, alta, renombrado y activar/desactivar contra
APP10. Código único validado y error 409 mostrado en el formulario.

### §APP20 Interfaz web cliente de la API

Pendiente de diseño. Lo que se sabe: es una interfaz web distinta del formulario público
y del área admin, y consume la API del apartado a a través del contrato de APP13. Falta
decidir quién la usa, qué operaciones necesita, si requiere autenticación con Keycloak
(otro cliente en el realm) y si vive en `frontend/` o en un proyecto aparte. Cuando se
defina, esta línea se divide en tareas de un commit cada una.

## Block C — Entorno y entrega

### §APP2 PostgreSQL en Docker compose

`docker-compose.yml` en la raíz con el servicio `postgres` (imagen
`postgres:16-alpine`), volumen con nombre, healthcheck `pg_isready` y puerto publicado
en el host 5433 para no colisionar con `proyecto_2-postgres-1`, que usa 5432.
Credenciales en `.env` (ignorado) con `.env.example` commiteado. Entregable: `docker
compose up -d postgres` deja el contenedor healthy.

### §APP8 Keycloak en Docker compose

Servicio `keycloak` en compose (modo dev, puerto host 8180) con `--import-realm` de
`infra/keycloak/minos-realm.json`. El realm `minos` define el cliente público
`minos-admin-web` (PKCE, redirect `http://localhost:5173/*`), el cliente bearer-only
`minos-api`, el rol de realm `admin` y un usuario de desarrollo con ese rol. Base de
datos de Keycloak en el mismo Postgres con un esquema propio o en `dev-file`.

### §APP21 Imagen y servicio de la API

`backend/Dockerfile` multi-stage (build con `mvnw` sobre JDK 21, runtime JRE 21 con
usuario no root). Servicio `api` en compose con `depends_on` postgres healthy, variables
de datasource e issuer de Keycloak, volumen para los ficheros subidos y healthcheck
contra `/actuator/health`.

### §APP22 Imagen y servicio del frontend

`frontend/Dockerfile` multi-stage (build con Node, runtime nginx). `nginx.conf` sirve la
SPA con fallback a `index.html` y hace proxy de `/api` al servicio `api`, eliminando
CORS en Docker. Servicio `web` en compose publicado en el host 3000.

### §APP23 Arranque completo y README

`docker compose up -d` levanta los cuatro servicios en orden con healthchecks y
`depends_on: condition: service_healthy`. Redirect URIs del realm incluyen el puerto
3000. `README.md` con requisitos, puertos (5433, 8180, 8080, 3000), usuario admin de
desarrollo, cómo ejecutar tests y cómo resetear volúmenes. Script `scripts/smoke.sh`
(LF) que comprueba health de API y que la web responde.
