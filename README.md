# Práctica Fuera de Clases - Arquitectura Spring Boot 3 & Angular (PFC Presustentaciones UTEQ)

Este repositorio contiene la documentación y diagramación UML del flujo de ejecución para peticiones autenticadas en una arquitectura basada en **Spring Boot 3**, **Angular** y **PostgreSQL** para el sistema de **Pre-Sustentaciones (PFC Presustentaciones UTEQ)**.

---

## Diagrama de Secuencia UML: Flujo de Petición Autenticada MVC

El siguiente diagrama representa el ciclo de vida completo de una solicitud HTTP autenticada mediante **JWT (JSON Web Token)**, utilizando las clases y métodos reales del proyecto: `Cliente Angular` → `JwtAuthFilter` → `SecurityContext` → `@RestController` → `@Service (@Transactional)` → `JpaRepository` → `PostgreSQL` → `DTO de respuesta` → `JSON al cliente`.

![Diagrama de Secuencia UML: Flujo MVC Spring Boot 3](docs/diagramas/flujo-mvc-springboot.png)

---

## Descripción Detallada de cada Paso del Flujo

1. **Cliente Angular (`ListarSolicitudesComponent` / `AuthInterceptor`)**: Envía la petición HTTP `GET /api/solicitudes/mis-solicitudes` adjuntando el token JWT en la cabecera `Authorization: Bearer <jwtToken>`.
2. **Filtro JWT (`JwtAuthenticationFilter`)**: Intercepta la solicitud en `doFilterInternal()`, extrae el token con `getJwtFromRequest()` y lo valida mediante `JwtTokenProvider.validateToken()` y `JwtTokenProvider.getUsernameFromToken()`.
3. **Contexto de Seguridad (`SecurityContextHolder`)**: Registra la autenticación en el hilo de ejecución mediante `SecurityContextHolder.getContext().setAuthentication(authenticationToken)` con un `UsernamePasswordAuthenticationToken`.
4. **Controlador REST (`SolicitudController` - `@RestController`)**: Recibe la solicitud encaminada por `filterChain.doFilter()` invocando el método anotado `@GetMapping("/mis-solicitudes") public ResponseEntity<?> listarMisSolicitudes()`.
5. **Servicio Transaccional (`SolicitudServiceImpl` - `@Service` / `@Transactional`)**: Inicia el contexto de transacción en solo lectura (`@Transactional(readOnly = true)`) y ejecuta la lógica en `solicitudService.listarPorUsuario(usuarioId)`.
6. **Repositorio JPA (`SolicitudRepository` / `EstudianteRepository` - `JpaRepository`)**: Invoca la abstracción ORM mediante `estudianteRepository.findByUsuarioId(usuarioId)` y `solicitudRepository.findByEstudianteId(estudianteId)`.
7. **Base de Datos (`PostgreSQL` - Base `presustentaciones_db`)**: Procesa la consulta SQL `SELECT s.* FROM solicitud s JOIN estudiante e ON s.estudiante_id = e.id WHERE e.usuario_id = ?` y retorna las filas en un `ResultSet`.
8. **DTO de Respuesta (`Entidad Solicitud` / `ObservacionesSolicitudDTO`)**: Construye y mapea las entidades JPA de persistencia (`List<Solicitud>`) a la estructura de datos requerida antes de completar la transacción.
9. **Respuesta JSON al Cliente (`MappingJackson2HttpMessageConverter`)**: Serializa la lista de solicitudes Java a un cuerpo JSON y retorna la respuesta HTTP `200 OK` al cliente Angular.

---

## Estructura del Repositorio

```text
.
├── docs/
│   └── diagramas/
│       ├── flujo-mvc-springboot.png   # Diagrama de secuencia UML en formato PNG
│       ├── flujo-mvc-springboot.mmd   # Código fuente ejecutable Mermaid
│       └── flujo-mvc-springboot.puml  # Código fuente ejecutable PlantUML
└── README.md                          # Documentación principal del repositorio
```