# Lecture 05 (18 Nov): Layered Architecture, Separation of Concerns, IoC and Dependency Injection

> Sources: the lecture transcript, `Note.pdf` (handwritten class notes) and `flashcards.csv`.
> Project context: the **DevConnect** app, which has a `Developer` resource at `/api/v1/developers`.

---

## 0. Quick Recap of the Last Session

| Concept | Key point |
|---|---|
| **API vs API endpoint** | API = the set of rules that let software components talk to each other. Endpoint = one specific URL path mapped to one operation on a resource. |
| **REST** | An architectural style built around **resources** and **HTTP methods**. |
| **Class path** | The URL path mapped to a controller class or method, e.g. `/api/v1/developers`. A path on the class applies to all its methods; method mappings add to it. |
| **Jackson** | Spring uses it to serialize Java objects to JSON and back automatically. You don't do it by hand. |

### Endpoints already built in `DeveloperController`

| Method | Path | Annotation(s) | What it does |
|---|---|---|---|
| GET | `/api/v1/developers` | `@GetMapping` | Returns all developers in the in-memory `Map` as a `List` |
| GET | `/api/v1/developers/{id}` | `@GetMapping("/{id}")` + `@PathVariable` | Returns one developer by ID |
| GET | `/api/v1/developers/search?skill=java` | `@GetMapping("/search")` + `@RequestParam` | Filters developers by skill |
| POST | `/api/v1/developers` | `@PostMapping` + `@RequestBody` | Creates a developer and returns **201 Created** |
| PUT | `/api/v1/developers/{id}` | `@PutMapping("/{id}")` | Replaces a developer. Returns **404** if it doesn't exist, otherwise **200** |

