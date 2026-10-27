
# Gestión de Recursos y Tiempos

## 1. Introducción

El proyecto se organiza en 6 sprints de una semana, siguiendo una metodología ágil Scrum. Cada sprint tiene un objetivo verificable y unos entregables concretos que permiten comprobar el progreso del desarrollo.

La planificación sigue un orden progresivo: primero se prepara la arquitectura y el entorno de desarrollo; después se implementan la autenticación y las funcionalidades principales; finalmente, se realizan las pruebas, la optimización, el despliegue y la documentación final.

Para gestionar los recursos y el tiempo se utilizarán GitHub Projects, para organizar las tareas, y Toggl Track, para registrar las horas reales de trabajo.

## 2. Gestión de recursos

### 2.1. Recursos humanos

El equipo está formado por cuatro integrantes: Gonzalo, Óscar, Laura e Ismael.

Los roles de Product Owner, Scrum Master y Developer serán rotativos para repartir las responsabilidades y favorecer la participación de todos los miembros.

| Rol | Responsabilidades |
|---|---|
| Product Owner | Priorizar las tareas y comprobar que las funcionalidades cumplen los objetivos del proyecto. |
| Scrum Master | Coordinar los sprints, identificar bloqueos y facilitar el seguimiento del trabajo. |
| Developer | Diseñar, implementar, probar y mantener las funcionalidades. |

Cada integrante podrá asumir distintas responsabilidades según las necesidades del sprint.

### 2.2. Recursos tecnológicos

| Recurso | Uso |
|---|---|
| GitHub | Control de versiones, ramas, pull requests y revisiones de código. |
| GitHub Projects | Planificación de sprints, prioridades, responsables y estados. |
| Toggl Track | Registro del tiempo dedicado a cada tarea. |
| React | Desarrollo de la interfaz de usuario. |
| Node.js y Express | Desarrollo de la API del servidor. |
| MongoDB Atlas | Almacenamiento de los datos. |
| ESLint y Prettier | Control de calidad y formato del código. |
| bcrypt y JWT | Gestión de contraseñas y autenticación. |
| Google Maps | Funcionalidades de mapas y ubicación. |
| Jest y Supertest | Pruebas del servidor y de la API. |
| Maestro | Pruebas visuales y automatización de flujos de usuario. |
| GitHub Actions | Integración continua y automatización del despliegue. |

### 2.3. Recursos de tiempo

Cada integrante dispone de una capacidad aproximada de 10 horas semanales.

- **Número de integrantes:** 4.
- **Capacidad semanal por integrante:** 10 horas.
- **Capacidad total del equipo:** 40 horas por sprint.
- **Margen para imprevistos:** 15 %.
- **Tiempo planificado:** 34 horas por sprint.

El margen restante permite afrontar errores, bloqueos técnicos, revisiones de código y cambios que puedan surgir durante el desarrollo.

La planificación se basa en las horas disponibles del equipo y no implica que las 34 horas se hayan completado hasta que se verifiquen las tareas realizadas y los registros de Toggl.

## 3. Planificación de los seis sprints

| Sprint | Fechas | Objetivo y entregables |
|---|---|---|
| **1. Setup y arquitectura base** | 02/11–06/11/2026 | Frontend y backend desplegados; `GET /api/health` responde 200 en producción. Repositorio con `client/` y `server/`, ESLint, Prettier, variables de entorno, conexión a MongoDB Atlas, esquemas de base de datos, ruta de ejemplo y configuración de GitHub Projects y Toggl. |
| **2. Autenticación y roles** | 09/11–13/11/2026 | Registro e inicio de sesión con bcrypt y JWT, roles de usuario y administrador, rutas protegidas en React y perfil básico. Sin token, la API devuelve 401 en las rutas protegidas. |
| **3. Funcionalidades principales (parte 1)** | 16/11–20/11/2026 | CRUD de anuncios, fotografías, filtros por marca, modelo, año y OEM, conversaciones, mensajes y datos de prueba. Un usuario puede publicar un anuncio y otro encontrarlo y abrir un chat. |
| **4. Funcionalidades principales (parte 2)** | 23/11–27/11/2026 | Integración de Google Maps, ubicaciones correctas, sistema de amigos, opción para ocultar el estado en línea y posibilidad de abrir un chat desde el mapa. Se verifican los objetivos 02 y 03. |
| **5. Testing y optimización** | 30/11–04/12/2026 | Pruebas con Jest y Supertest, pruebas visuales con Maestro, prueba de usuario con cinco personas externas, páginas legales, banner de cookies, mejoras de accesibilidad y refactorización. |
| **6. Despliegue y documentación final** | 07/12–11/12/2026 | CI/CD con GitHub Actions, aplicación desplegada en producción, README final, carpeta `docs`, informe de horas de Toggl y presentación final. |

