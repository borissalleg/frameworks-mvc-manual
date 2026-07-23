# 1. Desarrollo de API RESTful con Spring

## 🎯 Objetivos de aprendizaje

- Diseñar endpoints REST siguiendo los verbos HTTP correctamente.
- Usar `ResponseEntity` para controlar código de estado, cabeceras y cuerpo de la respuesta.
- Centralizar el manejo de errores con `@ControllerAdvice` y `@ExceptionHandler`.

## 📖 Principios REST aplicados a TaskFlow

| Verbo HTTP | Ruta | Acción | Código de éxito |
|---|---|---|---|
| `GET` | `/api/tareas` | Listar todas las tareas | `200 OK` |
| `GET` | `/api/tareas/{id}` | Obtener una tarea | `200 OK` |
| `POST` | `/api/tareas` | Crear una tarea | `201 Created` |
| `PUT` | `/api/tareas/{id}` | Actualizar una tarea completa | `200 OK` |
| `DELETE` | `/api/tareas/{id}` | Eliminar una tarea | `204 No Content` |

## 🧩 DTOs: no expongas tus entidades directamente

```java title="TaskRequest.java"
package com.taskflow.dto;

import jakarta.validation.constraints.NotBlank;

public class TaskRequest {

    @NotBlank(message = "El título es obligatorio")
    private String title;

    private String description;

    // Getters y setters
}
```

```java title="TaskResponse.java"
package com.taskflow.dto;

public record TaskResponse(Long id, String title, String description, boolean completed, String owner) {
}
```

!!! tip "Buena práctica"
    Usar DTOs (`TaskRequest`/`TaskResponse`) en lugar de exponer directamente `@Entity` evita filtrar detalles internos del modelo de datos (relaciones JPA, campos sensibles) y te da control total sobre el contrato de la API, independiente del esquema de base de datos.

## 🛠️ El controlador REST con `ResponseEntity`

```java title="TaskApiController.java"
package com.taskflow.controller;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
import com.taskflow.service.TaskService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/tareas")
public class TaskApiController {

    private final TaskService taskService;

    public TaskApiController(TaskService taskService) {
        this.taskService = taskService;
    }

    @GetMapping
    public ResponseEntity<List<TaskResponse>> listar() {
        return ResponseEntity.ok(taskService.obtenerTodasDTO());
    }

    @GetMapping("/{id}")
    public ResponseEntity<TaskResponse> obtener(@PathVariable Long id) {
        return ResponseEntity.ok(taskService.buscarPorIdDTO(id));
    }

    @PostMapping
    public ResponseEntity<TaskResponse> crear(@Valid @RequestBody TaskRequest request) {
        TaskResponse creada = taskService.crear(request);
        return ResponseEntity
                .created(URI.create("/api/tareas/" + creada.id()))
                .body(creada);
    }

    @PutMapping("/{id}")
    public ResponseEntity<TaskResponse> actualizar(@PathVariable Long id,
                                                     @Valid @RequestBody TaskRequest request) {
        return ResponseEntity.ok(taskService.actualizar(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        taskService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}
```

## 🚨 Manejo centralizado de excepciones con `@ControllerAdvice`

En lugar de envolver cada método en `try/catch`, centralizamos el manejo de errores en una sola clase:

```java title="TaskNotFoundException.java"
package com.taskflow.exception;

public class TaskNotFoundException extends RuntimeException {
    public TaskNotFoundException(Long id) {
        super("No se encontró la tarea con id " + id);
    }
}
```

```java title="GlobalExceptionHandler.java"
package com.taskflow.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

import java.time.Instant;
import java.util.Map;
import java.util.stream.Collectors;

@ControllerAdvice // aplica a TODOS los @RestController de la aplicación
public class GlobalExceptionHandler {

    @ExceptionHandler(TaskNotFoundException.class)
    public ResponseEntity<Map<String, Object>> manejarNoEncontrada(TaskNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(Map.of(
                "timestamp", Instant.now().toString(),
                "status", 404,
                "mensaje", ex.getMessage()
        ));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> manejarValidacion(MethodArgumentNotValidException ex) {
        Map<String, String> errores = ex.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(FieldError::getField, FieldError::getDefaultMessage, (a, b) -> a));
        return ResponseEntity.badRequest().body(Map.of(
                "status", 400,
                "errores", errores
        ));
    }
}
```

``` mermaid
sequenceDiagram
    participant C as Cliente
    participant RC as TaskApiController
    participant S as TaskService
    participant EH as GlobalExceptionHandler

    C->>RC: GET /api/tareas/999
    RC->>S: buscarPorIdDTO(999)
    S--xRC: lanza TaskNotFoundException
    RC--xEH: excepción propagada
    EH-->>C: 404 Not Found + JSON de error
```

!!! danger "Nunca expongas el stack trace"
    No devuelvas `ex.printStackTrace()` ni el mensaje crudo de una excepción interna (SQL, rutas de archivos) al cliente. Devuelve siempre mensajes controlados como en el ejemplo anterior — verás esto también en las [buenas prácticas de seguridad](seguridad-spring-security.md#46-buenas-practicas-de-seguridad).

## ✅ Autoevaluación

- [ ] Sé elegir el código de estado HTTP correcto para cada operación CRUD.
- [ ] Puedo construir una respuesta con `ResponseEntity.created(...)` incluyendo la cabecera `Location`.
- [ ] Entiendo cómo `@ControllerAdvice` centraliza el manejo de errores sin ensuciar los controladores.
