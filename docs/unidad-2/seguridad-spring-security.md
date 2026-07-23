# 🔐 Seguridad con Spring Security

## 🎯 Objetivos de aprendizaje

- Explicar el *filter chain* de Spring Security y el rol de `SecurityFilterChain`.
- Configurar autenticación con usuarios en memoria y con usuarios en base de datos (`UserDetailsService`).
- Implementar autorización basada en roles (RBAC) con `@PreAuthorize` y reglas de rutas.
- Implementar autenticación **stateless** con JWT: generación, validación y filtro de autenticación.
- Aplicar buenas prácticas: contraseñas, CORS, CSRF, validación de entradas y manejo seguro de errores.

!!! danger "Este capítulo protege el Entregable 4"
    Todo lo que aprendas aquí es la base directa del [Entregable 4](entregable-4-seguridad.md) (30% de la Unidad 2, el de mayor peso del curso). Léelo con calma y practica cada bloque de código sobre tu propio TaskFlow antes de continuar.

## 📖 4.1 Fundamentos: el *filter chain* de Spring Security

Spring Security intercepta **cada petición HTTP** antes de que llegue a tu controlador, haciéndola pasar por una cadena de filtros (*filter chain*). Cada filtro tiene una responsabilidad: uno valida credenciales, otro valida tokens JWT, otro verifica CSRF, etc.

``` mermaid
flowchart LR
    Req[Petición HTTP] --> F1[CorsFilter]
    F1 --> F2["JwtAuthenticationFilter<br/>(filtro propio)"]
    F2 --> F3[UsernamePasswordAuthenticationFilter]
    F3 --> F4[ExceptionTranslationFilter]
    F4 --> F5[FilterSecurityInterceptor<br/>autorización por regla]
    F5 --> DS[DispatcherServlet]
    DS --> C[Tu Controller]
```

Desde Spring Security 6 (Spring Boot 3), la configuración se define con un bean `SecurityFilterChain` dentro de una clase `@Configuration` anotada con `@EnableWebSecurity`:

