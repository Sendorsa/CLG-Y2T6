# Spring Boot — Lecture 3 (5 Nov): REST APIs, Controllers & Data Models

> Sources: lecture transcript (`03 - 5 Nov - Service Layers and Dependency Injection.txt`) + `flashcards.csv`.
> **Heads-up:** despite the file name, the lecture itself covered REST design, controller annotations and the Developer model. Service layers / DI were *not* taught in this session. A short primer is at the end (§10) and is marked as extra material, not from the lecture.

---

## 0. Recap of Lectures 1–2

| Concept | Meaning |
|---|---|
| **Backend** | Server side: takes requests, applies business logic, talks to the DB |
| **HTTP request–response cycle** | Client sends a request → server processes it → server returns a response |
| **API** | Set of rules/definitions that let two software systems (or modules: frontend ↔ backend ↔ DB) talk and exchange data |
| **Endpoint** | One specific address/path + method inside an API |
| **Library vs Framework** | *You* call a library. A framework calls *your* code (**Inversion of Control**) |
| **Spring Framework** | Java framework that manages components and their dependencies through the **IoC container** |
| **Spring Boot** | Spring plus auto-configuration and an **embedded server**, so there's very little boilerplate |
| **MVP** | Turn the project's problems into features and build the minimum viable product |

**Project:** *DevConnect*, a platform that connects developers (profiles, projects, skills).

---

## 1. Why Spring Boot? (Manual server vs annotations)

In the earlier health-check demo the code had to:
1. Create and start an `HttpServer` by hand
2. Send every request to a `route()` method
3. Parse the request path by hand and pick an action with `if/else`

**Spring Boot removes all of that:**
- No manual server. If a controller exists, Spring Boot **starts an embedded Tomcat** on its own.
- No manual path parsing. **Annotations** map URLs to methods.
- The port (and optionally the bind address) come from `application.properties`. The default is localhost:8080.
- The `main` method only does one thing: it runs the application class (`SpringApplication.run(DevConnectApplication.class, args)`). All the manual server and routing code was deleted from it.
- **Project structure:** root package `com.devconnect.devconnect`. Inside it, create a `controller` package (controllers) and a `model` package (data models).

```java
@RestController
public class HealthController {
    @GetMapping("/health")
    public String health() { return "OK"; }
}
```

**Annotation** = a metadata tag on a class or method that tells the framework how to configure, route or manage it.

**Package** = a folder-like grouping of related classes, e.g. `controller`, `model`.

---

## 2. API vs Protocol

| | Protocol (HTTP) | API |
|---|---|---|
| Defines | The **structure/format** of messages | **What** messages and data two programs can exchange |
| Analogy | The envelope format | What's allowed inside the envelope |

- A **UI** is how a human talks to a computer. An **API** is how one program talks to another.
- **API contract** = the agreed inputs and outputs for each endpoint (e.g. which fields a project object returns: id, name, owner, members, skills, metadata…).
- One API → **many endpoints**. For example, `/api/v1/developers` supports GET (list) and POST (create).

---

## 3. REST (Representational State Transfer)

- An **architectural style** for distributed systems. It is **not** a protocol or a standard.
- It's a set of **constraints**. Following them makes APIs **scalable and maintainable**.

### Core constraints

1. **Client–Server Separation**
   - The client doesn't care how the server stores data. The server doesn't care how the client renders the UI.
   - They talk **only** through the API contract, so each side can be developed independently.

2. **Statelessness**
   - Every request carries **all the info needed** to process it. The server stores **no session state** between requests.
   - Auth example: the server *hands out* a cookie/token. Attaching it to every later request is the **client's** job. The server just checks it on each request.

3. **Uniform Interface**
   - Resources are identified and represented the same way everywhere in the API.
   - The frontend only needs to know the endpoint. The backend returns the resource in a format both understand (JSON).
   - **Resource identification through URLs:** everything (developer, project, skill) is a **resource** with its **own unique URL**. Don't fetch skills or projects through `/developers`.
   - Data models map directly to URL patterns.

### Collection vs single-item URLs

