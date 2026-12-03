# Session 4: Relational Data and Persistent Profiles

*Spring Boot · Lecture of 17 Nov · Project: **DevConnect** (a developer-collaboration platform)*

> **Sources combined:** the lecture transcript and `flashcards.csv`.
> ⚠️ **Heads-up:** despite the title, this lecture was mostly a **revision of sessions 1–3** followed by **finishing the Developer REST API** (POST, PUT, `ResponseEntity`, `HttpStatus`). JPA and PostgreSQL were only *introduced*; the actual database work starts next session.
> The transcript has some speech-to-text errors. Where the lecturer misspoke (for example, status code numbers), these notes give the correct value and mark it with ⚠️.

---

## 0. The big picture

| Part | Topic | Status |
|---|---|---|
| 1 | Revision: project idea, why a backend, Spring vs Spring Boot, Maven, JPA, beans, IoC | Revision |
| 2 | Revision: APIs, endpoints, REST constraints, URL design, HTTP methods, mapping annotations | Revision |
| 3 | The Developer controller: GET all, GET by id, search by skill | Revision |
| 4 | **POST**: create a developer (`@RequestBody`, `AtomicLong`, curl) | **New** |
| 5 | How **Jackson** serializes (why a missing getter hides a field) | **New** |
| 6 | **PUT**: replace a developer (in-class exercise) | **New** |
| 7 | **`ResponseEntity`**, **`HttpStatus`**, the Builder pattern, custom errors | **New** |
| 8 | Homework + what comes next (custom (de)serialization, JPA, PostgreSQL) | Upcoming |

---

## PART 1: Revision of the foundations

### 1.1 The project: DevConnect
A platform where developers can:
- create **profiles** and add **skills**,
- create **projects** and **apply** to projects (the project owner is notified),
- be **searched and invited** by project owners (by skill, university, college, ...).

**Goal:** one platform where people show their skills and others find the right developers to work with.

### 1.2 Why a backend sits between frontend and database
1. The frontend **cannot run all the queries** and identification logic itself.
2. **Security:** business logic on the client is unsafe, and users must **never get direct access to the database**.
3. **Speed:** pushing all the logic into the frontend makes it slow.

**Responsibilities of a backend:**

| Responsibility | Meaning |
|---|---|
| **Routing** | send each request to the correct method/logic |
| **Validation** | enforce business rules |
| **Authentication / Authorization** | who you are / what you may do |
| **Persistence** | keep a DB connection open; store and retrieve data |
| **Response creation** | build a response the frontend can render |

### 1.3 Spring vs Spring Boot

| | Spring Framework | Spring Boot |
|---|---|---|
| What | The base Java framework | A layer **on top of** Spring |
| Gives you | Dependency injection, Web MVC | Removes manual configuration |
| Server | You deploy to a separate server | **Embedded server** (runs on its own) |
| Config | Manual | **Auto-configuration** (e.g. routing requests is automatic) |
| Dependencies | You manage versions | **Starter dependencies** manage compatible versions |

- **Spring Boot Starter Web:** a bundle dependency for web apps. You never manage versions of external libraries yourself; Spring Boot picks compatible ones.
- **Spring Initializr** (`start.spring.io`): web tool that generates a ready-to-run project.
- **Spring AI:** another layer on top of Spring Boot for working with AI models/agents (covered later in the course).

**Project settings used on start.spring.io:**

| Field | Value |
|---|---|
| Language | Java |
| Project | Maven |
| Group | `com.devconnect` (reverse of the domain name) |
| Artifact | `devconnect` (project name) |
| Packaging | Jar |
| Configuration | Properties |
| Java | 17 |
| Dependency | **Spring Web** |

Click **Generate**, unzip the download and open it in any IDE. Newer Java versions (up to 27) are fine too; they only add some extra collections, which makes no real difference for this course.

### 1.4 Maven
Maven is to Java what **npm** is to the MERN stack: a **build automation** tool.
- **Dependency management:** downloads and caches external dependencies.
- **Build lifecycle:** validate → compile → test → package (into a **jar** or **war**).
- **Standardisation:** enforces a standard project structure.
- **`pom.xml`:** Maven's XML project file. It holds the dependencies, plugins and project configuration, written as tags.
- **Group ID** = reverse domain (`com.devconnect`); **Artifact ID** = project name / name of the built artifact.

### 1.5 JPA and Spring Data JPA (introduced)
- **JPA** = **Jakarta (formerly Java) Persistence API**: a *specification* for mapping Java classes to database tables.
- **Spring Data JPA:** the Spring module that handles database access for you.

