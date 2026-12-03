# Lecture 01 — Backend Foundations: Why Frameworks, Why Spring Boot (3 Nov)

> Sources: the lecture transcript and `flashcards.csv` in this folder.
> The transcript has speech-to-text noise, so these notes give the meaning rather than a word-for-word copy. Where the lecture was loose on a detail, a **⚠ Note** gives the correct version.

---

## 0. Course logistics

| Component | Details |
|---|---|
| **Live lectures** | 3 per week. Each Spring Boot concept is taught on the running project, with hands-on practice and a **dashboard assignment** after each class. |
| **Labs** | ~9–10 labs. In each lab you add features to your project using that week's concepts, and the **given test cases must pass**. |
| **Take-home assignments** | Also given, on top of the dashboard assignments. |
| **Grading 1: Assignments** | Your PSP (problem-solving %) counts toward the assignment marks. Graded by test cases, so **every test case must pass** and there is **no partial marking**. The end-term exam works the same way. |
| **Grading 2: Project** | Built step by step through the labs. **If you submit the whole project only at the end, you get 0.** A **viva** follows, and if you can't defend your code you get 0. |
| **Grading 3: End-term exam** | Exact weightages are on the syllabus sheet. |
| **AI policy** | AI is allowed on the project **only if you fully understand your code**. **No AI** in assignments or labs. |
| **Attendance (online)** | Be present for **≥ 80% of the session**. Typing "present" in chat does nothing. |

---

## 1. The course project: **DevConnect**

### The problem
Student X is good at an Express backend and wants hackathon teammates: a React frontend dev, a DB person (PostgreSQL or Mongo) and a UI or mobile designer. Finding them through WhatsApp groups or one-to-one messages runs into these problems:

| Pain point | What goes wrong |
|---|---|
| **Discoverability** | No one can see who needs teammates or who is available. |
| **Relevance** | A chat message doesn't show someone's skills, past projects, year or proof of skill. |
| **Trust** | You can't check that a person is really from your college or is who they claim to be. |
| **Tracking** | Many applications arrive from many places, so it's hard to track or accept and reject them. |
| **Notifications** | People miss invites, and applicants never hear back. |

### The pain points become features
1. **Developer profiles**: info, skill sets and projects. Users must not be able to change other users' data.
2. **Search and filter** developers by skill (for example, show only React devs).
3. **Verification and auth**: for example, allow only `@sst.scaler.com` sign-ups. At minimum, you must be logged in to apply.
4. **Collaboration projects**: description, purpose and required skills.
5. **Invitation workflow**: the owner filters candidates and invites them, and the invitee accepts or rejects.
6. **Application workflow**: a developer applies to an open project, and the owner accepts (the developer joins) or rejects (the developer is notified).
7. **Notification system**: for invites, accepts and rejects.
8. *Extras:* project updates feed and live chat for project members.

> We build a **monolith**: one application that does everything.

---

## 2. Why we need a framework (the "weekend Express project" problem)

Say your Express + Mongo weekend project grows to **200 colleges**:
- 50–100 devs are working in the **same codebase** at the same time.
- It stores **passwords**, so one security bug is a real breach.
- A bug in the invite flow could add a **5th member to a 4-member team** (business rule broken).
- A **mobile app** launches, so changes made for the web must not break the mobile API.

➡ You need a framework that gives you **structure, conventions, safety nets and operational readiness**.

**Framework**: a pre-built structure that decides how application code is organised and which conventions it follows.
- **Structure**: everyone knows where each piece of code goes.
- **Conventions**: the framework sets the boring setup parameters for you.

---

## 3. Why Java + Spring Boot?

- **Static typing**: most mistakes are caught at **compile time**.
- **Mature ecosystem**: Spring Framework since **2003**, Spring Boot since **~2013–14**.
- **Industry use**: banks, e-commerce and SaaS companies (Netflix, Amazon, Flipkart). Big hiring market.
- Closest fit to **OOP and SOLID principles**, which leads to loosely coupled designs.

