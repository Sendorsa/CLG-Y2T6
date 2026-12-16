# Lecture 12 (15 Dec): DTOs in Practice, Validation & Global Exception Handling

> Sources: the class transcript (`13 - 15 Dec - ….txt`), `revision.txt`, `flashcards.csv` (no handwritten notes in this folder).
> **Heads-up:** the folder is named *Transactions, Failures, and Concurrent Requests*. What was taught: **wiring request/response DTOs through controller + service, triggering validation with `@Valid`/`@Validated`, custom exceptions, how Spring routes exceptions (DispatcherServlet → HandlerExceptionResolver), a standard error-response DTO and `@RestControllerAdvice`**. (The "failures" part = error handling; transactions/concurrency are not covered here.)
> The transcript has large garbled stretches; code marked **(reconstructed)** follows what was described. ⚠️ = transcript mistake, see [§9](#9--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. Recap: the 3 problems DTOs solve
2. Controller ↔ service ↔ repository with DTOs
3. Triggering validation: `@Valid` vs `@Validated`
4. What happens when validation fails
5. Custom exceptions (`ResourceNotFoundException`)
6. Using it: the PUT (replace) flow
7. How Spring handles exceptions + `@RestControllerAdvice`
8. Standard error response DTO + homework

---

## 1. Recap: why DTOs
1. Request bodies were deserialised straight into entities → **entities initialised with invalid input**.
2. Entities serialised straight into responses → **internal DB structure exposed**.
3. Bidirectional relationships → infinite recursion.

| DTO | Role |
|---|---|
| **Request DTO** | Jackson **deserialises** the incoming body into it |
| **Response DTO** | used to build the outgoing response body |
Naming: `Create{Entity}Request`, `Update{Entity}Request`, `{Entity}Response` (add a `DTO` suffix if you want it clearer, e.g. `DeveloperResponseDTO`).
Analogy: a restaurant **menu** separates customers from the kitchen.

---

## 2. The new flow
```
Client ──JSON──▶ Controller (Request DTO, @Valid) ──▶ Service (DTO → Entity, business logic)
                                                    ──▶ Repository (Entity ↔ table)
Client ◀──JSON── Controller (Response DTO) ◀── Service (Entity → Response DTO)
```
- **Controllers never touch entities.** Only DTOs (or simple types like `Long id`).
- **Repositories only work with entities** → the service converts both ways.
- Changing a controller signature means changing the service interface **and** impl.

```java
// Controller (reconstructed)
@PostMapping
public ResponseEntity<DeveloperResponseDTO> createDeveloper(
        @Valid @RequestBody CreateDeveloperRequestDTO request) {
    DeveloperResponseDTO created = developerService.createDeveloper(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

---

## 3. Triggering validation
Validation annotations on DTO fields (`@NotBlank`, `@Email`, `@Size`, `@Min`, …) do **nothing** until triggered.
| Annotation | What it does |
|---|---|
| `@Valid` | standard Bean Validation: validates **all** constrained fields of the DTO before the controller method runs |
| `@Validated` | Spring's extension; supports **validation groups** → different rules per operation |
- **Hibernate Validator** = the implementation of the Bean Validation spec.
- Groups example: **PUT** (full replace) → every field required; **PATCH** (partial update) → at least one field, others may be null.
- Validate at the **edge** (request DTO), not by letting a DB constraint fail later: a failed DB query could have many causes (constraint, connection, syntax), so invalid data should **never enter** the system.

---

## 4. When validation fails
- The request never reaches **your** code: Spring's handler-method **argument resolver** runs validation while binding the body.
- One or more violations → Spring throws **`MethodArgumentNotValidException`** → error response returned; the controller method never executes.
- Spring's default response for it can include a **stack trace** → must be replaced by our own format (§7–8).

---

## 5. Custom exceptions
- Application exceptions **extend `RuntimeException`** (unchecked: no `throws` declarations needed).
- One generic class serves every resource (developer, project, skill, invitation…). A hierarchy is also fine (`DeveloperNotFoundException extends ResourceNotFoundException`). Similar: `DuplicateResourceException` (email/phone already used → 409).
- Fields are **`final`** (immutable: an exception is a record of what happened) → getters only, no setters.
- Exception hierarchy: `Throwable` (holds `detailMessage`) → `Exception` → `RuntimeException` → your exceptions.
- **Call the parent constructor with a message**; `super()` (no-arg) leaves the message `null`. Java only calls the parent's no-arg constructor automatically.

```java
public class ResourceNotFoundException extends RuntimeException {
    private final String resourceName;   // "Developer"
    private final String fieldName;      // "id", "email"
    private final Object fieldValue;     // Object: may be Long, String…

    public ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue) {
        super(String.format("%s not found with %s: '%s'", resourceName, fieldName, fieldValue));
        this.resourceName = resourceName;
        this.fieldName = fieldName;
        this.fieldValue = fieldValue;
    }
    // getters only
}
```

---

## 6. Using it: PUT `/api/v1/developers/{id}` (replace)
```java
// Service (reconstructed)
public DeveloperResponseDTO replaceDeveloper(Long id, UpdateDeveloperRequestDTO request) {
    if (!developerRepository.existsById(id)) {
        throw new ResourceNotFoundException("Developer", "id", id);   // manually throw
    }
    Developer developer = new Developer();          // repositories need ENTITIES, not DTOs
    developer.setId(id);
    developer.setName(request.getName());
    developer.setEmail(request.getEmail());
    developer.setPhoneNumber(request.getPhoneNumber());
    developer.setBio(request.getBio());
    // … skills via addSkill(), urls, etc.
    Developer saved = developerRepository.save(developer);   // UPDATE (id exists)
    return toResponse(saved);                                  // never return the entity
}
```
- `UpdateDeveloperRequestDTO`: all fields (name, email, phone, bio, LinkedIn/GitHub URLs, …) with validation annotations; constructor + getters/setters.
- Same "not found" check for GET by id and PATCH.

---

## 7. How Spring handles exceptions
**Without Spring:** a `try/catch` in **every** controller method → massive duplication across 10s of controllers. Unhandled exception: repository → service → controller → crash.

**Request path:** Spring Boot starts an embedded **Tomcat** server → every request goes to the **`DispatcherServlet`** (Spring's front controller / internal router) → it finds the matching `@RestController` method and calls it **inside its own try/catch**.

**If an exception escapes the controller:** DispatcherServlet → **`HandlerExceptionResolver`** tries, in order:
1. an **`@ExceptionHandler`** method (inside a `@ControllerAdvice`/`@RestControllerAdvice` class) that matches the exception type,
2. Spring's built-in resolvers (e.g. `@ResponseStatus` / standard Spring exceptions),
3. the default error response.

**Problems with the default:** shape differs per exception type (`timestamp, status, error, path` for one; stack trace for `MethodArgumentNotValidException`; sometimes empty) → leaks internals (security risk) and forces the client to write many parsers.

### `@ControllerAdvice` / `@RestControllerAdvice`
- Marks a class as a **cross-cutting concern**: applies to **all controllers** (or a chosen subset) without them knowing (aspect-oriented idea).
- `@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody` (handlers return JSON).
- `@ExceptionHandler(X.class)` maps a method to an exception type.

---

## 8. A standard error response
Contract (example; you can design your own):
| Field | Meaning |
|---|---|
| `status` (int) | HTTP status code, e.g. 404 |
| `error` | its text, e.g. "Not Found" |
| `message` | human-readable description |
| `path` | request path that failed |
| `timestamp` | when the error happened (set in the constructor) |
| `errors` (Map, optional) | per-field details, e.g. multiple validation failures |
Two constructors: without `errors` and with `errors`.

```java
// (reconstructed)
public class ErrorResponseDTO {
    private int status; private String error; private String message;
    private String path; private LocalDateTime timestamp; private Map<String, String> errors;