**The problem it solves:**
- Without JPA you maintain **tables** and **Java data objects** separately. Change a table, and you must change the code too. If the two drift out of sync, the system can break.
- The old way: big **XML files of queries** with placeholders. The app had to find the right query, fill in the placeholders, and any DB change meant editing many XML files.

**With JPA:**
- Your **classes mirror the tables** and stay in sync.
- Basic read/write/update is simple, and complex or composite queries get easier with **JPQL** (*Java Persistence Query Language*), an object-oriented query language written **against entity classes**, not tables.

### 1.6 `@SpringBootApplication`
Placed on the **main starter class**. It is a **composite annotation** made of three:

| Annotation | What it does |
|---|---|
| `@SpringBootConfiguration` | marks this as the main configuration class of the app |
| `@EnableAutoConfiguration` | configures beans automatically, based on the dependencies on the **classpath** |
| `@ComponentScan` | scans the package and its **sub-packages** for components and creates **beans** from them |

```java
@SpringBootApplication
public class DevconnectApplication {
    public static void main(String[] args) {
        SpringApplication.run(DevconnectApplication.class, args);
    }
}
```

### 1.7 Inversion of Control (IoC) and Spring Beans
**Library vs Framework.** Both are pre-written code you reuse.

| Library | Framework |
|---|---|
| **You** call it | **It** calls your code |
| You control when and how it is used | It decides how to start, run and deploy the app |
| | Your code is the "fill-in-the-blanks" |

➡️ **Inversion of Control** = the framework is in control of the program flow, not you.

**Spring Bean:** a Java object whose **creation, initialization and deletion are managed by the Spring container** (an application of IoC). When to use beans vs plain objects comes later in the course.

---

## PART 2: Revision of APIs and REST

### 2.1 API vs Protocol vs Endpoint

| Term | Definition | Example |
|---|---|---|
| **API** | an agreed **contract** for how two software systems communicate | the Developer API |
| **Protocol** | rules for the **format/structure** of the messages | HTTP, FTP |
| **API Endpoint** | **one specific URL** in an API that does one operation | `GET /api/v1/developers/{id}` |

> **Memory hook:** *Protocols define **how**, APIs define **what**.*
> Think of the API as a **hub** and the endpoints as the many **spokes** of that hub.

The **Developer API** supports several operations, each with its own endpoint: create a profile, list all, get one by id, search by skill, update, replace, delete.

### 2.2 REST (Representational State Transfer)
An **architectural style for distributed systems**. It is **not a protocol and not a standard**: it is a set of **constraints** that, when followed, give **scalable and maintainable** APIs. (Books list 4 to 6 constraints.)

| Constraint | Meaning |
|---|---|
| **Client–Server separation** | client and server are independent and talk only through the API contract |
| **Statelessness** | each request is independent and carries its own auth info (HTTP itself is stateless) |
| **Resource identification** | **everything is a resource** (developer, skill, project, application, acceptance...) and each has its own **unique URI** |
| **Uniform interface** | one consistent, standard way to interact with every resource |

- **Resource:** any entity in the API, identified by a unique URI. Developers, skills and projects each get **their own** URLs, never shared.
- **URI** = Uniform Resource **Identifier**: the unique address of a resource.

### 2.3 URL design rules
- Use **nouns**, in the **plural**: `/developers`, not `/getDeveloper`.
- **Version** the API: `/api/v1/...`

| Type | Example | Returns |
|---|---|---|
| **Collection URL** | `/api/v1/developers` | the list of all developers |
| **Single item URL** | `/api/v1/developers/{id}` | one developer |

**Why versioning matters:** if the API changes tomorrow, you just ship `v2`. Old clients keep using `v1`, and every other part of the path stays the same, so nothing breaks.

### 2.4 HTTP methods ↔ Spring annotations

| HTTP method | Purpose | Spring annotation |
|---|---|---|
| **GET** | read / retrieve | `@GetMapping` |
| **POST** | create | `@PostMapping` |
| **PUT** | **full** replace/update | `@PutMapping` |
| **PATCH** | **partial** update | `@PatchMapping` |
| **DELETE** | remove | `@DeleteMapping` |

All of these are **shortcuts for `@RequestMapping`**, the generic annotation that can map any HTTP request (e.g. `@RequestMapping(method = RequestMethod.GET)`).

### 2.5 `@RestController`
A composite of:
- **`@Controller`**: tags the class as a controller.
- **`@ResponseBody`**: return values are written straight into the response body, serialized by **Jackson**.