### "But AI is all Python?" (myth busted)
- The end user sees **no difference** between frameworks. The output is a web app either way.
- Pick the tool for the job: **Python** has the best LLM and agent libraries, **FastAPI** gives low-latency APIs, and **Spring Boot + Java** suits scalable systems.
- **Microservices** split an app into **loosely coupled services** (search, mail, onboarding and so on) so there's no single point of failure. The core can be Java/Spring, and an AI-heavy part can be a Python microservice connected through **APIs**.
- **Monolith**: a single app that does all tasks. This is what we build.
- **Spring AI**: a Spring-style framework (Java, not Python) that connects your **data, APIs and apps to generative AI**. It will be covered later in the course.

---

## 4. What is a backend?

### Client–server architecture
- **Frontend**: the part that runs in the **browser or client**. It renders the UI and takes user input.
- **Database**: makes the app **persistent**, so data survives closing the app (for example, Instagram posts, likes and comments). A DB only answers queries. It doesn't apply business logic.
- **Server**: listens on a socket address, receives requests and returns responses. Data travels as bytes or bits.

### Why not put the logic in the frontend?
1. **Security**: frontend code (JS/TS/HTML/CSS) runs on the **user's device** and can be **modified**, and **secret keys can't be stored safely** there.
2. **Performance and UX**: making the client do validation, auth and DB calls makes it slow.
3. **Multiple clients**: web, mobile and third-party apps all "like a post" the same way. The business logic should be **written once**, in the backend, and not copied into every client.

### Backend responsibilities
| Responsibility | Meaning |
|---|---|
| **Routing** | Send each incoming request to the code that handles it. |
| **Validation / business rules** | For example, "Netflix: stream on max 4 devices" or "team max 4 members". |
| **Authentication** | Establish **who** the caller is when an operation needs it. |
| **Authorization** | Make sure only the **permitted** user can access a resource. |
| **DB communication** | Prevent unauthorized, unauthenticated or invalid access to data. |
| **Response creation** | Turn the raw DB result into a format the client understands. |

### Request–response flow
```
Client ──request──▶ Backend (route → validate → authN → authZ → logic) ──query──▶ DB
Client ◀─response── Backend (process / format DB result)               ◀─data─── DB
```

### Example: the "Like" feature (same for every client)
1. Validate the request.
2. Increment the post's like count.
3. Insert a row into the `post_likes` table (post X liked by user Y).

---

## 5. Backend frameworks by language

Every framework does the same core jobs: **route HTTP requests, parse params and body, manage DB connections, handle errors, secure endpoints, authN/authZ**.

| Language | Frameworks |
|---|---|
| Java | **Spring Boot**, Quarkus, Micronaut |
| Python | Django, Flask, FastAPI |
| JavaScript | Express, Next.js, Hapi |
| Go | Gin, Echo, Fiber |
| Ruby | Rails |
| C# | .NET (ASP.NET). *Unity is a game engine, not a backend framework.* |

---

## 6. Spring Framework vs Spring Boot

| | **Spring Framework** | **Spring Boot** |
|---|---|---|
| Released | **2003** | ~2013–14 |
| What it is | Java application framework | A **layer built on top of** Spring Framework |
| Provides | **Dependency Injection**, **Web MVC** | **Auto-configuration**, **starter dependencies**, **embedded server (Tomcat)**, Spring Initializr support |
| Main pain | Lots of **manual configuration** (like writing every entry of `package.json` by hand in MERN) | Sensible **defaults** for everything (based on the Boot version), which you can still override |

### Dependency Injection (DI)
**A class gets the objects it needs from outside instead of creating them itself.**

*Analogy: car assembly plant.* The plant doesn't build its own engine, tyres or music system. It brings in the parts and **wires them into** the car. Spring does that wiring (the injection) for you automatically. (Covered in depth later with IoC and beans.)