- `@RequestParam` options: `required` (is the parameter mandatory?) and `defaultValue` (the value used if it's missing). In class, the search method also declared a `count` param that wasn't actually used.
- On PUT, if the developer exists, the old entry is removed, the new one from the request body is added, and `ResponseEntity.ok(developer)` is returned.
- **On POST, the user does not send the ID.** The server assigns it with an atomic counter and also sets the `createdAt` timestamp in the constructor. The user sends name, email, phone, bio, city, skills, LinkedIn/GitHub URLs and years of experience.

### Anatomy of an HTTP POST request (PDF p.1)
```
POST /api/v1/developers HTTP/1.1      ← request line (method, path, version)
Content-Type: application/json        ← headers
                                      ← blank line
{ "name": "Ayush",                    ← request body (the Developer JSON)
  "email": "ayush@scaler.com", ... }
```

### Annotations and `ResponseEntity`
- `@RestController` = `@Controller` + `@ResponseBody`. It marks the class as a controller, and Jackson automatically serializes the return values into the response body.
- `ResponseEntity` lets you set the **status code, headers and body** yourself.
  - If you return a plain object, Spring wraps it for you and **always sends 200 OK**.
  - Spring **does not check your business logic.** If something "failed" logically but you still return an object, the client gets a 200. You have to send the correct status yourself. (The only exception: if an exception is thrown, Spring sends an error status by default. Exception handling gets its own session.)
  - Common forms:
    ```java
    ResponseEntity.ok(body);
    ResponseEntity.status(HttpStatus.CREATED).body(dev);
    new ResponseEntity<>(dev, HttpStatus.NOT_FOUND);
    ```
- Proper error responses (an error class and exception handling) will be covered in a **separate session**. For now, return an empty `Developer` along with the error status.

---

## 1. New Business Rule: Duplicate Check → `409 Conflict`

**Problem:** sending the same POST twice created two identical developers, because there was no duplicate check.

**Rule:** reject a new developer if **another developer already has the same email or phone number**.

```java
for (Developer existing : developerStore.values()) {
    if (existing.getPhoneNumber().equals(developer.getPhoneNumber())
        || existing.getEmail().equals(developer.getEmail())) {   // Strings → use .equals(), not ==
        return ResponseEntity.status(HttpStatus.CONFLICT).body(developer);
    }
}
```

| Status | Meaning | When to use |
|---|---|---|
| **200 OK** | Success | Spring's default |
| **201 Created** | Resource created | Successful POST |
| **400 Bad Request** | Malformed or invalid input | Bad input |
| **404 Not Found** | Resource doesn't exist | e.g. PUT or GET for an unknown ID |
| **409 Conflict** | Request clashes with existing data | **Duplicate resource** |

> Tip from class: if you're not sure which code fits, search for something like *"HTTP status code for resource already exists"*. The answer here is 409.

**Demo:** POST Pushkar → 201. POST the same Pushkar again → **409**. GET shows only **one** Pushkar.
(The data resets on restart because the store is an in-memory `HashMap` with no persistent storage yet.)

---

## 2. Why the Controller Is Doing Too Much

**MVC recap:** the **Model** holds the data, the **View** renders the user interface, and the **Controller** routes HTTP requests to the right model functions and builds the response for the view.
- So the controller **is** responsible for building the `ResponseEntity`.
- It is **not** responsible for business logic, managing users, or the store/DB.

Right now `DeveloperController` does all of this:
1. Receives HTTP requests ✅ *(its job)*
2. Validates business rules (no duplicate email or phone) ❌
3. Manages the in-memory store (the `HashMap`) ❌
4. Generates developer IDs ❌
5. Builds HTTP responses ✅ *(its job)*

The controller is already around 80–90 lines with only a few endpoints (it would pass 100 with PATCH and DELETE added) and no validation, authentication or authorization. Future features (creating projects, applying to open projects, owner-only actions, updating project metadata, notifications) would push it to **thousands of lines** that are hard to read and maintain, and where it's hard to find any given logic.

**Solution → Layered Backend Architecture.** This is a standard industry convention.

---

## 3. Layered Backend Architecture (PDF p.1–2)

```
Client ──HTTP Request──▶ ┌──────────────────────┐
                         │   CONTROLLER LAYER   │  @RestController
                         └──────────┬───────────┘
                                    │ calls
                         ┌──────────▼───────────┐
                         │    SERVICE LAYER     │  @Service
                         └──────────┬───────────┘
                                    │ calls
                         ┌──────────▼───────────┐
                         │  REPOSITORY LAYER    │  @Repository  (a.k.a. DAO / DB layer)
                         └──────────┬───────────┘
                                    │ calls
                              ┌─────▼─────┐
                              │ DATABASE  │
                              └───────────┘
```

The client sends a request to **domain + port + URL**. Since URLs are mapped to controller methods, the **controller layer** receives it first.

### Responsibilities of each layer

| Layer | Does ✅ | Does NOT ❌ |
|---|---|---|
| **Controller** | • Parses HTTP requests (path variables, request params, request body)<br>• Calls the relevant **service** methods<br>• Formats and creates the HTTP response (status code, body, error message) | **No business logic, no database access** |
| **Service** | • Holds **all business rules and validations**<br>• Coordinates multiple operations<br>• Makes decisions: *"Can this action happen?"* (authorization, validity) | **No HTTP knowledge** (no parsing, no response building), **no direct DB access** |
| **Repository** | • Reads from and writes to the database<br>• Knows SQL / JPA<br>• Returns domain entities | Knows **nothing** about business logic or HTTP. It just does what the service asks |

### Rules of the flow
- Requests **always enter through the controller**. They never go straight to the service or repository.
- Calls only go **one way, downward**: Controller → Service → Repository → DB.
  - A service **never** calls a controller. A repository **never** calls a service or controller. A repository talks **only** to the DB.
  - A service *can* call other methods in the service layer.
- **Data going down** travels as method **parameters**. **Data coming back up** travels as **return values**.

```
Controller → Service → Repository → DB
Controller ← Service ← Repository ← DB   (return values)
Controller → builds response → Client
```

### Why these rules matter

| Benefit | Explanation |
|---|---|
| **Testability** | You can test business logic (the service) without starting HTTP or a database. Each layer can be tested on its own. |
| **Maintainability** | Each layer has **one reason to change**. Routing change → controller. New validation → service. DB change → repository. |
| **Reusability** | Many controllers can use the same service (home screen, project page, analytics dashboard...). |
| **Replaceability** | You can swap PostgreSQL for MongoDB by changing **only the repository layer**. |
| **Clarity** | New engineers immediately know where to look for each kind of code. |

---

## 4. Separation of Concerns (SoC)

> **SoC is the principle that each part of a program should address a separate, well-defined concern.** If something about a concern changes, only that part of the program should be updated. It is **the fundamental principle behind layered architecture.**

- OOP already works this way: a `Developer` class owns its own attributes and behaviour (updating its email, adding a skill), so a change to developer logic stays inside that class.
- Concerns in our layers:
  - **Controller:** How is the HTTP request processed? How is the response built? Which service method handles this request?
  - **Service:** Which business rules apply to this operation?
  - **Repository:** How is the data retrieved, stored, updated or removed?
- SoC is used everywhere, not just in layered architecture. **LLD is built entirely on it**, and it connects to the SOLID principles (Single Responsibility) covered next term.

---

## 5. The New Problem: Managing Dependencies

Once the code is split into layers, the controller **depends on** the service, and the service depends on the repository. Who creates these objects?

### Singleton (quick definition)
- Normally you can create as many objects of a class as memory allows.
- **Singleton** is a design pattern that **restricts a class to a single shared instance** across the app. The first creation makes the object, and every later request returns that same object.
- Service classes only need **one** instance. Without singletons, a service used in 50 places would mean 50 objects.
- Doing this by hand is *your* responsibility. **Spring automates it with annotations.**

### Doing it manually causes tight coupling (PDF p.3)

```java
// BAD: tight coupling
public class DeveloperController {
    // Creating the dependency yourself — tightly coupled
    private DeveloperService service = new DeveloperServiceImpl();

    // Problems:
    // 1. DeveloperController is hardwired to DeveloperServiceImpl
    // 2. Cannot swap for a different implementation (e.g., for testing)
    // 3. If DeveloperServiceImpl needs its own dependencies,
    //    DeveloperController needs to know about those too (transitive dependency)
    // 4. Every class that needs a service creates its own instance
    //    (no sharing, potential memory waste)
}
```

- **Dependency:** the controller *depends on* the service because it calls the service's methods.
- **Tight coupling:** a change in one class forces a change in another, because it creates its dependency directly (the object creation is hard-coded). This breaks SoC.
- **Loose coupling** (the goal): a class depends only on an **interface**, so the implementation can change without touching the class. The lecture only named this; it is covered properly later.

### Interfaces and abstraction (PDF p.3–4)
- **Abstraction** means hiding what shouldn't be visible. The controller doesn't need to know *how* service methods work.
- **Class** = blueprint of an object, with attributes **and** method implementations.
- **Interface** = blueprint of a class (a "blueprint of a blueprint"). It has only **method signatures**, no implementations. It defines *what* an implementing class must provide, not *how*.

```java
// Interface: signature only
int add(int x, int y);

// Class: signature + implementation
int add(int x, int y) { return x + y; }
```
> The class wrote this as `void add(...)`, but a `void` method can't `return x + y`, so it is `int` here.

### The Impl1 / Impl2 story (PDF p.4)
```
Application ── Controller1 ──▶ Service (interface) ◀── Controller2
                                  /          \
                               Impl1        Impl2
```
- Controller1 and Controller2 both use `Impl1` through `new Impl1()`.
- Later, Controller2 needs a different behaviour, so you write `Impl2` for the same interface.
- Now you have to **edit Controller2 by hand** to say `new Impl2()`. **A change in the implementation forces a change in the controller. That is tight coupling.**
- Goal: change implementations **without touching the controller**. You get this by handing control to Spring, which is **Inversion of Control**.

---

## 6. Inversion of Control (IoC)

> **IoC is a design principle where control of object creation and wiring moves from your code to a framework.** Instead of your code calling the framework ("pull"), the framework calls your code ("push") and provides its dependencies.

| Without IoC | With IoC (Spring) |
|---|---|
| **You** create objects | **Spring** creates objects |
| **You** connect them | **Spring** connects them (wiring) |
| **You** manage their lifecycle | **Spring** manages their lifecycle |

You just add the right **annotations**, and the framework takes over instantiation, wiring and deletion.

---

## 7. Spring IoC Container, Component Scan and Beans

- **Spring Bean:** a Java object whose creation, instantiation, wiring and lifecycle are **managed by Spring**.
- **Spring IoC Container:** the part of Spring that creates, wires and manages beans. The ready container is the **Application Context**.
- `@SpringBootApplication` (on the main `DevConnectApplication` class) is a composite of 3 annotations: `@SpringBootConfiguration`, `@EnableAutoConfiguration` and **`@ComponentScan`**.
- **`@ComponentScan`:** It tells Spring to scan **the package and all sub-packages** for annotated classes and register them as beans.

### How the container starts up (PDF p.5)
```
Spring scans your packages
   ↓
Finds classes annotated with @Component, @Service, @Repository, @Controller
   ↓
Creates one instance of each (singleton by default)
   ↓
Looks at each class's constructor parameters
   ↓
Finds the right bean for each parameter
   ↓
Wires them together (Dependency Injection)
   ↓
Application Context is ready — all beans connected
```

---

## 8. Dependency Injection (DI)

> **DI:** a class **receives** its dependencies from outside, usually through its constructor, instead of creating them itself. DI is how Spring carries out IoC.

### Constructor Injection (recommended) (PDF p.5)
```java
@Service
public class DeveloperServiceImpl implements DeveloperService {

    private final DeveloperRepository developerRepository;

    // Spring sees this constructor.
    // It looks for a bean of type DeveloperRepository.
    // It creates one and passes it in here.
    public DeveloperServiceImpl(DeveloperRepository developerRepository) {
        this.developerRepository = developerRepository;
    }
}
```
- You only **declare** what you need as constructor parameters. Spring finds the matching bean and injects it.
- `final` field: the dependency is set once and can't change.
- Other kinds, such as **field injection**, will be covered in later sessions.

---

## 9. Bean-Defining Annotations (PDF p.6)

| Annotation | Layer | Special behaviour |
|---|---|---|
| `@Component` | Any | Generic bean. Use it when none of the others fit. |
| `@Service` | Business logic | No extra behaviour, but makes the role semantically clear. |
| `@Repository` | Data access | Enables automatic exception translation (`DataAccessException`). |
| `@Controller` | Web layer | Enables request mapping (routes based on class and method paths). |
| `@RestController` | Web API layer | `@Controller` + `@ResponseBody` (automatic JSON ⇄ Java). |
| `@Configuration` | Config | Marks a class that can define `@Bean` methods (used later in the project). |

`@Service`, `@Repository` and `@Controller` are all specialized forms of `@Component`.

---

## 10. Refactoring DevConnect: Moving Logic into the Service Layer

**Step 1: Create a `DeveloperService` interface** (signatures only, each with a doc comment).
```java
public interface DeveloperService {
    /** Returns a list of all developers. */
    List<Developer> getAllDevelopers();

    /** Retrieves a developer profile by id. @param id developer id @return the developer */
    Developer getDeveloperById(Long id);

    /** Returns developers having the given skill. @param skill skill to filter by */
    List<Developer> getDevelopersBySkill(String skill);
}
```
> The code compiles even without an implementation. That is the point of the interface: it shows *what* exists, not *how* it works.
> At runtime it fails until an `@Service` implementation exists, because Spring has no bean to inject.

**Step 2: Inject the service into the controller through its constructor and delegate.**
```java
@RestController
@RequestMapping("/api/v1/developers")
public class DeveloperController {

    private final DeveloperService developerService;

    public DeveloperController(DeveloperService developerService) {
        this.developerService = developerService;
    }

    @GetMapping
    public ResponseEntity<List<Developer>> getAllDevelopers() {
        return ResponseEntity.ok(developerService.getAllDevelopers());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Developer> getDeveloper(@PathVariable Long id) {
        return ResponseEntity.ok(developerService.getDeveloperById(id));
    }

    @GetMapping("/search")
    public ResponseEntity<List<Developer>> getBySkill(@RequestParam String skill) {
        return ResponseEntity.ok(developerService.getDevelopersBySkill(skill));
    }
}
```
- The controller now has **zero business logic**. It extracts the input, calls the service, wraps the result in a `ResponseEntity` and returns it.
- The controller doesn't care **how** the service is implemented. It only knows the method exists. **That is SoC in action.**

**Remaining work (next session):** move create, update and the duplicate check into `DeveloperServiceImpl`, and move the `HashMap` store and ID generation into a `DeveloperRepository`.

### Good coding habits mentioned in class
- Clear names make code readable. Also write comments for each method that describe **what it does, each parameter, and what it returns**.

---

## 11. Rapid Revision (Flashcards)

| Term | Definition |
|---|---|
| API | Rules that let software components communicate |
| API Endpoint | A specific URL path that maps to one operation on a resource |
| REST | Architectural style for networked APIs built around resources and HTTP methods |
| HTTP Request Method | A verb (GET, POST, PUT...) that indicates the action on a resource |
| Class Path | URL path mapped to a controller class or method, e.g. `/api/v1/developer` |
| `@GetMapping` / `@PostMapping` / `@PutMapping` | Map GET / POST / PUT (replace) requests to a method |
| `@PathVariable` | Reads a value from the URL path (e.g. an ID) |
| `@RequestParam` | Reads a query parameter. Options: `required`, `defaultValue` |
| `@RequestBody` | Deserializes the request body into a Java object |
| `@RestController` | `@Controller` + `@ResponseBody` |
| `@ResponseBody` | Serializes the returned object into the response body |
| Jackson | Library that converts Java ⇄ JSON |
| `ResponseEntity` | Wrapper for setting status code, headers and body |
| 200 / 201 / 404 / 409 | OK (default) / Created (POST) / Not Found / Conflict (duplicate) |
| Duplicate Check | Reject a developer whose email or phone already exists |
| Layered Architecture | Controller → Service → Repository, with one-directional calls |
| Controller Layer | Parses HTTP, calls the service, builds the response. No BL, no DB |
| Service Layer | Business logic and validations. No HTTP, no direct DB |
| Repository Layer | Reads and writes the DB. No business logic |
| MVC | Model (data), View (UI), Controller (routes requests) |
| Separation of Concerns | Each part of a program handles one well-defined concern |
| Singleton | Only one shared instance of a class in the app |
| Inversion of Control | The framework controls object creation, wiring and lifecycle |
| Dependency Injection | A class receives its dependencies from outside (usually the constructor) |
| Spring IoC Container | Creates, wires and manages beans |
| Spring Bean | An object whose lifecycle is managed by Spring |
| Component Scan | Scans packages and sub-packages to find annotated classes and register them as beans |
| `@Component` / `@Service` / `@Repository` | Generic bean / business-logic bean / data-access bean |
| Interface | Method signatures only. Hides the implementation |
| Tight Coupling | A change in one class forces a change in another (because it creates its dependency directly) |
| Constructor Injection | Recommended DI: dependencies passed in through the constructor |

---

## 12. Likely Exam and Viva Questions
1. What does each layer do, and what must each layer *not* do?
2. Why can't a repository call a service? Which way does data flow?
3. Name 5 benefits of layered architecture.
4. Define SoC and explain how it relates to layered architecture.
5. What is tight coupling? Show it with `new DeveloperServiceImpl()` inside the controller.
6. IoC vs DI: IoC is the *principle*, DI is the *technique* Spring uses to apply it.
7. Walk through the Spring IoC container's startup steps.
8. What is the default bean scope? (**Singleton**)
9. Why is constructor injection recommended? (dependencies are explicit, can be `final`, easy to test)
10. Which status code do you return for a duplicate resource? (**409 Conflict**)
11. What does Spring return if you return a plain object even though business logic failed? (**200 OK**, so you have to set the status yourself)
