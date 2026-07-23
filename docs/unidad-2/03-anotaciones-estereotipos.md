# 3. Anotaciones y estereotipos de Spring

## 🎯 Objetivos de aprendizaje

- Diferenciar `@Component`, `@Service`, `@Repository` y `@Bean`.
- Explicar qué comportamiento adicional añade `@Repository` frente a `@Component`.
- Usar `@Configuration` + `@Bean` para registrar objetos que no controlas (librerías externas).

## 📖 Los estereotipos de Spring

Todos derivan de `@Component` — son la forma en que le dices a Spring "esta clase es un bean, gestiónala tú":

``` mermaid
flowchart TB
    Component["@Component<br/>(estereotipo genérico)"]
    Service["@Service"]
    Repository["@Repository"]
    Controller["@Controller"]
    RestController["@RestController"]

    Component --> Service
    Component --> Repository
    Component --> Controller
    Controller --> RestController
```

| Anotación | Capa | Comportamiento extra |
|---|---|---|
| `@Component` | Genérica | Ninguno — marca la clase como bean |
| `@Service` | Lógica de negocio | Semántico (documenta intención); sin comportamiento técnico adicional |
| `@Repository` | Acceso a datos | Traduce excepciones específicas de la BD a `DataAccessException` de Spring |
| `@Controller` | Presentación (vistas) | Habilita resolución de vistas |
| `@RestController` | Presentación (API) | `@Controller` + `@ResponseBody` en todos los métodos |

```java title="TaskRepository.java"
package com.taskflow.repository;

import com.taskflow.model.Task;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository // opcional en interfaces JpaRepository (Spring Data ya las detecta), pero explícita = más clara
public interface TaskRepository extends JpaRepository<Task, Long> {
}
```

!!! note "¿Por qué usar el estereotipo correcto y no siempre `@Component`?"
    Técnicamente `@Component` funcionaría en cualquier capa — Spring no distingue funcionalmente entre `@Service` y `@Component` en la mayoría de los casos. Pero usar el estereotipo semánticamente correcto **documenta la arquitectura en el propio código**: cualquier persona que lea `@Repository` sabe inmediatamente que esa clase toca la base de datos, sin necesidad de leer su implementación.

## 🏗️ `@Configuration` + `@Bean`: para lo que no controlas

Cuando necesitas registrar un bean de una **clase de terceros** (que no puedes anotar directamente porque no es tuya), usas `@Bean` dentro de una clase `@Configuration`:

```java title="AppConfig.java"
package com.taskflow.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class AppConfig {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate(); // clase de Spring, no tuya — no puedes ponerle @Component
    }

    @Bean
    public java.time.Clock clock() {
        return java.time.Clock.systemDefaultZone(); // útil para testear fechas de forma controlada
    }
}
```

Ese mismo patrón se usa para `PasswordEncoder` (ver [Seguridad con Spring Security](seguridad-spring-security.md)) y para el `OpenAPI` de Swagger (ver [subtema 5](05-swagger-openapi.md)).

## 🧩 Resumen de decisión

| ¿Qué necesitas registrar? | Usa |
|---|---|
| Una clase tuya con lógica de negocio | `@Service` |
| Una clase tuya que accede a la BD | `@Repository` |
| Una clase tuya que maneja peticiones web | `@Controller` / `@RestController` |
| Una clase tuya de propósito general (mapper, validador) | `@Component` |
| Un objeto de una librería externa | `@Bean` dentro de `@Configuration` |

## ✅ Autoevaluación

- [ ] Sé explicar qué hace `@Repository` que no hace un `@Component` genérico.
- [ ] Puedo decidir entre anotar una clase directamente o registrarla con `@Bean`.
- [ ] Entiendo por qué los estereotipos correctos mejoran la legibilidad del proyecto.
