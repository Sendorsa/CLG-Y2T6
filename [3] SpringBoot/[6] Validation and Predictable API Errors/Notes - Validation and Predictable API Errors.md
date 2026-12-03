# Lecture 06 (19 Nov): Validation and Predictable API Errors

> **Sources:** the lecture transcript (`06 - 19 Nov - ...txt`) and `flashcards.csv`.
> The transcript is auto-generated and noisy, so the code below is a cleaned-up rebuild of what was shown in class.
> **Heads-up:** despite the title, most of this class was about **moving business logic from the Controller into a Service layer**. It also covered interfaces vs abstract classes, a **first look at exception handling** (why returning `null` is bad) and a **generic PATCH endpoint using a `Map`**. Full error handling (the "predictable API errors" part) has its own later session.

---

## 1. Where we are (recap)

- The project is a developer platform with **Developers** and **Projects**.
- Last session we created a `DeveloperService` **interface** with:
  - `getAllDevelopers()`
  - `getDeveloperById(Long id)`
  - `getDevelopersBySkill(String skill)`
- **Class setup:** each group gets its own GitHub repository holding the latest code. **`git clone`** it to get a local copy.
  - Git basics you're expected to know: pull code from the remote repo, create a branch, switch branches, and open a pull request. A dedicated Git session comes later. (Side note from class: Git's creator has talked about redesigning Git around agentic workflows, so today's push/PR flow may change.)
- **In-class exercise (10 min):** open `DeveloperController` and find (a) the **business logic** and (b) the **memory-access logic** (code that reads or writes the in-memory store). For each one, design a suitable `DeveloperService` method and call it from the controller.
- **Today's tasks:**
  1. Add service methods for **POST** (create) and **PUT** (replace).
  2. Write the **service implementation** class.
  3. Move the in-memory store and all business logic out of the controller.
  4. Build **PATCH** (partial update) using a `Map`.
  5. Homework: build the **Project API** the same way.

---

## 2. Layered architecture: who does what

| Layer | Job | Knows about HTTP? |
|---|---|---|
| **Controller** | Receives HTTP requests, turns JSON into Java objects (deserialization), calls the service, wraps the result in a `ResponseEntity` | **Yes**, and it is the only layer that does |
| **Service** | Business logic: validation, duplicate checks, assigning IDs, rules | **No** |
| **DAO / Repository** | Stores and fetches data in the database (an in-memory `Map` for now) | No |

**Key rules:**
- The service **never reads the request body**. The controller deserializes the JSON into a `Developer` and **passes that object** to the service.
- The controller **does not care** whether the email or phone already exists. That is business logic, so it belongs in the service.
- A controller method should be about **one line**: call the service, return a `ResponseEntity`.

---

## 3. Refactoring POST: `createDeveloper`

### Before: logic inside the controller
The controller used to:
1. **Validate** that no developer already has the same **email/phone**. If one did, it returned **409 CONFLICT**.
2. **Assign an ID** to the new developer.
3. **Add the skills** to the developer.
4. **Add the developer** to the in-memory store.

### After: the controller only delegates
```java
@PostMapping
public ResponseEntity<Developer> createDeveloper(@RequestBody Developer developer) {
    // Jackson has already turned the JSON into a Developer object
    return ResponseEntity.status(HttpStatus.CREATED)
                         .body(developerService.createDeveloper(developer));
}
```

Service interface method:
```java
Developer createDeveloper(Developer developer);
```

---

## 4. Refactoring PUT: `replaceDeveloper`

- **Old controller logic:** if the store doesn't contain the developer, return **NOT FOUND**. Otherwise remove the old profile and add the new one.
- **New controller:**
```java
@PutMapping("/{id}")
public ResponseEntity<Developer> replaceDeveloper(@PathVariable Long id,
                                                  @RequestBody Developer developer) {
    return ResponseEntity.ok(developerService.replaceDeveloper(id, developer));
}
```
- Service interface method: `Developer replaceDeveloper(Long id, Developer developer);`

> An interface only **declares** methods. Until a class implements them, **no code actually runs**.

---

## 5. The service implementation class

### Package and naming conventions
- Create a package called **`impl`** (short for implementation).
- Name the class **`DeveloperServiceImpl`**.
- Another common convention: prefix interfaces with `I`, e.g. `IDeveloperService` for the interface and `DeveloperServiceImpl` for the class.

