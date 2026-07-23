# 7. Integración con bases de datos vía ORM (Spring Data JPA + Hibernate)

## 🎯 Objetivos de aprendizaje

- Modelar relaciones `@ManyToOne`/`@OneToMany` entre `Task` y `User`.
- Escribir *query methods* derivados del nombre y consultas con `@Query`.
- Configurar una base de datos relacional real (PostgreSQL) para producción.

## 📖 De H2 a un modelo relacional real

En la Unidad 1 usamos una única entidad `Task`. Ahora TaskFlow necesita **usuarios propietarios de tareas**, para poder aplicar seguridad y control de acceso por usuario/rol en el siguiente capítulo.

``` mermaid
erDiagram
    USER ||--o{ TASK : posee
    USER }o--o{ ROLE : tiene

    USER {
        Long id
        string username
        string password
        string email
    }
    TASK {
        Long id
        string title
        string description
        boolean completed
        Long user_id
    }
    ROLE {
        Long id
        string name
    }
```

## 🧱 Entidades con relación `@ManyToOne` / `@OneToMany`

```java title="User.java"
package com.taskflow.model;

import jakarta.persistence.*;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String username;

    @Column(nullable = false)
    private String password; // siempre almacenada como hash BCrypt, ver capítulo de seguridad

    @Column(unique = true, nullable = false)
    private String email;

    @OneToMany(mappedBy = "owner", cascade = CascadeType.ALL, orphanRemoval = true)
    private Set<Task> tasks = new HashSet<>();

    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles = new HashSet<>();

    // Getters y setters
}
```

```java title="Role.java"
package com.taskflow.model;

import jakarta.persistence.*;

@Entity
@Table(name = "roles")
public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String name; // "ROLE_USER", "ROLE_ADMIN"

    // Getters y setters
}
```

```java title="Task.java (actualizada con relación al dueño)"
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

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User owner;

    // Getters y setters
}
```

!!! tip "`FetchType.LAZY` por defecto en `@ManyToOne`... casi"
    En JPA, `@ManyToOne` es `EAGER` por defecto, pero en la práctica **casi siempre conviene forzarlo a `LAZY`** (como en el ejemplo) para evitar cargar entidades relacionadas que no necesitas en cada consulta, lo que puede degradar el rendimiento a medida que el proyecto crece.

## 🔍 *Query methods* derivados y `@Query`

Spring Data JPA genera la consulta automáticamente a partir del **nombre del método**, siguiendo una convención:

```java title="TaskRepository.java"
package com.taskflow.repository;

import com.taskflow.model.Task;
import com.taskflow.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;

public interface TaskRepository extends JpaRepository<Task, Long> {

    // Query method derivado: Spring traduce el nombre a SQL automáticamente
    List<Task> findByOwner(User owner);

    List<Task> findByOwnerAndCompletedFalse(User owner);

    List<Task> findByTitleContainingIgnoreCase(String texto);

    // Consulta JPQL explícita, útil cuando el nombre derivado sería muy largo
    @Query("SELECT t FROM Task t WHERE t.owner.username = :username AND t.completed = false")
    List<Task> buscarPendientesPorUsuario(@Param("username") String username);
}
```

```java title="UserRepository.java"
package com.taskflow.repository;

import com.taskflow.model.User;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username); // usado por Spring Security, ver capítulo siguiente
}
```

| Prefijo del método | SQL generado (resumen) |
|---|---|
| `findBy` | `SELECT ... WHERE ...` |
| `countBy` | `SELECT COUNT(*) WHERE ...` |
| `existsBy` | `SELECT EXISTS(...)` |
| `deleteBy` | `DELETE FROM ... WHERE ...` |

## ⚙️ Base de datos real: PostgreSQL

=== "application.properties"
    ```properties title="src/main/resources/application-prod.properties"
    spring.datasource.url=jdbc:postgresql://localhost:5432/taskflow
    spring.datasource.username=taskflow_user
    spring.datasource.password=${DB_PASSWORD}
    spring.datasource.driver-class-name=org.postgresql.Driver

    spring.jpa.hibernate.ddl-auto=validate
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
    ```

=== "application.yml"
    ```yaml title="src/main/resources/application-prod.yml"
    spring:
      datasource:
        url: jdbc:postgresql://localhost:5432/taskflow
        username: taskflow_user
        password: ${DB_PASSWORD}
        driver-class-name: org.postgresql.Driver
      jpa:
        hibernate:
          ddl-auto: validate
        properties:
          hibernate:
            dialect: org.hibernate.dialect.PostgreSQLDialect
    ```

```xml title="pom.xml"
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

!!! danger "`ddl-auto=update` en producción"
    `update` (útil en desarrollo) puede alterar el esquema de forma impredecible en producción. Usa `validate` (falla si el esquema no coincide con las entidades) junto con una herramienta de migraciones versionadas como **Flyway** o **Liquibase** para cambios controlados de esquema.

## ✅ Autoevaluación

- [ ] Puedo modelar una relación `@OneToMany`/`@ManyToOne` entre dos entidades.
- [ ] Sé escribir un *query method* derivado y una consulta `@Query` en JPQL.
- [ ] Explico por qué `ddl-auto=update` es riesgoso en producción.
