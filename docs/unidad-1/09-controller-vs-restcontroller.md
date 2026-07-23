# 9. `@Controller` vs `@RestController`

## 🎯 Objetivos de aprendizaje

- Diferenciar el comportamiento de `@Controller` y `@RestController`.
- Explicar el rol de `@ResponseBody` como puente entre ambos.
- Decidir cuál usar según el tipo de endpoint que se está construyendo.

## 📖 Dos formas de responder a una petición

Ambas anotaciones son **estereotipos de Spring** (ver [Anotaciones y estereotipos](../unidad-2/03-anotaciones-estereotipos.md)) que marcan una clase como manejadora de peticiones web. La diferencia está en **qué hacen con el valor de retorno de tus métodos**.

| | `@Controller` | `@RestController` |
|---|---|---|
| Retorno típico | `String` con el **nombre lógico de una vista** | Objeto Java serializado a **JSON/XML** |
| ¿Quién lo resuelve? | El `ViewResolver` (Thymeleaf) | `HttpMessageConverter` (Jackson) |
| Uso típico | Páginas HTML para el navegador | Endpoints para APIs REST |
| Equivalente a | `@Controller` puro | `@Controller` + `@ResponseBody` en cada método |

``` mermaid
flowchart TD
    A["Método del controlador retorna un valor"] --> B{"¿@Controller o @RestController?"}
    B -->|"@Controller"| C["El String se interpreta como<br/>nombre lógico de vista"]
    C --> D["ViewResolver busca<br/>templates/tareas/listado.html"]
    D --> E["Respuesta: text/html"]
    B -->|"@RestController"| F["El objeto se serializa<br/>directamente"]
    F --> G["HttpMessageConverter (Jackson)<br/>lo convierte a JSON"]
    G --> H["Respuesta: application/json"]
```

## 🧩 El mismo dominio, dos estilos de controlador

**Vistas (Unidad 1)** — pensado para el navegador:

```java title="TaskController.java (vistas)"
@Controller
@RequestMapping("/tareas")
public class TaskController {

    private final TaskService taskService;

    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping
    public String listar(Model model) {
        model.addAttribute("tareas", taskService.obtenerTodas());
        return "tareas/listado"; // nombre de vista, NO el contenido de la respuesta
    }
}
```

**API REST (Unidad 2)** — pensado para clientes programáticos:

```java title="TaskApiController.java (API)"
@RestController // = @Controller + @ResponseBody en TODOS los métodos
@RequestMapping("/api/tareas")
public class TaskApiController {

    private final TaskService taskService;

    public TaskApiController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping
    public List<Task> listar() {
        return taskService.obtenerTodas(); // se serializa a JSON automáticamente
    }
}
```

## 🔑 `@ResponseBody`: el puente entre ambos

`@RestController` es literalmente **azúcar sintáctico** para no repetir `@ResponseBody` en cada método. Puedes lograr el mismo efecto con un `@Controller` clásico si solo un método debe devolver JSON:

```java title="TaskController.java (mixto)"
@Controller
@RequestMapping("/tareas")
public class TaskController {

    @GetMapping // Devuelve una VISTA (HTML)
    public String listar(Model model) {
        // ...
        return "tareas/listado";
    }

    @GetMapping("/{id}/json")
    @ResponseBody // Este método específico devuelve JSON, no una vista
    public Task verComoJson(@PathVariable Long id) {
        return taskService.buscarPorId(id);
    }
}
```

!!! tip "¿Cuál elijo?"
    - Vistas para usuarios finales (formularios, listados navegables) → **`@Controller`**.
    - Endpoints para consumo por otras aplicaciones (móvil, JS, Postman, `curl`) → **`@RestController`**.
    - Es perfectamente válido (y común en un monolito real) tener **ambos tipos de controlador conviviendo** en el mismo proyecto — así construiremos TaskFlow en la Unidad 2: vistas Thymeleaf **y** una API REST documentada con Swagger.

!!! warning "Error común"
    Anotar con `@RestController` un controlador que debía devolver una vista Thymeleaf hace que Spring intente serializar el `String "tareas/listado"` como **texto plano JSON**, en vez de resolverlo como nombre de vista. El síntoma es ver literalmente `tareas/listado` impreso en el navegador en lugar del HTML esperado.

## ✅ Autoevaluación

- [ ] Explico qué pasa con el valor de retorno según se use `@Controller` o `@RestController`.
- [ ] Sé cuándo usar `@ResponseBody` dentro de un `@Controller` clásico.
- [ ] Puedo decidir correctamente cuál anotación usar para un nuevo endpoint dado su propósito.
