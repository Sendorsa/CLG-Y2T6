# Lecture 02 (4 Nov): REST APIs and Developer Profiles

> Sources: lecture transcript, handwritten `Note.pdf`, `flashcards.csv`
> Project: **DevConnect**, a platform for finding developers by skill, inviting them to projects, and so on.

---

## 0. Recap of Lecture 01

**The 5 problems DevConnect solves**
1. **Discoverability**: there is no central database of developers and their skills
2. **Searching by skills**
3. **Trust layer**: no login, authentication or authorization yet
4. **Invitation / application workflow**
5. **Notifications**

**What a backend is responsible for**
- **Routing**: send each incoming request to the right handler
- **Validation**: enforce business rules
- **Authentication and authorization**
- **Persistence**: store data in a database
- **Response formation**: build the response that the frontend renders

**Spring Framework vs Spring Boot vs Spring AI**
- **Spring Framework** is the base framework.
- **Spring Boot** is a wrapper layer on top of Spring.
- **Spring AI** is another layer on top of Spring, used for building AI-enabled apps.

**What Spring Boot gives you**
- **Auto-configuration**: it configures beans based on the dependencies on the classpath
- **Starter dependencies**: for example, `spring-boot-starter-web` bundles Tomcat, Spring MVC and Jackson
- **Embedded server** (Tomcat by default; other embedded servers are also available) that receives and handles HTTP requests, so you don't install a separate server
- **Spring Initializr**: generates the whole project structure for you
- **Spring Data JPA**: saves data to a database using the Java Persistence API

**Maven** is a build automation tool with 3 jobs:
1. Dependency management (download, cache and manage libraries)
2. Build lifecycle
3. Project standardization

**Maven workflow:** validate `pom.xml` → download and cache dependencies → compile `.java` to `.class` → run unit tests → package into a `.jar` → run integration tests → install the jar in the local cache → deploy to a local or remote artifact repository

**`pom.xml` defines three key things:** the Java version, the dependencies, and the build plugins.

---

## 1. How a Spring Boot App Starts

**Step 1: the JVM runs `main()`.** The main method lives in `DevConnectApplication.java`.

```
src/
├── main/
│   ├── java/
│   │   └── com/devconnect/devconnect/      ← groupId + artifactId = root package
│   │       └── DevConnectApplication.java  ← main() lives here
│   └── resources/
│       ├── static/        ← CSS, JS, images
│       ├── templates/     ← ready-made template files
│       └── application.properties
└── test/
```

```java
@SpringBootApplication
public class DevConnectApplication {
    public static void main(String[] args) {
        SpringApplication.run(DevConnectApplication.class, args);
    }
}
```

> You never install or start Tomcat yourself. `SpringApplication.run(...)` starts the embedded server and wires up everything.

---

## 2. Project Identity: Group, Artifact, Package

These are set in Spring Initializr and map to tags in `pom.xml`.

| Field | Meaning | Convention / Example |
|---|---|---|
| **Group ID** | Unique ID of the organization or team that owns the project | Your domain in **reverse order**: `devconnect.com` → `com.devconnect` |
| **Artifact ID** | Unique name of the project being built | Becomes the base name of the build output, e.g. `devconnect.jar` / `.war` |
| **Package Name** | Root Java package where the main application class and its sub-packages live | `com.devconnect.devconnect` |

> These are **conventions**, not rules. The app still works if you break them, but they keep projects readable.

---

## 3. `@SpringBootApplication`

This is a **convenience annotation**, a shortcut that equals these three together:

| Annotation | What it does |
|---|---|
| `@SpringBootConfiguration` | Flags the class as a **source of configuration** (the "headquarters" where everything starts). It can declare `@Bean` methods. |
| `@EnableAutoConfiguration` | The "magic button". It **guesses and configures beans based on the classpath dependencies** (DB connection, web server, etc.) |
| `@ComponentScan` | Scans the project packages for classes marked `@Component`, `@Service`, `@Repository` or `@Controller` and registers them |

Anything written as `@Something` on a class or method is an **annotation**. Annotations tell Spring what a class or method does, how it is mapped, or which standard it follows.

---

## 4. Library vs Framework → Inversion of Control (IoC)

Both a library and a framework are pre-written code that you use without reading its implementation. The difference is **who is in control**:

| | Library | Framework |
|---|---|---|
| Who's in control | **You** | **The framework** |
| Who calls whom | Your code calls the library | The framework calls your code |
| Metaphor | The library fills the blanks in *your* code | *Your* code fills the blanks in the framework |
| Examples | NumPy, Pandas, scikit-learn, Lodash, jQuery, Axios, Three.js | Spring Boot |

```python
import numpy as np   # you decide when and how np.* gets called
```