| Type | Example | Purpose |
|---|---|---|
| Collection | `GET /api/v1/developers` | List all developers |
| Collection + filter | `GET /api/v1/developers?skill=react` | Filter the list |
| Single item | `GET /api/v1/developers/{id}` | One developer |
| Collection | `GET /api/v1/projects` | List all projects |
| Single item | `GET /api/v1/projects/{id}` | One project |

### URL design rules

| Rule | ✅ Good | ❌ Bad |
|---|---|---|
| Use **nouns**, not verbs | `/developers` | `/getDevelopers` |
| **Plural** for collections | `/developers` | `/developer` |
| **Lowercase + hyphens** | `/join-requests` | `/joinRequests` |
| **Version** your API | `/api/v1/...` | `/api/...` |

Versioning lets you release `v2` later **without breaking** existing `v1` clients.

---

## 4. HTTP Methods

| Method | Purpose | Safe? | Idempotent? |
|---|---|---|---|
| **GET** | Read a resource or list | ✅ | ✅ |
| **POST** | Create a new resource | ❌ | ❌ |
| **PUT** | **Full** update | ❌ | ✅ |
| **PATCH** | **Partial** update | ❌ | ❌ (generally; not discussed in class) |
| **DELETE** | Remove a resource | ❌ | ✅ |

- **Safe** = doesn't change server state. Only **GET** is safe.
- **Idempotent** = calling it N times leaves the server in the same state as calling it once.
  - *PUT example:* setting developer 1's email to `xyz@scaler.com` 3 times still gives one developer with that email.
  - *POST:* calling it twice creates **two** resources, unless a business rule (e.g. unique email) rejects the second one.

### DevConnect developer endpoints

| Method | Path | Action |
|---|---|---|
| GET | `/api/v1/developers` | List all developers |
| GET | `/api/v1/developers/{id}` | Get one developer |
| GET | `/api/v1/developers/search?skill=...` | Search by skill |
| POST | `/api/v1/developers` | Create a profile |
| PUT | `/api/v1/developers/{id}` | Replace the whole profile |
| PATCH | `/api/v1/developers/{id}` | Update some fields |
| DELETE | `/api/v1/developers/{id}` | Delete a profile |

> GET and POST on `/api/v1/developers` share a path but are **different endpoints** because the HTTP method differs.

---

## 5. The Data Model

"Model" means two different things:
- **Data layer:** a **database entity**. One model class = one DB table, and its fields = the columns.
- **Spring MVC (Model-View-Controller):** the data passed to the view layer.

**JPA (Java Persistence API)** is a specification that maps Java objects ↔ relational tables, so a model's fields are stored as table columns automatically. Apply **normalization** in the model itself (e.g. split `firstName`/`lastName` if you need to).

### `Developer` model

```java
package com.devconnect.model;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class Developer {
    private Long id;
    private String name;
    private String email;
    private String bio;
    private List<String> skills;
    private String linkedinUrl;
    private String githubUrl;
    private Integer yearsOfExperience;
    private String city;
    private LocalDateTime createdAt;   // ALWAYS have this in production tables

    public Developer() {
        this.skills = new ArrayList<>();
        this.createdAt = LocalDateTime.now();
    }

    public Developer(Long id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.skills = new ArrayList<>();
        this.createdAt = LocalDateTime.now();
    }

    // getters & setters for each field ...
    public LocalDateTime getCreatedAt() { return createdAt; }
    // NO setCreatedAt(): it's set once, at creation

    // SAFE: append, don't replace
    public void setSkills(List<String> skills) {
        if (this.skills == null) this.skills = skills;
        else this.skills.addAll(skills);
    }

    public void addSkill(String skill) {
        if (skills == null) skills = new ArrayList<>();
        skills.add(skill);
    }
}
```

### Key points
- **Field choices made in class:** the `id` can be `int` or `Long`, either is fine. The class also asked for LinkedIn and GitHub URLs, years of experience and location (`city` was added later for the search example). **Company/current role was left out** because the users are students, so it's outside the initial scope.
- **Private attributes + public getters/setters** = encapsulation. Fields can only be accessed in controlled ways.
- **`createdAt`** is good practice for every table (logging/auditing). It's set in the constructor with `LocalDateTime.now()`. **No setter**, because it should never change.
  - Variation: if you want the time the row was *saved to the DB*, JPA can set it at persist time instead.
