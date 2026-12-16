# Lecture 11 (9 Dec, Part 1): Lazy Loading Pitfalls, N+1, and Why We Need DTOs

> Sources: the class transcript (`11 - 9 Dec - … – Part 1.txt`) and the handwritten notes (`\.pdf`, 8 pages). No revision/flashcards were provided for this folder.
> **Heads-up:** the folder is named *Applying to Projects and Reviewing Applications*, but Part 1 covers **`LazyInitializationException`, the N+1 query problem, `@EntityGraph`/`JOIN FETCH`, an annotation recap, and the motivation for DTOs + validation**. The apply/review feature itself isn't in this part.
> ⚠️ = transcript mistake, see [§8](#8--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. Recap: cascade + lazy vs eager
2. Hibernate session = transaction boundary
3. `LazyInitializationException` and 3 fixes
4. The N+1 query problem and its fix
5. Relationship annotation cheat sheet
6. Three problems with exposing entities → **DTOs** + **validation**
7. Lab info

---

## 1. Recap
- Cascade `ALL` on Project → members (members are meaningless without the project).
- Cascade lives on the parent side; for M:N put it where the join table is defined (usually none); rarely on `@ManyToOne`.
- **Eager:** children loaded with the parent. **Lazy:** loaded only when accessed (`getSkills()`).

---

## 2. Hibernate session and transactions
- Every DB access opens a **Hibernate session**; the queries run inside a **transaction**, which is the session's boundary.
- By default each **repository method** is its own transaction: session opens → queries run → session **closes** when the method returns.

---

## 3. `LazyInitializationException`
```
org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role:
com.devconnect.model.Developer.skills, could not initialize proxy - no Session
```
**How it happens**
```java
// Repository
Optional<Developer> findById(Long id);          // SELECT * FROM developers WHERE id = ?  (skills LAZY → not loaded)

// Service
Optional<Developer> d = developerRepository.findById(id);   // session opened AND closed here
if (d.isEmpty()) return null;
Developer dev = d.get();
dev.getSkills();     // 💥 needs the DB, but the session is already closed
```

### Fix 1: keep the session open with `@Transactional` (on the **service** method)
```java
@Transactional          // session boundary = this whole method
public Developer getDeveloper(Long id) {
    Developer dev = developerRepository.findById(id).orElseThrow();
    dev.getSkills().size();    // lazy collection loaded while session is open
    return dev;
}
```
### Fix 2: `@EntityGraph` (on the **repository** method): fetch eagerly for this query only
```java
@EntityGraph(attributePaths = {"skills"})
Optional<Developer> findById(Long id);     // Hibernate generates one JOIN query
```
### Fix 3: `JOIN FETCH` in JPQL (simplest; keeps both lazy and eager versions)
```java
@Query("SELECT d FROM Developer d LEFT JOIN FETCH d.skills WHERE d.id = :id")
Optional<Developer> findByIdWithSkills(@Param("id") Long id);
```
- `JOIN` only joins (for filtering); **`JOIN FETCH`** also **loads** the association into the entity.

---

## 4. The N+1 query problem
```java
List<Developer> developers = developerRepository.findAll();   // 1 query → 100 rows
developers.forEach(d ->
    System.out.println(d.getName() + ": " + d.getSkills()));   // LAZY load each!
// SELECT * FROM developer_skills WHERE developer_id = 1
// SELECT * FROM developer_skills WHERE developer_id = 2
// ... 100 more  →  1 + 100 = 101 queries
```
Loading the lazy association of **N** parents costs **N + 1** queries when **one** JOIN would do.

**Fix:** one fetch-join query
```java
@Query("SELECT DISTINCT d FROM Developer d LEFT JOIN FETCH d.skills")
List<Developer> findAllWithSkills();
// SQL: SELECT DISTINCT d.*, s.* FROM developers d
//      LEFT JOIN developer_skills ds ON d.id = ds.developer_id
//      LEFT JOIN skills s ON ds.skill_id = s.id        → 1 query
```
(`DISTINCT` removes duplicate developers created by the join; `@EntityGraph` on `findAll` also works.)

---

## 5. Cheat sheet: relationship annotations
| Term | Meaning |
|---|---|
| ER diagram | visual model of entities + relationships |
| `@OneToMany` | one parent → many children |
| `@ManyToOne` | many children → one parent; **owns the FK column** |
| `@ManyToMany` | many ↔ many via a join table |
| `@JoinColumn` | names the FK column |
| `@JoinTable` | names the join table + its FK columns (M:N) |
| `mappedBy` | on the inverse side; points to the field in the other entity that owns the FK |
| Owning side | holds the FK (`@ManyToOne` or the `@JoinTable` side) |
| Inverse side | has `mappedBy`; no FK column |
| `CascadeType` | which JPA operations flow parent → children |
| `FetchType.LAZY` / `EAGER` | load on first access / always with parent |
| `LazyInitializationException` | lazy collection accessed outside a Hibernate session |
| N+1 problem | N parents → 1 + N queries |
| `JOIN FETCH` | JPQL clause that loads associations in the same query |
| `@EntityGraph` | which associations to load eagerly for a specific repository method |
| `@JsonIgnore` | Jackson skips the field (prevents infinite recursion) |

Layers so far: controller → service (`@Transactional` when needed) → repository (`JpaRepository` + derived queries + JPQL/native `@Query`) → entity ↔ table.

---

## 6. Why entities shouldn't be the API: DTOs
Front end → backend (`Developer`, `Project` entities) → DB (`developers`, `projects`). Hibernate saves whatever was deserialised into the entity.

**Problem 1: invalid input is accepted**
```json
{ "name": "", "email": "invalid-format", "bio": "…20,500 chars…", "yearsOfExperience": -5 }
```
→ today this returns **201 Created**. It should be rejected.

**Problem 2: returning `ResponseEntity<Developer>`** sends the whole entity → **sensitive data exposed** (anything on the entity, e.g. future password hashes).

**Problem 3: infinite recursion** from bidirectional relationships when serialising: Developer → ProjectMembers → Developer → … and ProjectMember → Project → ProjectMembers → …

**Solution: DTO (Data Transfer Object)** = a plain Java object (POJO) that only carries data across a boundary: no JPA annotations, no persistence logic, no business rules.
| DTO | Purpose |
|---|---|
| **Request DTO** | what the client may send (POST/PUT/PATCH); carries **validation annotations** so bad data is rejected before service/DB |
| **Response DTO** | what the server chooses to expose; shaped for the client, decoupled from the entity |

Naming: `Create{Entity}Request`, `Update{Entity}Request`, `{Entity}Response`, `{Entity}ListResponse` (when needed).

### Bean Validation (`jakarta.validation.constraints`)
| Annotation | Validates | Key attrs |
|---|---|---|
| `@NotNull` | not null | message |
| `@NotBlank` | String not null and not empty after trim | message |
| `@NotEmpty` | String/collection not null and not empty (whitespace-only passes) | message |
| `@Email` | email format | message, regexp |
| `@Size` | String/collection length in bounds | min, max, message |
| `@Min` / `@Max` | number ≥ / ≤ value | value, message |
| `@Positive` / `@PositiveOrZero` | > 0 / ≥ 0 | message |
| `@Pattern` | matches a regex | regexp, message |
| `@Past` / `@Future` | date in past / future | message |
```java
@NotBlank(message = "Name must not be blank")
@Size(min = 2, max = 100, message = "Name must be between 2 and 100 characters")
private String name;
```

### Package layout
```
com.devconnect
├── controller   DeveloperController, ProjectController
├── dto
│   ├── developer  CreateDeveloperRequest, UpdateDeveloperRequest, DeveloperResponse
│   └── project    CreateProjectRequest, ProjectResponse
├── entity       Developer, Project, Skill, ProjectMember
├── repository   DeveloperRepository, ProjectRepository
└── service      DeveloperService, ProjectService
```

---

## 7. Lab info
- Lab today 2:30–4:00 (1.5 h). Pull the latest code before the lab.
- Pick **one of six project ideas** and build the same features in it before the next lab; each lab has **test cases that must pass**.
- Submit via Google Form: **repo link + link/hash of the latest PR** to evaluate. Deadline: before the next lab.

---

## 8. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "In a one-to-many, the many table gets `mappedBy`" | `mappedBy` goes on the **one / inverse** side (`@OneToMany(mappedBy = "owner")`); the many side has `@ManyToOne` + `@JoinColumn`. |
| "Project to project member: project is the parent… many-to-many, one parent owns the FK" (garbled) | `@ManyToOne` (child) owns the FK; in M:N the side declaring `@JoinTable` is the owning side. |
| "Cascading for M:N is defined wherever we create the join table" | M:N normally has **no cascade** (never REMOVE); define it only if really needed. |
| "N+1 query also has to join with skills table" | With `@ManyToMany` each lazy load is a select on the join table + skills; the point is still 1 + N round-trips. |
| "Hibernate executes the queries; JPA entities are a reference to the table" | Entities are **mapped** to tables; changes reach the DB when the persistence context is flushed/committed, not instantly. |
