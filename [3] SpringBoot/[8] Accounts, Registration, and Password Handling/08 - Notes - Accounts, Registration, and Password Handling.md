# Lecture 8 (2 Dec): JPA Entities & the Spring Data Repository

> Sources: the class transcript (`08 - 2 Dec - ….txt`), the handwritten notes (`Note_3.pdf`), `revision.txt`, `flashcards.csv`.
> **Heads-up:** the folder is named *Accounts, Registration, and Password Handling*, but this class actually covered **turning the Developer model into a JPA entity and writing its repository**. Accounts/passwords are not covered here.
> The transcript is noisy, so code marked **(reconstructed)** follows what was described in class and fills gaps with standard Spring Boot code. ⚠️ = transcript mistake, see [§9](#9--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. Revision: non-persistence, JDBC pain, ORM stack
2. PostgreSQL + `pom.xml` + `application.properties`
3. `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`
4. Composite primary keys: `@IdClass` vs `@EmbeddedId`
5. Multi-valued attributes: `@ElementCollection` + `@CollectionTable` (1NF)
6. `created_at`, no-arg constructor, lifecycle callbacks (`@PrePersist`, `@PreUpdate`)
7. `JpaRepository` and derived query methods
8. Homework

---

## 1. Revision: why we need an ORM
- **Non-persistence:** in-memory storage → data lost on every restart.
- **Object ↔ table gap:** Java objects and DB tables have no built-in link.
- **Raw JDBC** (Java Database Connectivity) does everything by hand:
  - `PreparedStatement`: write SQL, fill `?` placeholders **by position** (pre-compiled → faster, safer vs SQL injection).
  - `ResultSet`: rows returned; you map columns → object fields **by name**, manually. Error-prone.
- **Stack:** Spring Data JPA → JPA (spec) → **Hibernate** (most common Java ORM) → JDBC → DB.

---

## 2. Setup
**PostgreSQL:** install, add `bin` to PATH, start the server, connect with `psql`, then:
```sql
CREATE DATABASE devconnect;
CREATE USER devconnect_c WITH PASSWORD 'yourpassword';
GRANT ALL PRIVILEGES ON DATABASE devconnect TO devconnect_c;
```
**`pom.xml`:** `spring-boot-starter-data-jpa` + `postgresql` driver (Google the Maven snippet; no need to memorise). Refresh Maven.

**`application.properties` (reconstructed):**
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/devconnect
spring.datasource.username=devconnect_c
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update        # create | create-drop | update | validate
spring.jpa.show-sql=true                    # print every SQL query
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```
- **Dialect** = which SQL variant to generate. **ddl-auto** = how the schema is generated.

---

## 3. Making `Developer` a JPA entity

| Annotation | Purpose | Required? |
|---|---|---|
| `@Entity` | maps the class to a table | **Yes** (the only required one) |
| `@Table(name=…, uniqueConstraints=…)` | table name + table-level constraints | No (default: class name) |
| `@Id` | primary key; at least one field must have it | Yes |
| `@GeneratedValue(strategy=…)` | auto-generate the key (like `AUTO_INCREMENT`; replaces our old `AtomicLong` counter) | No |
| `@Column(name, nullable, unique, length, updatable, insertable)` | customise a column | No |

**Defaults if you skip `@Column`:** name = field name, `nullable = true`, `unique = false`, String length = **VARCHAR(255)**.
**Why set names:** SQL uses `snake_case`, Java uses `camelCase` → `@Column(name = "linkedin_url")`.
**Unique constraints** can go on the column (`unique = true`) **or** in `@Table(uniqueConstraints = …)` (needed for a *combination* of columns), just like SQL lets you declare constraints inline or at the end.

### GenerationType strategies
| Strategy | How | When |
|---|---|---|
| `IDENTITY` | DB auto-increments 1, 2, 3… | one-by-one inserts (most common for PostgreSQL/MySQL) |
| `SEQUENCE` | uses a DB sequence | efficient for **batch** inserts |
| `UUID` | random UUID string | distributed systems; sequential IDs would expose business data |

```java
@Entity
@Table(name = "developers",
       uniqueConstraints = @UniqueConstraint(columnNames = {"email", "phone_number"}))
public class Developer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name", nullable = false, length = 100)
    private String name;

    @Column(name = "phone_number", unique = true, length = 15)
    private String phoneNumber;

    @Column(name = "email", unique = true, nullable = false, length = 100)
    private String email;

    @Column(name = "bio", length = 1000)
    private String bio;

    @Column(name = "city")
    private String city;

    @ElementCollection(fetch = FetchType.LAZY)
    @CollectionTable(name = "developer_skills",
                     joinColumns = @JoinColumn(name = "developer_id"))
    @Column(name = "skill")
    private List<String> skills;

    @Column(name = "linkedin_url") private String linkedinUrl;
    @Column(name = "github_url")   private String githubUrl;
    @Column(name = "years_of_experience") private Integer yearsOfExperience;

    @Column(name = "created_at", updatable = false)   // set once, never updated
    private LocalDateTime createdAt;

    public Developer() {}            // JPA REQUIRES a no-arg constructor

    @PrePersist
    void onCreate() { createdAt = LocalDateTime.now(); }   // runs before the first INSERT
    // getters/setters …
}
```

---

## 4. Composite primary key (a combination of columns)
A composite key is **one** primary key made of several attributes (not several primary keys).

**Way 1: `@IdClass`**
- Separate class in **its own file** (e.g. `DeveloperId.java`) that `implements Serializable`, holding the key fields (same names).
- Entity: `@IdClass(DeveloperId.class)` on the class; key fields **still declared in the entity**, each tagged `@Id`.

**Way 2: `@EmbeddedId`**
- Key class marked `@Embeddable` (implements `Serializable`).
- Entity has **one** field `@EmbeddedId private DeveloperId id;` and does **not** repeat the key fields. Don't also use `@IdClass`.

```java
// (reconstructed)
@Embeddable
public class DeveloperId implements Serializable {
    private Long id;
    private String phoneNumber;
    // equals() + hashCode()
}
```
- In a collection table, the **whole** composite key becomes the join/foreign key by default.
- `Serializable` = objects can be converted to bytes.

---

## 5. Multi-valued attributes: skills
- Storing `["React", "Java"]` as one VARCHAR breaks **1NF** (every attribute must be atomic) and makes "search developers by skill" slow.
- Fix: separate table `developer_skills(developer_id FK → developers.id, skill)`.
- Skill is just an **attribute** of Developer, not its own entity → no separate class; JPA creates the join table.

| Annotation | Does |
|---|---|
| `@ElementCollection` | maps a collection of basic types (String, Integer) to a separate table |
| `fetch = FetchType.LAZY` | skills fetched (join executed) only when the field is actually **used**; **default** for `@ElementCollection` |
| `@CollectionTable(name, joinColumns)` | name of the new table + its foreign-key column; defaults: name from the field, FK = owner's primary key |
| `@JoinColumn(name = "developer_id")` | the FK column used to join |

Lazy fetching ≈ lazy propagation in segment trees: compute only when needed.

---

## 6. Timestamps, constructors, lifecycle callbacks
- `createdAt` must be set when the **row is inserted**, not when the Java object is created, and never updated → `updatable = false` + `@PrePersist`.
- Every JPA entity needs a **no-argument constructor** (JPA instantiates it).

| Callback | Runs |
|---|---|
| `@PrePersist` | before the first INSERT |
| `@PreUpdate` | before every UPDATE (e.g. set `updatedAt`) |
| `@PreRemove` / `@PostRemove` | before / after DELETE |
Without an ORM you'd fetch the time and add it to every SQL update by hand.

---

## 7. The repository
```java
@Repository
public interface DeveloperRepository extends JpaRepository<Developer, Long> {  // <Entity, type of PK>
    Optional<Developer> findByEmail(String email);   // SELECT * FROM developers WHERE email = ?
}
```
- It's an **interface**; Spring **generates the implementation at runtime**. Inject it into the service (DI) and stop using the in-memory map.
- For a composite key, the second type is the **key class** (e.g. `JpaRepository<Developer, DeveloperId>`).

### Inherited methods
| Method | SQL |
|---|---|
| `save(e)` | **INSERT** if the PK is absent/new, **UPDATE** if a row with that PK exists |
| `findById(id)` | SELECT by PK (returns `Optional`) |
| `findAll()` | SELECT all |
| `deleteById(id)`, `deleteAll()` | DELETE |
| `existsById(id)` | is the row there? (boolean) |
| `count()` | number of rows |

### Derived query methods (Spring parses the name)
`findBy[Condition][And/Or][Condition]…[OrderBy][Field][Asc/Desc]`
| Keyword | SQL |
|---|---|
| `findBy`, `readBy`, `queryBy`, `getBy` | SELECT … WHERE |
| `countBy` | SELECT COUNT … WHERE |
| `existsBy` | COUNT > 0 |
| `deleteBy` | DELETE … WHERE |

| Operator | SQL |
|---|---|
| `Containing` / `StartingWith` / `EndingWith` | `LIKE '%v%'` / `'v%'` / `'%v'` |
| `IgnoreCase` | `LOWER(f) = LOWER(v)` |
| `Between`, `LessThan`, `GreaterThan` | `BETWEEN a AND b`, `<`, `>` |
| `IsNull`, `In` | `IS NULL`, `IN (…)` |
| `OrderByXAsc/Desc` | `ORDER BY x` |
| `Top5` / `First5` | `LIMIT 5` |
Custom SQL (`@Query`) for anything the grammar can't express: next class.

---

## 8. Homework
1. Convert the **Project** model into a JPA entity (same steps as Developer).
2. Design the **DevConnect ER diagram** (entities, relations, keys, joins).
3. Read the Spring docs for `JpaRepository` (interface + contract).
4. Project repository: wait until next class.

---

## 9. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "Default port is 5443 or 5643" | PostgreSQL's default port is **5432**. |
| "Email ID will be the primary key" | `id` is the primary key; **email** and **phone number** are unique columns. |
| "Spring JPA is an abstraction on JPA, which is an abstraction on Hibernate" | **JPA is the specification**; **Hibernate implements it**. Spring Data JPA sits on top of JPA. |
| "`unique` is a boolean to define whether the value can be null" | `unique` = no duplicates; **`nullable`** controls nulls. |
| "Bio: project description is mandatory" | Mixed up Developer.bio with Project.description; bio was just given `length = 1000`. |
| "Tag both fields with `@Id`… and also use `@EmbeddedId`" | `@IdClass` → fields stay in the entity with `@Id`; `@EmbeddedId` → one embedded field, don't repeat them. |
| "`existsById` returns a count 1 or 0" | It returns a **boolean**. |
| "Repository: will it be implements or extends" | An interface **extends** `JpaRepository`. |
| "`@PreUpdate` runs before any update to that attribute" | It runs before an UPDATE of the **entity/row**. |
| "`@Repository` class" | `DeveloperRepository` is an **interface**; `@Repository` on it is optional (Spring Data detects it). |