**Jackson** = the library that **serializes Java objects → JSON** and **deserializes JSON → Java objects**.

The first controller built was a simple `HealthController` with two GET methods.

---

## PART 3: The Developer Controller (GET endpoints, revision)

### 3.1 Endpoints planned for the Developer API

| # | Method | URL | Purpose |
|---|---|---|---|
| 1 | GET | `/api/v1/developers` | list all developers |
| 2 | GET | `/api/v1/developers/{id}` | get one developer by id |
| 3 | GET | `/api/v1/developers/search?skill=React` | search by skill |
| 4 | POST | `/api/v1/developers` | create a developer |
| 5 | PUT | `/api/v1/developers/{id}` | **replace** a profile |
| 6 | PATCH | `/api/v1/developers/{id}` | **partially update** a profile *(homework)* |
| 7 | DELETE | `/api/v1/developers/{id}` | delete a profile *(homework)* |

### 3.2 Class-level `@RequestMapping`
Every endpoint shares the prefix `/api/v1/developers`, so put it **on the class once**. Each method then adds only its *extra* path (if any).

### 3.3 In-memory storage (no database yet)
Until JPA is added, developers live in a **`HashMap<Long, Developer>`** (key = id, value = developer object).

### 3.4 The `Developer` model
Fields: `id`, `name`, `email`, `bio`, `city`, `skills` (List), `linkedinUrl`, `githubUrl`, `yearsOfExperience`, `createdAt`, and `phoneNumber` (added during class).

- The **id is assigned by the server**, never chosen by the user.
- The parameterised constructor initialises the `skills` list; the **empty constructor does not**. So `addSkill()` **must null-check** first:

```java
public void addSkill(String skill) {
    if (this.skills == null) {
        this.skills = new ArrayList<>();
    }
    this.skills.add(skill);
}
```

### 3.5 `@PathVariable` vs `@RequestParam`

| | `@PathVariable` | `@RequestParam` |
|---|---|---|
| Reads from | a **path segment**: `/developers/{id}` | the **query string**: `?skill=React` |
| Role | **locates** the resource | **filters** resources already located |
| Part of the resource path? | Yes | **No** |

### 3.6 GET code

```java
@RestController
@RequestMapping("/api/v1/developers")
public class DeveloperController {

    private final Map<Long, Developer> developerStore = new HashMap<>();
    private final AtomicLong idCounter = new AtomicLong(1);

    // 1. List all  →  GET /api/v1/developers
    @GetMapping
    public List<Developer> getAllDevelopers() {
        return new ArrayList<>(developerStore.values());
    }

    // 2. One by id  →  GET /api/v1/developers/2
    @GetMapping("/{id}")
    public Developer getDeveloperById(@PathVariable Long id) {
        return developerStore.get(id);
    }

    // 3. Search by skill  →  GET /api/v1/developers/search?skill=React
    @GetMapping("/search")
    public List<Developer> searchBySkill(@RequestParam String skill) {
        List<Developer> result = new ArrayList<>();
        for (Developer d : developerStore.values()) {
            if (d.getSkills() != null && d.getSkills().contains(skill)) {
                result.add(d);
            }
        }
        return result;
    }
}
```

---

## PART 4: POST — creating a developer ⭐

### 4.1 Anatomy of the HTTP POST request

```http
POST /api/v1/developers HTTP/1.1
Content-Type: application/json
                                    ← blank line separates headers from body
{
  "name": "Ayush",
  "email": "ayush@scaler.com",
  "phoneNumber": "1234"
}
```

- **Request line:** method + URL + HTTP version.
- **Headers:** the one that matters here is **`Content-Type: application/json`**, which tells the server the body's format.
- **Blank line**, then the **body** (JSON).

### 4.2 `@RequestBody`
Binds the JSON body to a Java object. Jackson does the conversion; you write no parsing code.

### 4.3 `AtomicLong` for ids: why not a plain `long`?
- The server is **concurrent**: many threads can create developers at the same time.
- With a plain `count++`, two threads could read the same value and give **two developers the same id**.
- `AtomicLong` is a **thread-safe counter**. Its methods:
  - `get()`: read the current value.
  - `incrementAndGet()`: increment, then return.
  - **`getAndIncrement()`**: return the current value, then increment. **Used here.**

### 4.4 POST code (as built in class)

