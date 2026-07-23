# 👋 Bienvenido al curso Frameworks MVC

Este manual es tu guía de acompañamiento en la asignatura **Frameworks MVC**, una electiva del sexto semestre del programa **Tecnología en Desarrollo de Software**. Aquí aprenderás a construir aplicaciones web modernas usando el patrón **Modelo-Vista-Controlador (MVC)** con el ecosistema **Java + Spring**.

!!! quote "Resultado de aprendizaje de la asignatura"
    *"Construye aplicaciones web modernas utilizando frameworks Modelo-Vista-Controlador (MVC)."*

## 🎯 Objetivos del curso

Al finalizar esta asignatura serás capaz de:

- Explicar la arquitectura monolítica y el patrón MVC, y reconocer cómo Spring los implementa internamente.
- Configurar un entorno de desarrollo profesional con Java, Maven y Spring Boot.
- Construir vistas dinámicas con **Thymeleaf** integradas a un backend Spring.
- Diseñar y exponer **APIs RESTful** documentadas con **Swagger/OpenAPI**.
- Persistir información en una base de datos relacional usando **Spring Data JPA**.
- Proteger una aplicación con **Spring Security**: autenticación, autorización por roles y tokens **JWT**.
- Integrar todo lo anterior en un **proyecto monolítico completo**: vistas + API + persistencia + seguridad.

## 🗺️ Mapa de contenidos

``` mermaid
mindmap
  root((Frameworks MVC))
    Unidad 1 · Fundamentos
      Arquitectura monolítica
      Patrón MVC en Spring
      Maven y Spring Boot
      Enrutamiento
      Thymeleaf
      Estructura del proyecto
    Unidad 2 · App Monolítica MVC
      API RESTful
      Inyección de dependencias
      Swagger / OpenAPI
      Thymeleaf avanzado
      Spring Data JPA
      Spring Security
        Autenticación
        Autorización RBAC
        JWT
    Proyecto Integrador
```

Este mapa se recorre en dos grandes unidades:

| Unidad | Enfoque | Entregables |
|---|---|---|
| **Unidad 1** — Conceptos y Fundamentos | Arquitectura, MVC, Maven, Thymeleaf, estructura de un proyecto Spring Boot | Entregable 1 (20%), Entregable 2 (25%) |
| **Unidad 2** — Aplicación Monolítica MVC | API REST, ORM, Swagger, Spring Security (auth + JWT) | Entregable 3 (25%), Entregable 4 (30%) |
| **Cierre** | Proyecto Integrador | Aplicación completa: vistas + API + persistencia + seguridad |

## 🧩 El proyecto guía: TaskFlow

A lo largo de todo el manual construiremos **el mismo proyecto**, para que puedas ver cómo evoluciona una aplicación real unidad tras unidad: **TaskFlow**, una aplicación de gestión de tareas (*to-do list* colaborativo) con:

- Vistas web renderizadas con Thymeleaf (Unidad 1).
- Una API RESTful documentada con Swagger (Unidad 2).
- Persistencia de tareas y usuarios con Spring Data JPA (Unidad 2).
- Autenticación y control de acceso por roles con Spring Security + JWT (Unidad 2).

!!! tip "¿Por qué un solo proyecto?"
    Trabajar sobre un mismo dominio (tareas, usuarios, roles) te permite enfocarte en **el framework**, no en reaprender un dominio de negocio distinto en cada clase. Todo el código de los capítulos es compatible entre sí: puedes clonar el repositorio de una unidad y continuar en la siguiente.

## ✅ Requisitos previos

**Saberes previos:**

- Ingeniería de Software (ciclo de vida, requisitos, patrones básicos).
- Ingeniería Web (HTTP, HTML/CSS, cliente-servidor).

**Prerrequisito de programa:** Bases de Datos (modelo relacional, SQL básico).

**Entorno técnico** que necesitas instalar antes de la Unidad 1 (ver [Entregable 1](unidad-1/entregable-1-entorno.md) para la guía paso a paso):

- ☕ **JDK 17** o superior (LTS recomendado).
- 🧰 **Maven 3.9+** (usaremos Maven como gestor de dependencias en todo el curso).
- 💻 Un IDE: **IntelliJ IDEA** (Community o Ultimate) o **VS Code** con el *Extension Pack for Java*.
- 🌐 **Postman** (o Insomnia) para probar endpoints.
- 🗄️ **PostgreSQL** o **MySQL** (usaremos también **H2** en memoria para pruebas rápidas).
- 🔧 **Git** para el control de versiones de tus entregas.

!!! note "¿Maven o Gradle?"
    Este manual usa **Maven** de forma consistente en todos los ejemplos, por ser el gestor de dependencias que genera **Spring Initializr** por defecto y el más usado en entornos académicos y empresariales con Spring. Si tu IDE lo permite, puedes explorar Gradle por tu cuenta, pero **todos los `pom.xml` y comandos de este manual asumen Maven**.

## 📖 Cómo usar este manual

- Cada capítulo abre con una lista de **🎯 Objetivos de aprendizaje** y cierra con una **✅ Autoevaluación**. No avances de capítulo sin poder responder esos puntos.
- El código Java/Spring está siempre comentado y con el nombre del archivo en el título del bloque, así:

```java title="TaskController.java"
@Controller
public class TaskController {
    // ...
}
```

- Los recuadros de color te avisan de cosas importantes:

!!! note "Nota"
    Aclaraciones conceptuales o contexto adicional.

!!! tip "Buena práctica"
    Recomendaciones que usarás en proyectos reales.

!!! warning "Atención"
    Errores comunes o puntos donde los estudiantes suelen trabarse.

!!! danger "Riesgo de seguridad"
    Prácticas inseguras que **nunca** debes llevar a producción.

!!! example "Ejemplo práctico"
    Ejercicios guiados paso a paso.

- Usa las **pestañas** (tabs) para comparar alternativas de configuración, por ejemplo `application.properties` vs `application.yml`.
- Sigue el orden Unidad 1 → Unidad 2 → Proyecto Integrador: cada entregable depende del código construido en el capítulo anterior.

## 🛠️ Estructura de este manual

```text
docs/
├── index.md                                   # Esta portada
├── unidad-1/                                  # Fundamentos y MVP con Thymeleaf
├── unidad-2/                                  # API REST, ORM y Spring Security
├── proyecto-integrador.md                     # Especificación y rúbrica final
└── recursos.md                                # Glosario y bibliografía
```

¿Listo? Comienza por la [Unidad 1 — Conceptos y Fundamentos](unidad-1/index.md). 🚀
