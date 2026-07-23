# 7. Estructura de carpetas y organización del código

## 🎯 Objetivos de aprendizaje

- Aplicar la organización de paquetes por capa (*layered package by feature*) estándar en Spring.
- Ubicar correctamente clases, plantillas y recursos dentro del árbol Maven.
- Justificar por qué esta organización facilita el mantenimiento del monolito.

## 📖 El árbol estándar de un proyecto Spring Boot (Maven)

```text
taskflow/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/taskflow/
    │   │       ├── TaskflowApplication.java   # clase con @SpringBootApplication
    │   │       ├── controller/                # @Controller / @RestController
    │   │       │   └── TaskController.java
    │   │       ├── service/                   # @Service — lógica de negocio
    │   │       │   └── TaskService.java
    │   │       ├── repository/                # @Repository — acceso a datos
    │   │       │   └── TaskRepository.java
    │   │       ├── model/                     # @Entity — entidades JPA
    │   │       │   └── Task.java
    │   │       ├── dto/                       # Data Transfer Objects (Unidad 2)
    │   │       ├── config/                    # @Configuration (seguridad, CORS, Swagger...)
    │   │       └── security/                  # Spring Security (Unidad 2)
    │   └── resources/
    │       ├── templates/                     # Vistas Thymeleaf
    │       │   └── tareas/
    │       ├── static/                        # CSS, JS, imágenes
    │       └── application.properties
    └── test/
        └── java/com/taskflow/                 # Pruebas JUnit
```

## 🧩 Por qué organizamos por capa

Cada paquete agrupa clases con la **misma responsabilidad técnica**, siguiendo el mismo espíritu del patrón MVC:

| Paquete | Responsabilidad | Anotaciones típicas |
|---|---|---|
| `controller` | Recibir peticiones HTTP, devolver vista o JSON | `@Controller`, `@RestController` |
| `service` | Reglas de negocio, orquestación de repositorios | `@Service` |
| `repository` | Acceso a la base de datos | `@Repository` (o interfaces `JpaRepository`) |
| `model` | Entidades persistentes (tablas) | `@Entity` |
| `dto` | Objetos de transferencia entre capas/API | *(POJOs planos)* |
| `config` | Configuración de beans, seguridad, CORS, Swagger | `@Configuration` |
| `security` | Filtros, `UserDetailsService`, JWT | `@Component`, `@Configuration` |

``` mermaid
flowchart TB
    Controller --> Service
    Service --> Repository
    Repository --> DB[(Base de datos)]
    Model["model (entidades)"] -.usado por.-> Service
    Model -.usado por.-> Repository
    DTO["dto"] -.usado por.-> Controller
```

!!! tip "Regla de dependencia"
    Las flechas de dependencia van **siempre hacia abajo**: un `controller` puede llamar a un `service`, un `service` puede llamar a un `repository` — pero **nunca al revés**, y un `controller` **nunca** debería inyectar un `repository` directamente.

!!! warning "Error común"
    Poner toda la lógica dentro del `Controller` "porque es más rápido" es la trampa más común al iniciar con Spring. A corto plazo funciona; a mediano plazo hace que las pruebas unitarias y el mantenimiento sean mucho más difíciles. Empieza bien desde el Entregable 2.

## 🏛️ La clase de arranque

```java title="TaskflowApplication.java"
package com.taskflow;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication // combina @Configuration + @EnableAutoConfiguration + @ComponentScan
public class TaskflowApplication {
    public static void main(String[] args) {
        SpringApplication.run(TaskflowApplication.class, args);
    }
}
```

`@SpringBootApplication` activa el **escaneo automático de componentes** (`@ComponentScan`) a partir del paquete donde vive esta clase (`com.taskflow`) hacia abajo — por eso todos los paquetes (`controller`, `service`, etc.) deben estar **dentro** de `com.taskflow`, nunca fuera.

## ✅ Autoevaluación

- [ ] Puedo ubicar correctamente una nueva clase `@Service` dentro del árbol de paquetes.
- [ ] Explico por qué un controlador no debe llamar directamente a un repositorio.
- [ ] Sé qué hace `@SpringBootApplication` y por qué la ubicación del paquete raíz importa.
