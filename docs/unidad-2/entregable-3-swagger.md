# 📦 Entregable 3 — API RESTful documentada con Swagger/OpenAPI

!!! example "Peso: 25% de la Unidad 2"
    Evalúa tu capacidad de diseñar una API REST completa, con manejo de errores y documentación automática.

## 🎯 Objetivo

Convertir TaskFlow en una API RESTful completa, con persistencia relacional (`Task`/`User`) y documentación interactiva generada con Swagger/OpenAPI.

## 📋 Requisitos funcionales

1. Endpoints REST completos para `Task`: `GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}` (ver [API RESTful con Spring](01-api-restful-spring.md)).
2. Uso de DTOs (`TaskRequest`/`TaskResponse`) — nunca exponer la entidad JPA directamente.
3. Validación de entrada con `@Valid` y anotaciones de Bean Validation.
4. Manejo centralizado de errores con `@ControllerAdvice` (`404` para no encontrado, `400` para validación fallida).
5. Relación `Task` → `User` modelada con `@ManyToOne` (ver [ORM con Spring Data JPA](07-orm-spring-data-jpa.md)).
6. Documentación completa en Swagger UI: cada endpoint con `@Operation`, `@ApiResponse` y ejemplos (`@Schema(example = ...)`).

## 🛠️ Guía práctica paso a paso

1. Añade las dependencias `spring-boot-starter-validation` y `springdoc-openapi-starter-webmvc-ui` al `pom.xml`.
2. Crea los DTOs `TaskRequest` y `TaskResponse` (subtema 1).
3. Actualiza `TaskService` para trabajar con DTOs (mapeo manual o con una clase `TaskMapper`).
4. Crea `TaskApiController` en `/api/tareas` con `ResponseEntity` en cada método.
5. Crea `TaskNotFoundException` y `GlobalExceptionHandler`.
6. Configura `OpenApiConfig` (subtema 5) con título, descripción y versión de la API.
7. Anota cada endpoint con `@Operation`/`@Tag`/`@ApiResponse`.
8. Verifica en `http://localhost:8080/swagger-ui.html` que todos los endpoints aparecen correctamente documentados y son ejecutables desde "Try it out".

## 📊 Rúbrica de evaluación

| Criterio | Puntos |
|---|---|
| CRUD REST completo con verbos y códigos HTTP correctos | 30 |
| Uso correcto de DTOs (no se expone la entidad directamente) | 15 |
| Validación de entrada (`@Valid`) y manejo de errores centralizado | 20 |
| Documentación Swagger completa y navegable (`@Operation`, ejemplos) | 25 |
| Relación `Task`-`User` correctamente modelada y persistida | 10 |

## 📤 Entrega

- Repositorio Git con el código fuente.
- Captura de Swagger UI mostrando todos los endpoints documentados.
- Colección de Postman exportada (`.json`) con al menos un caso de éxito y uno de error por endpoint.

## ✅ Autoevaluación

- [ ] Cada endpoint de mi API responde con el código HTTP correcto en éxito y en error.
- [ ] Ningún endpoint expone directamente una entidad `@Entity`.
- [ ] Swagger UI permite ejecutar cada endpoint sin errores desde "Try it out".
