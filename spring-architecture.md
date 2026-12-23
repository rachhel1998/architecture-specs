# Spring Boot Microservice Architecture & Coding Guide

A reusable Spring Boot + PostgreSQL + Flyway + Spring Security microservice architecture and folder structure guide. Use this as the standard blueprint when scaffolding new Spring Boot services or instructing AI coding agents where to place files and how to structure modules.

---

## 1. Core Stack & Principles

- **Framework:** Spring Boot (WebMVC, Data JPA, Validation, Security, Actuator)
- **Database & Migrations:** PostgreSQL + Flyway (`db/migration/V{N}__{description}.sql`)
- **API Docs:** SpringDoc OpenAPI (`@Tag`, `@Operation`)
- **Boilerplate Reduction:** Lombok (`@Builder`, `@RequiredArgsConstructor`, `@Slf4j`, `@Getter`, `@Setter`, `@Data`)
- **HTTP Clients:** Spring `RestClient` via a centralized `RestClientFactory`
- **Auth:** Stateless JWT / service-to-service token filter populating an immutable `AuthContext`
- **Mapping:** Explicit builder-based mapping (or `ModelMapper` with `MatchingStrategies.STRICT` where appropriate)
- **Primary Keys:** `UUID` (`@GeneratedValue(strategy = GenerationType.UUID)`)
- **Timestamps:** Always use `java.time.Instant` (UTC, mapped to `TIMESTAMPTZ` in PostgreSQL) for database columns and entity fields — never `LocalDateTime` or `java.util.Date`.

---

## 2. Preferred Folder & Package Structure

Base package: `com.<org>.<product>.<service>`

```text
src/
├── main/
│   ├── java/com/<org>/<product>/<service>/
│   │   ├── <Service>Application.java          # @SpringBootApplication (+ @EnableScheduling if needed)
│   │   ├── client/                            # Outbound HTTP clients to other microservices
│   │   │   ├── core/
│   │   │   │   ├── RestClientFactory.java     # Shared RestClient builder + error handler
│   │   │   │   └── RequestInterceptor.java    # Propagates auth / trace headers
│   │   │   └── <downstream-service>/
│   │   │       ├── <Downstream>Client.java
│   │   │       ├── dto/                       # Request/response DTOs for downstream calls
│   │   │       └── enums/                     # Downstream-specific enums
│   │   ├── config/                            # Spring @Configuration & @ConfigurationProperties
│   │   │   ├── AppConfig.java                 # ObjectMapper, RestClient.Builder, ModelMapper
│   │   │   ├── AppConstants.java
│   │   │   └── AppProperties.java             # Typed config properties
│   │   ├── controller/                        # Inbound REST controllers
│   │   │   ├── internal/                      # Service-to-service endpoints (/internal/v1/...)
│   │   │   │   └── <Feature>InternalController.java
│   │   │   └── <Feature>Controller.java       # Gateway/public endpoints (/public/v1/...)
│   │   ├── dto/                               # Inbound/outbound API contracts
│   │   │   ├── core/                          # Shared wrappers
│   │   │   │   ├── PaginatedResponse.java
│   │   │   │   ├── SimpleResponse.java
│   │   │   │   └── EntityBasicResponse.java
│   │   │   └── <feature>/
│   │   │       ├── <Feature>CreateRequest.java
│   │   │       ├── <Feature>UpdateRequest.java
│   │   │       ├── <Feature>DetailResponse.java
│   │   │       └── <Feature>SummaryResponse.java
│   │   ├── entity/                            # JPA @Entity classes
│   │   ├── enums/                             # Domain enums (stored as STRING in DB)
│   │   ├── exception/                         # Custom exceptions, error models, & @RestControllerAdvice
│   │   │   ├── handler/                       # Ordered @RestControllerAdvice classes
│   │   │   │   ├── SecurityExceptionHandler.java      # @Order(1)
│   │   │   │   ├── ValidationExceptionHandler.java    # @Order(2)
│   │   │   │   ├── BusinessExceptionHandler.java      # @Order(3)
│   │   │   │   ├── ResourceExceptionHandler.java      # @Order(4)
│   │   │   │   ├── DownstreamExceptionHandler.java    # @Order(5)
│   │   │   │   ├── <Domain>ExceptionHandler.java      # @Order(6) (optional domain handlers)
│   │   │   │   └── GlobalExceptionHandler.java        # @Order(7) catch-all
│   │   │   ├── model/
│   │   │   │   ├── ApiErrorCode.java          # Centralized error code enum
│   │   │   │   └── ApiErrorResponse.java      # Standard error payload
│   │   │   ├── BusinessException.java
│   │   │   ├── CallerContextException.java
│   │   │   ├── DownstreamServiceException.java
│   │   │   ├── ResourceAlreadyExistsException.java
│   │   │   └── ResourceNotFoundException.java
│   │   ├── helper/                            # Stateless helpers, JPA AttributeConverters
│   │   ├── repository/                        # Spring Data JPA repositories
│   │   ├── scheduler/                         # @Scheduled background jobs
│   │   ├── security/                          # SecurityConfig, JWT filter, AuthContext, AuthProvider
│   │   └── service/                           # Service interfaces
│   │       ├── <Feature>Service.java
│   │       └── impl/                          # Service implementations
│   │           └── <Feature>ServiceImpl.java
│   └── resources/
│       ├── application.yaml                   # App name, active profile, server port, context-path
│       ├── application-local.yaml
│       ├── application-alpha.yaml
│       ├── application-prod.yaml
│       ├── logback-spring.xml
│       └── db/migration/
│           └── V1__init_schema.sql
└── test/
    ├── java/com/<org>/<product>/<service>/
    └── resources/
        └── application-test.yaml
```

