# Créditos

Skill Hub lo empecé yo, Facundo Soria ([@facundosoria](https://github.com/facundosoria)): escribí la primera versión
en Next.js y después la migré a Spring Boot y Angular. Sobre esa base, tres compañeros sumaron módulos. Esta copia
se publica con su acuerdo.

| Parte | Quién | Dónde está |
|---|---|---|
| Versión original en Next.js y migración a Spring Boot + Angular | Facundo Soria | todo el repo |
| Servidor MCP propio (JSON-RPC), búsqueda full-text, detección de idioma y duplicados | Facundo Soria | `backend/.../mcp`, `backend/.../skill` |
| Sesiones, API keys, API REST, votos y revisión de propuestas | Facundo Soria | `backend/.../session`, `backend/.../auth`, `backend/.../skill` |
| Front en Angular (catálogo, editor, diff, revisión, claves, perfil, insights, auditoría) | Facundo Soria | `frontend/` |
| Salas de agentes (SSE y tools MCP) | Facundo Soria | `backend/.../agentroom`, `frontend/.../rooms` |
| Docker Compose, migraciones Flyway y ADR | Facundo Soria | `docker-compose.yml`, `backend/src/main/resources/db/migration`, `docs/adr` |
| OAuth 2.1 con Ory Hydra para el MCP | [@Brf93](https://github.com/Brf93) | `backend/.../oauth`, `HYDRA-OAUTH.md`, `e2e/oauth` |
| Mapa de dependencias | [@Brf93](https://github.com/Brf93) | `frontend/.../depmap`, `V23__dependency_map.sql` |
| Panel de salud de microservicios y script de despliegue (`rebuild-app.sh`) | [@Brf93](https://github.com/Brf93) | `frontend/.../infra`, `scripts/` |
| Colector y panel de logs del gateway | [@412061-Ibazeta](https://github.com/412061-Ibazeta) | `tools/gateway-log-collector`, `frontend/.../infra` |
| Monitor de infraestructura (Eureka) y acceso por Tailscale | [@421674-1W1-MoyaSantiago](https://github.com/421674-1W1-MoyaSantiago) | `backend/.../infra`, `docker-compose.tailscale.yml` |

Esta es una copia limpia para mostrar el proyecto, sin el historial de trabajo: se sacaron dominios, nombres de
servidores y rutas internas, y no incluye credenciales.
