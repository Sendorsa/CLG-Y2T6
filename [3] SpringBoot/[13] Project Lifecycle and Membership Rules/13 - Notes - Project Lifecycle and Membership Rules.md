# Lecture 13 (16 Dec): Secure Exception Handling, Logging & Pagination

> Sources: the class transcript (`14 - 16 Dec - ….txt`), the handwritten notes (`Note_7.pdf`), `revision.txt`, `flashcards.csv`.
> **Heads-up:** the folder is named *Project Lifecycle and Membership Rules*, but this class covered **finishing the global exception handler (handler matching, `MethodArgumentNotValidException` → field errors, a generic 500 handler, why not to leak error messages), logging, and pagination (`Pageable`, `PageRequest`, `Sort`, `Page<T>`)**.
> Code marked **(reconstructed)** follows what was described in class. ⚠️ = transcript mistake, see [§9](#9--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. Recap: checked vs unchecked, custom exception names, DispatcherServlet
2. Which handler wins? (most specific match)
3. Error response contract (4xx vs 5xx)
4. `MethodArgumentNotValidException` → `BindingResult` → field errors
5. Generic `Exception` handler + logging
6. Why never return raw exception messages (3 leaks)
7. Scale problem → pagination
8. `Pageable`, `PageRequest`, `Sort`, `Page<T>`, the two SQL queries, `DeveloperResponse.from()`

---

## 1. Recap
| Type | Must catch/declare? | In Spring |
|---|---|---|
| **Checked** exception | **Yes**, or the code doesn't compile | catch it, **log** it, rethrow/handle properly |
| **Unchecked** (`RuntimeException`) | No | DispatcherServlet catches it → HandlerExceptionResolver → no crash |

**Custom exception names**
| Exception | When | Status |
|---|---|---|
| `ResourceNotFoundException` | resource doesn't exist | 404 |
| `DuplicateResourceException` | unique field already used (email/phone) | 409 |
| `BusinessRuleViolationException` | operation breaks a business rule | 400/422 |
| `UnauthorizedActionException` | identified but not allowed (role-based access, later) | 403 |
**401 Unauthorized** = no valid credentials; **403 Forbidden** = identified but not permitted.

**DispatcherServlet** (Spring's front controller): Tomcat request → `HttpServletRequest` → finds the `@RestController`/`@Controller` method by path → calls it inside a try/catch → serialises the returned `ResponseEntity` → or, on exception, hands it to the **HandlerExceptionResolver** (1. `@ExceptionHandler` methods in `@RestControllerAdvice`, 2. & 3. Spring's other resolvers, else crash). `@RestControllerAdvice` can also be limited to a subset of controllers.

---

## 2. Which `@ExceptionHandler` runs? **Most specific match**
Handlers for `NullPointerException` and `RuntimeException` both exist → an NPE goes to the **NPE handler**. A subclass with no handler of its own walks **up** the hierarchy (its parent's handler, then `RuntimeException`, then `Exception`). A parent's handler can handle a subclass, never the reverse. (Like longest-prefix match in routing tables.)

---

## 3. Error response contract
| Field | Meaning |
|---|---|
| `status` | HTTP code (must) |
| `error` | **reason phrase**: 400 → "Bad Request", 404 → "Not Found" |
| `message` | human-readable description of this problem |
| `path` | request path (API endpoint) |
| `timestamp` | UTC time of the error |
| `errors` | `Map<field, message>`: only for 400 validation (or similar) errors |
- **4xx = client errors** → you may say what the client did wrong.
- **5xx = server errors** → generic message only ("something went wrong, try again later"). **No stack trace, no internal error message.**
- Add comments to each field of the DTO.

---

## 4. Validation errors → field errors
`MethodArgumentNotValidException` → **`BindingResult`** → target object, global errors, **field errors (List)** → each `FieldError` has `field`, `rejectedValue`, `defaultMessage`, `codes`.

```java
// (reconstructed)
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ErrorResponseDTO> handleValidation(MethodArgumentNotValidException ex,
                                                         HttpServletRequest request) {
    Map<String, String> fieldErrors = new LinkedHashMap<>();       // keeps insertion order in JSON
    for (FieldError fe : ex.getBindingResult().getFieldErrors()) {
        fieldErrors.put(fe.getField(), fe.getDefaultMessage());
    }
    ErrorResponseDTO body = new ErrorResponseDTO(
            HttpStatus.BAD_REQUEST.value(),
            HttpStatus.BAD_REQUEST.getReasonPhrase(),               // "Bad Request"
            "Validation failed for the request. See errors for details.",
            request.getRequestURI(),
            fieldErrors);
    return ResponseEntity.badRequest().body(body);
}
```
Several fields can fail at once → one generic `message` + details in `errors`.

---

## 5. Catch-all handler + logging
```java
private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

@ExceptionHandler(Exception.class)       // catches everything unhandled: checked AND runtime
public ResponseEntity<ErrorResponseDTO> handleGeneric(Exception ex, HttpServletRequest request) {
    log.error("Unexpected error processing {}: {}", request.getRequestURI(), ex.getMessage(), ex);
    ErrorResponseDTO body = new ErrorResponseDTO(500, "Internal Server Error",
            "An unexpected error occurred", request.getRequestURI());   // NO field errors, NO ex.getMessage()
    return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(body);
}

@ExceptionHandler(NullPointerException.class)   // a bug in OUR code → 500, never explain it
public ResponseEntity<ErrorResponseDTO> handleNpe(NullPointerException ex, HttpServletRequest request) { … }
```
- Null **input** is caught by validation (400); any other NPE is our bug → **500**.
- **Why a logger, not `System.out`:** the console is lost when the session/terminal closes; logs are persistent and searchable for debugging.
- Get it from **`LoggerFactory`** (shared logger, not `new` each time). Never log sensitive data either.

---

## 6. Why the client must never see raw error messages
| Leak | Example message | What it exposes |
|---|---|---|
| **JDBC exception** | `PSQLException: duplicate key value violates unique constraint "developers_email_key" … Key (email)=(alice@example.com) already exists` | DB is PostgreSQL, table/constraint names, **that a user exists** (account enumeration) |
| **NullPointerException** | `Cannot invoke "com.devconnect.entity.Developer.getId()" because "developer" is null` | internal class/package, method and variable names, where the bug is |
| **Connection failure** | `Unable to acquire JDBC Connection: Connection refused to host: jdbc:postgresql://internal-db.devconnect.svc.cluster.local:5432/devconnect_prod` | internal host, port, DB name, Kubernetes setup |
Error messages are for **you** (logs), not for clients.

DevConnect now: persistent DB, entity/DTO decoupling, validation, specific + generic exception handlers, safe error responses.

---

## 7. The scale problem → pagination
Scenario: DevConnect launches to 2,500 SST students → grows to **50,000 developers, 6,800 projects** (avatars, college table…).
```java
@GetMapping
public ResponseEntity<List<DeveloperResponse>> getAllDevelopers() {
    return ResponseEntity.ok(developerService.getAllDevelopers());   // returns ALL 50,000
}
```
- 1 `DeveloperResponse` ≈ 1.6 KB → 50,000 × 1,600 B = 80,000,000 B ≈ **76 MB per request**.
- JPA loads 50,000 rows into the heap (+ lazy skill loads/joins) → Jackson serialises ~76 MB → network sends it all before the client shows one row.
- **10 concurrent users → 760 MB RAM**, on top of PostgreSQL, Redis, etc. Hackathon deadline with thousands of users → out of memory.

**Pagination** = split a large result into numbered chunks (**pages**); the client requests **one page at a time** (LinkedIn connections, Instagram followers, "see more").

---

## 8. Pagination in Spring Data

### Request side
| Param | Meaning | Example |
|---|---|---|
| `page` | which page (**0-indexed**) | 0 = first |
| `size` | records per page | 20 |
| `sort` | field to order by | name |
| `order` | direction | asc / desc |
- Clients count from 1 → apply the **offset** on one side, preferably the **server** ("let the client live peacefully").
- **`Pageable`** = interface (page number + size + sort); never instantiate it. **`PageRequest`** = the concrete implementation, created via the static factory `PageRequest.of(...)`.

```java
Pageable p1 = PageRequest.of(0, 20);                                   // page 0, 20/page, unsorted
Pageable p2 = PageRequest.of(2, 20, Sort.by("name").ascending());      // page 2, sorted by name
Sort sort = Sort.by(Sort.Order.asc("name"), Sort.Order.desc("joinedAt"));
Pageable p3 = PageRequest.of(0, 20, sort);
Sort.by("name").descending();   Sort.unsorted();
```
- Sorting is applied to the **whole dataset first**, then it's cut into pages (not per page).

### Response side: `Page<T>` (`org.springframework.data.domain.Page`, **not** a Hibernate class)
| Method | Returns |
|---|---|
| `getContent()` | `List<T>`: the 20 records |
| `getTotalElements()` | long: total rows (50,000) |
| `getTotalPages()` | int (2,500) |
| `getNumber()` | current page (0-indexed) |
| `getSize()` | page size (20) |
| `isFirst()` / `isLast()` | page == 0 / page == totalPages − 1 |
| `isEmpty()` | content empty |
| `hasNext()` / `hasPrevious()` | navigation flags |
| `getSort()` | the Sort |
| `getNumberOfElements()` | elements on **this** page (may be < size on the last page) |

### SQL generated for one paginated call: **two queries**
```sql
SELECT d.* FROM developers d ORDER BY d.name ASC LIMIT 20 OFFSET 0;   -- data query (this page)
SELECT COUNT(*) FROM developers d;                                      -- count query (totals)
```
(Rows inserted between page requests can shift pages: a concurrency issue for later.)

### Using it
```java
// JpaRepository already has: Page<T> findAll(Pageable pageable);
Page<Developer> developerPage = developerRepository.findAll(PageRequest.of(page, size));

// Custom paginated methods: derived query or @Query, just add a Pageable parameter and return Page<T>
Page<Developer> findByNameContaining(String name, Pageable pageable);
```
- Don't declare your own `findAll()` with the same name: it already exists (paged and unpaged).
- Services must not return `Page<Developer>` (entity) → next class: a **page response DTO**, plus filtering + sorting.

### Static factory method on the response DTO
```java
public static DeveloperResponseDTO from(Developer d) {
    DeveloperResponseDTO dto = new DeveloperResponseDTO();
    dto.setId(d.getId()); dto.setName(d.getName()); dto.setEmail(d.getEmail());
    dto.setPhoneNumber(d.getPhoneNumber()); dto.setBio(d.getBio());
    dto.setSkills(d.getSkills().stream().map(Skill::getName).toList());   // entities → names; never put Skill entities in a DTO
    return dto;
}
```
`static` → call without an object: `DeveloperResponseDTO.from(dev)`. Keep an empty constructor for Jackson. (Need full skill objects? Make a `SkillResponseDTO`.)

**Next class:** implement pagination, filtering and sorting end to end + page response DTOs; two more exception-resolver strategies.

---

## 9. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Checked exception… your code will not compile, so you have to throw some exception" | A checked exception must be **caught or declared** (`throws`); handle it by logging + translating it. |
| "Reason phrase for 200 is success" | 200's reason phrase is **"OK"**. |
| "Limit is the number of pages you want; offset tells which page" | `LIMIT` = **rows per page** (size); `OFFSET` = **rows to skip** = page × size. |
| "50,000 × 1,600 B = 80,000,000 B ≈ 75/76 MB" | ✔ ≈ 76 MiB (80 MB decimal). |
| "`getSort()` will perform a sorting on that page" | `getSort()` just **returns** the `Sort` used; sorting happens in SQL `ORDER BY`. |
| "`@ExceptionHandler(Exception.class)` catches checked exceptions too" | ✔, but only those that actually reach the controller boundary; most checked exceptions should already be wrapped earlier. |
| Folder title "Project Lifecycle and Membership Rules" | Not covered in this class. |
