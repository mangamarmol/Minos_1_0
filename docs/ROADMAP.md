# Roadmap (active backlog)

## Block A — Backend

- 📋 **APP1** (deps: —) **No existe un proyecto Spring Boot que compile y arranque** — Sin esqueleto Maven con wrapper, Java 21 y health de Actuator no hay base sobre la que entregar ninguna otra tarea del backend. → §APP1
- 📋 **APP3** (deps: APP1, APP2) **La API no conecta con PostgreSQL ni versiona el esquema** — Sin datasource y Flyway cada cambio de tablas sería manual y el esquema divergiría entre entornos. → §APP3
- 📋 **APP4** (deps: APP3) **No existe modelo persistido de documentos ni de categorías** — La clasificación necesita entidades y tablas para guardar qué se recibió y en qué categoría quedó. → §APP4
- 📋 **APP5** (deps: APP1) **Los errores de la API no tienen formato común y el navegador bloquea las llamadas del frontend** — Ambos frontends necesitan errores predecibles para mostrarlos y CORS configurado para llamar a la API en desarrollo. → §APP5
- 📋 **APP6** (deps: APP4) **El formulario público no puede saber qué categorías existen** — El usuario anónimo puede sugerir una categoría al enviar, así que necesita la lista de categorías activas sin autenticarse. → §APP6
- 📋 **APP7** (deps: APP4, APP5) **No se pueden enviar documentos para clasificar desde fuera** — Es la entrada del sistema: sin este endpoint no llega ningún documento que el área de administración pueda clasificar. → §APP7
- 📋 **APP9** (deps: APP1, APP8) **Las rutas de administración de la API no exigen un token de Keycloak válido** — Sin resource server cualquiera podría leer o clasificar documentos, y las tareas de administración no tendrían usuario ni rol. → §APP9
- 📋 **APP10** (deps: APP4, APP9) **El administrador no puede gestionar las categorías** — Las categorías cambian con el negocio y no deberían requerir una migración cada vez que se añade o desactiva una. → §APP10
- 📋 **APP11** (deps: APP7, APP9) **El administrador no puede ver ni descargar los documentos recibidos** — Para clasificar hay que encontrar primero los pendientes, así que el listado filtrado es el paso previo a todo el trabajo del área admin. → §APP11
- 📋 **APP12** (deps: APP11) **El administrador no puede asignar ni cambiar la categoría de un documento** — Clasificar es el objetivo del proyecto: sin esta operación los documentos se quedan para siempre en estado recibido. → §APP12
- 📋 **APP13** (deps: APP7, APP12) **Los consumidores de la API no tienen un contrato documentado** — La interfaz web del apartado b y los dos frontends deben construirse contra un contrato publicado y no leyendo el código. → §APP13

## Block B — Frontend

- 📋 **APP14** (deps: —) **No existe una aplicación React que compile y arranque** — Formulario público y área admin necesitan una base común con build, rutas y cliente HTTP antes de construir pantallas. → §APP14
- 📋 **APP15** (deps: APP14, APP6, APP7) **El público no tiene una pantalla para enviar un documento** — Es la cara pública del proyecto y la única forma prevista de que lleguen documentos sin acceso de administración. → §APP15
- 📋 **APP16** (deps: APP14, APP8) **El área de administración del frontend no exige iniciar sesión** — Las pantallas admin llaman a rutas protegidas, así que necesitan login en Keycloak y un token en cada petición. → §APP16
- 📋 **APP17** (deps: APP16, APP11) **El administrador no ve en pantalla los documentos pendientes** — Es la vista principal del área admin y desde la que se llega a clasificar cada documento. → §APP17
- 📋 **APP18** (deps: APP17, APP12) **El administrador no puede clasificar un documento desde la interfaz** — Completa el flujo de negocio en el frontend: recibir, revisar y asignar categoría sin herramientas externas. → §APP18
- 📋 **APP19** (deps: APP16, APP10) **El administrador no puede gestionar categorías desde la interfaz** — Sin pantalla, cambiar categorías exigiría llamar a la API a mano. → §APP19
- 💭 **APP20** (deps: APP13) **No existe la interfaz web que consume la API de clasificación** — El apartado b pide una segunda interfaz web sobre esta API, pero su alcance y usuarios están por definir antes de dividirla en tareas. → §APP20

## Block C — Entorno y entrega

- 📋 **APP2** (deps: —) **No hay un PostgreSQL local reproducible para desarrollar la API** — Cada desarrollador necesita la misma base de datos con un solo comando y sin chocar con el Postgres de proyecto_2 que ya ocupa el 5432. → §APP2
- 📋 **APP8** (deps: APP2) **No hay Keycloak con realm, clientes y roles listos al arrancar** — El área de administración y la API dependen de un proveedor de identidad idéntico en cada máquina, sin configurarlo a mano. → §APP8
- 📋 **APP21** (deps: APP3) **La API no se puede levantar con Docker compose** — Para probar el sistema completo y entregarlo, la API tiene que ejecutarse como contenedor igual que en producción. → §APP21
- 📋 **APP22** (deps: APP14, APP21) **El frontend no se puede levantar con Docker compose** — El formulario y el área admin deben servirse como estáticos tras un servidor web, con la API en el mismo origen. → §APP22
- 📋 **APP23** (deps: APP8, APP21, APP22) **No se puede levantar todo el sistema con un solo comando documentado** — Cualquier persona del equipo debe poder arrancar postgres, Keycloak, API y frontend y saber cómo entrar al área admin. → §APP23

## Non-goals