### Alternative: Domain-Wise (Package-by-Feature) Structure

For larger or multi-domain services, keep shared cross-cutting infrastructure at the root and group each business domain under `domains/<domain>/` so controllers, DTOs, entities, repositories, and services for a feature stay co-located:

```text
src/main/java/com/<org>/<product>/<service>/
├── <Service>Application.java
├── client/                                    # Outbound HTTP clients (RestClientFactory, RequestInterceptor, <downstream>/)
├── config/                                    # AppConfig, AppConstants, AppProperties
├── dto/core/                                  # Shared response wrappers (PaginatedResponse, SimpleResponse)
├── exception/                                 # Custom exceptions, ApiErrorCode, ApiErrorResponse, @RestControllerAdvice handlers
├── helper/                                    # Stateless helpers, JPA AttributeConverters
├── scheduler/                                 # Cross-domain @Scheduled jobs
├── security/                                  # SecurityConfig, JWT filter, AuthContext, AuthProvider
└── domains/
    └── <domain>/                              # e.g., orders/, users/, billing/
        ├── controller/                        # <Domain>Controller.java (+ optional internal/)
        ├── dto/                               # <Domain>CreateRequest, <Domain>UpdateRequest, <Domain>DetailResponse
        ├── entity/                            # JPA @Entity classes for this domain
        ├── enums/                             # Domain-specific enums
        ├── repository/                        # Spring Data JPA repositories for this domain
        └── service/                           # <Domain>Service.java + impl/<Domain>ServiceImpl.java
```

> **When to choose which:** Use the **layer-first** layout for small, single-domain microservices, and the **domain-wise (`domains/<domain>/`)** layout when a service owns multiple distinct business domains.

---

## 3. Lombok & Builder Conventions (Mandatory)

Always prefer **Lombok** and the **Builder pattern** over manual constructors, setters chains, or verbose boilerplate.

1. **Always use `@Builder` on Entities, Response DTOs, Error Models, and Context objects.**
   - Construct objects using `ClassName.builder()...build()` rather than `new ClassName()` followed by `.setX(...)`.
   - Use `@Builder.Default` whenever a field has a default value (e.g., default enum status, empty collections, UTC timestamp, MDC trace ID).
2. **Always use `@RequiredArgsConstructor` for dependency injection** in Controllers, Services, Clients, Handlers, and Helpers. Declare injected dependencies as `private final`.
3. **Always use `@Slf4j` for logging** — never instantiate `LoggerFactory.getLogger(...)` manually.
4. **JPA Entities:** Use `@Getter`, `@Setter`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@Builder`. **Avoid `@Data` on `@Entity` classes** to prevent `equals`/`hashCode`/`toString` issues with lazy JPA proxies.
5. **Response DTOs:** Use `@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`.
6. **Request DTOs:** Use `@Data` (or `@Data @Builder @NoArgsConstructor @AllArgsConstructor` if constructed in tests/services) with Jakarta Validation annotations (`@NotBlank`, `@NotNull`, `@Size`, `@Valid`).

---

## 4. Layer-by-Layer Patterns & Code Snippets

### 4.1 Entity Layer (`entity/`)

- Always use `java.time.Instant` for timestamp fields (`createdAt`, `updatedAt`, etc.) backed by `TIMESTAMPTZ` columns in PostgreSQL Flyway migrations.

```java
package com.example.service.entity;