Cada sprint tendrá una planificación inicial, seguimiento durante la semana y revisión de los resultados al finalizar.

## 4. Gestión de tareas con GitHub Projects

GitHub Projects será el tablero central para planificar, asignar y controlar las tareas.

Cada tarea deberá estar asociada a un sprint y disponer de una descripción clara, una prioridad, una estimación de horas y una persona responsable.

### 4.1. Campos del tablero

| Campo | Utilidad |
|---|---|
| Sprint | Identifica la iteración de trabajo, desde Sprint 1 hasta Sprint 6. |
| Prioridad | Ordena las tareas mediante un número, donde 1 representa la máxima prioridad. |
| Estimación (horas) | Indica el tiempo previsto para completar la tarea, estimado mediante Planning Poker. |
| Categoría | Clasifica la tarea como Frontend, Backend, BD, DevOps, Testing o Documentación. |
| Estado | Refleja el progreso: Backlog, To Do, In Progress, In Review o Done. |
| Assignee | Identifica a la persona responsable. |

Las prioridades se asignarán evitando duplicados dentro del mismo sprint y responsable, de acuerdo con las reglas de organización del equipo.

### 4.2. Flujo de trabajo

El flujo de trabajo establecido será:

1. Crear o seleccionar el issue en GitHub.
2. Asignar responsable, prioridad, categoría, sprint y estimación.
3. Crear una rama para implementar la tarea.
4. Iniciar el temporizador en Toggl Track.
5. Realizar el trabajo y registrar las incidencias o avances en el issue.
6. Abrir una pull request.
7. Solicitar la revisión de otro integrante.
8. Corregir los comentarios de la revisión, si los hubiera.
9. Integrar los cambios mediante merge.
10. Marcar la tarea como Done cuando cumpla los criterios de aceptación.

Este procedimiento permite mantener la trazabilidad entre la planificación, el desarrollo, el tiempo invertido y la entrega final.

## 5. Seguimiento del tiempo con Toggl Track

Toggl Track se utilizará para registrar el tiempo real invertido por cada integrante en las tareas del proyecto.

### 5.1. Procedimiento de registro

1. Crear un proyecto en Toggl Track con el nombre del proyecto.
2. Utilizar descripciones que permitan identificar cada tarea o issue.
3. Iniciar el temporizador al comenzar el trabajo.
4. Detenerlo al terminar o interrumpir la actividad.
5. Revisar los registros al final de cada semana.
6. Comparar las horas reales con las estimaciones de GitHub Projects.

Se registrarán las actividades de arquitectura, programación, base de datos, pruebas, documentación, revisiones y despliegue.

### 5.2. Comparación entre estimación y tiempo real

La desviación horaria se calculará mediante la siguiente fórmula:

**Desviación (h) = Horas reales − Horas estimadas**

La desviación porcentual será:

**Desviación (%) = ((Horas reales − Horas estimadas) / Horas estimadas) × 100**

Un resultado positivo indica que se ha invertido más tiempo del previsto. Un resultado negativo indica que la tarea ha requerido menos horas de las estimadas.

Las tareas que presenten desviaciones importantes se analizarán para mejorar las estimaciones y la distribución del trabajo en los siguientes sprints.

## 6. Riesgos y medidas preventivas

| Riesgo | Medida preventiva |
|---|---|
| Falta de tiempo | Reservar un 15 % de la capacidad del equipo para imprevistos. |
| Bloqueo técnico | Solicitar ayuda a otro integrante si un error bloquea el trabajo durante más de dos horas. |
| Problemas de despliegue | Mantener un despliegue funcional desde el Sprint 1 y verificar el endpoint de salud. |
| Complejidad del mapa | Concentrar su implementación principal en el Sprint 4 y realizar pruebas específicas. |
| Errores de integración | Utilizar ramas, pull requests y revisión por pares antes del merge. |
| Fallos detectados tarde | Dedicar el Sprint 5 a pruebas, correcciones y optimización antes de la entrega final. |
| Pérdida de trazabilidad | Vincular las tareas con sus issues, pull requests y registros de tiempo. |