```java
@Service                       // or @Component: both register it as a Spring bean
public class DeveloperServiceImpl implements DeveloperService {
    ...
}
```

### `@Service` vs `@Component`
- Both make the class a **Spring-managed bean**, so it can be **autowired** (injected automatically) into the controller.
- `@Service` is a specialised `@Component`. It just marks the class as part of the service layer. `@Component` alone would still work for wiring.

### `implements` = a contract
- As soon as you write `implements DeveloperService`, the IDE shows an **error**.
- **Why:** a class that implements an interface **must implement every method** declared in that interface.
- **Exception:** if the class is declared **`abstract`**, it may skip some methods.
- **But** an abstract class **cannot be a `@Service`**, because you **cannot create an object** of an abstract class, so Spring cannot make a bean from it.
- IDE tip: the "Implement methods" quick-fix copies every signature from the interface for you. Mark each one with `@Override`. It is optional, but it makes the compiler check that the method really overrides something.

---

## 6. Side topic: abstract classes and inheritance (the Payment example)

**When to use an abstract class:** when building a **hierarchy** where subclasses share some attributes and behaviour. The abstract class acts as a **template or base version**.

**Example:** a premium subscription (e.g. 1–2 free projects, then you must pay). Payments can be made by **UPI, credit card, debit card, wallet or net banking**. Every type has an `amount` and a `transactionId`, but each also has its own extra fields.

```java
public abstract class Payment {
    protected double amount;
    protected String transactionId;

    public Payment(double amount, String transactionId) {
        this.amount = amount;
        this.transactionId = transactionId;
    }

    public double getAmount() { return amount; }
    public String getTransactionId() { return transactionId; }
}

public class CreditCardPayment extends Payment {
    private String cardNumber;              // its own attribute

    public CreditCardPayment(double amount, String txnId, String cardNumber) {
        super(amount, txnId);               // initialise the parent's attributes
        this.cardNumber = cardNumber;
    }
}

public class UpiPayment extends Payment { ... }  // inherits the same common parts
```

```
                Payment (abstract)
     ┌──────────┬────────┴────┬──────────────┐
CreditCard     UPI        DebitCard      NetBanking
```

| Concept | Meaning |
|---|---|
| **Abstraction** | Hide implementation details and expose a common structure through a base type |
| **Inheritance** | A child class automatically gets the parent's attributes and methods |
| **`extends`** | Makes a class inherit from a parent class |
| **`super(...)`** | Calls the parent's constructor or accesses its members |
| **Abstract class** | Cannot be instantiated and may leave some methods unimplemented |
| **Interface** | A pure contract of method signatures that implementers must define |

*(OOP will be covered properly in a separate module this term.)*

---

## 7. Implementing the service methods

**Step 1: move the in-memory store** out of the controller and into the service implementation.

```java
@Service
public class DeveloperServiceImpl implements DeveloperService {

    private final Map<Long, Developer> developerStore = new HashMap<>();

    @Override
    public List<Developer> getAllDevelopers() {
        return new ArrayList<>(developerStore.values());   // wrap the values in a List
    }

    @Override
    public Developer getDeveloperById(Long id) {
        if (!developerStore.containsKey(id)) {
            return null;   // ⚠️ BAD PRACTICE (see section 8). Throw an exception instead.
        }
        return developerStore.get(id);
    }

    @Override
    public List<Developer> getDevelopersBySkill(String skill) {
        List<Developer> developersWithSkill = new ArrayList<>();
        for (Developer developer : developerStore.values()) {
            if (developer.getSkills().contains(skill)) {
                developersWithSkill.add(developer);
            }
        }
        return developersWithSkill;
    }

    @Override
    public Developer createDeveloper(Developer developer) {
        // 1. validate: duplicate email / phone?
        // 2. assign an ID
        // 3. assign skills
        // 4. add to the store
        return developer;   // the service returns the object, NOT a ResponseEntity
    }

    @Override
    public Developer replaceDeveloper(Long id, Developer developer) { ... }
}
```

> **The service returns domain objects** (`Developer`, `List<Developer>`). Only the controller builds a `ResponseEntity`.

After the refactor we have three files: `DeveloperController`, the `DeveloperService` interface and `DeveloperServiceImpl`. The code was pushed with the commit message *"refactoring business logic from controller to service"*.

---

