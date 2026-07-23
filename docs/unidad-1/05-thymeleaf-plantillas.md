# 5. Sistema de plantillas: Thymeleaf

## 🎯 Objetivos de aprendizaje

- Configurar Thymeleaf como motor de vistas en Spring Boot.
- Usar los atributos `th:text`, `th:if`, `th:each` y `th:field` en plantillas HTML.
- Renderizar el listado y el formulario de tareas de TaskFlow.

## 📖 ¿Qué es Thymeleaf?

**Thymeleaf** es un motor de plantillas para Java que genera HTML del lado del servidor. Su ventaja principal frente a otros motores: sus archivos `.html` son **HTML válido** — se pueden abrir directamente en el navegador como maqueta estática, y Thymeleaf los "completa" con datos reales cuando el servidor los procesa.

Spring Boot lo autoconfigura al detectar la dependencia `spring-boot-starter-thymeleaf`: cualquier plantilla en `src/main/resources/templates/` queda disponible para ser devuelta desde un controlador.

## 🧵 Sintaxis básica `th:*`

```html title="src/main/resources/templates/tareas/listado.html"
<!DOCTYPE html>
<html lang="es" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="'TaskFlow · Tareas'">TaskFlow</title>
</head>
<body>
    <h1>Mis tareas</h1>

    <!-- th:if / th:unless: condicionales -->
    <p th:if="${tareas.isEmpty()}">Aún no tienes tareas. ¡Crea la primera!</p>

    <table th:unless="${tareas.isEmpty()}">
        <thead>
            <tr><th>Título</th><th>Estado</th><th>Acciones</th></tr>
        </thead>
        <tbody>
            <!-- th:each: iteración sobre la lista del Model -->
            <tr th:each="tarea : ${tareas}">
                <td th:text="${tarea.title}">Título de ejemplo</td>
                <td th:text="${tarea.completed} ? 'Hecha ✅' : 'Pendiente ⏳'">Estado</td>
                <td>
                    <!-- th:href: construye la URL con variables -->
                    <a th:href="@{/tareas/{id}/editar(id=${tarea.id})}">Editar</a>
                </td>
            </tr>
        </tbody>
    </table>

    <a th:href="@{/tareas/nueva}">+ Nueva tarea</a>
</body>
</html>
```

| Atributo | Uso |
|---|---|
| `th:text` | Escribe el texto de un elemento (equivalente seguro a interpolar una variable) |
| `th:if` / `th:unless` | Renderiza el elemento solo si la condición es verdadera / falsa |
| `th:each` | Repite el elemento por cada ítem de una colección |
| `th:href` / `th:action` | Construye URLs, resolviendo variables con `@{...}` |
| `th:field` | Enlaza un `input` de formulario a una propiedad de un objeto (`*{...}`) |
| `th:object` | Define el objeto de formulario sobre el que operan los `th:field` |

## 📝 Formulario con `th:object` y `th:field`

```html title="src/main/resources/templates/tareas/formulario.html"
<form th:action="@{/tareas}" th:object="${tarea}" method="post">
    <input type="hidden" th:field="*{id}" />

    <label>Título</label>
    <input type="text" th:field="*{title}" required />

    <label>Descripción</label>
    <textarea th:field="*{description}"></textarea>

    <label>
        <input type="checkbox" th:field="*{completed}" /> Completada
    </label>

    <button type="submit">Guardar</button>
</form>
```

`th:object="${tarea}"` indica que este formulario edita el objeto `tarea` puesto en el `Model` por el controlador; cada `th:field="*{propiedad}"` lo enlaza a un campo específico (equivalente a `name`, `id` y `value` combinados).

## 🎨 Recursos estáticos

Thymeleaf convive con los recursos estáticos que Spring Boot sirve automáticamente desde `src/main/resources/static/`:

```text
src/main/resources/
├── templates/          # Plantillas Thymeleaf (.html)
│   └── tareas/
│       ├── listado.html
│       └── formulario.html
└── static/              # CSS, JS, imágenes servidos tal cual
    ├── css/estilos.css
    └── js/app.js
```

```html
<link rel="stylesheet" th:href="@{/css/estilos.css}">
```

!!! tip "Buena práctica"
    Usa siempre `@{...}` (expresión de URL de Thymeleaf) en lugar de rutas escritas a mano (`href="/css/estilos.css"`). `@{}` respeta automáticamente el *context path* de la aplicación si este cambia.

!!! warning "Error común"
    Si tu plantilla muestra literalmente `${tarea.title}` en el navegador en lugar del valor, casi siempre es porque **falta el atributo `th:text`** (escribiste `${tarea.title}` directo en el HTML sin ningún `th:*` que lo procese) o porque el nombre no coincide con el atributo añadido al `Model` en el controlador.

## ✅ Autoevaluación

- [ ] Puedo listar tareas con `th:each` y mostrar un mensaje alternativo con `th:if`.
- [ ] Sé construir un formulario enlazado a un objeto con `th:object` y `th:field`.
- [ ] Entiendo la diferencia entre `templates/` (Thymeleaf) y `static/` (recursos crudos).
