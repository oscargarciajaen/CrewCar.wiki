# Planificación de Sprints
 
## Introducción
Dividimos el proyecto en 6 sprints de 1 semana. Cada sprint tiene un objetivo que se puede comprobar y unos entregables concretos. Seguimos un orden lógico: primero la base, luego el login, después las funcionalidades del MVP, y al final testing y despliegue.
 
## 1. Cómo trabajamos
- **Duración:** 6 sprints de 1 semana (lunes a viernes).
- **Equipo:** Gonzalo, Óscar, Laura e Ismael, con roles rotativos de Product Owner, Scrum Master y Dev.
- **Capacidad:** unas 10 horas por persona a la semana (40 h por sprint). Dejamos un 15 % de margen para imprevistos, así que planificamos 34 h por sprint.
- **Flujo:** issue → rama → timer en Toggl → trabajo → comentario en el issue → PR → review de un compañero → merge.
## 2. Configuración en GitHub Projects
 
| Campo | Para qué sirve |
|---|---|
| Sprint | Iteración con fecha de inicio y fin (Sprint 1 a Sprint 6) |
| Prioridad | Número desde 1 (máxima), sin repetir por persona y sprint |
| Estimación (horas) | Horas estimadas con Planning Poker |
| Categoría | Frontend, Backend, BD, DevOps, Testing o Documentación |
| Estado | Backlog, To Do, In Progress, In Review, Done |
| Assignee | Persona responsable |
 
## 3. Los 6 sprints
 
| Sprint | Fechas | Objetivo | Entregables |
|---|---|---|---|
| **1. Setup y arquitectura base** | 02/11 – 06/11 | Frontend y backend desplegados y `GET /api/health` responde 200 en producción. | Repositorio con `client/` y `server/`, ESLint, Prettier, variables de entorno, conexión a MongoDB Atlas, esquemas de la base de datos, ruta de ejemplo, GitHub Projects y Toggl configurados. |
| **2. Autenticación y roles** | 09/11 – 13/11 | Un usuario puede registrarse, iniciar sesión y entrar en una ruta protegida. Sin token la API devuelve 401. | Registro y login con bcrypt y JWT, roles usuario y administrador, rutas protegidas en React, perfil básico. |
| **3. Funcionalidades principales (parte 1)** | 16/11 – 20/11 | Un usuario publica un anuncio, otro lo encuentra con los filtros y abre un chat con él (objetivo 01). | CRUD de anuncios, fotos, filtros por marca, modelo, año y OEM, conversaciones y mensajes, datos de prueba. |
| **4. Funcionalidades principales (parte 2)** | 23/11 – 27/11 | Cumplir los objetivos 02, 03 y 04: mapa con ubicaciones correctas, chat desde el mapa y detección de fraudes. | Mapa con Google Maps, sistema de amigos, ocultar estado en línea, moderación con IA que guarda avisos. |
| **5. Testing y optimización** | 30/11 – 04/12 | Tests pasando en las rutas principales y prueba de usuario con 5 personas ajenas. | Tests con Jest y Supertest, test visual con Maestro, páginas legales y banner de cookies, mejoras de accesibilidad, refactorización. |
| **6. Despliegue y documentación final** | 07/12 – 11/12 | Aplicación en producción con despliegue automático y documentación completa. | CI/CD con GitHub Actions, README final, carpeta `docs`, informe de horas de Toggl, presentación final. |
 
## 4. Riesgos de tiempo
- Dejamos un 15 % de margen en cada sprint.
- Si un error nos bloquea más de 2 horas, pedimos ayuda a un compañero.
- Desplegamos desde el Sprint 1 para no tener sorpresas al final.
- Las partes más difíciles (mapa e IA) están en el Sprint 4, y el Sprint 5 sirve de margen.
## 5. Velocidad del equipo
Al terminar cada sprint sumamos las horas estimadas de las tareas en Done. Con ese dato planificamos el siguiente.
 
| Sprint | Horas planificadas | Horas completadas |
|---|---|---|
| 1 | 34 | |
| 2 | 34 | |
| 3 | 34 | |
| 4 | 34 | |
| 5 | 34 | |
| 6 | 34 | |
 