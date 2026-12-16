# Lecture 9 (3 Dec): Project Entity, JpaRepository Methods & Custom Queries

> Sources: the class transcript (`09 - 3 Dec - ….txt`), the handwritten notes (`Note_4.pdf`), `revision.txt`, `flashcards.csv`.
> **Heads-up:** the folder is named *Authenticated Requests with Spring Security*, but this class actually covered **the Project JPA entity, the full `JpaRepository` API, derived queries, `@Query`, and moving `DeveloperServiceImpl` from in-memory storage to the repository**. Spring Security is not covered here.
> Code marked **(reconstructed)** follows what was described in class. ⚠️ = transcript mistake, see [§9](#9--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. Homework review: `Project` → JPA entity
2. Java generics (`JpaRepository<T, ID>`)
3. Methods you inherit (`JpaRepository` + `CrudRepository`)
4. Derived queries (`findByEmailContaining`)
5. Custom queries with `@Query` + `@Param` (JPQL)
6. `Optional` and where to handle "not found"
7. Refactoring `DeveloperServiceImpl` and the controller
8. Homework + what's next

---

## 1. `Project` as a JPA entity (homework solution)
Same recipe as Developer: `@Entity` → optional `@Table` → `@Id` + `@GeneratedValue(IDENTITY)` → `@Column` for names/constraints → `@ElementCollection` for lists → `@PrePersist` for `createdAt` → **no-arg constructor**.

```java
@Entity
@Table(name = "project")
public class Project {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "project_title", nullable = false)
    private String title;

    @Column(name = "project_description", nullable = false)
    private String description;

    @Column(name = "owner_id") private Long ownerId;
    @Column(name = "github_url") private String githubUrl;

    @ElementCollection(fetch = FetchType.LAZY)
    @CollectionTable(name = "project_skills", joinColumns = @JoinColumn(name = "project_id"))
    private List<String> skills;

    @ElementCollection(fetch = FetchType.LAZY)
    @CollectionTable(name = "project_members")     // join column/FK default to the PK
    private List<Long> memberIds;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    public Project() {}

    @PrePersist protected void onCreate() { createdAt = LocalDateTime.now(); }
    // optional: updatedAt + @PreUpdate
}
```
**Why an ORM helps here:** without it, loading a project = one SQL for the project + one for its members (or a JOIN returning many rows you must merge into one object by hand). JPA does it for you, and **LAZY** fetch skips members until you use them.

---

## 2. Java generics
`JpaRepository<T, ID>`: one class works for any entity type `T` and any key type `ID`, just like `Stack<Integer>`, `Stack<String>`, `HashMap<K, V>` share one implementation.
```java
public interface DeveloperRepository extends JpaRepository<Developer, Long> { }
//                                                     T = entity ↑   ↑ ID = type of primary key
```

---

## 3. Methods you get for free
Hierarchy: `JpaRepository` → `ListCrudRepository` / `CrudRepository` (+ paging/sorting). Read the official Spring Docs page for `JpaRepository`.

| Method | What it does |
|---|---|
| `save(e)` | INSERT if new, UPDATE if the PK exists |
| `saveAll(list)` | save many |
| `saveAndFlush(e)` / `saveAllAndFlush(list)` | save + push to DB **immediately** |
| `flush()` | push pending changes in the persistence context to the DB now |
| `findById(id)` | `Optional<T>` |
| `findAll()` / `findAllById(ids)` | list of entities |
| `getReferenceById(id)` | reference to the entity (replaces deprecated `getById` / `getOne`) |
| `existsById(id)` | boolean |
| `count()` | number of rows |
| `deleteById(id)`, `delete(e)`, `deleteAllById(ids)`, `deleteAll(…)` | deletes |
| `deleteAllByIdInBatch(ids)` | **one** query: `DELETE … WHERE id IN (…)` (not one per ID) |
| `deleteAllInBatch()` / `deleteAllInBatch(entities)` | one query for all / given entities |
`Iterable` = any collection you can loop over (List, Set…).

---

## 4. Derived queries (method-name grammar)
`findBy[Condition][And/Or][Condition]…[OrderBy][Field][Asc/Desc]`; prefixes `findBy` / `readBy` / `queryBy` / `getBy` (SELECT), `countBy`, `existsBy`, `deleteBy`; operators `Containing`, `StartingWith`, `EndingWith`, `IgnoreCase`, `Between`, `LessThan`, `GreaterThan`, `IsNull`, `In`, `OrderBy…Asc/Desc`, `Top5`/`First5`.

```java
Optional<Developer> findByEmail(String email);                 // one developer
Optional<Developer> findByPhoneNumber(String phoneNumber);     // uses the FIELD name phoneNumber
List<Developer> findByEmailContaining(String emailDomain);      // e.g. "sst.scaler.com" → LIKE '%…%'
```
- Return type follows the meaning: unique field → `Optional<T>`; many matches → `List<T>`.
- Single-attribute conditions → derived query is enough. **Joins** (e.g. skills table) → write `@Query`.
- Always test: unit tests planned for repository + service (aim ~100% coverage there).

---

## 5. Custom queries: `@Query` + `@Param`
```java
@Query("SELECT DISTINCT d FROM Developer d JOIN d.skills s WHERE LOWER(s) = LOWER(:skill)")
List<Developer> getDevelopersBySkill(@Param("skill") String skill);
```
- Written in **JPQL**, on **entities and fields**, not tables: `Developer` (not `developers`), `d.skills` (the `@ElementCollection` field, not `developer_skills`). Spring maps them to tables.
- `SELECT *` doesn't work → select the entity alias `d` (or specific fields `d.name, d.email`).
- `:skill` = **named parameter**, bound by `@Param("skill")`. Order of parameters doesn't matter (unlike JDBC's positional `?`).
- `DISTINCT` avoids duplicate developers when several skills match.
- Practise `@Query` this week (docs added to the syllabus sheet).

