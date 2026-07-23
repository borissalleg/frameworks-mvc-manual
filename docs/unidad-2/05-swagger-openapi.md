# 5. Documentación con Swagger/OpenAPI

## 🎯 Objetivos de aprendizaje

- Integrar `springdoc-openapi` en un proyecto Spring Boot.
- Enriquecer la documentación generada con anotaciones (`@Operation`, `@Schema`, `@Tag`).
- Explorar y probar la API desde la interfaz de Swagger UI.

## 📖 ¿Qué es OpenAPI/Swagger?

**OpenAPI** es una especificación estándar para describir APIs REST (rutas, parámetros, esquemas de datos, respuestas). **Swagger UI** es la interfaz web interactiva que renderiza esa especificación, permitiendo explorar y **probar la API sin salir del navegador**.

`springdoc-openapi` es la librería que, para proyectos Spring Boot, **genera automáticamente** el documento OpenAPI a partir de tus controladores y DTOs — sin escribirlo a mano.

## ⚙️ Instalación

```xml title="pom.xml"
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.5.0</version>
</dependency>
```

Con solo esta dependencia, Spring Boot ya expone:

- La especificación JSON en `/v3/api-docs`.
- La interfaz interactiva en `/swagger-ui.html`.

## 🏷️ Metadatos generales de la API

```java title="OpenApiConfig.java"
package com.taskflow.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.security.SecurityRequirement;
import io.swagger.v3.oas.models.security.SecurityScheme;
import io.swagger.v3.oas.models.Components;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI taskflowOpenAPI() {
        final String esquemaJwt = "bearerAuth";
        return new OpenAPI()
                .info(new Info()
                        .title("TaskFlow API")
                        .description("API RESTful para la gestión de tareas — Curso Frameworks MVC")
                        .version("v1.0")
                        .contact(new Contact().name("Equipo TaskFlow")))
                .addSecurityItem(new SecurityRequirement().addList(esquemaJwt))
                .components(new Components().addSecuritySchemes(esquemaJwt,
                        new SecurityScheme()
                                .name(esquemaJwt)
                                .type(SecurityScheme.Type.HTTP)
                                .scheme("bearer")
                                .bearerFormat("JWT")));
    }
}
```

Ese bloque de seguridad (`bearerAuth`) permite que, una vez agregues Spring Security con JWT (ver [capítulo de seguridad](seguridad-spring-security.md)), Swagger UI muestre un botón **"Authorize"** donde pegar tu token y probar endpoints protegidos.

## ✍️ Documentando controladores y DTOs

```java title="TaskApiController.java (con anotaciones OpenAPI)"
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;

@RestController
@RequestMapping("/api/tareas")
@Tag(name = "Tareas", description = "Operaciones CRUD sobre tareas de TaskFlow")
public class TaskApiController {

    @Operation(summary = "Listar todas las tareas del usuario autenticado")
    @ApiResponse(responseCode = "200", description = "Listado obtenido correctamente")
    @GetMapping
    public ResponseEntity<List<TaskResponse>> listar() {
        // ...
    }

    @Operation(summary = "Crear una nueva tarea")
    @ApiResponse(responseCode = "201", description = "Tarea creada")
    @ApiResponse(responseCode = "400", description = "Datos inválidos")
    @PostMapping
    public ResponseEntity<TaskResponse> crear(@Valid @RequestBody TaskRequest request) {
        // ...
    }
}
```

```java title="TaskRequest.java (con anotaciones OpenAPI)"
import io.swagger.v3.oas.annotations.media.Schema;

public class TaskRequest {

    @Schema(description = "Título de la tarea", example = "Repasar Spring Security")
    @NotBlank
    private String title;

    @Schema(description = "Descripción detallada (opcional)", example = "Revisar filtros JWT")
    private String description;
}
```

## 🖥️ Explorando Swagger UI

Con la aplicación corriendo, visita:

```text
http://localhost:8080/swagger-ui.html
```

Ahí verás cada endpoint agrupado por `@Tag`, con sus parámetros, ejemplos de request/response, y un botón **"Try it out"** para ejecutar peticiones reales sin salir del navegador.

!!! tip "Buena práctica"
    Escribe siempre un `summary` claro en `@Operation` — piensa en él como el título que vería un desarrollador externo consumiendo tu API por primera vez, sin haber leído tu código.

!!! warning "Error común"
    Olvidar `@Valid` en el parámetro `@RequestBody` hace que las validaciones (`@NotBlank`, etc.) definidas en el DTO **nunca se ejecuten**, aunque aparezcan documentadas correctamente en Swagger.

## ✅ Autoevaluación

- [ ] Puedo instalar `springdoc-openapi` y acceder a Swagger UI en mi proyecto.
- [ ] Sé documentar un endpoint con `@Operation` y `@ApiResponse`.
- [ ] Entiendo para qué sirve el esquema de seguridad `bearerAuth` en la configuración de OpenAPI.