- **The unsafe setter problem:** `this.skills = skills;` **replaces** the existing list. A developer with `[React, Hadoop, Express]` who adds `[GenAI]` would lose the old skills. Also, Java passes the list *reference*, so if the caller later changes their list, the developer's skills change too.
  - **Fix:** if the list is null, initialize it. Otherwise call `addAll()`.
- **Null-safety:** `addSkill` initializes the list if it's null (covers the empty-constructor case) to avoid a `NullPointerException`.
- Mac tip: **Option + Enter** in IntelliJ auto-imports.

---

## 6. Controller Annotations

| Annotation | Purpose |
|---|---|
| `@RestController` | Marks a class as a controller. Methods return **data (JSON)** directly in the response body |
| `@RequestMapping("/api/v1/developers")` | **Base path** at class level, combined with each method's path |
| `@GetMapping` | Handles GET: retrieve |
| `@PostMapping` | Handles POST: create |
| `@PutMapping` | Handles PUT: full update |
| `@PatchMapping` | Handles PATCH: partial update |
| `@DeleteMapping` | Handles DELETE: remove |
| `@PathVariable` | Binds a `{segment}` of the URL path to a parameter |
| `@RequestParam` | Binds a **query-string** value (`?key=value`) to a parameter |
| `@RequestBody` | Binds the request payload (JSON) to a Java object |
| `@ResponseBody` | Writes the return value into the response body (already implied by `@RestController`) |

### Path variable vs request parameter

```
https://devconnect.com/api/v1/developers/42                     ← 42 is a PATH VARIABLE
https://devconnect.com/api/v1/developers/search?skill=java&city=bangalore
                                              └── query/request params, after "?", joined by "&"
```

- **Path variable:** part of the resource path, written in `{curly braces}`. Identifies *which* resource.
- **Request parameter:** comes after `?`. Used to **filter, sort, search or paginate**.

### Full controller example

```java
@RestController
@RequestMapping("/api/v1/developers")
public class DeveloperController {

    // In-memory "DB" (no persistence yet)
    private final Map<Long, Developer> developerStore = new HashMap<>();
    private final AtomicLong idCounter = new AtomicLong();   // thread-safe ID generator

    // GET /api/v1/developers/{id}
    @GetMapping("/{id}")
    public Developer getDeveloperById(@PathVariable Long id) {
        return developerStore.get(id);
    }

    // Multiple path variables
    @GetMapping("/skills/{skill1}/{skill2}")
    public List<Developer> getBySkills(@PathVariable String skill1,
                                       @PathVariable String skill2) {
        return new ArrayList<>();
    }

    // GET /api/v1/developers/search?skill=java&city=bangalore&count=15
    @GetMapping("/search")
    public List<Developer> getDeveloperBySkillAndLocation(
            @RequestParam String skill,                              // required (default)
            @RequestParam(required = false) String city,             // optional
            @RequestParam(defaultValue = "10") int count) {          // default value
        // iterate developerStore, check each developer's skills (naive O(n))
        return new ArrayList<>();
    }

    // POST /api/v1/developers   body: {"name":"Rhea","email":"...","skills":[...]}
    @PostMapping
    public Developer createDeveloper(@RequestBody Developer developer) {
        System.out.println(developer.getName() + " " + developer.getEmail());
        Long id = idCounter.incrementAndGet();
        developerStore.put(id, developer);
        return developer;
    }
}
```

### `@RequestParam` options
- `required` defaults to **true**. Leaving out a required param makes the request fail (400).
- `required = false` makes it optional.
- `defaultValue = "10"` is used when the client doesn't send it (and makes the param optional). Example: `?skill=java&count=15` returns the top 15, and leaving out `count` returns 10.
- Query parameters are used to **filter, sort, search or paginate** a resource. (The instructor said "request body" at one point here but was describing query params.)

### Request body
HTTP request format: **request line** (method, path, version) → **headers** → **blank line** → **body**.
- GET usually has **no body**.
- POST / PUT / PATCH carry a body (usually JSON).
- The JSON keys must **match the model's fields/constructor** so Jackson can map them. Otherwise deserialization fails.

