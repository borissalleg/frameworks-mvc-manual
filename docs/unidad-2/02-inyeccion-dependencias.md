# 2. Inyección de dependencias e inversión de control

## 🎯 Objetivos de aprendizaje

- Explicar el principio de Inversión de Control (IoC) y cómo lo implementa el contenedor de Spring.
- Aplicar inyección por constructor como forma preferida de inyección de dependencias.
- Reconocer los problemas de la inyección por campo (`@Autowired` en atributos).

## 📖 ¿Qué es la Inversión de Control?

Sin IoC, una clase crea sus propias dependencias:

```java
public class TaskService {
    private TaskRepository taskRepository = new TaskRepositoryImpl(); // acoplamiento fuerte
}
```

Con IoC, el **contenedor de Spring** crea y entrega las dependencias — la clase solo declara *qué* necesita, no *cómo* obtenerlo:

```java
public class TaskService {
    private final TaskRepository taskRepository;

    public TaskService(TaskRepository taskRepository) { // Spring lo inyecta
        this.taskRepository = taskRepository;
    }
}
```

Este cambio de responsabilidad — de "la clase crea sus dependencias" a "algo externo se las entrega" — es la **Inversión de Control**. La **Inyección de Dependencias (DI)** es la técnica concreta que Spring usa para lograrlo.

``` mermaid
flowchart LR
    subgraph "Contenedor IoC de Spring (ApplicationContext)"
        R[TaskRepository bean]
        S[TaskService bean]
        C[TaskController bean]
    end
    R -->|inyectado en| S
    S -->|inyectado en| C
```

## 🧩 Las tres formas de inyección

=== "Por constructor (recomendada)"
    ```java title="TaskService.java"
    @Service
    public class TaskService {

        private final TaskRepository taskRepository;

        public TaskService(TaskRepository taskRepository) {
            this.taskRepository = taskRepository;
        }
    }
    ```
    Ventajas: permite `final` (inmutabilidad), hace explícitas las dependencias obligatorias, y facilita las pruebas unitarias (puedes pasar mocks directo al constructor sin Spring).

=== "Por setter"
    ```java title="TaskService.java"
    @Service
    public class TaskService {

        private TaskRepository taskRepository;

        @Autowired
        public void setTaskRepository(TaskRepository taskRepository) {
            this.taskRepository = taskRepository;
        }
    }
    ```
    Útil solo para dependencias **opcionales** que pueden cambiar después de construir el objeto.

=== "Por campo (evitar)"
    ```java title="TaskService.java"
    @Service
    public class TaskService {

        @Autowired
        private TaskRepository taskRepository; // difícil de testear, oculta dependencias
    }
    ```

!!! warning "Por qué evitamos `@Autowired` en campos"
    La inyección por campo oculta las dependencias reales de la clase (no aparecen en ningún constructor), impide declarar el campo como `final`, y obliga a usar reflection o un contexto de Spring completo para escribir pruebas unitarias. Desde Spring 4.3, si una clase tiene **un solo constructor**, ni siquiera necesitas escribir `@Autowired` explícitamente — Spring lo detecta automáticamente.

```java title="TaskController.java — inyección múltiple por constructor"
@RestController
@RequestMapping("/api/tareas")
public class TaskApiController {

    private final TaskService taskService;
    private final TaskMapper taskMapper; // otra dependencia, mismo patrón

    public TaskApiController(TaskService taskService, TaskMapper taskMapper) {
        this.taskService = taskService;
        this.taskMapper = taskMapper;
    }
}
```

## 🔄 Ciclo de vida de un bean

1. Spring escanea los paquetes (`@ComponentScan`, activado por `@SpringBootApplication`).
2. Encuentra clases anotadas con `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`, o métodos `@Bean` dentro de clases `@Configuration`.
3. Crea una instancia (**bean**) de cada una y resuelve sus dependencias mirando los constructores.
4. Registra los beans en el **`ApplicationContext`** (el contenedor IoC).
5. Los inyecta donde se necesiten.

Por defecto, cada bean es un **singleton**: existe una sola instancia compartida en toda la aplicación.

!!! tip "Buena práctica"
    Si una clase tiene 5 o más dependencias inyectadas por constructor, probablemente está haciendo demasiadas cosas — es una señal para dividirla en servicios más pequeños y enfocados (principio de responsabilidad única).

## ✅ Autoevaluación

- [ ] Explico con mis palabras la diferencia entre IoC y DI.
- [ ] Sé por qué la inyección por constructor es la forma preferida en Spring moderno.
- [ ] Entiendo qué es un bean y qué significa que sea singleton por defecto.
