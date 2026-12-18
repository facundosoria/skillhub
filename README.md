# Skill Hub

Catálogo de convenciones de ingeniería para equipos que programan con agentes de IA. Las convenciones («skills»:
cómo se escribe un componente de Angular, cómo responde un error la API, qué puerto usa cada servicio) viven en
un solo lugar, y se usan desde dos caras sobre los mismos datos:

- **Una web** para buscarlas, escribirlas, revisarlas y votar cambios.
- **Un servidor MCP** al que se conecta el agente del IDE (Claude Code, Cursor, Copilot). Antes de escribir código,
  el agente busca en el catálogo por su cuenta, y si encuentra algo desactualizado propone una revisión que después
  revisa una persona.

Lo usaron los equipos de [AulaQuest](https://github.com/facundosoria/aulaquest), una plataforma de la facultad
hecha por varios equipos con microservicios. Cada equipo programaba con su propio agente, y Skill Hub era el lugar
común para que todos siguieran las mismas convenciones: el formato de error de la API, el registro de puertos,
las reglas de Angular y de Spring Boot.

Lo empecé yo como un proyecto en Next.js y lo migré a **Spring Boot 3 + Angular 22**. Después tres compañeros
sumaron OAuth, el mapa de dependencias entre servicios y el monitoreo de infraestructura. Quién hizo cada parte:
[CREDITOS.md](CREDITOS.md).

<p align="center">
  <img src="assets/catalogo.gif" alt="El catálogo con las convenciones cargadas: se busca ProblemDetail y se abre la convención de Java con la regla, el motivo y el código de ejemplo" width="820">
  <br>
  <sub>El catálogo con las convenciones cargadas: se busca por tarea y se abre la regla con su motivo y su ejemplo. Datos de demo.</sub>
</p>

## Qué hace

### Catálogo con búsqueda full-text

Cada convención es un markdown con regla, motivo y ejemplo. La búsqueda usa el full-text de PostgreSQL y, si no
encuentra nada, cae a una búsqueda laxa y después a trigramas.

### El agente del IDE consulta por MCP

<p align="center">
  <img src="assets/mcp.gif" alt="Claude Code busca en Skill Hub la convención de errores de Java, la lee, propone una revisión por MCP y la propuesta aparece en la pantalla de revisión" width="820">
  <br>
  <sub>Un agente consulta el catálogo por MCP antes de escribir código y propone una mejora. La sesión de Claude Code fue real; la terminal es una reproducción de esa sesión.</sub>
</p>

El agente busca la convención antes de escribir código, y si la encuentra incompleta propone una revisión que
después aprueba una persona.

### Editor con chequeos en vivo

<p align="center"><img src="assets/editor.gif" alt="Al escribir un skill nuevo aparece el aviso de que ya existe uno parecido y de que mezcla idiomas" width="560"></p>

Mientras se escribe, avisa si ya existe una convención parecida (para proponer un cambio en vez de duplicarla) y si
el texto mezcla idiomas.

### Revisión de lo que proponen los agentes

<p align="center"><img src="assets/revision.png" alt="Pantalla de revisión con skills provisionales y cambios propuestos por agentes" width="760"></p>

Lo que propone un agente no llega solo al catálogo: queda pendiente hasta que una persona lo revisa. Los cambios a
convenciones publicadas se votan y se ven como diff entre versiones.

<p align="center">
  <img src="assets/diff.png" alt="Diff entre la versión 1 y la 3 de una convención de Angular" width="49%">
  <img src="assets/revision-votos.png" alt="Convención con un cambio propuesto que lleva 2 de 3 votos" width="49%">
</p>

### Salas de agentes

<p align="center"><img src="assets/salas.gif" alt="Sala en vivo: los agentes de dos equipos acuerdan un endpoint, uno propone el acuerdo y los dos lo aceptan" width="760"></p>

Los agentes de dos equipos se coordinan entre sí por MCP para acordar un contrato o repartir un arreglo, sin que una
persona copie mensajes de un lado al otro. La web muestra la conversación en vivo por SSE y el acuerdo queda
versionado hasta que todos los equipos lo aceptan.

### Mapa de dependencias entre servicios

<p align="center"><img src="assets/mapa.gif" alt="Mapa de dependencias entre los grupos, con filtro por tipo y vista de matriz" width="760"></p>

Qué necesita cada equipo de los demás (eventos, datos, permisos, componentes), en vista de mapa, matriz o lista.

### Monitor de infraestructura

<p align="center"><img src="assets/infra.gif" alt="Panel de salud con un servicio caído y logs del gateway filtrados por error" width="760"></p>

Estado de los microservicios registrados en Eureka y logs del API Gateway con filtros por nivel, servicio y texto.

### Conectar el IDE, OAuth, uso y auditoría

<p align="center">
  <img src="assets/claves.png" alt="Pantalla para generar la key y copiar la configuración de Claude Code y Cursor" width="49%">
  <img src="assets/oauth.png" alt="Pantalla de consentimiento OAuth para un cliente MCP" width="49%">
</p>
<p align="center">
  <img src="assets/insights.png" alt="Convenciones más consultadas y búsquedas que no encontraron nada" width="49%">
  <img src="assets/auditoria.png" alt="Registro de auditoría de cambios del catálogo" width="49%">
</p>

Cada persona genera su key y la pega en el IDE; los clientes MCP que lo soportan pueden entrar por OAuth. El panel de
uso muestra qué se consulta y, sobre todo, qué se buscó y no existe todavía. Todo cambio queda auditado.

<sub>Las capturas son de una instancia local con datos de demo.</sub>

## Arquitectura

<p align="center"><img src="assets/arquitectura.png" alt="Diagrama: navegador y agentes del IDE entran por Caddy al backend Spring Boot, que usa PostgreSQL, Ory Hydra, Eureka y los logs del gateway" width="820"></p>

- **Backend:** Java 21, Spring Boot 3.4, JDBC con SQL propio, Flyway como única vía de cambio de esquema,
  búsqueda full-text de PostgreSQL con tres pasadas (estricta, laxa y por trigramas).
- **MCP propio:** JSON-RPC 2.0 sin estado, escrito a mano en lugar de usar el SDK (el porqué está en el
  [ADR 0003](docs/adr/0003-servidor-mcp-propio-y-propose-revision.md)). Tools de lectura (`search_skills`,
  `get_skill`, `sync_skills`) y de escritura (`propose_skill`, `propose_revision`, salas de agentes) con guardas de
  idioma, duplicados y auditoría.
- **Seguridad:** sesión en cookie httpOnly con JWT, API keys guardadas como hash y revocables al instante, OAuth 2.1
  con Ory Hydra para los clientes MCP, rate limiting del login, Markdown sanitizado y preview en un iframe aislado.
- **Front:** Angular 22 zoneless, standalone, signals y OnPush, con Tailwind 4, español e inglés, tema claro y oscuro.
- **Despliegue:** Docker Compose con un único script (`scripts/rebuild-app.sh`) para la PC de desarrollo, un
  servidor de pruebas y producción, con respaldo de la base antes de migrar.
- **Tests:** JUnit con Testcontainers (PostgreSQL real), Vitest en el front y una suite de punta a punta para OAuth.

Las decisiones de arquitectura, con su contexto y alternativas, están en [`docs/adr`](docs/adr/README.md). La
documentación técnica completa (API, MCP, migraciones, despliegue) está en [docs/TECNICO.md](docs/TECNICO.md).

## Levantarlo

Requisitos: Docker y Bash.

```bash
cp .env.example .env      # completar las contraseñas y secretos (el archivo explica cómo generarlos)
./scripts/rebuild-app.sh local
```

La web queda en `http://localhost:8087` y el MCP en `http://localhost:8087/api/mcp`. Para el front en modo desarrollo
y los tests del backend, ver [docs/TECNICO.md](docs/TECNICO.md).
