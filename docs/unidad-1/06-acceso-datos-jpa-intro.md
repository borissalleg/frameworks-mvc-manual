# 6. Acceso a bases de datos: introducción a Spring Data JPA

## 🎯 Objetivos de aprendizaje

- Explicar qué resuelve un ORM y qué es Spring Data JPA a alto nivel.
- Configurar una base de datos H2 en memoria para desarrollo.
- Crear una entidad y un repositorio mínimo para persistir tareas.

!!! note "Profundizaremos más adelante"
    Este subtema es una **introducción**. El ORM completo (relaciones `@OneToMany`/`@ManyToOne`, consultas derivadas, etc.) se cubre a fondo en la Unidad 2, subtema [ORM con Spring Data JPA](../unidad-2/07-orm-spring-data-jpa.md). Aquí solo necesitas lo mínimo para que el MVP del Entregable 2 persista datos reales en vez de una lista en memoria.

## 📖 ¿Qué es un ORM?

Un **ORM** (*Object-Relational Mapping*) traduce entre objetos Java y filas de una tabla relacional, evitando que escribas SQL a mano para las operaciones básicas. **Spring Data JPA** es la capa de Spring sobre **Hibernate** (el ORM más usado en Java) que además genera automáticamente la implementación de tus repositorios.

``` mermaid
flowchart LR
    A["Task task = new Task(...)"] -->|repository.save| B[Spring Data JPA]
    B --> C[Hibernate]
    C -->|SQL: INSERT INTO tasks...| D[(Base de datos)]
```

## ⚙️ Configuración con H2 (desarrollo)

=== "application.properties"
    ```properties title="src/main/resources/application.properties"
    spring.datasource.url=jdbc:h2:mem:taskflow
    spring.datasource.driver-class-name=org.h2.Driver
    spring.datasource.username=sa
    spring.datasource.password=

    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true

    # Consola web de H2, útil para inspeccionar datos en desarrollo
    spring.h2.console.enabled=true
    spring.h2.console.path=/h2-console
    ```

=== "application.yml"
    ```yaml title="src/main/resources/application.yml"
    spring:
      datasource:
        url: jdbc:h2:mem:taskflow
        driver-class-name: org.h2.Driver
        username: sa
        password:
      jpa:
        hibernate:
          ddl-auto: update
        show-sql: true
      h2:
        console:
          enabled: true
          path: /h2-console
    ```

Dependencias necesarias en el `pom.xml`:

```xml title="pom.xml"
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

## 🧱 Entidad y repositorio mínimos

```java title="Task.java"
package com.taskflow.model;

import jakarta.persistence.*;

@Entity
@Table(name = "tasks")
public class Task {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    private String description;

    private boolean completed = false;

    // Getters y setters omitidos por brevedad
}
```

```java title="TaskRepository.java"
package com.taskflow.repository;

import com.taskflow.model.Task;
import org.springframework.data.jpa.repository.JpaRepository;

// JpaRepository ya provee save(), findAll(), findById(), deleteById()...
public interface TaskRepository extends JpaRepository<Task, Long> {
}
```

```java title="TaskService.java"
package com.taskflow.service;

import com.taskflow.model.Task;
import com.taskflow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class TaskService {

    private final TaskRepository taskRepository;

    public TaskService(TaskRepository taskRepository) {
        this.taskRepository = taskRepository;
    }

    public List<Task> obtenerTodas() {
        return taskRepository.findAll();
    }

    public Task guardar(Task tarea) {
        return taskRepository.save(tarea);
    }
}
```

Con solo esto, `TaskController` (subtema 4) ya persiste tareas reales sin escribir una sola línea de SQL.

!!! danger "H2 en memoria no es para producción"
    `jdbc:h2:mem:taskflow` **pierde todos los datos al reiniciar la aplicación**. Es perfecta para desarrollo y pruebas rápidas. Para el proyecto integrador usarás PostgreSQL o MySQL con datos persistentes reales.

## ✅ Autoevaluación

- [ ] Puedo explicar en una frase qué hace un ORM.
- [ ] Sé configurar H2 en `application.properties`.
- [ ] Puedo crear una entidad `@Entity` y un repositorio `JpaRepository` mínimos.