```java
// Without DI: tightly coupled
class Car { Engine e = new Engine(); }

// With DI: the engine is supplied from outside (Spring does this)
class Car {
    private final Engine e;
    Car(Engine e) { this.e = e; }
}
```

### MVC (Model–View–Controller)
| Part | Role |
|---|---|
| **Model** | Data, business rules, DB connections |
| **View** | Presentation: HTML page or GUI, layout, UI |
| **Controller** | The bridge. It receives input, talks to the Model and picks the View to render. |

**Spring MVC** is Spring's web MVC framework, included in Spring Boot through `spring-boot-starter-web`.

### What Spring Boot adds
1. **Auto-configuration**: default config based on the Boot version and the dependencies on the classpath.
2. **Starter dependencies**: one dependency pulls in a compatible bundle (for example, `starter-web` brings Spring MVC, Tomcat and Jackson).
3. **Embedded Tomcat**: run the app directly, with no separate server to deploy to.
4. **Spring Data JPA**: work with DB objects without writing SQL for basic CRUD.

### Spring Data JPA ("Spring JPA")
> Called *one of the most powerful tools in Spring Boot* in the lecture.

- **Old way:** 100 data accesses meant 100 SQL queries. If 30 of them use the same table and its structure changes, you edit 30 queries.
- **JPA way:** you write Java classes that JPA **maps to DB tables** (it can even create the tables). Basic read, write and update need **no SQL**. Complex queries still need custom queries (JPQL or SQL).
- **Hibernate** is the ORM implementation underneath JPA. **ORM** (object-relational mapping) maps Java objects to tables.

> ⚠ **Note:** The lecture and flashcards say "DTOs are linked to tables". In standard Spring terms, the class mapped to a table is an **Entity** (`@Entity`). A **DTO (Data Transfer Object)** is a plain class used to carry data in API requests and responses. The **Entity ↔ DTO mapping** is taught in a later lecture (Lecture 5).

---

## 7. Spring Initializr ([start.spring.io](https://start.spring.io))

A web tool that generates a ready-to-use Spring Boot project skeleton as a zip. IntelliJ Ultimate has it built in, but the Community edition doesn't.

**Settings used in class (DevConnect):**
| Option | Value |
|---|---|
| Project (build tool) | **Maven** |
| Language | **Java** |
| Spring Boot version | **4.1.2** in class (pick the current stable default) |
| Name / Artifact | `DevConnect` |
| Packaging | **Jar** (the alternative is War, explained later) |
| Configuration | **Properties** (`application.properties`), not YAML |
| Java | **17** |
| Dependency | **Spring Web** |

Click **Generate**, unzip, then open in IntelliJ or VS Code.

> **Homework:** have the project set up before the next class.

### Common import error (IntelliJ Community)
If the project shows a Maven error on import: **Settings → Build Tools → Maven → Maven home path: change "Maven wrapper" to "Bundled (Maven 3)"**. VS Code had no issue.

### Project structure
```
DevConnect/
├── .idea/                 # IntelliJ settings
├── .mvn/                  # Maven wrapper config / properties
├── pom.xml                # Maven config (dependencies, Java version, plugins)
├── src/
│   ├── main/
│   │   ├── java/.../DevConnectApplication.java   # entry point (main method)
│   │   └── resources/application.properties
│   └── test/              # mirrors the structure of main/
└── target/                # compiled output (.class, .jar)
```

```java
@SpringBootApplication
public class DevConnectApplication {
    public static void main(String[] args) {
        SpringApplication.run(DevConnectApplication.class, args); // app starts here
    }
}
```

---

## 8. Maven

A **build automation tool for Java**, comparable to **npm** (JS) or **pip** (Python). It does three things:
1. **Dependency management**: downloads and caches libraries.
2. **Build**: compiles `.java` to `.class`, runs tests and packages a **jar** or **war**.
3. **Standardisation**: a fixed project layout and conventions.

### Dependencies
A **dependency** is any library, framework, service or module your code needs to **build or run**.
- **External:** downloaded libraries (password hashing, DB drivers, JSON handling, Spring itself, payment gateway clients, clients for services like PostgreSQL or Redis).
- **Internal:** your own module or package used by another part of the project.