```java
@PostMapping
public Developer createDeveloper(@RequestBody Developer developer) {
    developer.setId(idCounter.getAndIncrement());   // server assigns id

    // demo-only hard-coding of skills
    if (developer.getId() > 3) {
        // developers 4+ get 6 skills
        developer.addSkill("React");
        developer.addSkill("JavaScript");
        // ... 4 more
    }
    // (the first 3 developers got only 3 skills, e.g. C++, ...)

    developerStore.put(developer.getId(), developer);
    return developer;
}
```

### 4.5 Testing with curl

```bash
# GET (curl's default method). -i also prints the status line and headers
curl -i http://127.0.0.1:8080/api/v1/developers

# POST with a JSON body
curl -i -X POST http://127.0.0.1:8080/api/v1/developers \
  -H "Content-Type: application/json" \
  -d '{"name":"Ayush","email":"ayush@scaler.com","phoneNumber":"1234"}'
```

**What happened:**
- The first GET returned **200 OK** with an **empty list** (no developers yet).
- Each POST returned **200** and the created object: id assigned by the counter, `createdAt` filled in, fields not sent (`bio`, `city`, `linkedinUrl`, ...) = `null`.
- **You do not control the order of fields in the JSON.** Jackson decides.
- GET endpoints can also be tested straight from the **browser** (the browser sends a GET), e.g. open `http://127.0.0.1:8080/api/v1/developers`.
- After 7 POSTs, `GET /developers` listed all 7, `GET /developers/2` returned one, and `/search?skill=React` returned only developers with React.

### 4.6 Problem found: no validation
POST the same name/email/phone again and a **duplicate developer** is created. There are no checks for duplicate emails or phone numbers yet. (Validation is covered in Session 6.)

---

## PART 5: How Jackson decides which fields to (de)serialize

**Observation:** `GET /developers/2` returned **no `email` field**.
**Cause:** `getEmail()` had been **commented out**.

**Rule:** Jackson first uses **public fields**. If the fields are private, it uses **getters** (to write JSON) and **setters** (to read JSON).

| Missing method | Effect |
|---|---|
| no **getter** | the field is **left out of the JSON response** |
| no **setter** | the field is **not filled in** from the request body |

> 💡 **`@JsonCreator`** (from the flashcards): a Jackson annotation that tells it **which constructor or factory method** to use when building an object during deserialization.

---

## PART 6: PUT — replacing a developer (in-class exercise)

**Task:** write the PUT endpoint.
1. Read the **full** new profile with `@RequestBody`.
2. Find the existing developer by `{id}` (`@PathVariable`).
3. Remove the old entry and **store the new profile** under the same id.

```java
@PutMapping("/{id}")
public ResponseEntity<Developer> replaceDeveloper(@PathVariable Long id,
                                                  @RequestBody Developer updated) {
    if (!developerStore.containsKey(id)) {
        return ResponseEntity.notFound().build();         // 404
    }
    updated.setId(id);                                    // keep the same id
    developerStore.put(id, updated);                      // full replacement
    return ResponseEntity.ok(updated);                    // 200 is right for PUT
}
```