import com.example.service.enums.ItemStatus;
import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "items")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Item {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "tenant_id", nullable = false, updatable = false) // optional: multi-tenant services only
    private UUID tenantId;

    @Column(name = "name", nullable = false, length = 255)
    private String name;

    @Enumerated(EnumType.STRING)
    @Builder.Default
    @Column(name = "status", nullable = false, length = 20)
    private ItemStatus status = ItemStatus.DRAFT;

    @CreationTimestamp
    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "created_by", nullable = false, updatable = false)
    private UUID createdBy;

    @UpdateTimestamp
    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @Column(name = "updated_by")
    private UUID updatedBy;
}
```

### 4.2 DTO Layer (`dto/core/` & `dto/<feature>/`)

**Core Response Wrappers (`dto/core/`):**

```java
// SimpleResponse.java
@Data
@Builder
public class SimpleResponse {
    private String message;
}
```

```java
// PaginatedResponse.java (aligned with frontend/Express specs)
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
public class PaginatedResponse<T> {
    private List<T> items;
    private Map<String, Object> summary;
    private Pagination pagination;

    @Data
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    public static class Pagination {
        private int page;
        private int pages;
        private int limit;
        private long total;
    }

    public static <T> PaginatedResponse<T> from(Page<T> page) {
        return buildResponse(page, page.getContent(), null);
    }

    public static <T, U> PaginatedResponse<U> from(Page<T> page, Function<T, U> mapper) {
        List<U> items = page.getContent().stream().map(mapper).toList();
        return buildResponse(page, items, null);
    }

    public static <T, U> PaginatedResponse<U> from(
            Page<T> page, Function<T, U> mapper, Map<String, Object> summary) {
        List<U> items = page.getContent().stream().map(mapper).toList();
        return buildResponse(page, items, summary);
    }

    private static <T, U> PaginatedResponse<U> buildResponse(
            Page<T> page, List<U> items, Map<String, Object> summary) {
        return PaginatedResponse.<U>builder()
                .items(items)
                .summary(summary)
                .pagination(Pagination.builder()
                        .page(page.getNumber() + 1) // 1-based to match frontend/Express pagination
                        .pages(Math.max(1, page.getTotalPages()))
                        .limit(page.getSize())
                        .total(page.getTotalElements())
                        .build())
                .build();
    }
}
```

**Feature Request & Response DTOs (`dto/<feature>/`):**

```java
@Data
public class ItemCreateRequest {
    @NotBlank(message = "Name is required")
    @Size(max = 255, message = "Name must not exceed 255 characters")
    private String name;
}

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ItemDetailResponse {
    private UUID id;
    private UUID tenantId;
    private String name;
    private ItemStatus status;
    private Instant createdAt;
    private Instant updatedAt;
}
```

### 4.3 Controller Layer (`controller/` & `controller/internal/`)

- Use `/api/v1/...` for standalone services, or `/public/v1/...` (gateway-routed) and `/internal/v1/...` (service-to-service) in microservice setups.
- Extract caller identity (and `tenantId` when multi-tenant) from `AuthProvider` (`authProvider.get()`), never trust client-supplied user IDs.
- Keep controllers thin: validate input, delegate to `Service`, return `ResponseEntity`.

```java
@Slf4j
@RestController
@RequestMapping("/public/v1/items")
@RequiredArgsConstructor
@Tag(name = "Items", description = "APIs for managing items")
public class ItemController {

    private final ItemService itemService;
    private final AuthProvider authProvider;

    @PostMapping
    @Operation(summary = "Create a new item")
    public ResponseEntity<SimpleResponse> createItem(@Valid @RequestBody ItemCreateRequest request) {
        AuthContext ctx = authProvider.get();
        itemService.createItem(ctx.getUserTenantId(), ctx.getUserId(), request);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(SimpleResponse.builder().message("Item created successfully.").build());
    }