### Maven build lifecycle
```
validate → compile → test → package → verify → install → deploy
```
| Phase | Does |
|---|---|
| validate | Checks that `pom.xml` and the project are correct |
| compile | Turns `.java` into `.class` |
| test | Runs the unit tests |
| package | Builds the **jar** or **war** |
| verify | Runs integration checks (for example, third-party integrations work) |
| install | Puts the jar in the **local Maven cache** (`~/.m2`) |
| deploy | Publishes or deploys the artifact |

*(The flashcard gives the short version: validate, compile, test, package, deploy.)*

### `pom.xml` (Project Object Model)
**XML basics:** the first line declares the XML **version and encoding**. Then comes a single **root element**, and every other element sits under it as **child** elements (elements at the same level are **siblings**).

Maven's config file, always in the **project root**. It describes the project: **Java version, dependencies and build plugins**.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>                                  <!-- root element; everything else is a child -->
  <parent>                                 <!-- MOST IMPORTANT TAG -->
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>...</version>                 <!-- the ONLY Spring version you pick -->
  </parent>

  <groupId>com.example</groupId>           <!-- organisation / group that owns the project -->
  <artifactId>devconnect</artifactId>      <!-- project / module name -->

  <properties>
    <java.version>17</java.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
      <!-- no <version>: the parent manages it -->
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>                  <!-- available only when tests run -->
    </dependency>
  </dependencies>

  <build><plugins>...</plugins></build>