> **PUT vs PATCH:** PUT replaces the **whole** resource (fields you don't send become null). PATCH changes **only the fields sent**.

---

## PART 7: `ResponseEntity` and `HttpStatus` ⭐

### 7.1 The problem
POST returned **200 OK**, but creating a resource should return **201 Created**. When you return a plain object, Spring builds the response with the default status, and you **don't control** the status or headers.

### 7.2 `ResponseEntity<T>`
A class that lets the controller set the **status code, headers and body** of the response itself.

```java
@PostMapping
public ResponseEntity<Developer> createDeveloper(@RequestBody Developer developer) {
    developer.setId(idCounter.getAndIncrement());
    developerStore.put(developer.getId(), developer);
    return ResponseEntity.status(HttpStatus.CREATED).body(developer);   // 201
}
```

**Common ways to build one:**

| Code | Status |
|---|---|
| `ResponseEntity.ok(obj)` / `ResponseEntity.ok().body(obj)` | 200 OK |
| `ResponseEntity.status(HttpStatus.CREATED).body(obj)` | 201 Created |
| `ResponseEntity.noContent().build()` | 204 No Content (good for DELETE) |
| `ResponseEntity.badRequest().body(...)` | 400 Bad Request |
| `ResponseEntity.notFound().build()` | 404 Not Found |
| `ResponseEntity.status(HttpStatus.X).body(...)` | any status, with a custom body |

### 7.3 `HttpStatus` enum
An **enum** that maps readable names to status codes, so you don't have to memorise numbers.
- **Enum** = a fixed set of named constants; values outside the set are not allowed.

| Enum constant | Code |
|---|---|
| `CONTINUE` | 100 |
| `SWITCHING_PROTOCOLS` | 101 |
| `OK` | 200 |
| `CREATED` | **201** |
| `ACCEPTED` | 202 |
| `NO_CONTENT` | 204 |
| `BAD_REQUEST` | 400 |
| `NOT_FOUND` | 404 |
| `INTERNAL_SERVER_ERROR` | 500 |

> ⚠️ In the lecture these were misspoken ("switching protocols → 102", "accepted → 201"). The correct values are in the table above. **Created = 201.**

**Rule:** pick the status that matches **the action you performed**: create → 201, read/replace → 200, delete → 204, missing → 404, bad input → 400.

### 7.4 The Builder pattern (why `ResponseEntity.status(...).body(...)` chains)
- A **creational design pattern** (covered in detail in the LLD module).
- It builds an object **step by step through chained method calls**: each call sets one attribute.
- **Purpose:** create many variations of an object **without writing a constructor for each combination**.

### 7.5 Custom error bodies (started, continued next session)
- You can return your own error body: `ResponseEntity.status(HttpStatus.NOT_FOUND).body(...)`.
- Trying to use Spring's **`ErrorResponse`** directly failed because it is an **abstract type with no implementation of its own**. You must **write your own class that implements/extends it** (or a plain error DTO). This is done next session.

---

## PART 8: Homework and what comes next

### Homework
1. Write the **PATCH** (partial update) and **DELETE** endpoints for developers.
2. Read the **`ResponseEntity` documentation** and look at its methods.
3. Make sure **PostgreSQL** is installed and reachable: run the code file the instructor shares. An instance may already come with the Spring Boot setup, but check it works. If it doesn't, install it using the instructions shared on the group, so you can connect the code to the database next lecture.

### Class logistics
- The class code is pushed to a repository at the end of each session, with a **separate repo for each group** (the batches are at different points).
- **Attendance:** you must write and run the same code during the lecture. Being present but not working can mean losing attendance for that session.
- Fill in the **feedback form** after the session.

### Next session
- **Custom serialization/deserialization:** what to do when the request body *doesn't* match the class.
- **Persistence:** what JPA is, connecting the project to a **database**, and how JPA makes queries easy (replacing the `HashMap`).

---

## Quick-revision cheat sheet

| Concept | One-liner |
|---|---|
| Spring Boot | Spring + auto-configuration + embedded server + starter dependencies |
| `@SpringBootApplication` | `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| IoC | the framework calls your code, not the other way round |
| Bean | object whose lifecycle is managed by the Spring container |
| Maven / `pom.xml` | build tool + its XML config (dependencies, plugins) |
| JPA / JPQL | spec mapping classes ↔ tables / OO query language over entities |
| API vs Protocol | API = *what*, Protocol = *how* |
| Endpoint | one URL + method in an API |
| REST | style with constraints: client–server, stateless, resources with URIs, uniform interface |
| `@RestController` | `@Controller` + `@ResponseBody` (Jackson serializes the return value) |
| `@RequestMapping` on class | common URL prefix for all methods |
| `@PathVariable` | `/developers/{id}` → **locate** |
| `@RequestParam` | `?skill=React` → **filter** |
| `@RequestBody` | JSON body → Java object |
| `Content-Type: application/json` | tells the server the body is JSON |
| `AtomicLong.getAndIncrement()` | thread-safe unique ids |
| Jackson + getters | no getter → field missing from JSON; no setter → field not read |
| `@JsonCreator` | which constructor/factory Jackson uses to deserialize |
| `ResponseEntity` | you control status + headers + body |
| `HttpStatus.CREATED` | 201, the correct status for POST |
| Builder pattern | chained calls build an object step by step |
| PUT vs PATCH | full replace vs partial update |
| API versioning | `/api/v1` → `/api/v2` without breaking clients |

## Self-test questions
1. Why shouldn't the frontend talk to the database directly? *(security, performance, logic placement)*
2. Name the three annotations inside `@SpringBootApplication` and what each does.
3. Library vs framework: which one shows Inversion of Control?
4. Is REST a protocol? *(No: it's an architectural style made of constraints.)*
5. `/developers/5?skill=Java`: which part uses `@PathVariable`, which uses `@RequestParam`, and why?
6. Why `AtomicLong` instead of `long count++`?
7. A field is missing from your JSON response. What's the most likely cause?
8. What status should a successful POST return, and how do you return it in Spring?
9. What problem does the Builder pattern solve?
10. Why did returning `ErrorResponse` directly fail?