**Inversion of Control (IoC)** means the framework becomes the controlling authority. Spring's rules decide that a directory is the source directory and that the class marked `@SpringBootApplication` is the entry point. Spring runs your app. You don't run Spring.

---

## 5. Spring Beans and Dependency Injection (intro)

- **A plain class has these problems:** you create objects yourself (`new ClassB()`), wire their dependencies yourself, and manage their creation and destruction yourself.
- **A Spring Bean** is **just a Java object**, nothing special. The difference is that it is **created, configured and managed by the Spring IoC container**. You never write `new` for a bean.
- **Dependency Injection (DI):** if Bean A needs Bean B, Spring **automatically injects B into A**.

```
Plain Java:   class A { B b = new B(); }   ← you manage it
Spring:       Spring creates B and hands it to A  ← container manages it
```

> The lecture said `@Component` vs `@Bean` will be covered later.

---

## 6. Stereotype Annotations (the layers)

`@ComponentScan` finds these. All of them make a class a Spring-managed component:

| Annotation | Layer | Responsibility |
|---|---|---|
| `@Component` | Generic | General Spring-managed component. Use it when nothing more specific fits. |
| `@Service` | Service | **Business logic**: calculations, rules, workflows |
| `@Repository` | Data access | Stores and retrieves data from a DB or external store, and turns it into usable formats |
| `@Controller` | Web | Takes incoming HTTP requests and **routes them to the correct service** |
| `@RestController` | Web (REST) | `@Controller` + `@ResponseBody` |

> `@Service`, `@Repository` and `@Controller` are **specialised forms of `@Component`**.

---

## 7. Configuration Files

### `application.properties`
This is the central configuration file for **Spring Boot properties**.
```properties
server.port=8080
```
Change a value once here instead of hard-coding it everywhere.

### `application.properties` vs `.env`
| `application.properties` | `.env` |
|---|---|
| Only for **Spring Boot** properties | For **OS environment variables** |

Both are configuration files.

### Maven Wrapper (`mvnw`, `.mvn/wrapper/maven-wrapper.properties`)
It **pins the Maven version** so every team member builds with the same version. The instructor hit a Maven version error during class, which is exactly the problem the wrapper prevents.

---

## 8. Package Structure (convention)

```
com.devconnect.devconnect
├── controller/    ← HTTP entry points
├── service/       ← business logic
├── repository/    ← data access
├── dto/
│   ├── request/   ← incoming request objects
│   └── response/  ← outgoing response objects
├── config/        ← configuration classes
├── security/      ← security files and configs
└── util/          ← helpers shared across layers
```
**DTO = Data Transfer Object.** The only purpose of this layout is a clean, readable codebase. Spring would still work if everything sat in one package.

---

## 9. First Controller: `HealthController`

**What a controller does:** it handles incoming HTTP requests by **routing them to the correct business logic in the service layer**.

```java
@RestController   // = @Controller + @ResponseBody
public class HealthController {

    @GetMapping("/health")
    public String health() {
        return "DevConnect backend is live and healthy";
    }

    @GetMapping("/api/v1/status")
    public Map<String, Object> status() {
        Map<String, Object> map = new HashMap<>();
        map.put("service", "DevConnect");
        map.put("status", "running");
        map.put("version", "1.0.0");
        map.put("timestamp", LocalDateTime.now());
        return map;   // Jackson turns this into JSON automatically
    }
}
```

### Key annotations
| Annotation | Purpose |
|---|---|
| `@ResponseBody` | Send the method's **return value as the HTTP response body** |
| `@GetMapping("/path")` | Map an HTTP **GET** on that path to this method |
| `@PostMapping("/path")` | Map an HTTP **POST** on that path to this method |
| `@PathVariable` | Bind a **segment of the URL path** to a method parameter |

### How routing connects to HTTP
The **HTTP request line** is the **first line of an HTTP request**. It holds the **method**, the **resource path** and the **protocol version**, e.g. `GET /profile HTTP/1.1`.
The 2nd part (`/profile`) is the **resource locator**: the path inside the app plus any query params.
`@GetMapping("/health")` tells Spring: *any GET to `/health` goes to this method*. The return value becomes the HTTP response sent back to the **same client**.

### Jackson: Java object → JSON
- **JSON** is a lightweight text data format used to exchange data in API responses.
- A frontend **cannot render a Java `Map`**, because it is a Java object.
- Spring Boot uses the **Jackson** library to convert any returned Java object to **JSON** automatically.
- In the Computer Networks course you built responses by hand: write a string line by line, then convert it to bytes. Spring does this for you.
- You *can* hand-write a JSON string, but you're then responsible for the exact formatting, and one small mistake breaks it. **Return Java objects instead.**
- There are no `if/else` chains on the URL path. The annotations handle routing.