</project>
```

| Element | Meaning |
|---|---|
| `<parent>` = **spring-boot-starter-parent** | Libraries and languages keep releasing new versions (Python 2 to 3, Java 8 to 17), and not every version works with every other. The parent **manages compatible versions** of all dependencies. You choose only the parent version and the Java version, and you never write `<version>` on individual Spring dependencies. Without it, you would have to work out compatible versions for 20–30 libraries by hand. |
| `groupId` | Organisation or group that owns the project |
| `artifactId` | Project or module name within the group |
| `scope` | **When** the dependency is available: compile, test or runtime |
| **Jar** | Java ARchive, the packaged compiled code |

---

## 9. Spring Boot starters used in this course

| Starter | Used for |
|---|---|
| `spring-boot-starter-web` | REST APIs, with **embedded Tomcat** and **Jackson** (Java ↔ JSON) |
| `spring-boot-starter-data-jpa` | DB access through **JPA / Hibernate** |
| `spring-boot-starter-security` | **Authentication and authorization** |
| `spring-boot-starter-validation` | **Bean Validation API** for validating API requests |
| `spring-boot-starter-test` | **JUnit** (unit tests), **Mockito** (mock objects), **MockMvc** (testing API or controller endpoints without a real server) |

**API testing tools:** **Swagger UI**, a simple browser UI for calling your endpoints (the main tool in this course), and **Postman** where possible.

> ⚠ **Note:** The lecture paired Mockito with integration tests. Mockito is really a **mocking** library, mostly used in **unit tests** to replace real dependencies with fakes.

---

## 10. Course roadmap (what's coming)

| # | Topic |
|---|---|
| 1 | ✅ Backend basics, client–server, request–response cycle, Spring vs Boot, starters, auto-config, project setup |
| 2 | First endpoint (**health API**), REST APIs, HTTP methods, status codes, path variables, query params, request body, **in-memory CRUD**, Git branches, PRs, code review |
| 3 | **Service layer**, **Dependency Injection**, **IoC**, **Spring Beans**, bean annotations and lifecycle, Git merge conflicts |
| 4 | Persistence: **PostgreSQL** through **JPA + Hibernate + Spring Data** (data no longer lost on restart), with a quick revision of DB concepts |
| 5 | DB **relationships**, **lazy loading**, **Entity ↔ DTO mapping** |
| 6 | Full **API contract**, error responses, API documentation |
| 7 | **Search** (by skill or keyword), **pagination** (Pageable, Slice), **JPQL**, the **N+1 query problem**, GitHub workflows |
| 8–9 | **Auth**: password management, input validation, duplicate accounts, then **JWT**, security filter chain, stateless auth, **role-based access** (only the owner edits a project) |
| — | **Transactions** at the application level (application code + DB queries), **file upload** (with a brief look at the **FTP** protocol) |
| — | **Testing**: unit, integration, regression, concurrency |
| — | **Debugging and observability**: loggers, stack traces |
| — | **Secrets and configuration**, **CSRF** (Cross-Site Request Forgery) |
| — | **CI/CD pipeline** (automatic tests and deploy) |
| Final | Course recap and final project scope |

---

## 11. Quick-revision glossary (from flashcards)

| Term | Definition |
|---|---|
| Backend | Server side: validation, authN, authZ, business logic, DB communication |
| Front End | The part that runs in the browser or client |
| Client–Server Architecture | Clients send requests to a server listening on a socket address, and the server returns responses |
| Routing | Sending each request to the code that handles it |
| Authentication | Establishing the caller's identity |
| Authorization | Only the permitted user can access a resource |
| Persistence | Data stored in a DB survives closing the app |
| Framework | Pre-built structure that dictates code organisation and conventions |
| Spring Framework | Java framework (2003) with DI and Web MVC |
| Spring Boot | Layer on Spring with auto-config, starters and an embedded server |
| Dependency Injection | Required objects are supplied from outside, not created by the class |
| Auto Configuration | Boot sets defaults based on its version and the dependencies |
| Starter Parent | Parent pom that manages compatible dependency versions |
| Spring Initializr | start.spring.io, which generates a project skeleton |
| Maven | Java build tool: dependencies, compile, test, package |
| pom.xml | Project Object Model in the root: dependencies, Java version, plugins |
| Maven Lifecycle | validate, compile, test, package, (verify, install,) deploy |
| Dependency | External or internal library, framework, service or module the code relies on |
| Group ID / Artifact ID | Owning organisation / project or module name |
| Scope | When a dependency is available: compile, test or runtime |
| Jar | Java archive of compiled code |
| MVC / Model / View / Controller | Data and rules / presentation / input bridge that picks the view |
| Spring MVC | Spring's web MVC framework, included in Boot |
| Tomcat | Embedded web server bundled with Boot |
| Spring (Data) JPA | DB objects and basic CRUD without SQL |
| DTO | Data Transfer Object (see the ⚠ note in §6: tables map to Entities) |
| Hibernate | ORM implementation behind JPA |
| Jackson | Converts Java ↔ JSON |
| JUnit / Mockito | Unit-test framework / mocking framework |
| Swagger UI | Browser UI for testing APIs |
| Static Typing | Types checked at compile time, so mistakes are caught early |
| Microservices / Monolith | Many loosely coupled services / one app doing everything |
| Spring AI | Spring framework connecting data, APIs and apps to generative AI |

---

## 12. Likely viva / exam questions
1. Why can't authentication or validation live on the frontend? *(The code can be modified, secrets are exposed, it's slow, and logic would be duplicated across clients.)*
2. List the backend's responsibilities. *(Routing, validation, authN, authZ, DB access, response formatting.)*
3. Spring Framework vs Spring Boot? *(Boot = Spring + auto-config + starters + embedded Tomcat.)*
4. What is DI? Give an analogy. *(Car assembly plant brings in parts from outside.)*
5. Explain MVC.
6. What does `spring-boot-starter-parent` do, and why are there no `<version>` tags on dependencies?
7. Walk through the Maven lifecycle.
8. What's in `pom.xml`? What are groupId, artifactId and scope?
9. How does JPA reduce SQL maintenance? *(Change the mapping in one class, not 30 queries.)*
10. Why Java and Spring Boot when AI tooling is mostly Python? *(Scalability, static typing, maturity, jobs. Microservices let you mix languages.)*