## 8. Why returning `null` is bad, and what to do instead

### The problem
- `getDeveloperById` returns `null` when the ID doesn't exist.
- The controller passes that value to `ResponseEntity.ok(...)`. We **can't see how** `ResponseEntity` or Jackson will handle it.
- If anyone forgets a null check, you get a **`NullPointerException`**: a runtime crash caused by using a member of a `null` reference.
- Returning `null` from a method is described as "**the worst possible way**" and is **never done** in real products.

### The fix: exceptions
- Java and Spring apps signal errors with **exceptions**.
- Wrap code in **try/catch** anywhere an error is possible: calls to other services, non-primitive return values that could be `null`, database connections, and so on.
- The service **throws** an exception instead of returning `null`. The controller **catches** it and returns the correct HTTP status.

```java
// Service
public Developer getDeveloperById(Long id) {
    if (!developerStore.containsKey(id)) {
        throw new RuntimeException("Developer not found");   // exact exception type: later session
    }
    return developerStore.get(id);
}

// Controller: the return type must be ResponseEntity<Developer>
@GetMapping("/{id}")
public ResponseEntity<Developer> getDeveloperById(@PathVariable Long id) {
    try {
        return ResponseEntity.ok(developerService.getDeveloperById(id));
    } catch (Exception e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(null);
    }
}
```

**How try/catch works:** code in `try` runs normally. If **any line throws**, the rest of the `try` block is skipped and control jumps to `catch`, which receives the **exception object**. There you decide what response to send.

**A bug from class:** the method's return type was still `Developer`, but the code returned a `ResponseEntity`. The fix was to change the return type to `ResponseEntity<Developer>`.

**Q from class:** *"If the developer already exists, why do we still return `HttpStatus.CREATED`?"*
**A:** Error handling hasn't been done yet. A later session covers how a service exception is turned into the **correct HTTP response** (e.g. 409 / 404). **Assignment format:** you get broken code with missing error handling, and you must add the catches and the correct controller responses.

---

## 9. PATCH: partial updates

**PATCH** updates **only the fields that are sent**. **PUT** replaces the whole resource.

- **The ID cannot be updated.** The system assigns it.
- In a PATCH, the server **doesn't know in advance which fields** the client will send.

### Two design options
| Option | How it works |
|---|---|
| **A. One endpoint per field** | The frontend decides which field changed and calls a separate PATCH endpoint for the email, name, bio, URL, and so on. This means many PATCH methods in the controller. |
| **B. One generic PATCH** ✅ (used in class) | A single endpoint accepts **any subset of fields** |

### Why use a `Map` instead of `Developer`?
If the body only contains `{"email": "..."}`, deserializing it into a full `Developer` model makes little sense. **Jackson can deserialize JSON into any suitable type**, so parse it into a **`Map<String, Object>`** of *attribute name → new value*.

```java
// Controller (class-level @RequestMapping("/api/v1/developers"))
@PatchMapping("/{id}")
public ResponseEntity<Developer> updateDeveloper(@PathVariable Long id,
                                                 @RequestBody Map<String, Object> updates) {
    return ResponseEntity.ok(developerService.updateDeveloper(id, updates));
}

// Service interface
Developer updateDeveloper(Long id, Map<String, Object> updates);

// Service impl
@Override
public Developer updateDeveloper(Long id, Map<String, Object> updates) {
    if (!developerStore.containsKey(id)) {
        return new Developer();          // placeholder; later this becomes an exception
    }
    for (Map.Entry<String, Object> entry : updates.entrySet()) {
        switch (entry.getKey()) {
            case "name"  -> updateDeveloperName(id, (String) entry.getValue());
            case "email" -> updateDeveloperEmail(id, (String) entry.getValue());
            // case "bio", "url", ... one per updatable attribute
        }
    }
    return developerStore.get(id);
}

// Helper methods: one per attribute
public Developer updateDeveloperName(Long id, String name)   { ... }
public Developer updateDeveloperEmail(Long id, String email) { ... }
```

- **Contract with the frontend:** the keys must **exactly match** the attribute names in the model.
- **Why this isn't optimal:** with a real database, **every helper would run its own DB query**, so one PATCH could trigger many queries. Later we'll use a **design pattern** that applies the whole map to **one `Developer` object** and saves it with **a single DB update**.

---

## 10. Homework (due before the next session, or no attendance)