---

## 10. Testing with `curl`

`curl` is a terminal command that sends HTTP requests.

```bash
curl http://localhost:8080/health
# DevConnect backend is live and healthy

curl -i http://localhost:8080/health
# -i also prints the response status line and headers
# HTTP/1.1 200
# Content-Type: text/plain
# Content-Length: ...

curl -i http://localhost:8080/api/v1/status
# Content-Type: application/json   ← Jackson converted the Map
# {"service":"DevConnect","status":"running","version":"1.0.0","timestamp":"..."}
```

| Return type | Content-Type |
|---|---|
| `String` | `text/plain` |
| `Map` / object | `application/json` |

---

## 11. First POST Endpoint

Developer-profile logic **should not live in `HealthController`**. Give each concern its own controller.

```java
@RestController
public class ProfileController {        // later refactored to DeveloperController

    @PostMapping("/api/v1/developers")
    public String createDeveloper() {
        return "Developer created";     // placeholder: nothing is actually created yet
    }
}
```

**Ways to send input to an HTTP request:**
1. **Path variable** (`@PathVariable`): part of the URL, e.g. `/api/v1/developers/{id}`. If the variable segment is missing, the URL is not valid.
2. **Request body**: the transcript cuts off here, so the details are coming next lecture. Its use is sending JSON data in a POST/PUT request.

---

## 12. API vs REST API vs Endpoint vs API Contract

| Term | Definition |
|---|---|
| **API** | An interface that software components use to talk to each other |
| **REST API** | An API that follows a **defined set of rules, optimized for communication over the internet** |
| **API Endpoint** | **One resource path + one HTTP method**, handled by one controller method. `/health` and `/api/v1/status` are *endpoints*, not APIs. |
| **API Contract** | The precise, agreed description of how a client may talk to a server: **which URLs exist, which HTTP methods each accepts, what data the client must send, what the server returns, and which status codes signal success or each kind of failure** |

**An API can have just one endpoint or many.** For example, one Developer API can have several:
```
/api/v1/developers ─┬─ Create developer profile  → POST
                    ├─ List all profiles         → GET
                    └─ Update a profile          → PUT / PATCH
```

> Each API contract should **list its own status codes**, even though generic HTTP codes exist.

---

## 13. Git and GitHub Workflow

| Term | Meaning |
|---|---|
| **Git** | Version control: tracks code changes version by version |
| **GitHub** | Hosted service that stores Git repos remotely |
| **Remote origin** | Reference from your local repo to the GitHub-hosted repo |
| `git add` | Move changed files to the **staging area** |
| `git commit` | Save staged changes to the **local** repo with a message |

> `git init` is run in the **project root**. Spring Initializr already creates `.gitignore` and `.gitattributes` for you.

```bash
git init                                    # in the project root
git add .                                   # stage everything
git commit -m "first spring boot application health check"
git remote add origin <github-repo-url>     # link to GitHub
git push -u origin main                     # upload
```
> If terminal authentication fails, add the remote and push from **IntelliJ's Git settings** instead (the instructor did this in class).

---

## 14. Coming Up Next Lecture
- Create the first **DTO** (`Developer` class) for incoming POST requests
- **GET** all developers, and GET one developer by ID
- **PUT / PATCH** to update a profile, with their annotations
- **Custom HTTP responses** (status codes)
- Add a **service layer** to separate business logic out
- **Filter developers by skill** in the service layer
- Start looking at **unit tests**

> **Study tip from the instructor:** a **pre-read** is added to the curriculum sheet before each session. Read it beforehand so the live-coding pace (which speeds up from next class) feels familiar.

---

## Quick Revision Cheat-Sheet

- **JVM → `main()` → `SpringApplication.run()`** starts the embedded Tomcat and the app
- **`@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`**
- **Library** = you're in control. **Framework** = it's in control. That is **IoC**.
- **Bean** = a Java object managed by the Spring container. **DI** = Spring injects the beans a class depends on.
- **Layers:** Controller (routing) → Service (business logic) → Repository (data)
- **`@RestController` = `@Controller` + `@ResponseBody`**
- **Jackson** turns a Java object into JSON automatically
- **Endpoint** = path + HTTP method. **API** = a group of endpoints. **Contract** = URLs + methods + request/response + status codes.
- **Group ID** = reverse domain. **Artifact ID** = project/jar name. **Package** = where `main` lives.
- `application.properties` holds Spring config (`server.port=8080`). `.env` holds OS env vars.
- **Maven Wrapper** = everyone uses the same Maven version
- `curl -i` shows the status line and headers along with the body