### Jackson
A library that **serializes** Java objects → JSON (responses) and **deserializes** JSON → Java objects (`@RequestBody`). The frontend can't read Java objects, so this conversion is essential.

### `@ResponseBody`
Lets you control what the HTTP response looks like. You don't have to leave all the (de)serialization to Jackson and can do it yourself. That's covered **next session**, along with the exact structure the request/response body should follow.

**DTO (Data Transfer Object)** = a plain object that carries data between layers or across the API boundary.

---

## 7. In-Memory Storage (until we add a DB)

- `Map<Long, Developer> developerStore`: ID → Developer
- `AtomicLong`: a **thread-safe** counter (`java.util.concurrent.atomic`) for unique IDs
- **Get by id:** `developerStore.get(id)`
- **Search by skill:** loop over every developer and check their skill list. ⚠️ This is inefficient. The real design will use a **normalized `developer_skills` table** with an **index** for fast lookups.

---

## 8. Assignment (from the lecture)
- Work **only in the controller file**.
- Implement endpoints for the given paths and request bodies, e.g.:
  - Get all developers by skill
  - POST: create a developer from the request body, give it the next ID, add it to `developerStore`
- Use the Spring docs the instructor shares. GitHub repo link is on the syllabus sheet.
- Assignments for the first two lectures were due to be posted the day after this lecture. Solve them over the Diwali break.

**Admin notes**
- **Attendance:** if you don't respond in chat during the lecture, you can be marked absent. You're expected to code along in your IDE.
- **Labs** start the week after Diwali, with senior TAs (and the instructor) there to help with doubts. Until then, contact the instructor directly.

---

## 9. Quick Revision / Likely Questions

1. **Library vs framework?** You call a library. A framework calls you (IoC).
2. **Is REST a protocol?** No. It's an architectural style, a set of constraints.
3. **Three REST constraints covered?** Client–server separation, statelessness, uniform interface.
4. **Which HTTP method is safe?** Only GET.
5. **Idempotent methods?** GET, PUT, DELETE. POST is not.
6. **PUT vs PATCH?** Full update vs partial update.
7. **`/getUsers` vs `/users`?** `/users`: nouns and plural.
8. **`/joinRequests` vs `/join-requests`?** `/join-requests`: lowercase with hyphens.
9. **Why `/v1`?** So new versions don't break old clients.
10. **`@PathVariable` vs `@RequestParam`?** A `{segment}` in the path vs a `?key=value` in the query.
11. **What converts JSON ↔ Java?** Jackson.
12. **Why no `setCreatedAt()`?** It's set once, when the object is created, and should never change.
13. **What's wrong with `this.skills = skills`?** It replaces existing skills and shares the caller's reference. Use `addAll`.
14. **What does `@RequestMapping` on a class do?** Sets a base path for every method in the class.
15. **Why `AtomicLong`?** Thread-safe unique ID generation.
16. **Who starts the server in Spring Boot?** Spring Boot, using embedded Tomcat. The port comes from `application.properties`.
17. **What is JPA?** A spec that maps Java objects to relational tables.

---

## 10. Extra (NOT covered in the lecture): Service Layer & Dependency Injection primer

*This lecture's title suggests these topics come next. Here's a short preview.*

**Layered architecture:**
```
Controller  →  Service  →  Repository  →  Database
(HTTP I/O)    (business    (data access,
               logic)       JPA)
```
- **Controller** (`@RestController`): handles HTTP only (parse input, return a response).
- **Service** (`@Service`): business logic (validation, rules, combining data).
- **Repository** (`@Repository`): DB access.
- Right now our controller does all three (it even holds the `developerStore` map). Moving that logic into a service is the next step.

**Dependency Injection (DI):** classes don't create their own dependencies with `new`. The **Spring IoC container** creates the beans (`@Component`, `@Service`, `@Repository`, `@RestController`) and **injects** them where they're needed.

```java
@Service
public class DeveloperService { /* store + logic here */ }

@RestController
@RequestMapping("/api/v1/developers")
public class DeveloperController {
    private final DeveloperService service;
    public DeveloperController(DeveloperService service) {  // constructor injection (preferred)
        this.service = service;
    }
}
```
Benefits: loose coupling, easier testing (you can inject mocks), one shared instance (beans are singletons by default).
