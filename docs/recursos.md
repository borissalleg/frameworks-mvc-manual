# 📚 Recursos y glosario

## 📖 Glosario

**Arquitectura monolítica**
: Estilo arquitectónico donde toda la aplicación se despliega como una sola unidad ejecutable.

**Bean**
: Objeto gestionado por el contenedor IoC de Spring (creado, configurado e inyectado automáticamente).

**BCrypt**
: Algoritmo de hash con salt integrado, estándar recomendado por Spring Security para almacenar contraseñas.

**CORS (Cross-Origin Resource Sharing)**
: Mecanismo que controla qué orígenes (dominios) pueden consumir tu API desde el navegador.

**CSRF (Cross-Site Request Forgery)**
: Ataque que fuerza a un usuario autenticado a ejecutar acciones no deseadas; Spring Security lo mitiga mediante tokens CSRF en flujos basados en sesión/cookies.

**DispatcherServlet**
: *Front controller* de Spring MVC; recibe todas las peticiones HTTP y las despacha al controlador correspondiente.

**DTO (Data Transfer Object)**
: Objeto simple usado para transportar datos entre capas o hacia/desde el cliente, sin exponer directamente las entidades JPA.

**Inyección de dependencias (DI)**
: Técnica mediante la cual un objeto recibe sus dependencias desde afuera (normalmente por constructor) en lugar de crearlas él mismo.

**Inversión de Control (IoC)**
: Principio de diseño en el que el control de la creación y del ciclo de vida de los objetos se delega a un contenedor externo (el `ApplicationContext` de Spring).

**JWT (JSON Web Token)**
: Token firmado digitalmente que codifica información de identidad (usuario, roles, expiración) y permite autenticación *stateless*.

**MVC (Modelo-Vista-Controlador)**
: Patrón que separa una aplicación en modelo (datos/negocio), vista (presentación) y controlador (orquestación de peticiones).

**ORM (Object-Relational Mapping)**
: Técnica/herramienta que mapea objetos de un lenguaje de programación a filas de una base de datos relacional (Hibernate en el caso de Spring/Java).

**RBAC (Role-Based Access Control)**
: Modelo de autorización donde los permisos se otorgan según el rol asignado a cada usuario.

**Spring Data JPA**
: Módulo de Spring que simplifica el acceso a datos generando automáticamente la implementación de repositorios sobre JPA/Hibernate.

**Spring Security**
: Framework de seguridad de Spring para autenticación, autorización y protección contra vulnerabilidades comunes.

**Starter (Spring Boot)**
: Paquete de dependencias preconfiguradas para una funcionalidad específica (web, JPA, security, etc.).

**Stateless**
: Diseño donde el servidor no guarda estado de sesión entre peticiones; cada petición debe llevar toda la información necesaria (p. ej., el JWT).

**Thymeleaf**
: Motor de plantillas del lado del servidor para Java, que genera HTML a partir de archivos `.html` válidos combinados con datos del modelo.

**UserDetailsService**
: Interfaz de Spring Security que define cómo cargar los datos de un usuario (típicamente desde una base de datos) durante la autenticación.

## 🔗 Bibliografía y enlaces oficiales

**Documentación oficial**

- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Framework Reference — Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Data JPA Reference Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [Thymeleaf — Documentación oficial](https://www.thymeleaf.org/documentation.html)
- [springdoc-openapi — Documentación oficial](https://springdoc.org/)
- [Spring Initializr](https://start.spring.io)

**Tutoriales y guías recomendadas**

- [Baeldung — Spring Boot](https://www.baeldung.com/spring-boot)
- [Baeldung — Spring Security](https://www.baeldung.com/security-spring)
- [Baeldung — JWT con Spring Security](https://www.baeldung.com/spring-security-oauth-jwt)
- [Spring Guides — Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)
- [Spring Guides — Securing a Web Application](https://spring.io/guides/gs/securing-web)
- [Spring Guides — Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa)

**Herramientas**

- [Postman](https://www.postman.com/)
- [Maven — Documentación oficial](https://maven.apache.org/guides/)
- [Java 17 — Documentación oficial (Oracle)](https://docs.oracle.com/en/java/javase/17/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — referencia para las buenas prácticas del capítulo de seguridad.

!!! tip "Cómo usar esta bibliografía"
    Este manual cubre lo esencial para aprobar el curso, pero Spring tiene una superficie enorme. Cuando necesites profundizar en un tema puntual (por ejemplo, paginación con `Pageable`, o *refresh tokens* en JWT), la documentación oficial y Baeldung son tus dos primeras paradas recomendadas.
