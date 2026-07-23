# 8. Integración de frontend y backend en una sola aplicación

## 🎯 Objetivos de aprendizaje

- Explicar cómo un monolito Thymeleaf sirve HTML, CSS y JS desde el mismo servidor.
- Incorporar Bootstrap (o CSS propio) y JavaScript en las vistas de TaskFlow.
- Comprender los fragmentos de Thymeleaf como forma de reutilizar layout.

## 📖 Un solo servidor, todo el frontend

En este monolito **no hay un frontend separado** (React, Angular, etc.) — Spring Boot sirve HTML ya renderizado (Thymeleaf) junto con CSS/JS estáticos desde el mismo proceso y puerto. Esto simplifica enormemente el despliegue: **un solo `.jar`** contiene todo.

``` mermaid
flowchart LR
    subgraph Servidor["Spring Boot (puerto 8080)"]
        T[Thymeleaf<br/>genera HTML]
        S["/static<br/>CSS, JS, imágenes"]
    end
    Nav[Navegador] -->|GET /tareas| T
    Nav -->|GET /css/estilos.css| S
    Nav -->|GET /js/app.js| S
```

!!! note "Esto cambiará parcialmente en la Unidad 2"
    Cuando agreguemos la **API RESTful** (Unidad 2), TaskFlow seguirá siendo un monolito, pero expondrá **dos superficies**: vistas Thymeleaf para humanos y endpoints JSON para clientes programáticos (apps móviles, Postman, un futuro frontend SPA). Ambas conviven en el mismo proyecto.

## 🎨 Incorporando Bootstrap

```html title="src/main/resources/templates/layout/base.html"
<!DOCTYPE html>
<html lang="es" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="${titulo} + ' · TaskFlow'">TaskFlow</title>
    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet">
    <link rel="stylesheet" th:href="@{/css/estilos.css}">
</head>
<body class="container py-4">
    <nav class="navbar navbar-light bg-light mb-4 px-3 rounded">
        <a class="navbar-brand" th:href="@{/tareas}">📋 TaskFlow</a>
    </nav>

    <div th:replace="${contenido}">
        <!-- Contenido específico de cada página, ver subtema 6 (Unidad 2) sobre fragmentos -->
    </div>

    <script th:src="@{/js/app.js}"></script>
</body>
</html>
```

!!! tip "Buena práctica"
    Puedes servir Bootstrap desde un CDN (como arriba, más simple para el curso) o descargarlo dentro de `static/vendor/` si necesitas que la app funcione **sin conexión a internet**. Para entornos de examen o demo offline, prefiere la segunda opción.

## 🧠 JavaScript ligero para interactividad

Para pequeñas mejoras de experiencia (confirmar antes de eliminar, validar un campo) basta JavaScript plano, sin frameworks de frontend:

```js title="src/main/resources/static/js/app.js"
document.addEventListener("DOMContentLoaded", () => {
    document.querySelectorAll("form.form-eliminar").forEach((form) => {
        form.addEventListener("submit", (evento) => {
            const confirmar = window.confirm("¿Eliminar esta tarea?");
            if (!confirmar) evento.preventDefault();
        });
    });
});
```

```html
<form class="form-eliminar" th:action="@{/tareas/{id}/eliminar(id=${tarea.id})}" method="post">
    <button type="submit" class="btn btn-sm btn-danger">Eliminar</button>
</form>
```

## 🧵 Fragmentos reutilizables (adelanto)

Repetir cabecera y pie en cada plantilla no escala. Thymeleaf resuelve esto con `th:fragment` / `th:replace`, que veremos con más detalle en [Thymeleaf avanzado](../unidad-2/06-thymeleaf-avanzado.md):

```html title="src/main/resources/templates/fragmentos/navbar.html"
<nav th:fragment="navbar" class="navbar navbar-light bg-light">
    <a class="navbar-brand" th:href="@{/tareas}">📋 TaskFlow</a>
</nav>
```

```html
<div th:replace="~{fragmentos/navbar :: navbar}"></div>
```

## ✅ Autoevaluación

- [ ] Explico por qué el frontend y el backend viven en el mismo proceso en este monolito.
- [ ] Puedo enlazar Bootstrap y un archivo CSS/JS propio desde una plantilla Thymeleaf.
- [ ] Sé para qué sirve `th:replace` a nivel introductorio (sin necesitar aún el detalle completo de fragmentos).
