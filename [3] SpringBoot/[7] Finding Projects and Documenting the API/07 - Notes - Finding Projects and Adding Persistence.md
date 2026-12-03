# Lecture 7 (1 Dec): Finding Projects & Moving Towards Persistence

> Sources: the class transcript (`07 - 1 Dec - ….txt`) and the handwritten notes (`Note_2.pdf`).
> The transcript is noisy, so code marked **(reconstructed)** follows what was described in class and fills the gaps with standard Spring Boot code.

---

## 0. Quick Map of the Lecture

1. Revision: layered architecture, IoC, DI, and the Spring bean annotations
2. Project API: controller endpoints, service interface, service implementation
3. `ResponseEntity` and the **Builder pattern**, with proper status codes
4. The problem: **in-memory storage = data loss**
5. Java objects vs DB tables, and the pain of raw JDBC
6. **ORM → Hibernate → JPA → Spring Data JPA**
7. PostgreSQL setup (install, start, create DB/user)
8. `pom.xml` dependencies, `application.properties`, and `@Entity` (preview of next class)
9. Homework

---

## 1. Revision: Layered Architecture, IoC & DI

### Three layers

| Spring Boot | MERN equivalent | Responsibility |
|---|---|---|
| **Controller** | Route | Parses the HTTP request, calls the right service method, returns the HTTP response |
| **Service** | Controller | Business logic |
| **Repository** | Model / DB access | Talks to the database |

Only the names differ. The idea is the same.

### Dependency & Dependency Injection
- The controller needs a **service object** to call service methods, so the controller **depends** on the service.
- **Dependency Injection (DI)** means giving (injecting) that service object to the controller instead of the controller creating it.

### Why not create the dependency manually (`new DeveloperServiceImpl()`)?
1. **Tight coupling / breaks Separation of Concerns.** The controller is hard-coded to one implementation. If the service's implementation or its own dependencies change, the **controller code has to change too**. A class should change for only one reason: a controller should change only when routing logic changes.
2. **Duplicate instances.** Every class that needs the dependency creates its own copy, even though **one shared instance (a singleton)** can serve everyone.

→ **Inversion of Control (IoC):** Spring creates and manages the objects (beans) and injects them where they're needed.

### Bean annotations
| Annotation | Used for |
|---|---|
| `@Component` | Generic: marks any class as a Spring bean |
| `@Service` | Business logic classes |
| `@Repository` | Database access classes |
| `@Controller` | Routing classes (HTTP request/response) |
| `@RestController` | Compound: `@Controller` + `@ResponseBody` (returns JSON directly) |

---

## 2. The Project API

### Project model (fields discussed)
- `id`, `title`, `description`, `ownerId`, repo/URL, `skills` (required skills), `members`, …

> A developer can't have two projects with the same title, but **two different developers can**.
> → The **(ownerId + title)** combination uniquely identifies a project (like GitHub repo names).

### Endpoints

| Method | Path | Purpose | Success | Failure |
|---|---|---|---|---|
| GET | `/projects` | All projects | `200 OK` | `404` if null/empty |
| GET | `/projects/{id}` | One project | `200 OK` | `404 Not Found` |
| GET | `/projects?skill=React` | **Find projects by skill** | `200 OK` (a **List**) | `404` if none |
| POST | `/projects` | Create a project | `201 Created` + body | `409 Conflict` if owner+title already exists |
| PUT | `/projects/{id}` | **Replace** the whole project | `200 OK` | `400 Bad Request` (invalid body), `404` |
| PATCH | `/projects/{id}` | **Partial** update | `200 OK` | `404` |

**Key points**
- **Search by skill returns `List<Project>`**, because many projects can need the same skill (e.g. React). The skill is passed as a **query/request parameter** (`@RequestParam`).
- **An endpoint is identified by (HTTP method + path).** The same path (`/projects/{id}`) can be used for GET, PUT and PATCH because the methods differ.
- Update endpoints **return the updated object**.
- **PUT = full replacement.** Every attribute must be present in the body, otherwise return **400 Bad Request**.
- **PATCH = partial update.** The body can contain any subset of fields (only name, or name + URL, or new members…). A neat way to handle this is to deserialize the body into a **`Map<String, Object>`**, iterate over it, and update only the keys that are present.

### Controller (reconstructed)

