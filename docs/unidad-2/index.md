# Unidad 2 — Aplicación Monolítica MVC 🚀

De un MVP con vistas a una aplicación monolítica completa: API RESTful, ORM avanzado y seguridad con Spring Security.

## 🎯 Objetivos de la unidad

Al terminar esta unidad podrás:

- Diseñar y construir una API RESTful con Spring, usando `ResponseEntity` y manejo centralizado de excepciones.
- Explicar la inyección de dependencias y el contenedor IoC de Spring.
- Documentar tu API automáticamente con Swagger/OpenAPI.
- Dominar Thymeleaf avanzado: fragmentos, layouts y `th:fragment`/`th:replace`.
- Modelar relaciones entre entidades (`@OneToMany`/`@ManyToOne`) con Spring Data JPA.
- **Proteger tu aplicación con Spring Security:** autenticación, autorización por roles (RBAC) y tokens JWT.

## 🧩 Evolución de TaskFlow

TaskFlow deja de ser solo un CRUD con vistas y se convierte en una aplicación con dos superficies (vistas + API) respaldadas por un modelo de datos relacional y protegidas por seguridad:

``` mermaid
flowchart TB
    subgraph Clientes
        Nav[Navegador]
        App[App externa / Postman]
    end
    subgraph "TaskFlow (monolito)"
        direction TB
        Sec["Spring Security<br/>(Filter Chain)"]
        VC["TaskController<br/>(vistas Thymeleaf)"]
        RC["TaskApiController<br/>(REST + JWT)"]
        Srv[TaskService / UserService]
        Repo["TaskRepository / UserRepository<br/>(Spring Data JPA)"]
    end
    DB[(PostgreSQL)]

    Nav --> Sec --> VC --> Srv
    App -->|"Authorization: Bearer &lt;token&gt;"| Sec --> RC --> Srv
    Srv --> Repo --> DB
```

Ahora **cada tarea pertenece a un usuario** (`@ManyToOne`), y solo usuarios autenticados pueden gestionar sus propias tareas; los administradores pueden ver todas.

## 📚 Contenido

1. [API RESTful con Spring](01-api-restful-spring.md)
2. [Inyección de dependencias e inversión de control](02-inyeccion-dependencias.md)
3. [Anotaciones y estereotipos](03-anotaciones-estereotipos.md)
4. [Construcción y prueba de servicios](04-pruebas-servicios.md)
5. [Documentación con Swagger/OpenAPI](05-swagger-openapi.md)
6. [Thymeleaf avanzado](06-thymeleaf-avanzado.md)
7. [ORM con Spring Data JPA](07-orm-spring-data-jpa.md)
8. 🔐 [Seguridad con Spring Security](seguridad-spring-security.md) — capítulo extendido

## 📦 Entregables de la unidad

| Entregable | Peso | Descripción |
|---|---|---|
| [Entregable 3](entregable-3-swagger.md) | 25% | API RESTful documentada con Swagger/OpenAPI |
| [Entregable 4](entregable-4-seguridad.md) | 30% | API RESTful con autenticación y control de acceso por roles (Spring Security) |

## 🏁 Cierre de unidad: Proyecto Integrador

Al finalizar esta unidad, todo lo construido converge en el [Proyecto Integrador](../proyecto-integrador.md): una aplicación monolítica MVC completa — vistas + API + persistencia + seguridad.

!!! tip "Ruta sugerida"
    Lee los subtemas 1 a 7 antes de entrar al capítulo de seguridad: necesitas la API REST y el ORM funcionando para poder protegerlos con Spring Security de forma significativa.