La reserva de tiempo es una medida de planificación; si aparecen problemas importantes, se revisarán las prioridades y el alcance de las tareas.

## 7. Capacidad y seguimiento de los sprints

La capacidad total teórica del equipo es de 40 horas semanales. Después de reservar aproximadamente un 15 % para imprevistos, se planifican 34 horas por sprint.

La tabla siguiente se utilizará para registrar el avance real una vez finalizada cada iteración.

| Sprint | Horas planificadas | Horas completadas |
|---|---:|---:|
| 1 | 34 | Pendiente de registrar |
| 2 | 34 | Pendiente de registrar |
| 3 | 34 | Pendiente de registrar |
| 4 | 34 | Pendiente de registrar |
| 5 | 34 | Pendiente de registrar |
| 6 | 34 | Pendiente de registrar |
| **Total** | **204** | **Pendiente de registrar** |

Las horas completadas se calcularán a partir de las tareas terminadas y sus estimaciones. Las horas reales trabajadas se obtendrán de Toggl Track y se compararán con las estimaciones para analizar las desviaciones.

Ambas métricas deben distinguirse: las horas estimadas de tareas completadas no son necesariamente iguales a las horas reales registradas.

## 8. Presupuesto del proyecto

El presupuesto se calculará a partir del esfuerzo de trabajo y de los gastos tecnológicos que existan.

### 8.1. Coste estimado de personal

La fórmula para calcular el coste de personal será:

**Coste de personal = Horas de trabajo × Tarifa por hora**

La planificación inicial contempla 204 horas de trabajo del equipo durante los seis sprints.

Si se utiliza una tarifa horaria de referencia, esta deberá indicarse como una hipótesis de cálculo académico y no como un gasto real si no existe remuneración.

### 8.2. Costes adicionales

| Concepto | Método de cálculo |
|---|---|
| Personal | Horas de trabajo × tarifa horaria estimada |
| Herramientas | Coste de licencias o suscripciones, si existen |
| Alojamiento | Coste del despliegue y del servidor, si existe |
| Servicios externos | Costes asociados a servicios como mapas, si se generan |
| Otros gastos | Cualquier coste adicional justificado |

El coste total será la suma de los costes de personal y los gastos adicionales. Los importes definitivos se completarán cuando se conozcan los datos reales.

## 9. Evaluación del ROI

El retorno de la inversión (ROI) permite evaluar la rentabilidad económica del proyecto.

Se calculará mediante la fórmula:

**ROI (%) = ((Beneficio obtenido − Coste total) / Coste total) × 100**

Para calcularlo será necesario identificar el beneficio económico obtenido, por ejemplo, ingresos generados o ahorro de tiempo cuantificado económicamente.

Si el proyecto no genera ingresos ni dispone de una estimación justificable del ahorro económico, no se presentará un ROI ficticio. En ese caso, se evaluará el resultado mediante indicadores de cumplimiento, calidad, funcionalidad y eficiencia del trabajo.

## 10. Indicadores de evaluación

Al finalizar cada sprint se revisarán los siguientes indicadores:

- **Cumplimiento del sprint:** porcentaje de tareas planificadas que se han completado.
- **Desviación horaria:** diferencia entre horas estimadas y reales.
- **Tareas pendientes:** trabajo que debe replanificarse.
- **Incidencias:** errores o bloqueos detectados durante el desarrollo.
- **Calidad:** resultados de las pruebas y revisiones de código.
- **Despliegue:** disponibilidad y funcionamiento de la aplicación.
- **Coste acumulado:** coste estimado a partir del esfuerzo y de los gastos registrados.

Estos indicadores permitirán comprobar si el proyecto avanza de acuerdo con el calendario y detectar necesidades de ajuste.

## 11. Conclusión

La gestión de recursos y tiempos se basa en una planificación de seis sprints semanales, una capacidad estimada de 34 horas por sprint y un equipo de cuatro integrantes con responsabilidades rotativas.

GitHub Projects permitirá organizar las tareas y supervisar su estado, mientras que Toggl Track proporcionará los datos necesarios para analizar el tiempo real invertido.

La reserva para imprevistos, el despliegue temprano, las revisiones de código y el sprint dedicado a pruebas ayudarán a reducir riesgos. Finalmente, el seguimiento de horas, costes e indicadores permitirá evaluar el cumplimiento de los objetivos y documentar los resultados reales del proyecto.
