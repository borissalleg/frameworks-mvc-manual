# Unidad 1 — Conceptos y Fundamentos 🧱

Arquitectura, frameworks, herramientas y tecnologías del desarrollo web con Spring.

## 🎯 Objetivos de la unidad

Al terminar esta unidad podrás:

- Explicar qué es una arquitectura monolítica y por qué Spring Boot es su herramienta natural.
- Describir el patrón MVC y cómo lo implementa Spring (`DispatcherServlet`, `Controller`, `Model`, `View`).
- Configurar dependencias con Maven y Spring Initializr.
- Definir rutas con `@RequestMapping` y sus variantes.
- Renderizar vistas dinámicas con Thymeleaf.
- Organizar un proyecto Spring Boot en capas (`controller`, `service`, `repository`, `model`).
- Diferenciar `@Controller` de `@RestController`.

## 🧩 Lo que vas a construir

En esta unidad arrancamos **TaskFlow**: un MVP (*Minimum Viable Product*) que permite listar, crear, editar y eliminar tareas, renderizado completamente con Thymeleaf (sin API REST todavía — eso llega en la Unidad 2).

``` mermaid
flowchart LR
    subgraph Navegador
        A[Usuario]
    end
    subgraph "TaskFlow (Spring Boot)"
        B[DispatcherServlet]
        C[TaskController]
        D[TaskService]
        E["Vista Thymeleaf (HTML)"]
    end
    A -- "GET /tareas" --> B
    B --> C
    C --> D
    D --> C
    C --> E
    E -- "HTML renderizado" --> A
```

## 📚 Contenido

1. [Arquitectura monolítica](01-arquitectura-monolitica.md)
2. [Patrón MVC en Spring](02-patron-mvc-spring.md)
3. [Gestión de dependencias con Maven](03-gestion-dependencias.md)
4. [Enrutamiento y manejo de URLs](04-enrutamiento-urls.md)
5. [Plantillas con Thymeleaf](05-thymeleaf-plantillas.md)
6. [Introducción al acceso a datos con JPA](06-acceso-datos-jpa-intro.md)
7. [Estructura de carpetas y organización del código](07-estructura-proyecto.md)
8. [Integración de frontend y backend](08-integracion-frontend-backend.md)
9. [`@Controller` vs `@RestController`](09-controller-vs-restcontroller.md)

## 📦 Entregables de la unidad

| Entregable | Peso | Descripción |
|---|---|---|
| [Entregable 1](entregable-1-entorno.md) | 20% | Instalación y configuración del entorno de desarrollo |
| [Entregable 2](entregable-2-proyecto-basico.md) | 25% | Proyecto básico Spring Boot + Thymeleaf con vistas dinámicas |

!!! tip "Ruta sugerida"
    Lee los subtemas 1 a 9 en orden — cada uno reutiliza el código del anterior — y realiza el Entregable 1 en paralelo a la lectura del subtema 3 (Maven), ya que necesitas el entorno funcionando para seguir los ejemplos.