```java
@RestController
@RequestMapping("/projects")
public class ProjectController {

    private final ProjectService projectService;

    // Constructor injection: Spring injects the @Service bean
    public ProjectController(ProjectService projectService) {
        this.projectService = projectService;
    }

    @GetMapping
    public ResponseEntity<List<Project>> getAllProjects() {
        List<Project> projects = projectService.getAllProjects();
        if (projects == null || projects.isEmpty()) {
            return ResponseEntity.notFound().build();          // or .status(HttpStatus.NOT_FOUND).build()
        }
        return ResponseEntity.ok(projects);
    }

    @GetMapping("/{id}")
    public ResponseEntity<Project> getProjectById(@PathVariable Long id) {
        Project project = projectService.getProjectById(id);
        if (project == null) return ResponseEntity.notFound().build();
        return ResponseEntity.ok(project);
    }

    @GetMapping(params = "skill")
    public ResponseEntity<List<Project>> getProjectsBySkill(@RequestParam String skill) {
        List<Project> projects = projectService.getProjectsBySkill(skill);
        if (projects == null || projects.isEmpty()) return ResponseEntity.notFound().build();
        return ResponseEntity.ok(projects);
    }

    @PostMapping
    public ResponseEntity<Project> createProject(@RequestBody Project project) {
        Project newProject = projectService.createProject(project);
        if (newProject == null) {                               // owner + title already exists
            return ResponseEntity.status(HttpStatus.CONFLICT).build();   // 409, no body needed
        }
        return ResponseEntity.status(HttpStatus.CREATED).body(newProject); // 201 + created object
    }

    @PutMapping("/{id}")
    public ResponseEntity<Project> replaceProject(@PathVariable Long id, @RequestBody Project project) {
        // PUT: the body must be a complete project, otherwise 400
        // if (missing required fields) return ResponseEntity.status(HttpStatus.BAD_REQUEST).build();
        Project updated = projectService.replaceProject(id, project);
        if (updated == null) return ResponseEntity.notFound().build();
        return ResponseEntity.ok(updated);
    }

    @PatchMapping("/{id}")
    public ResponseEntity<Project> updateProject(@PathVariable Long id,
                                                 @RequestBody Map<String, Object> updatedValues) {
        Project updated = projectService.updateProject(id, updatedValues);
        if (updated == null) return ResponseEntity.notFound().build();
        return ResponseEntity.ok(updated);
    }
}
```

> Convention used in class: the **service returns `null`** when something is not found or conflicts, and the **controller decides the status code**.

### Service interface

```java
public interface ProjectService {          // NO @Service here
    List<Project> getAllProjects();
    Project getProjectById(Long id);
    List<Project> getProjectsBySkill(String skill);
    Project createProject(Project project);
    Project replaceProject(Long id, Project project);
    Project updateProject(Long id, Map<String, Object> updatedValues);
}
```

**Mistakes to avoid when copying methods from the controller into the interface:**
- Remove the method bodies (an interface only declares them).
- Remove the web annotations (`@GetMapping`, `@PathVariable`, `@RequestBody`…). Those belong in the controller.
- Return the plain types (`Project`, `List<Project>`), **not** `ResponseEntity`. HTTP concerns stay in the controller.
- **Don't put `@Service` on the interface.** Spring creates objects from **classes**, and an interface can't be instantiated. Put `@Service` on the **implementation**.

### Service implementation (skeleton)

```java
@Service
public class ProjectServiceImpl implements ProjectService {
    private final Map<Long, Project> projects = new HashMap<>();   // in-memory for now
    // implement each method: return null for not-found / conflict
}
```

**Connecting controller ↔ service:** `@Service` on the impl, plus an interface-typed field in the controller injected through the constructor (same as in `DeveloperController`).

### Should the controller also have an interface?
Optional. It's useful when the API is also **shipped as a client library** that others call directly (not through HTTP), because it hides the implementation details. For plain web APIs it isn't needed. It depends on how the endpoints are exposed.

---

## 3. `ResponseEntity` & the Builder Pattern

Ways to build a response:

```java
ResponseEntity.ok(body);                                   // 200 + body
ResponseEntity.notFound().build();                         // 404, no body
ResponseEntity.status(HttpStatus.NOT_FOUND).build();       // custom status, no body
ResponseEntity.status(HttpStatus.CREATED).body(obj);       // 201 + body
ResponseEntity.badRequest().build();                       // 400
```

- `.build()` → a response **with no body**
- `.body(x)` → a response **with a body**

**Why the builder pattern?** A `ResponseEntity` can be built from many combinations of status, headers and body. Writing 20–25 constructors for every combination is impractical, so a **builder** lets you chain only the parts you need and then `build()`.