1. **Finish PATCH:** complete the `updateDeveloper` controller method, the service method and all the helper methods. Loop over the map and update each attribute through its helper.
2. **Build the Project API** using the same layered structure:
   - **`Project` model**: decide its attributes, plus getters and setters.
   - **`ProjectController`**
   - **`ProjectService`** interface
   - **`ProjectServiceImpl`** (`@Service`, `implements ProjectService`)
   - **3 endpoints:**
     - `GET /api/v1/projects` returns all projects
     - `GET /api/v1/projects/{id}` returns a project by ID
     - `POST /api/v1/projects` creates a project
3. Expect **viva-style questions** on previous and current sessions in class. Failing them can cost attendance.

- **Deadline:** next session (about 5 days). It doesn't have to be the most optimal implementation, but it **must be attempted**. Students without the files created lose attendance.
- The instructor will share a link with **typed notes for each lecture**, all the code **file by file**, and access to the full Spring Boot codebase.

---

## 11. Glossary (from the flashcards)

| Term | Definition |
|---|---|
| **Controller** | Receives HTTP requests and returns HTTP responses |
| **Service Layer** | Holds business logic and is independent of HTTP |
| **Service Interface** | Declares the method signatures the service exposes |
| **Service Implementation** | Class that provides the actual logic for those methods |
| **`@Service`** | Marks a class as a service-layer bean so Spring detects and wires it |
| **`@Component`** | Generic annotation that registers a class as a Spring bean |
| **Autowiring** | Spring injects a bean dependency automatically, without `new` |
| **`implements`** | Commits a class to implementing every method of an interface |
| **Interface** | A contract of method signatures |
| **`@Override`** | Marks a method that overrides an interface or superclass method |
| **Abstract class** | Cannot be instantiated and may leave methods unimplemented |
| **Abstraction** | Hides implementation and exposes a common structure through a base type |
| **Inheritance** | A child automatically gets the parent's attributes and methods |
| **`extends`** | Inherits from a parent class |
| **`super`** | Calls the parent constructor or accesses parent members |
| **Null** | No object reference. Avoid it as a return value |
| **NullPointerException** | Thrown when code uses a member of a `null` reference |
| **Exception handling** | Throw exceptions to signal failure and catch them to send the correct response |
| **Try-catch** | `try` runs normally and `catch` handles anything thrown |
| **ResponseEntity** | The full HTTP response: status code and body |
| **HttpStatus** | Enum of status codes, e.g. `CREATED`, `NOT_FOUND`, `CONFLICT` |
| **Serialization** | Java object → JSON (for responses) |
| **Deserialization** | JSON → Java object (from request bodies) |
| **Jackson** | The library Spring uses for JSON ↔ Java conversion |
| **`@RequestBody`** | Binds the HTTP request body to a parameter |
| **`@PathVariable`** | Binds a URL segment (e.g. `{id}`) to a parameter |
| **`@RequestMapping`** | Maps a base path (e.g. `/api/v1/developers`) to a controller class |
| **`@PatchMapping`** | Maps HTTP PATCH requests to a method |
| **PATCH** | Partial update: only the changed fields are sent |
| **Endpoint** | A URL path plus an HTTP method |
| **Map** | Key-value collection, used here to hold the attribute names and values to update |
| **Switch case** | Runs different code depending on a value (here, the attribute name) |
| **DAO layer** | Data-access layer that stores and retrieves data from the DB |
| **Git Clone** | Downloads a copy of a remote repository to your machine (`git clone <repo-url>`) |

*(The Map flashcard has a blank "front" in the CSV, and the Git Clone card's "back" just repeats "Git Clone", so I filled in both.)*

---

## 12. Quick revision checklist

- [ ] Can I explain what belongs in the **controller** and what belongs in the **service**?
- [ ] Why must the service **never touch the HTTP request**?
- [ ] What happens when a class `implements` an interface but misses a method? What is the one exception, and why can't that class be a `@Service`?
- [ ] When is an **abstract class** better than an interface? (Think of the Payment hierarchy.)
- [ ] Why is returning **`null`** dangerous? What do we do instead?
- [ ] How does **try/catch** turn a service exception into a **404**?
- [ ] **PUT vs PATCH**: what is the difference?
- [ ] Why use **`Map<String, Object>`** for a PATCH body? What is the downside of updating one field at a time against a DB?
