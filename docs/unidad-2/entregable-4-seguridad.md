# 📦 Entregable 4 — API RESTful con autenticación y control de acceso por roles

!!! example "Peso: 30% de la Unidad 2 — el entregable de mayor peso del curso"
    Evalúa tu dominio de Spring Security: autenticación en base de datos, autorización RBAC y JWT sobre la API construida en el Entregable 3.

## 🎯 Objetivo

Proteger la API RESTful de TaskFlow con **Spring Security**: registro y login de usuarios, autenticación stateless con JWT, y autorización basada en roles (`USER`/`ADMIN`).

## 📋 Requisitos funcionales

1. **Registro** (`POST /api/auth/registro`): crea un usuario con contraseña hasheada (BCrypt) y rol `USER` por defecto.
2. **Login** (`POST /api/auth/login`): valida credenciales y devuelve un JWT.
3. **Rutas protegidas:**
      - `GET /api/tareas`: requiere estar autenticado (`USER` o `ADMIN`); cada usuario ve **solo sus propias tareas**.
      - `POST /api/tareas`, `PUT /api/tareas/{id}`: requiere `USER` o `ADMIN`.
      - `DELETE /api/tareas/{id}`: requiere `ADMIN`.
      - `GET /api/admin/usuarios`: requiere `ADMIN`, lista todos los usuarios registrados.
4. Peticiones sin token válido a rutas protegidas deben responder `401 Unauthorized`.
5. Peticiones con token válido pero rol insuficiente deben responder `403 Forbidden`.

## 🧱 Requisitos técnicos (ver [capítulo de seguridad](seguridad-spring-security.md) para el detalle de cada punto)

- `CustomUserDetailsService` consultando la tabla `users` real.
- `PasswordEncoder` con `BCryptPasswordEncoder`.
- `SecurityFilterChain` con `SessionCreationPolicy.STATELESS`.
- `JwtService` para generar y validar tokens.
- `JwtAuthenticationFilter` registrado antes de `UsernamePasswordAuthenticationFilter`.
- Reglas de autorización combinando rutas (`hasRole`) y `@PreAuthorize` donde corresponda.
- CORS configurado explícitamente (no `*` abierto).
- CSRF desactivado únicamente para `/api/**`.

## 🛠️ Guía práctica paso a paso

1. Agrega las dependencias de Spring Security y JJWT al `pom.xml`.
2. Crea las entidades `User` y `Role` con relación `@ManyToMany` (ya modeladas en el subtema de ORM).
3. Implementa `CustomUserDetailsService`.
4. Configura `PasswordEncoder` como bean.
5. Implementa `AuthController` con `/registro` y `/login`.
6. Implementa `JwtService` y `JwtAuthenticationFilter`.
7. Ensambla `SecurityConfig` con el `SecurityFilterChain` completo.
8. Aplica `@PreAuthorize` o reglas de ruta a cada endpoint de `TaskApiController`.
9. Actualiza Swagger (`OpenApiConfig`) con el esquema de seguridad `bearerAuth` para poder probar endpoints protegidos desde la propia interfaz.
10. Recorre el [checklist de seguridad](seguridad-spring-security.md#checklist-de-seguridad-para-el-entregable-4) completo antes de entregar.

## 🧪 Casos de prueba mínimos (Postman)

| Caso | Petición | Resultado esperado |
|---|---|---|
| Registro exitoso | `POST /api/auth/registro` con datos válidos | `201 Created`, sin exponer la contraseña |
| Login exitoso | `POST /api/auth/login` con credenciales correctas | `200 OK` con `token` JWT |
| Login fallido | `POST /api/auth/login` con contraseña incorrecta | `401 Unauthorized`, mensaje genérico |
| Acceso sin token | `GET /api/tareas` sin cabecera `Authorization` | `401 Unauthorized` |
| Acceso con rol insuficiente | `DELETE /api/tareas/1` con token de rol `USER` | `403 Forbidden` |
| Acceso autorizado | `GET /api/tareas` con token válido | `200 OK`, solo tareas del usuario autenticado |

## 📊 Rúbrica de evaluación

| Criterio | Puntos |
|---|---|
| Registro y login funcionales, contraseñas hasheadas con BCrypt | 20 |
| Generación y validación correcta de JWT (`JwtService` + filtro) | 25 |
| Autorización por roles correctamente aplicada (`401` vs `403` distinguidos) | 25 |
| Configuración de sesión stateless, CORS y CSRF según buenas prácticas | 15 |
| Checklist de seguridad completo y verificable en el código | 15 |

## 📤 Entrega

- Repositorio Git con el código fuente completo.
- Colección de Postman con los 6 casos de prueba de la tabla anterior, ejecutados y con capturas de las respuestas.
- Documento breve (1 página) explicando por qué se desactivó CSRF en `/api/**` y cómo se mitiga ese riesgo.

## ✅ Autoevaluación

- [ ] Un usuario sin token nunca puede acceder a `/api/tareas`.
- [ ] Un usuario con rol `USER` no puede eliminar tareas (`403`, no `500`).
- [ ] Las contraseñas nunca aparecen en texto plano en ninguna respuesta ni log.
- [ ] Mi secreto JWT vive en una variable de entorno, no en el código fuente.