---

## 6. `Optional<T>`
A container that may or may not hold a value → avoids returning `null` / NPEs.
```java
Optional<Developer> dev = developerRepository.findById(id);
dev.isPresent();   dev.isEmpty();   dev.get();   // get() only after checking!
```
**Where to handle "not found"?** Repository just returns `Optional`. Simplest here: service returns the `Optional`, **controller** decides the HTTP response. (Cleaner later: custom exceptions + global handler, lambdas like `map/orElse`.)

---

## 7. Refactor: in-memory → repository

### Service (reconstructed)
```java
@Service
public class DeveloperServiceImpl implements DeveloperService {
    private final DeveloperRepository developerRepository;

    public DeveloperServiceImpl(DeveloperRepository developerRepository) {   // constructor injection
        this.developerRepository = developerRepository;
    }

    public List<Developer> getAllDevelopers() { return developerRepository.findAll(); }

    public Optional<Developer> getDeveloperById(Long id) { return developerRepository.findById(id); }

    public List<Developer> getDevelopersBySkill(String skill) {
        return developerRepository.getDevelopersBySkill(skill);
    }

    public Developer createDeveloper(Developer d) {
        if (developerRepository.findByEmail(d.getEmail()).isPresent()
                || developerRepository.findByPhoneNumber(d.getPhoneNumber()).isPresent()) {
            return null;                       // duplicate → controller returns 409
        }
        return developerRepository.save(d);    // INSERT (no manual ID / AtomicLong any more)
    }
}
```
### Controller (reconstructed)
```java
@GetMapping("/{id}")
public ResponseEntity<Developer> getDeveloperById(@PathVariable Long id) {
    Optional<Developer> developer = developerService.getDeveloperById(id);
    if (developer.isEmpty()) return ResponseEntity.notFound().build();          // 404
    return ResponseEntity.ok(developer.get());                                   // 200
}

@PostMapping
public ResponseEntity<Developer> createDeveloper(@RequestBody Developer d) {
    Developer created = developerService.createDeveloper(d);
    if (created == null) return ResponseEntity.status(HttpStatus.CONFLICT).build();  // 409
    return ResponseEntity.status(HttpStatus.CREATED).body(created);                   // 201
}
```
Changing a service return type (Developer → `Optional<Developer>`) means updating the interface, impl **and** controller.

---

## 8. Homework + next
- Explore `@Query` (custom SQL/JPQL for repository methods).
- Finish `DeveloperServiceImpl` (search, PUT, PATCH, delete) + fix the controller; use lecture-notes code as **reference, don't copy-paste**.
- Try `ProjectRepository` + `ProjectServiceImpl`.
- From next week: **weekly Spring Boot labs**.
- Next class: entity relationships & full DB model, lazy loading/initialisation, **N+1 query problem**, **DTOs**, validation, API contract (entities shouldn't be returned to the front end directly).

---

## 9. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Spring JPA is a wrapper on top of JPA, so JPA repositories are what Spring JPA inherits" | `CrudRepository`/`JpaRepository` are **Spring Data** interfaces; JPA itself (spec) has `EntityManager`, not repositories. |
| "Iterable… even a HashMap" (then corrected) | `Map` is **not** `Iterable`; List/Set are. |
| "`SELECT * FROM Developer D JOIN …`" | JPQL needs `SELECT d FROM Developer d …`; `*` is invalid (the instructor fixed this later). |
| "`findByEmail` returns one developer ID" | It returns the **Developer** (wrapped in `Optional`). |
| "findById returns null if not found" | Spring Data's `findById` returns **`Optional.empty()`**, never null. |
| "Return null from createDeveloper on duplicates" | Works for now, but `null` is what `Optional`/exceptions are meant to avoid; later replaced by exception handling. |
| Folder title "Spring Security" | Content is JPA repositories; security wasn't taught in this class. |