    @GetMapping
    @Operation(summary = "List items")
    public ResponseEntity<PaginatedResponse<ItemDetailResponse>> listItems(
            @RequestParam(defaultValue = "1") int page,
            @RequestParam(defaultValue = "20") int limit) {
        AuthContext ctx = authProvider.get();
        int safePage = Math.max(0, page - 1);
        int safeLimit = Math.min(100, Math.max(1, limit));
        Pageable pageable = PageRequest.of(safePage, safeLimit, Sort.by(Sort.Direction.DESC, "createdAt"));
        return ResponseEntity.ok(itemService.listItems(ctx.getUserTenantId(), pageable));
    }
}
```

### 4.4 Service Layer (`service/` & `service/impl/`)

- Always define a `service/<Feature>Service` interface and implement it in `service/impl/<Feature>ServiceImpl`.
- Annotate implementations with `@Slf4j`, `@Service`, `@RequiredArgsConstructor`, `@Transactional` (use `@Transactional(readOnly = true)` on read-only methods when appropriate).
- Always construct entities and response DTOs using `.builder()`.

```java
public interface ItemService {
    ItemDetailResponse createItem(UUID tenantId, UUID createdBy, ItemCreateRequest request);
    PaginatedResponse<ItemDetailResponse> listItems(UUID tenantId, Pageable pageable);
}

@Slf4j
@Service
@RequiredArgsConstructor
@Transactional
public class ItemServiceImpl implements ItemService {

    private final ItemRepository itemRepository;

    @Override
    public ItemDetailResponse createItem(UUID tenantId, UUID createdBy, ItemCreateRequest request) {
        log.info("Creating item for tenantId={}", tenantId);

        Item item = Item.builder()
                .tenantId(tenantId)
                .name(request.getName())
                .status(ItemStatus.DRAFT)
                .createdBy(createdBy)
                .updatedBy(createdBy)
                .build();

        item = itemRepository.save(item);
        return toDetailResponse(item);
    }

    @Override
    @Transactional(readOnly = true)
    public PaginatedResponse<ItemDetailResponse> listItems(UUID tenantId, Pageable pageable) {
        Page<Item> page = itemRepository.findByTenantIdAndStatusNot(tenantId, ItemStatus.ARCHIVED, pageable);
        return PaginatedResponse.from(page, this::toDetailResponse);
    }

    private ItemDetailResponse toDetailResponse(Item item) {
        return ItemDetailResponse.builder()
                .id(item.getId())
                .tenantId(item.getTenantId())
                .name(item.getName())
                .status(item.getStatus())
                .createdAt(item.getCreatedAt())
                .updatedAt(item.getUpdatedAt())
                .build();
    }
}
```

### 4.5 Repository Layer (`repository/`)

- Extend `JpaRepository<Entity, UUID>`.
- Always scope queries by `tenantId` in multi-tenant services to prevent cross-tenant data leakage (omit `tenantId` filtering in single-tenant services).
- For PostgreSQL case-insensitive text search on `TEXT` columns, prefer native queries with `ILIKE` over `LOWER(...)` to avoid Hibernate 6 `bytea` inference issues.

---

## 5. Exception Handling Architecture (`exception/`)

Exception handling is **centralized, layered, and strictly ordered** using multiple `@RestControllerAdvice` classes, all returning a uniform `ApiErrorResponse`.

### 5.1 Standard Error Model & Codes (`exception/model/`)

```java
// ApiErrorCode.java (aligned with React / Next.js / Express specs)
public enum ApiErrorCode {
    // Security
    UNAUTHORIZED,
    FORBIDDEN,
    TOKEN_EXPIRED,
    INVALID_TOKEN,
    INVALID_CREDENTIALS,
    INVALID_CALLER_CONTEXT,

    // Validation
    VALIDATION_ERROR,
    INVALID_REQUEST,
    METHOD_NOT_ALLOWED,
    UNSUPPORTED_MEDIA_TYPE,

    // Resources
    RECORD_NOT_FOUND,
    RESOURCE_ALREADY_EXISTS,

    // Business
    BUSINESS_RULE,
    ACCOUNT_INACTIVE,

