# 3. Gestión de dependencias y paquetes (Maven + Spring Initializr)

## 🎯 Objetivos de aprendizaje

- Explicar para qué sirve un gestor de dependencias como Maven.
- Generar un proyecto Spring Boot con Spring Initializr.
- Leer e interpretar un `pom.xml`, identificando los *starters* de Spring Boot.

## 📖 ¿Por qué necesitamos un gestor de dependencias?

Una app Spring usa decenas de librerías (el propio Spring, Thymeleaf, el driver de la base de datos, JSON, testing…). Descargarlas y versionarlas a mano sería inmanejable. **Maven** resuelve esto: describes *qué* necesitas en un archivo `pom.xml` (Project Object Model) y Maven descarga, versiona y empaqueta todo por ti.

!!! note "Maven en este curso"
    Usaremos **Maven** de forma consistente en todo el manual. Gradle es una alternativa válida (y más rápida en proyectos grandes), pero para mantener la consistencia de los ejemplos y comandos, todo el curso asume Maven.

## 🚀 Generando el proyecto con Spring Initializr

[Spring Initializr](https://start.spring.io) es la herramienta oficial para arrancar un proyecto Spring Boot con la configuración base ya lista.

!!! example "Configuración para TaskFlow"
    | Campo | Valor |
    |---|---|
    | Project | Maven |
    | Language | Java |
    | Spring Boot | Última versión estable 3.x |
    | Group | `com.taskflow` |
    | Artifact | `taskflow` |
    | Packaging | Jar |
    | Java | 17 |
    | Dependencies (Unidad 1) | `Spring Web`, `Thymeleaf`, `Spring Boot DevTools` |

    Más adelante, en la Unidad 2, añadiremos `Spring Data JPA`, `H2/PostgreSQL Driver`, `Validation`, `Spring Security` y `springdoc-openapi`.

## 📄 Anatomía del `pom.xml`

```xml title="pom.xml"
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
    </parent>

    <groupId>com.taskflow</groupId>
    <artifactId>taskflow</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>taskflow</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Controladores, DispatcherServlet, servidor Tomcat embebido -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Motor de plantillas Thymeleaf -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>

        <!-- Recarga automática en desarrollo -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

        <!-- Pruebas -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## 📦 ¿Qué es un *starter*?

Los `spring-boot-starter-*` son paquetes que agrupan **todas las dependencias transitivas necesarias** para una funcionalidad. Por ejemplo, `spring-boot-starter-web` trae de una sola vez: Spring MVC, Jackson (JSON), validación básica y un servidor Tomcat embebido.

| Starter | Para qué sirve | ¿Cuándo lo usamos? |
|---|---|---|
| `spring-boot-starter-web` | Controladores MVC/REST + servidor embebido | Unidad 1 |
| `spring-boot-starter-thymeleaf` | Motor de plantillas | Unidad 1 |
| `spring-boot-starter-data-jpa` | ORM con Hibernate | Unidad 2 |
| `spring-boot-starter-validation` | Validación de DTOs (`@Valid`) | Unidad 2 |
| `spring-boot-starter-security` | Autenticación/autorización | Unidad 2 |
| `springdoc-openapi-starter-webmvc-ui` | Documentación Swagger/OpenAPI | Unidad 2 |

## 🖥️ Comandos Maven esenciales

```bash
# Compilar y descargar dependencias
mvn clean install

# Ejecutar la aplicación
mvn spring-boot:run

# Ejecutar solo las pruebas
mvn test
```

!!! warning "Error común"
    Si al ejecutar `mvn spring-boot:run` obtienes `Port 8080 was already in use`, significa que ya tienes otra instancia de TaskFlow corriendo (o algún otro proceso usando el puerto). Detén el proceso anterior o cambia el puerto en `application.properties` con `server.port=8081`.

## ✅ Autoevaluación

- [ ] Puedo generar un proyecto Spring Boot desde Spring Initializr con las dependencias correctas.
- [ ] Sé identificar en un `pom.xml` cuáles líneas corresponden a *starters* de Spring Boot.
- [ ] Puedo ejecutar la aplicación desde la terminal con Maven.
