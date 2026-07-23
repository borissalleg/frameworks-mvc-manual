# 1. Arquitectura de software monolítica

## 🎯 Objetivos de aprendizaje

- Definir qué es una arquitectura monolítica y contrastarla con una arquitectura de microservicios.
- Identificar las capas típicas de un monolito Spring Boot.
- Reconocer ventajas y riesgos de este estilo arquitectónico.

## 📖 ¿Qué es un monolito?

Una **arquitectura monolítica** es aquella en la que toda la aplicación (interfaz de usuario, lógica de negocio y acceso a datos) se despliega como **una única unidad ejecutable**. En el mundo Java/Spring, esto normalmente significa: **un solo archivo `.jar`** que arranca un servidor embebido (Tomcat) y sirve tanto las vistas HTML como, si las hay, los endpoints de una API.

``` mermaid
flowchart TB
    subgraph Monolito["Aplicación monolítica TaskFlow (.jar único)"]
        direction TB
        UI["Capa de presentación<br/>(Controllers + Thymeleaf)"]
        BL["Capa de lógica de negocio<br/>(Services)"]
        DA["Capa de acceso a datos<br/>(Repositories + JPA)"]
        UI --> BL --> DA
    end
    DA --> DB[(Base de datos)]
    Cliente[Navegador] <--> UI
```

!!! note "Monolito ≠ mal diseño"
    Un monolito **no es sinónimo de código desordenado**. Un monolito bien diseñado tiene capas claramente separadas (como veremos en el [patrón MVC](02-patron-mvc-spring.md)) y puede evolucionar más tarde hacia microservicios si el negocio lo requiere. Empresas grandes siguen operando monolitos "modulares" en producción.

## ⚖️ Monolito vs. microservicios

| Característica | Monolito | Microservicios |
|---|---|---|
| Despliegue | Una sola unidad (`.jar`/`.war`) | Múltiples servicios independientes |
| Comunicación interna | Llamadas a métodos en memoria | HTTP/mensajería entre servicios |
| Complejidad operativa | Baja al inicio | Alta (orquestación, red, resiliencia) |
| Escalabilidad | De toda la app en bloque | Independiente por servicio |
| Curso ideal para... | Equipos pequeños, MVPs, aprendizaje del patrón MVC | Equipos grandes, dominios muy desacoplados |

Este curso se enfoca en el monolito porque es el punto de partida natural para **aprender MVC a fondo**: verás cómo interactúan sus capas sin la complejidad adicional de la red entre servicios.

## 🛠️ El monolito de TaskFlow

Nuestra aplicación TaskFlow será un monolito Spring Boot con esta separación de responsabilidades:

- **Presentación:** controladores Spring MVC + plantillas Thymeleaf (Unidad 1) y, más adelante, controladores REST (Unidad 2).
- **Negocio:** clases `@Service` con las reglas de la aplicación (p. ej. "una tarea vencida no puede marcarse como pendiente de nuevo").
- **Persistencia:** repositorios `@Repository` con Spring Data JPA sobre PostgreSQL/H2.
- **Seguridad** (Unidad 2): Spring Security protegiendo tanto las vistas como la API.

!!! tip "Buena práctica"
    Aunque el despliegue sea monolítico, **organiza el código como si algún día pudieras separarlo**: evita que un controlador acceda directamente al repositorio saltándose el service, y evita lógica de negocio dentro de las plantillas Thymeleaf.

## ✅ Autoevaluación

- [ ] Puedo explicar con mis palabras qué significa que una app sea "monolítica".
- [ ] Puedo nombrar las tres capas típicas de un monolito Spring Boot.
- [ ] Sé mencionar al menos una ventaja y un riesgo de usar un monolito frente a microservicios.