```java title="SecurityConfig.java (esqueleto base)"
package com.taskflow.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity // habilita @PreAuthorize en métodos
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/css/**", "/js/**").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

## 👤 4.2 Autenticación: en memoria vs. en base de datos

=== "Usuarios en memoria"
    Útil solo para pruebas rápidas o prototipos — **nunca** para producción.

    ```java title="SecurityConfig.java (usuarios en memoria)"
    import org.springframework.context.annotation.Bean;
    import org.springframework.security.core.userdetails.User;
    import org.springframework.security.core.userdetails.UserDetailsService;
    import org.springframework.security.provisioning.InMemoryUserDetailsManager;
    import org.springframework.security.crypto.password.PasswordEncoder;

    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder encoder) {
        var user = User.withUsername("ana")
                .password(encoder.encode("clave123"))
                .roles("USER")
                .build();

        var admin = User.withUsername("admin")
                .password(encoder.encode("admin123"))
                .roles("ADMIN")
                .build();

        return new InMemoryUserDetailsManager(user, admin);
    }
    ```

    !!! warning "Solo para aprendizaje"
        Los usuarios en memoria se pierden al reiniciar la app y no escalan a un sistema real de registro de usuarios. Úsalos únicamente para validar tu `SecurityFilterChain` mientras aprendes.

=== "Usuarios en base de datos"
    El enfoque real para TaskFlow: implementas `UserDetailsService` para que Spring Security consulte tu propia tabla `users`.

    ```java title="CustomUserDetailsService.java"
    package com.taskflow.security;

    import com.taskflow.model.User;
    import com.taskflow.repository.UserRepository;
    import org.springframework.security.core.GrantedAuthority;
    import org.springframework.security.core.authority.SimpleGrantedAuthority;
    import org.springframework.security.core.userdetails.*;
    import org.springframework.stereotype.Service;

    import java.util.List;

    @Service
    public class CustomUserDetailsService implements UserDetailsService {

        private final UserRepository userRepository;

        public CustomUserDetailsService(UserRepository userRepository) {
            this.userRepository = userRepository;
        }

        @Override
        public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
            User user = userRepository.findByUsername(username)
                    .orElseThrow(() -> new UsernameNotFoundException("Usuario no encontrado: " + username));

            List<GrantedAuthority> authorities = user.getRoles().stream()
                    .map(role -> new SimpleGrantedAuthority(role.getName())) // ej. "ROLE_ADMIN"
                    .toList();

            return new org.springframework.security.core.userdetails.User(
                    user.getUsername(), user.getPassword(), authorities);
        }
    }
    ```

## 🔑 4.3 `PasswordEncoder`: nunca guardes contraseñas en texto plano

```java title="SecurityConfig.java (PasswordEncoder)"
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(); // hash con salt automático e incremental en costo
}
```

```java title="AuthService.java — registro de usuario"
@Service
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public AuthService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    public User registrar(String username, String rawPassword, String email) {
        User user = new User();
        user.setUsername(username);
        user.setPassword(passwordEncoder.encode(rawPassword)); // ¡jamás guardar rawPassword!
        user.setEmail(email);
        return userRepository.save(user);
    }
}
```

!!! danger "Riesgo de seguridad"
    Guardar contraseñas en texto plano o con hashes débiles (MD5, SHA-1 sin salt) es una de las fallas más graves y comunes en aplicaciones web. **BCrypt** es el estándar recomendado por Spring Security: incorpora *salt* automático y permite ajustar el costo computacional con el tiempo.

## 🛡️ 4.4 Autorización basada en roles (RBAC)

**Opción A — reglas a nivel de ruta**, dentro del `SecurityFilterChain`:

```java title="SecurityConfig.java (autorización por rutas)"
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/registro", "/css/**", "/js/**").permitAll()
            .requestMatchers("/api/auth/**").permitAll()
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .requestMatchers(HttpMethod.DELETE, "/api/tareas/**").hasRole("ADMIN")
            .requestMatchers("/api/tareas/**").hasAnyRole("USER", "ADMIN")
            .anyRequest().authenticated()
        );
    return http.build();
}
```

**Opción B — reglas a nivel de método**, con `@PreAuthorize` (requiere `@EnableMethodSecurity`):

```java title="TaskApiController.java (con @PreAuthorize)"
import org.springframework.security.access.prepost.PreAuthorize;

@RestController
@RequestMapping("/api/tareas")
public class TaskApiController {

    @PreAuthorize("hasAnyRole('USER','ADMIN')")
    @GetMapping
    public ResponseEntity<List<TaskResponse>> listar(Authentication auth) {
        // auth.getName() = username autenticado, útil para filtrar "mis tareas"
        return ResponseEntity.ok(taskService.obtenerPorUsuario(auth.getName()));
    }

    @PreAuthorize("hasRole('ADMIN')")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        taskService.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    @PreAuthorize("#username == authentication.name or hasRole('ADMIN')")
    @GetMapping("/usuario/{username}")
    public ResponseEntity<List<TaskResponse>> porUsuario(@PathVariable String username) {
        return ResponseEntity.ok(taskService.obtenerPorUsuario(username));
    }
}
```

!!! tip "¿Rutas o métodos?"
    Usa reglas por **ruta** para límites generales y grandes (todo `/admin/**` requiere `ADMIN`). Usa `@PreAuthorize` cuando la regla depende de **datos del propio request** (como comparar el usuario autenticado con el recurso solicitado, tercer ejemplo arriba).

## 🪪 4.5 Autenticación stateless con JWT

Una API REST no debería depender de sesiones HTTP guardadas en el servidor (*stateless*). En su lugar, el cliente recibe un **JSON Web Token (JWT)** al iniciar sesión y lo envía en cada petición posterior.

``` mermaid
sequenceDiagram
    actor U as Cliente (app/Postman)
    participant Auth as AuthController
    participant AM as AuthenticationManager
    participant JWT as JwtService
    participant F as JwtAuthenticationFilter
    participant API as TaskApiController

    U->>Auth: POST /api/auth/login (username, password)
    Auth->>AM: authenticate(credenciales)
    AM-->>Auth: Authentication OK
    Auth->>JWT: generarToken(usuario, roles)
    JWT-->>Auth: token JWT firmado
    Auth-->>U: 200 OK { "token": "eyJhbGciOi..." }

    U->>API: GET /api/tareas<br/>Authorization: Bearer eyJhbGciOi...
    API->>F: intercepta la petición
    F->>JWT: validarToken(token)
    JWT-->>F: válido → username + roles
    F->>F: setea el SecurityContext
    F->>API: continúa la cadena
    API-->>U: 200 OK con las tareas del usuario
```

### Dependencia JWT

```xml title="pom.xml"
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

### Generación y validación del token

```java title="JwtService.java"
package com.taskflow.security;

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.stream.Collectors;

@Service
public class JwtService {

    @Value("${app.jwt.secret}") // NUNCA hardcodees el secreto, ver sección de buenas prácticas
    private String secret;

    @Value("${app.jwt.expiration-ms}")
    private long expirationMs;

    private SecretKey signingKey() {
        return Keys.hmacShaKeyFor(secret.getBytes());
    }

    public String generarToken(UserDetails userDetails) {
        String roles = userDetails.getAuthorities().stream()
                .map(Object::toString)
                .collect(Collectors.joining(","));

        return Jwts.builder()
                .subject(userDetails.getUsername())
                .claim("roles", roles)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expirationMs))
                .signWith(signingKey())
                .compact();
    }

    public String extraerUsername(String token) {
        return Jwts.parser().verifyWith(signingKey()).build()
                .parseSignedClaims(token).getPayload().getSubject();
    }

    public boolean esTokenValido(String token, UserDetails userDetails) {
        String username = extraerUsername(token);
        Date expiracion = Jwts.parser().verifyWith(signingKey()).build()
                .parseSignedClaims(token).getPayload().getExpiration();
        return username.equals(userDetails.getUsername()) && expiracion.after(new Date());
    }
}
```

### El filtro que valida el token en cada petición

```java title="JwtAuthenticationFilter.java"
package com.taskflow.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService, UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                     FilterChain filterChain) throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response); // sin token: sigue la cadena, quedará "anonymous"
            return;
        }

        String token = authHeader.substring(7);
        String username = jwtService.extraerUsername(token);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            if (jwtService.esTokenValido(token, userDetails)) {
                var authToken = new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

### El endpoint de login

```java title="AuthController.java"
package com.taskflow.controller;

import com.taskflow.dto.LoginRequest;
import com.taskflow.dto.LoginResponse;
import com.taskflow.security.JwtService;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final JwtService jwtService;

    public AuthController(AuthenticationManager authenticationManager, JwtService jwtService) {
        this.authenticationManager = authenticationManager;
        this.jwtService = jwtService;
    }

    @PostMapping("/login")
    public LoginResponse login(@RequestBody LoginRequest request) {
        var authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.username(), request.password()));
        // Si las credenciales son inválidas, authenticate() lanza una excepción
        // que Spring Security traduce automáticamente en un 401 Unauthorized.

        UserDetails userDetails = (UserDetails) authentication.getPrincipal();
        String token = jwtService.generarToken(userDetails);
        return new LoginResponse(token);
    }
}
```

### Ensamblando el `SecurityFilterChain` completo (stateless)

```java title="SecurityConfig.java (versión final con JWT)"
@Bean
public SecurityFilterChain filterChain(HttpSecurity http, JwtAuthenticationFilter jwtFilter) throws Exception {
    http
        .csrf(csrf -> csrf.disable()) // ver sección CSRF más abajo — solo para APIs stateless
        .cors(Customizer.withDefaults())
        .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/tareas/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
        )
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

    return http.build();
}

@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
    return config.getAuthenticationManager();
}
```

## ✅ 4.6 Buenas prácticas de seguridad

!!! tip "Manejo seguro de contraseñas"
    - Usa siempre `BCryptPasswordEncoder` (o Argon2) — nunca MD5/SHA-1 puro.
    - Exige contraseñas con longitud mínima y complejidad razonable en el DTO de registro (`@Size(min = 8)`).
    - Nunca devuelvas el campo `password` en un DTO de respuesta.

!!! tip "CORS (Cross-Origin Resource Sharing)"
    Si un frontend en otro dominio/puerto consumirá tu API, configura CORS explícitamente — no lo dejes abierto a `*` en producción:

    ```java title="CorsConfig.java"
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://taskflow.miuniversidad.edu"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
    ```

!!! tip "CSRF: cuándo desactivarlo y cuándo no"
    - **CSRF protege sesiones basadas en cookies** (típico de las vistas Thymeleaf con formularios). Mantenlo **activo** para esas rutas.
    - Una **API REST stateless con JWT** no usa cookies de sesión — el token va en la cabecera `Authorization`, que un sitio malicioso no puede forjar automáticamente. Por eso es aceptable desactivar CSRF **solo para `/api/**`**, nunca para toda la aplicación si aún sirves formularios Thymeleaf con sesión.

    ```java
    http.csrf(csrf -> csrf.ignoringRequestMatchers("/api/**"));
    ```

!!! tip "Validación de entradas"
    Usa siempre `@Valid` + anotaciones de Bean Validation (`@NotBlank`, `@Email`, `@Size`) en tus DTOs de entrada, y deja que `GlobalExceptionHandler` (ver [API RESTful](01-api-restful-spring.md)) traduzca los errores a respuestas `400` controladas.

!!! danger "Manejo de errores sin exponer información sensible"
    - Nunca devuelvas mensajes como `"Usuario no encontrado"` vs `"Contraseña incorrecta"` por separado en el login — un atacante podría enumerar usuarios válidos. Usa un mensaje genérico: `"Credenciales inválidas"`.
    - No expongas stack traces, nombres de tablas/columnas ni rutas de archivos en respuestas de error.
    - No guardes el secreto JWT (`app.jwt.secret`) en el código fuente ni en el repositorio Git — usa variables de entorno.

    ```properties title="application.properties"
    app.jwt.secret=${JWT_SECRET}
    app.jwt.expiration-ms=3600000
    ```

## ✅ Checklist de seguridad para el Entregable 4

- [ ] Las contraseñas se almacenan **siempre** con `BCryptPasswordEncoder`, nunca en texto plano.
- [ ] `UserDetailsService` consulta usuarios reales desde la base de datos (no en memoria).
- [ ] Las rutas están protegidas por rol (`hasRole`/`hasAnyRole` o `@PreAuthorize`), con al menos dos roles distintos (`USER`, `ADMIN`) probados.
- [ ] El login genera un JWT válido y expira correctamente pasado el tiempo configurado.
- [ ] El `JwtAuthenticationFilter` rechaza tokens inválidos, expirados o ausentes en rutas protegidas (`401`).
- [ ] `SessionCreationPolicy.STATELESS` está configurado — la API no depende de sesiones de servidor.
- [ ] CSRF está desactivado **solo** en `/api/**`, no en toda la aplicación.
- [ ] CORS está restringido a los orígenes esperados, no abierto con `*` en producción.
- [ ] Los DTOs de entrada usan `@Valid` con anotaciones de validación.
- [ ] Ningún mensaje de error expone información sensible (usuarios existentes, stack traces, rutas internas).
- [ ] El secreto JWT se lee desde una variable de entorno, no está hardcodeado ni en el repositorio.

## ✅ Autoevaluación

- [ ] Puedo dibujar el flujo completo login → token → petición protegida → validación → acceso.
- [ ] Sé implementar `UserDetailsService` sobre una tabla de usuarios real.
- [ ] Explico cuándo es seguro desactivar CSRF y cuándo no.
- [ ] Puedo justificar por qué el secreto JWT nunca debe estar en el código fuente.