    // System
    DOWNSTREAM_FAILURE,
    UNKNOWN_ERROR
}
```

```java
// ApiErrorResponse.java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ApiErrorResponse {
    private Integer status;
    private String code;
    private String message;

    @Builder.Default
    private String traceId = Optional.ofNullable(MDC.get("TRACE_ID")).orElse("N/A");

    @Builder.Default
    private Instant timestamp = Instant.now();

    private Map<String, String> details;
}
```

### 5.2 Custom Exceptions (`exception/`)

Throw unchecked exceptions extending `RuntimeException` from the service/client layers — never return error codes from services or catch-and-swallow exceptions silently.

- `ResourceNotFoundException` → HTTP `404 Not Found` (`RECORD_NOT_FOUND`)
- `ResourceAlreadyExistsException` → HTTP `409 Conflict` (`RESOURCE_ALREADY_EXISTS`)
- `BusinessException` → HTTP `400 Bad Request` (`BUSINESS_RULE`)
- `CallerContextException` → HTTP `401 Unauthorized` (`INVALID_CALLER_CONTEXT`)
- `DownstreamServiceException` → Preserves downstream `4xx` status/code/message, or maps `5xx` to `DOWNSTREAM_FAILURE`

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### 5.3 Ordered `@RestControllerAdvice` Handlers (`exception/handler/`)

Split handlers by concern and assign explicit `@Order` so specific handlers always run before the global fallback:

| Order | Handler Class | Responsibilities |
| :--- | :--- | :--- |
| `@Order(1)` | `SecurityExceptionHandler` | `CallerContextException`, `BadCredentialsException`, `AccessDeniedException`, `ExpiredJwtException`, JWT exceptions |
| `@Order(2)` | `ValidationExceptionHandler` | `MethodArgumentNotValidException`, `ConstraintViolationException`, `HttpMessageNotReadableException`, `MissingServletRequestParameterException`, `MethodArgumentTypeMismatchException`, `HttpMediaTypeNotSupportedException`, `HttpRequestMethodNotSupportedException` |
| `@Order(3)` | `BusinessExceptionHandler` | `BusinessException`, domain account/state exceptions |
| `@Order(4)` | `ResourceExceptionHandler` | `ResourceNotFoundException`, `ResourceAlreadyExistsException` |
| `@Order(5)` | `DownstreamExceptionHandler` | `DownstreamServiceException` (4xx pass-through, 5xx masked as `"A dependent service is unavailable"`) |
| `@Order(6)` | `<Domain>ExceptionHandler` | Optional domain-specific handlers (e.g., `PaymentExceptionHandler`) |
| `@Order(7)` | `GlobalExceptionHandler` | Catch-all `Exception.class` → logs full stack trace, returns `500 UNKNOWN_ERROR` with a safe generic message |

**Example Validation Handler (`ValidationExceptionHandler.java`):**

```java
@Order(2)
@RestControllerAdvice
public class ValidationExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> details = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                details.putIfAbsent(error.getField(), error.getDefaultMessage()));

        ApiErrorResponse response = ApiErrorResponse.builder()
                .status(HttpStatus.BAD_REQUEST.value())
                .code(ApiErrorCode.VALIDATION_ERROR.name())
                .message("Validation failed")
                .details(details)
                .build();
        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }
}
```

**Example Resource Handler (`ResourceExceptionHandler.java`):**

```java
@Slf4j
@Order(4)
@RestControllerAdvice
public class ResourceExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        ApiErrorResponse response = ApiErrorResponse.builder()
                .status(HttpStatus.NOT_FOUND.value())
                .code(ApiErrorCode.RECORD_NOT_FOUND.name())
                .message(ex.getMessage())
                .build();
        return new ResponseEntity<>(response, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(ResourceAlreadyExistsException.class)
    public ResponseEntity<ApiErrorResponse> handleAlreadyExists(ResourceAlreadyExistsException ex) {
        ApiErrorResponse response = ApiErrorResponse.builder()
                .status(HttpStatus.CONFLICT.value())
                .code(ApiErrorCode.RESOURCE_ALREADY_EXISTS.name())
                .message(ex.getMessage())
                .build();
        return new ResponseEntity<>(response, HttpStatus.CONFLICT);
    }
}
```

**Global Fallback (`GlobalExceptionHandler.java`):**

```java
@Slf4j
@Order(7)
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiErrorResponse> handleGlobalException(Exception ex) {
        log.error("Unhandled exception occurred: ", ex);
        ApiErrorResponse response = ApiErrorResponse.builder()
                .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
                .code(ApiErrorCode.UNKNOWN_ERROR.name())
                .message("An unexpected error occurred. Please try again later.")
                .build();
        return new ResponseEntity<>(response, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

---

## 6. Outbound HTTP Clients (`client/`)

Use Spring's `RestClient` created through `RestClientFactory` so all outbound calls share:
1. `RequestInterceptor` (for auth/trace propagation).
2. Unified error parsing into `DownstreamServiceException`.

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class RestClientFactory {

    private final ObjectMapper objectMapper;
    private final RestClient.Builder restClientBuilder;
    private final RequestInterceptor requestInterceptor;

    public RestClient createClient(String baseUrl) {
        return restClientBuilder
                .baseUrl(baseUrl)
                .requestInterceptor(requestInterceptor)
                .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                    ApiErrorResponse error = null;
                    try (var bodyStream = response.getBody()) {
                        error = objectMapper.readValue(bodyStream, ApiErrorResponse.class);
                    } catch (Exception e) {
                        log.warn("Could not parse error response: {}", e.getMessage());
                    }

                    throw new DownstreamServiceException(
                            (error != null && error.getCode() != null) ? error.getCode() : ApiErrorCode.DOWNSTREAM_FAILURE.name(),
                            (error != null && error.getMessage() != null) ? error.getMessage() : "Downstream service error",
                            response.getStatusCode()
                    );
                })
                .build();
    }
}
```

---

## 7. Security & Context (`security/`)

- **Stateless:** Disable CSRF, form login, HTTP basic, logout; use `SessionCreationPolicy.STATELESS`.
- **Route Protection:**
  - `appProperties.getPublicUrls()` → `permitAll()`
  - For standalone APIs: `/api/v1/**` → `authenticated()` (with `@PreAuthorize` for role checks)
  - For gateway-routed microservices *(optional)*: `/public/**` → `hasAuthority("@GATEWAY-SERVICE")` and `/internal/**` → `hasAuthority("@INTERNAL-SERVICE")`
- **Filter Error Delegation:** In `SecurityConfig`, delegate `authenticationEntryPoint` and `accessDeniedHandler` to `HandlerExceptionResolver` so security errors are formatted by `SecurityExceptionHandler` as `ApiErrorResponse`.
- **Context Access:** Populate `AuthContext` (`@Getter @Builder`) in `ServiceJwtAuthFilter` and read it via `AuthProvider`.

---

## 8. Configuration & Database Migrations

- **AppConfig (`config/AppConfig.java`):** Register `ModelMapper` (with `MatchingStrategies.STRICT`), `RestClient.Builder`, and `@Primary ObjectMapper` (with `JavaTimeModule` and `WRITE_DATES_AS_TIMESTAMPS` disabled).
- **Profiles:** Keep `application.yaml` minimal (`spring.application.name`, `spring.profiles.active`, `server.port`, `server.servlet.context-path`), and put environment-specific settings in `application-{local,alpha,prod}.yaml`.
- **Flyway:** All schema changes must go into `src/main/resources/db/migration/V{N}__{snake_case_description}.sql`. Never rely on `ddl-auto: update` in non-local environments.

---

## 9. Testing (`src/test/`)

- **Service unit tests:** Use JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`) in `*ServiceImplTest.java` to verify business rules and exception paths without loading the Spring context.
- **Controller slice tests:** Use `@WebMvcTest(<Feature>Controller.class)` with `MockMvc` to verify request validation (`400 VALIDATION_ERROR` + `details`), security rules, and `PaginatedResponse` / `ApiErrorResponse` serialization.
- **Repository / integration tests:** Use `@DataJpaTest` (or `@SpringBootTest`) backed by PostgreSQL Testcontainers + Flyway migrations (`application-test.yaml`).

---

## 10. AI Agent Coding Checklist

When generating a new feature or endpoint in this architecture:
1. **Schema first:** Add a Flyway migration (`V{N}__...sql`) if new tables/columns are needed.
2. **Domain:** Create/update `entity/`, `enums/`, and `repository/` (always tenant-scoped).
3. **Contracts:** Create request/response DTOs in `dto/<feature>/` using Lombok (`@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`).
4. **Service:** Define the method in `service/<Feature>Service.java` and implement it in `service/impl/<Feature>ServiceImpl.java` using `@RequiredArgsConstructor`, `@Slf4j`, `@Transactional`, and `.builder()` for all object construction.
5. **Exceptions:** Throw `ResourceNotFoundException`, `ResourceAlreadyExistsException`, or `BusinessException` — never return `null` or raw error strings for failure cases.
6. **Controller:** Expose the endpoint in `controller/` (or `controller/internal/`), annotate with OpenAPI `@Operation`, validate with `@Valid`, resolve caller via `AuthProvider`, and return `ResponseEntity` wrapping `SimpleResponse`, `PaginatedResponse<T>`, or the feature response DTO.
