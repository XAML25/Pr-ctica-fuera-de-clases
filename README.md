# Práctica Fuera de Clases - Arquitectura Spring Boot 3 & Angular

Este repositorio contiene la documentación y diagramación UML del flujo de ejecución para peticiones autenticadas en una arquitectura basada en **Spring Boot 3**, **Angular** y **PostgreSQL**.

---

## Diagrama de Secuencia UML: Flujo de Petición Autenticada MVC

El siguiente diagrama representa el ciclo de vida completo de una solicitud HTTP autenticada mediante **JWT (JSON Web Token)**, pasando por la capa de filtros de seguridad, contexto de seguridad, controladores REST, servicios transaccionales, repositorios JPA, la base de datos PostgreSQL, la transformación a DTO y la respuesta JSON serializada al cliente.

![Diagrama de Secuencia UML: Flujo MVC Spring Boot 3](docs/diagramas/flujo-mvc-springboot.png)

---

## Descripción Detallada de cada Paso del Flujo

1. **Cliente Angular (`ProductListComponent` / `JwtAuthInterceptor`)**: Envía la petición HTTP `GET /api/v1/products` adjuntando el token JWT en la cabecera `Authorization: Bearer <token>`.
2. **Filtro JWT (`JwtAuthenticationFilter`)**: Intercepta la solicitud mediante `doFilterInternal()`, extrae el token JWT y valida su autenticidad mediante `JwtService.extractUsername()` y `JwtService.isTokenValid()`.
3. **Contexto de Seguridad (`SecurityContextHolder`)**: Almacena el objeto `UsernamePasswordAuthenticationToken` en el hilo de la petición mediante `SecurityContextHolder.getContext().setAuthentication(authToken)`.
4. **Controlador REST (`ProductController` - `@RestController`)**: Recibe la solicitud encaminada por `filterChain.doFilter()` invocando el método anotado con `@GetMapping("/api/v1/products")`.
5. **Servicio Transaccional (`ProductServiceImpl` - `@Service` / `@Transactional`)**: Inicia la frontera de transacción de base de datos (`@Transactional`) y ejecuta la lógica de negocio en `getAllProducts()`.
6. **Repositorio JPA (`ProductRepository` - `JpaRepository`)**: Invoca la abstracción ORM de Spring Data JPA mediante `ProductRepository.findAll()` para construir la consulta a la base de datos.
7. **Base de Datos (`PostgreSQL Database`)**: Procesa la consulta SQL nativa `SELECT p.id, p.name, p.price FROM products p` y retorna las filas correspondientes en un `ResultSet`.
8. **DTO de Respuesta (`ProductMapper` / `ProductDTO`)**: Mapea y transforma las entidades JPA (`List<ProductEntity>`) a objetos de transferencia de datos (`List<ProductDTO>`) antes de cerrar la transacción.
9. **Respuesta JSON al Cliente (`MappingJackson2HttpMessageConverter`)**: Serializa la lista de DTOs en formato JSON y envía la respuesta con código HTTP `200 OK` de vuelta al cliente Angular.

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