    public ErrorResponseDTO(int status, String error, String message, String path) {
        this.status = status; this.error = error; this.message = message;
        this.path = path; this.timestamp = LocalDateTime.now();
    }
    public ErrorResponseDTO(int status, String error, String message, String path, Map<String, String> errors) {
        this(status, error, message, path);
        this.errors = errors;
    }
    // getters/setters
}

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponseDTO> handleNotFound(ResourceNotFoundException ex,
                                                           HttpServletRequest request) {
        ErrorResponseDTO body = new ErrorResponseDTO(404, "Not Found",
                ex.getMessage(), request.getRequestURI());
        return new ResponseEntity<>(body, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponseDTO> handleValidation(MethodArgumentNotValidException ex,
                                                             HttpServletRequest request) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(fe -> errors.put(fe.getField(), fe.getDefaultMessage()));
        return ResponseEntity.badRequest().body(new ErrorResponseDTO(400, "Bad Request",
                "Validation failed", request.getRequestURI(), errors));
    }
}
```
**Homework:** explore the fields of `MethodArgumentNotValidException` and build the `ErrorResponseDTO` from them (the handler above is one way); update every controller/service method to use DTOs.

---

## 9. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Request DTO is used to **serialise** the request body" | Jackson **deserialises** JSON → request DTO; it **serialises** response DTOs → JSON. |
| "If it is a **post** request, at least one attribute should be present" | That's **PATCH** (partial update). PUT = full replacement. |
| "`@Valid` triggers a **Hibernate** validation" | It triggers **Bean Validation**; Hibernate Validator is just the implementation (not Hibernate ORM). |
| "Exception goes to the JVM… your compiler" | Exceptions are runtime objects thrown up the **call stack**; the compiler isn't involved. |
| "Attributes are final, so we can't create setters because the class is final" | The **fields** are `final`; the class doesn't have to be. |
| "Status message: 404 is not found 200 is okay" | ✔; note the `error` field is the reason phrase, `message` is your own description. |
| Folder title "Transactions, Concurrent Requests" | Not covered in this class (only failures/error handling). |
