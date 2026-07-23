# 2. Patrón de diseño MVC — cómo lo implementa Spring

## 🎯 Objetivos de aprendizaje

- Explicar el rol de cada componente del patrón MVC.
- Describir el recorrido de una petición HTTP dentro de Spring MVC.
- Identificar `DispatcherServlet`, `Controller`, `Model` y `View` en código real.

## 📖 El patrón Modelo-Vista-Controlador

MVC divide una aplicación en tres responsabilidades:

- **Modelo (Model):** los datos y las reglas de negocio (nuestras entidades JPA y servicios).
- **Vista (View):** lo que ve el usuario (plantillas Thymeleaf que generan HTML).
- **Controlador (Controller):** recibe la petición HTTP, coordina al modelo y decide qué vista devolver.

## ⚙️ MVC dentro de Spring: el `DispatcherServlet`

Spring MVC implementa el patrón mediante un componente central llamado **`DispatcherServlet`**, que actúa como *front controller*: todas las peticiones HTTP pasan primero por él.

``` mermaid
sequenceDiagram
    actor U as Usuario (navegador)
    participant DS as DispatcherServlet
    participant HM as HandlerMapping
    participant C as TaskController
    participant S as TaskService
    participant V as ViewResolver (Thymeleaf)

    U->>DS: GET /tareas
    DS->>HM: ¿Qué controlador maneja "/tareas"?
    HM-->>DS: TaskController.listar()
    DS->>C: invoca listar(Model model)
    C->>S: obtenerTodas()
    S-->>C: List<Task>
    C-->>DS: "tareas/listado" + Model
    DS->>V: resuelve la vista "tareas/listado"
    V-->>DS: HTML renderizado
    DS-->>U: Respuesta HTTP 200 (HTML)
```

Este ciclo (petición → `DispatcherServlet` → controlador → servicio → vista → respuesta) ocurre en **cada request** de una aplicación Spring MVC clásica basada en vistas.

## 🧩 Los componentes en código

**Modelo** — una entidad JPA (la veremos a fondo en el subtema 6):

```java title="Task.java"
package com.taskflow.model;

import jakarta.persistence.*;

@Entity
@Table(name = "tasks")
public class Task {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String description;
    private boolean completed;

    // Getters y setters
}
```

**Controlador** — recibe la petición y prepara el `Model` para la vista:

```java title="TaskController.java"
package com.taskflow.controller;

import com.taskflow.model.Task;
import com.taskflow.service.TaskService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller // Devuelve VISTAS, no JSON (ver subtema 9)
public class TaskController {

    private final TaskService taskService;

    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping("/tareas")
    public String listar(Model model) {
        model.addAttribute("tareas", taskService.obtenerTodas());
        return "tareas/listado"; // nombre lógico de la vista Thymeleaf
    }
}
```

**Vista** — la plantilla Thymeleaf que consume el `Model` (detalle en el subtema 5):

```html title="src/main/resources/templates/tareas/listado.html"
<table>
    <tr th:each="tarea : ${tareas}">
        <td th:text="${tarea.title}">Título</td>
        <td th:text="${tarea.completed} ? 'Hecha' : 'Pendiente'">Estado</td>
    </tr>
</table>
```

!!! note "¿Dónde está el 'Modelo' realmente?"
    En Spring, la palabra **`Model`** (con mayúscula, `org.springframework.ui.Model`) es solo el *contenedor de datos* que viaja del controlador a la vista. El **Modelo** del patrón MVC (con mayúscula conceptual) es más amplio: incluye tus entidades (`Task`), tus servicios (`TaskService`) y tus repositorios. No los confundas.

## 🔍 Responsabilidades, una a una

| Componente Spring | Rol MVC | Anotación típica |
|---|---|---|
| `DispatcherServlet` | Controlador frontal (ya viene configurado por Spring Boot) | *(automático)* |
| `TaskController` | Controlador | `@Controller` / `@RestController` |
| `Task`, `TaskService`, `TaskRepository` | Modelo | `@Entity`, `@Service`, `@Repository` |
| `listado.html` (Thymeleaf) | Vista | *(archivo `.html` en `templates/`)* |

!!! tip "Buena práctica"
    Un controlador **no debe** contener lógica de negocio ni acceder directamente a la base de datos. Su trabajo es *orquestar*: recibir la petición, llamar al service correspondiente y elegir la vista o respuesta adecuada.

## ✅ Autoevaluación

- [ ] Puedo dibujar de memoria el recorrido de una petición GET en Spring MVC.
- [ ] Sé explicar la diferencia entre el `Model` de Spring y el "Modelo" del patrón MVC.
- [ ] Identifico en código cuál clase es el controlador y cuál es la vista.
