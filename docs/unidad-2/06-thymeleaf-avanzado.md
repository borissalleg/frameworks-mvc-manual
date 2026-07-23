# 6. Motor de plantillas Thymeleaf — nivel avanzado

## 🎯 Objetivos de aprendizaje

- Crear layouts reutilizables con `th:fragment`, `th:insert` y `th:replace`.
- Aplicar condicionales e iteración avanzada (`th:switch`, `#lists`, `#numbers`).
- Mostrar/ocultar elementos de la interfaz según el rol del usuario autenticado.

## 📖 Fragmentos y layouts

Un **fragmento** es una porción de plantilla reutilizable, definida con `th:fragment` e incluida en otras vistas con `th:insert` o `th:replace`.

```html title="src/main/resources/templates/fragmentos/layout.html"
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <th:block th:fragment="cabecera(titulo)">
        <meta charset="UTF-8">
        <title th:text="${titulo} + ' · TaskFlow'">TaskFlow</title>
        <link rel="stylesheet" th:href="@{/css/estilos.css}">
    </th:block>
</head>
<body>
    <nav th:fragment="navbar" class="navbar">
        <a th:href="@{/tareas}">📋 TaskFlow</a>
        <!-- sec:authorize se explica en el capítulo de seguridad -->
        <span sec:authorize="hasRole('ADMIN')">👑 Panel admin</span>
    </nav>

    <footer th:fragment="pie">
        <p>&copy; 2026 TaskFlow — Curso Frameworks MVC</p>
    </footer>
</body>
</html>
```

```html title="src/main/resources/templates/tareas/listado.html"
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head th:replace="~{fragmentos/layout :: cabecera('Mis tareas')}"></head>
<body>
    <div th:replace="~{fragmentos/layout :: navbar}"></div>

    <h1>Mis tareas</h1>
    <!-- contenido específico de esta página -->

    <div th:replace="~{fragmentos/layout :: pie}"></div>
</body>
</html>
```

| Atributo | Diferencia |
|---|---|
| `th:insert` | Inserta el fragmento **dentro** del tag anfitrión (conserva el tag `<div>` que lo contiene) |
| `th:replace` | **Reemplaza** el tag anfitrión completo por el contenido del fragmento |

!!! tip "Buena práctica"
    Usa `th:replace` en la gran mayoría de los casos — es la opción más limpia porque no deja tags "envoltorio" innecesarios en el HTML final. Reserva `th:insert` para casos donde realmente necesitas conservar el elemento contenedor.

## 🔀 Condicionales avanzadas: `th:switch`

```html
<span th:switch="${tarea.prioridad}">
    <span th:case="'ALTA'" class="badge bg-danger">Alta 🔴</span>
    <span th:case="'MEDIA'" class="badge bg-warning">Media 🟡</span>
    <span th:case="*" class="badge bg-secondary">Baja ⚪</span>
</span>
```

## 🔁 Iteración con utilidades (`#lists`, `#numbers`)

```html
<p th:if="${#lists.isEmpty(tareas)}">No hay tareas registradas.</p>

<tr th:each="tarea, iter : ${tareas}" th:class="${iter.odd} ? 'fila-impar' : 'fila-par'">
    <td th:text="${iter.count}">1</td> <!-- número de fila -->
    <td th:text="${tarea.title}">Título</td>
    <td th:text="${#numbers.formatDecimal(tarea.horasEstimadas, 1, 1)}">0.0</td>
</tr>
```

La variable de estado `iter` (segundo parámetro de `th:each`) expone `index`, `count`, `odd`/`even`, `first`, `last` — muy útil para alternar estilos o numerar filas sin lógica adicional en el controlador.

## 🔐 Mostrando contenido según el rol (adelanto de seguridad)

Con la dependencia `thymeleaf-extras-springsecurity6` (se instala junto con Spring Security, ver [capítulo de seguridad](seguridad-spring-security.md)), puedes condicionar partes de la vista al rol del usuario autenticado:

```xml title="pom.xml"
<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity6</artifactId>
</dependency>
```

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
<body>
    <p sec:authorize="isAuthenticated()">
        Hola, <span sec:authentication="name">usuario</span> 👋
    </p>

    <a th:href="@{/tareas/nueva}" sec:authorize="hasAnyRole('USER','ADMIN')">+ Nueva tarea</a>

    <a th:href="@{/admin/usuarios}" sec:authorize="hasRole('ADMIN')">Gestionar usuarios</a>
</body>
</html>
```

!!! note "Esto es solo la capa visual"
    `sec:authorize` **oculta** botones y enlaces en la interfaz, pero **no reemplaza** la protección real de las rutas. Un usuario podría escribir la URL directamente en el navegador. La protección efectiva siempre va en el `SecurityFilterChain` del backend — ver [Autorización basada en roles](seguridad-spring-security.md#44-autorizacion-basada-en-roles-rbac).

## ✅ Autoevaluación

- [ ] Puedo crear un layout reutilizable con `th:fragment` y consumirlo con `th:replace`.
- [ ] Sé usar la variable de estado de `th:each` para numerar o alternar estilos de fila.
- [ ] Entiendo que `sec:authorize` es solo cosmético y debe combinarse con seguridad real en el backend.
