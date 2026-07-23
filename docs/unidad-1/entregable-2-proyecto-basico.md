# 📦 Entregable 2 — Proyecto básico Spring Boot + Thymeleaf

!!! example "Peso: 25% de la Unidad 1"
    Este entregable evalúa tu dominio del patrón MVC, el enrutamiento y Thymeleaf construyendo un MVP funcional de TaskFlow.

## 🎯 Objetivo

Construir el MVP de **TaskFlow**: una aplicación Spring Boot + Thymeleaf que permita **listar, crear, editar y eliminar tareas**, persistidas con Spring Data JPA + H2, siguiendo la estructura de paquetes por capa.

## 📋 Requisitos funcionales

1. **Listado de tareas** (`GET /tareas`): tabla con título, estado (pendiente/completada) y acciones.
2. **Crear tarea** (`GET /tareas/nueva` + `POST /tareas`): formulario con título (obligatorio) y descripción.
3. **Editar tarea** (`GET /tareas/{id}/editar` + `POST /tareas/{id}`): mismo formulario, precargado.
4. **Marcar como completada**: checkbox en el formulario de edición.
5. **Eliminar tarea** (`POST /tareas/{id}/eliminar`) con confirmación en el navegador.
6. **Mensaje vacío**: si no hay tareas, mostrar un mensaje amigable (`th:if`).

## 🧱 Requisitos técnicos

- Paquetes: `controller`, `service`, `repository`, `model` (ver [Estructura del proyecto](07-estructura-proyecto.md)).
- Persistencia con **H2 en memoria** vía Spring Data JPA.
- Vistas con Thymeleaf, usando `th:each`, `th:if`, `th:object`/`th:field`.
- Al menos una plantilla base (`layout/base.html`) reutilizada con `th:replace` (ver [Integración frontend/backend](08-integracion-frontend-backend.md)).
- El proyecto debe ejecutarse con `mvn spring-boot:run` sin errores.

## 🗂️ Estructura esperada

```text
taskflow/
├── pom.xml
└── src/main/
    ├── java/com/taskflow/
    │   ├── TaskflowApplication.java
    │   ├── controller/TaskController.java
    │   ├── service/TaskService.java
    │   ├── repository/TaskRepository.java
    │   └── model/Task.java
    └── resources/
        ├── templates/tareas/{listado,formulario}.html
        ├── static/{css,js}/...
        └── application.properties
```

## 🛠️ Guía práctica paso a paso

1. Genera el proyecto en Spring Initializr con `Spring Web`, `Thymeleaf`, `Spring Data JPA`, `H2 Database`.
2. Crea la entidad `Task` (subtema 6) con `id`, `title`, `description`, `completed`.
3. Crea `TaskRepository extends JpaRepository<Task, Long>`.
4. Crea `TaskService` con los métodos `obtenerTodas()`, `buscarPorId(id)`, `guardar(tarea)`, `actualizar(id, tarea)`, `eliminar(id)`.
5. Crea `TaskController` con las rutas del CRUD (subtema 4).
6. Crea las plantillas `listado.html` y `formulario.html` (subtema 5), reutilizando `layout/base.html`.
7. Prueba manualmente cada operación desde el navegador.

!!! example "Autoevaluación funcional antes de entregar"
    - [ ] Crear una tarea nueva y verla aparecer en el listado.
    - [ ] Editar una tarea existente y confirmar que los cambios se guardan.
    - [ ] Marcar una tarea como completada y ver el estado actualizado.
    - [ ] Eliminar una tarea y confirmar que desaparece del listado.
    - [ ] Reiniciar la app (los datos de H2 se pierden — es esperado) y comprobar que el listado vacío muestra el mensaje amigable.

## 📊 Rúbrica de evaluación

| Criterio | Puntos |
|---|---|
| Estructura de paquetes correcta (`controller`, `service`, `repository`, `model`) | 20 |
| CRUD completo y funcional (crear, listar, editar, eliminar) | 35 |
| Uso correcto de Thymeleaf (`th:each`, `th:if`, `th:object`/`th:field`) | 20 |
| Persistencia funcional con Spring Data JPA + H2 | 15 |
| Código limpio, sin lógica de negocio en el controlador | 10 |

## 📤 Entrega

- Repositorio Git con el código fuente completo (incluye `pom.xml`).
- `README.md` con instrucciones para ejecutar el proyecto (`mvn spring-boot:run`).
- Capturas de pantalla de las 4 operaciones del CRUD funcionando.

## ✅ Autoevaluación

- [ ] Mi CRUD de tareas funciona de principio a fin sin errores en consola.
- [ ] Mis controladores no acceden directamente al repositorio (pasan siempre por el service).
- [ ] Mis plantillas Thymeleaf no muestran variables sin resolver (`${...}` literal en el navegador).