> 📌 The instructor asked everyone to **explore all the static methods of `ResponseEntity`**.

### Status codes used
| Code | Meaning | When |
|---|---|---|
| 200 OK | Success | GET / PUT / PATCH success |
| 201 Created | Resource created | POST success |
| 400 Bad Request | Invalid input | PUT with an incomplete body |
| 404 Not Found | Missing | Unknown id / empty result |
| 409 Conflict | Duplicate | Project with the same owner + title exists |

---

## 4. The Problem: Data Loss with In-Memory Storage

- Right now data lives in a `HashMap`/`List` inside the app (**in-memory**).
- Create developers and projects, restart the server, and **everything is gone**.
- Real applications are never built on in-memory storage. They need a **database**.
- **Solution → a relational database (SQL)**, here **PostgreSQL**.

---

## 5. Java Objects vs Database Tables

The same data exists in **two different forms**:

| Backend: `Developer` object | Database: `developers` table |
|---|---|
| `long id` | `id BIGINT PRIMARY KEY` |
| `String name` | `name VARCHAR(255)` |
| `String email` | `email VARCHAR(255) UNIQUE` |
| `LocalDateTime createdAt` | `createdAt TIMESTAMP` |
| `List<String> skills` | `skills VARCHAR` |

### Without an ORM (raw JDBC): painful, error-prone, risk of SQL injection

```java
PreparedStatement ps = connection.prepareStatement(
    "INSERT INTO developers (name, email, bio) VALUES (?, ?, ?)"
);
ps.setString(1, developer.getName());
ps.setString(2, developer.getEmail());
ps.setString(3, developer.getBio());
ps.executeUpdate();

ResultSet rs = connection.executeQuery("SELECT * FROM developers WHERE id = ?");
Developer d = new Developer();
d.setId(rs.getLong("id"));
d.setName(rs.getString("name"));
// ... 20 more lines
```

