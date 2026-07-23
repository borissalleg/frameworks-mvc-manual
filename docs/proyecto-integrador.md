# 🏁 Proyecto Integrador

## 🎯 Objetivo

Consolidar todo lo aprendido en el curso construyendo **la versión final de TaskFlow**: una aplicación monolítica MVC completa que integra vistas Thymeleaf, una API RESTful documentada, persistencia relacional y seguridad con Spring Security + JWT.

``` mermaid
flowchart TB
    subgraph Clientes
        Nav["Navegador<br/>(vistas Thymeleaf)"]
        Ext["Cliente externo<br/>(Postman / futura app móvil)"]
    end

    subgraph "TaskFlow — Monolito Spring Boot"
        Sec["Spring Security<br/>Filter Chain + JWT"]
        VC["Controllers de vista<br/>@Controller"]
        RC["Controllers REST<br/>@RestController"]
        Srv["Services<br/>@Service"]
        Repo["Repositories<br/>Spring Data JPA"]
        Swag["Swagger UI<br/>/swagger-ui.html"]
    end

    DB[(PostgreSQL)]

    Nav --> Sec --> VC --> Srv
    Ext -->|Bearer JWT| Sec --> RC --> Srv
    Ext -.consulta docs.-> Swag
    Srv --> Repo --> DB
```

## 📋 Alcance funcional obligatorio

1. **Autenticación:** registro y login con JWT (Entregable 4).
2. **Gestión de tareas** con vistas Thymeleaf para el usuario autenticado (Unidad 1 + subtema Thymeleaf avanzado).
3. **API RESTful** equivalente, documentada con Swagger (Entregable 3).
4. **Autorización por roles:** `USER` gestiona sus propias tareas; `ADMIN` gestiona todas las tareas y usuarios.
5. **Persistencia relacional** con Spring Data JPA sobre PostgreSQL (o MySQL), con relación `Task`–`User` (`@ManyToOne`/`@OneToMany`).
6. **Manejo de errores centralizado** (`@ControllerAdvice`) tanto para la API como, de forma amigable, para las vistas.

## 🗂️ Checklist técnico final

- [ ] Estructura de paquetes por capa (`controller`, `service`, `repository`, `model`, `dto`, `config`, `security`).
- [ ] `@Controller` para vistas y `@RestController` para la API, ambos consumiendo los mismos `@Service`.
- [ ] Thymeleaf con layout reutilizable (`th:fragment`/`th:replace`) y visibilidad condicional por rol (`sec:authorize`).
- [ ] Swagger UI accesible y funcional, con esquema `bearerAuth` configurado.
- [ ] Spring Security: `UserDetailsService` sobre base de datos, `BCryptPasswordEncoder`, `SecurityFilterChain` stateless con JWT.
- [ ] CORS y CSRF configurados según las [buenas prácticas de seguridad](unidad-2/seguridad-spring-security.md#46-buenas-practicas-de-seguridad).
- [ ] Pruebas mínimas (unitarias de al menos un `@Service` y de integración de al menos un controlador).
- [ ] `README.md` con instrucciones de instalación, variables de entorno necesarias (`DB_PASSWORD`, `JWT_SECRET`) y comandos para ejecutar el proyecto.

## 📊 Rúbrica general

| Criterio | Peso |
|---|---|
| Arquitectura MVC y organización del código | 20% |
| Vistas Thymeleaf funcionales e integradas con el modelo de seguridad | 20% |
| API RESTful completa y documentada con Swagger | 20% |
| Persistencia relacional correctamente modelada | 15% |
| Seguridad: autenticación, RBAC y JWT correctamente implementados | 25% |

## 🎤 Sustentación

Prepárate para demostrar en vivo:

1. Registro de un nuevo usuario y login exitoso (obteniendo el JWT).
2. Un intento de acceso no autorizado (`401`) y uno con rol insuficiente (`403`).
3. El flujo completo de gestión de tareas desde las vistas Thymeleaf.
4. El mismo flujo ejecutado desde Swagger UI o Postman usando el token JWT.
5. Explicación breve del `SecurityFilterChain` de tu proyecto: qué protege cada regla y por qué.

!!! tip "Consejo final"
    No dejes la integración de seguridad para el final. Es común que los equipos construyan primero vistas y API por separado, y luego tengan problemas al "encajar" Spring Security sobre ambas. Ve verificando el checklist de seguridad desde que completas el Entregable 3.

¿Listo para tu sustentación? Repasa el [glosario y los recursos](recursos.md) si necesitas reforzar algún concepto antes de presentar. 🚀
