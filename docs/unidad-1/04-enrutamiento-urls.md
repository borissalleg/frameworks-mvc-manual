# 4. Enrutamiento y manejo de URLs

## 🎯 Objetivos de aprendizaje

- Usar `@RequestMapping` y sus variantes por verbo HTTP.
- Capturar parámetros de ruta (`@PathVariable`) y de consulta (`@RequestParam`).
- Diseñar URLs consistentes para el CRUD de tareas.

## 📖 `@RequestMapping` y variantes

Spring MVC asocia una URL (y opcionalmente un verbo HTTP) a un método Java mediante anotaciones. `@RequestMapping` es la anotación base; las variantes son atajos más legibles.

| Anotación | Equivalente a | Uso típico |
|---|---|---|
| `@GetMapping` | `@RequestMapping(method = GET)` | Consultar/listar |
| `@PostMapping` | `@RequestMapping(method = POST)` | Crear |
| `@PutMapping` | `@RequestMapping(method = PUT)` | Actualizar completo |
| `@PatchMapping` | `@RequestMapping(method = PATCH)` | Actualizar parcial |
| `@DeleteMapping` | `@RequestMapping(method = DELETE)` | Eliminar |

## 🛠️ Rutas del CRUD de tareas (vistas Thymeleaf)

```java title="TaskController.java"
package com.taskflow.controller;

import com.taskflow.model.Task;
import com.taskflow.service.TaskService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

@Controller
@RequestMapping("/tareas") // prefijo común para todas las rutas del controlador
public class TaskController {

    private final TaskService taskService;

    public TaskController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping
    public String listar(Model model) {
        model.addAttribute("tareas", taskService.obtenerTodas());
        return "tareas/listado";
    }

    @GetMapping("/nueva")
    public String formularioNueva(Model model) {
        model.addAttribute("tarea", new Task());
        return "tareas/formulario";
    }

    @PostMapping
    public String crear(@ModelAttribute Task tarea) {
        taskService.guardar(tarea);
        return "redirect:/tareas"; // Patrón Post-Redirect-Get
    }

    @GetMapping("/{id}/editar")
    public String formularioEditar(@PathVariable Long id, Model model) {
        model.addAttribute("tarea", taskService.buscarPorId(id));
        return "tareas/formulario";
    }

    @PostMapping("/{id}")
    public String actualizar(@PathVariable Long id, @ModelAttribute Task tarea) {
        taskService.actualizar(id, tarea);
        return "redirect:/tareas";
    }

    @PostMapping("/{id}/eliminar")
    public String eliminar(@PathVariable Long id) {
        taskService.eliminar(id);
        return "redirect:/tareas";
    }

    @GetMapping("/buscar")
    public String buscar(@RequestParam(required = false) String texto, Model model) {
        model.addAttribute("tareas", taskService.buscarPorTitulo(texto));
        return "tareas/listado";
    }
}
```

## 🔎 `@PathVariable` vs `@RequestParam`

| | `@PathVariable` | `@RequestParam` |
|---|---|---|
| Ejemplo de URL | `/tareas/12/editar` | `/tareas/buscar?texto=informe` |
| Se usa para | Identificar un recurso específico | Filtros, búsquedas, paginación |
| Declaración | `@GetMapping("/{id}/editar")` + `@PathVariable Long id` | `@RequestParam String texto` |

!!! tip "Diseño de URLs consistente"
    Sigue convenciones REST-friendly incluso en tus rutas de vistas: el **recurso va en el sustantivo** (`/tareas`) y la **acción**, si no es un verbo HTTP estándar, va como sufijo (`/tareas/nueva`, `/tareas/{id}/editar`). Esto facilita muchísimo la migración a una API REST pura en la Unidad 2.

!!! warning "Error común"
    Olvidar `redirect:` después de un `POST` que modifica datos provoca que, al recargar la página (F5), el navegador **reenvíe el formulario** y duplique la operación. Aplica siempre el patrón **Post-Redirect-Get (PRG)**.

## ✅ Autoevaluación

- [ ] Sé elegir la anotación correcta (`@GetMapping`, `@PostMapping`, etc.) según la acción.
- [ ] Puedo capturar un id de la URL con `@PathVariable`.
- [ ] Entiendo por qué se usa `redirect:` tras procesar un formulario.