Problems:
- You read every field from the object **by hand** and plug it into SQL placeholders **by position** (`?` #1, #2…).
- Converting a `ResultSet` back into an object is also **manual**.
- SQL lives in strings or XML files (the instructor's first job did this, with custom wrappers to fill placeholders by name).
- **Joins** make this far more complicated.
- There is **no direct link** between Java classes and tables, so it's easy to make mistakes.
- `PreparedStatement` exists to help prevent **SQL injection**; concatenating strings is dangerous.

---

## 6. ORM, Hibernate, JPA, Spring Data JPA

### ORM (Object-Relational Mapping)
> A technique that **automatically translates between OOP objects and relational database tables**. **You write Java; the ORM generates and runs the SQL.**

- The DB table becomes a **replica of your Java object**.
- Most SQL is generated for you. Some custom queries are still written by hand, but even those become easier.
- (Mongoose in MERN is an **ODM**, Object-Document Mapper, which does the same job for MongoDB documents.)

### Hibernate
- The **most commonly used Java ORM framework**.

### JPA (Java / Jakarta Persistence API)
- A **specification** (a set of interfaces/rules): `javax.persistence` (old) → **`jakarta.persistence`** (current name).
- Hibernate is an **implementation** of JPA. There are others too (e.g. EclipseLink).

### Spring Data JPA
- **Spring's abstraction layer over JPA/Hibernate**, a ready-to-use library so you don't deal with Hibernate directly.
- Analogy: like **sockets** in Computer Networks. You used socket APIs without implementing TCP yourself, and here you use Spring Data JPA without writing JDBC/SQL plumbing.

### The stack (remember this!)

```
Your Code
   ↓
Spring Data JPA        (abstraction)
   ↓
JPA                    (specification: javax.persistence / jakarta.persistence)
   ↓
Hibernate              (implementation / ORM)
   ↓
JDBC                   (Java Database Connectivity)
   ↓
PostgreSQL Driver
   ↓
PostgreSQL Database
```

**JDBC** is the low-level bridge the backend uses to talk to the database (in both directions).

---

## 7. PostgreSQL Setup

- The database is a **separate server** from your backend, so it must be **running** before the app connects.
- Download: https://www.postgresql.org/download/ (or `brew install postgresql@15` on Mac). Version 15 or 17 both work, since the SQL syntax we use won't differ.
- ⚠️ `pip` is for Python packages. Don't use it to install Postgres.

### Add Postgres `bin` to PATH (Mac/Linux)
Export the path to Postgres's `bin` folder in `~/.zshrc` / `~/.bashrc` so `psql` works from the terminal. On Windows, add it to the system **Path** environment variable.

```bash
# example for Homebrew postgresql@15 (Apple Silicon)
export PATH="/opt/homebrew/opt/postgresql@15/bin:$PATH"
```

### Start the server

| OS | Command |
|---|---|
| macOS (Homebrew) | `brew services start postgresql@15` |
| Linux | `sudo systemctl start postgresql` |
| Windows | `net start postgresql-x64-15` |

### Create the database, user & permissions (in `psql`)

```sql
CREATE DATABASE devconnectC;
CREATE USER devconnect_c WITH PASSWORD 'scaler123';
GRANT ALL PRIVILEGES ON DATABASE devconnectC TO devconnect_c;
```

> ⚠️ The handwritten note says `GRANT … ON DATABASE devconnect`, but the database created is `devconnectC`. Use the **same name** in both. Also note that Postgres lowercases unquoted names, so `devconnectC` is actually stored as `devconnectc`.

- One Postgres server can hold **many databases**. This app needs only one.
- The installer also asks you to set a default user/password. Run the commands above from `psql` (the terminal) after the server has started.
- The exact Postgres version you have installed matters when writing the config. That will be covered when setting up the connection.
- **GUI option: pgAdmin** lets you browse tables visually. Still, try to get comfortable with the **CLI (`psql`)**. The SQL is the same as MySQL, but the meta-commands differ (`\l` lists DBs, `\c db` connects, `\dt` lists tables, `\q` quits).

---

## 8. Wiring Spring Boot to the Database (preview, done fully next class)

### `pom.xml`: add 2 dependencies

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```
Then **reload/refresh Maven** in the IDE.

### `application.properties` (in `src/main/resources`)
It currently holds only the app name and port. Copy the configuration from the **Lecture 4 note, in the "Configure application.properties" tab**. It sets up the **DB connection, connection pool and JPA settings**. Typical content:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/devconnectc
spring.datasource.username=devconnect_c
spring.datasource.password=scaler123
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update     # create/update tables from entities
spring.jpa.show-sql=true                 # print generated SQL
spring.jpa.properties.hibernate.format_sql=true
```
*(The instructor will explain each property next class. Use the version from the class notes if it differs.)*

### `@Entity`: turning a model into a table

```java
import jakarta.persistence.*;

@Entity
public class Developer { ... }
```

- `@Entity` (from **`jakarta.persistence`**) marks the class as mapped to a DB table.
- Table name, **primary key**, **unique** constraints and so on are all defined **in the Java class** with annotations. No hand-written `CREATE TABLE`.
- Because of the ORM (Spring Data JPA + Hibernate), **whatever you define in the model is replicated in the database**.

---

## 9. Homework / Before Next Class

- [ ] Make sure you've **cloned the latest code from the `master` branch** of the class repo
- [ ] Finish **`ProjectServiceImpl`** (all methods, in-memory for now)
- [ ] Finish **`DeveloperServiceImpl`**: implement `updateDeveloperName` and `updateDeveloperEmail`
- [ ] **Install PostgreSQL**, add it to PATH, start the server, and create the DB, user and grants
- [ ] Add the **JPA + PostgreSQL dependencies** to `pom.xml`
- [ ] Paste the config into **`application.properties`**
- [ ] Explore the methods of **`ResponseEntity`**

The instructor will push the completed service code to the repo **after** the next session. Try writing it yourself first; they'll check laptops in class.

**Next class:** convert `Developer` and `Project` from plain objects into **JPA entities**, and write repository functions to persist data.

---

## 🔑 Quick Revision Cheatsheet

- **Endpoint = HTTP method + path.**
- **PUT** replaces everything (missing fields → 400). **PATCH** updates partially (`Map<String,Object>`).
- **POST success → 201**, duplicate → **409**, not found → **404**.
- **Search by skill → `List<Project>` + `@RequestParam`.**
- **`@Service` goes on the implementation, never on the interface.**
- **Builder pattern** in `ResponseEntity` avoids constructor explosion.
- **In-memory = data lost on restart → use a DB.**
- **ORM** maps objects ↔ tables. **Hibernate** is the ORM. **JPA** is the spec. **Spring Data JPA** is Spring's abstraction over them. **JDBC** is the low-level connector.
- **`@Entity` (jakarta.persistence)** makes a class map to a table.
