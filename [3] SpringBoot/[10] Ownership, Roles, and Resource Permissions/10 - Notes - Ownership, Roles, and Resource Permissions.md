# Lecture 10 (8 Dec): DevConnect ER Design & JPA Relationships

> Sources: the class transcript (`10 - 8 Dec - ….txt`), the handwritten notes (`Note_5.pdf`), `revision.txt`, `flashcards.csv`.
> **Heads-up:** the folder is named *Ownership, Roles, and Resource Permissions*. This class built the **data model** for that: project **owner** (ownership), `ProjectMember` with a **role** enum, plus JPA relationships, cascading and fetch types. Role-based permission checks themselves come in a later session.
> Code marked **(reconstructed)** follows what was described in class. ⚠️ = transcript mistake, see [§9](#9--watch-out-mistakes-in-the-transcript).

---

## 0. Quick Map
1. ER diagram for DevConnect (entities, attributes, cardinalities)
2. `Skill` as an entity (no free-text skills)
3. Many-to-many: `@ManyToMany` + `@JoinTable`
4. Ownership: `@ManyToOne` / `@OneToMany(mappedBy)` + `@JsonIgnore`
5. Membership with metadata: `ProjectMember` (M:N split into two 1:N)
6. Enums: `@Enumerated(EnumType.STRING)`
7. Composite unique constraint
8. Cascade types and fetch types (lazy vs eager)

---

## 1. The ER diagram
```
Developer ──M:N── Skill            (join table developer_skills: developer_id, skill_id)
    │1                     │1
    │ ownership            │ membership
    │M (child)             │M
 Project ──1:M── ProjectMember ──M:1── Developer
    └──M:N── Skill         (join table project_tech_stack)
```
| Entity | Attributes |
|---|---|
| **Developer** | id (PK), name, email (UNIQUE), phone_number (UNIQUE), bio, github_url, linkedin_url, years_of_experience, created_at, updated_at |
| **Skill** | id (PK), name (UNIQUE, NOT NULL), category (enum: frontend/backend/AI/ML…) |
| **Project** | id (PK), title, description, owner_id (FK → developer), status (ENUM: open/closed/…), created_at |
| **ProjectMember** | id (PK), project_id (FK), developer_id (FK), role (ENUM), joined_at |

**Cardinality** = how many instances of one entity can relate to another. Ask both directions ("can one developer own many projects? can one project have many owners?").

| Relationship | Cardinality | How it's stored |
|---|---|---|
| Developer – Skill | **M:N** | join table `developer_skills` |
| Developer (owner) – Project | **1:N** (owner = the one **creator**) | FK `owner_id` in project |
| Developer – Project (membership) | M:N **with metadata** | entity `ProjectMember` = two 1:N |
| Project – Skill (tech stack) | M:N | join table |
Multiple admins? Not multiple owners → add an ADMIN **role** in ProjectMember. Only the owner can delete a project.

---

## 2. Skill as its own entity
Free-text skills let people write "Pithon" vs "Python" → make Skill an entity with a **unique name** and a **category** (metadata). Developer's `List<String> skills` becomes `List<Skill> skills`.
`@ElementCollection` only works for **basic values**; a relation between **two entities** needs relationship annotations.

```java
@Entity
@Table(name = "skills")
public class Skill {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name", unique = true, nullable = false)
    private String name;

    @Column(name = "category")
    private String category;          // or an enum

    public Skill() {}
}
```

---

## 3. Many-to-many (Developer ↔ Skill)
- Decide the **owning (parent) side**: "add a skill to a developer" is the operation we need → **Developer** owns it and defines the join table. Skill is the inverse side.
```java
// in Developer
@ManyToMany(fetch = FetchType.LAZY)              // no cascade for M:N (see §8)
@JoinTable(name = "developer_skills",
           joinColumns = @JoinColumn(name = "developer_id"),          // FK to the OWNING entity
           inverseJoinColumns = @JoinColumn(name = "skill_id"))       // FK to the INVERSE entity
private List<Skill> skills = new ArrayList<>();
```
- `@JoinColumn(name=…)` names the column **inside the join table** (it points to Developer's PK by default).
- `referencedColumnName` = which column of the other table to refer to (needed only if not the PK).
- For list fields prefer an **`addSkill()`** method over a setter: a setter replaces the whole list.

Same for Project's tech stack:
```java
@ManyToMany(fetch = FetchType.LAZY)
@JoinTable(name = "project_tech_stack",
           joinColumns = @JoinColumn(name = "project_id"),
           inverseJoinColumns = @JoinColumn(name = "skill_id"))
private List<Skill> techStack = new ArrayList<>();
```

---

## 4. Ownership: one-to-many / many-to-one
The **child / many side** is where the **foreign key** lives (Project has `owner_id`).
```java
// in Project (many side: REQUIRED)
@ManyToOne(fetch = FetchType.LAZY)        // don't load the owner when only editing skills
@JoinColumn(name = "owner_id")            // store only the developer's PK, not the whole object
private Developer owner;

// in Developer (one side: OPTIONAL, add only if you need "my owned projects")
@OneToMany(mappedBy = "owner", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
@JsonIgnore                               // don't serialise it into the developer's JSON
private List<Project> ownedProjects = new ArrayList<>();
```
- `mappedBy` = the **field name** on the many side that owns the FK (`"owner"`). No extra column is created on the one side.
- `@JsonIgnore` = skip during JSON serialisation/deserialisation (also prevents infinite Developer ↔ Project loops).
- Replace the old `Long ownerId` field and its getter/setter with `Developer owner`.

---

## 5. Membership with metadata: `ProjectMember`
Extra attributes (role, joined date) **can't** live in a plain `@JoinTable` → create an entity. The M:N Developer–Project becomes **two 1:N**: Project 1:N ProjectMember, Developer 1:N ProjectMember. One `ProjectMember` row = one developer's membership in one project.

```java
public enum ProjectMemberRole { ADMIN, MENTOR, MEMBER }

@Entity
@Table(name = "project_members",
       uniqueConstraints = @UniqueConstraint(columnNames = {"developer_id", "project_id"}))
public class ProjectMember {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "developer_id", nullable = false)
    private Developer developer;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "project_id", nullable = false)
    private Project project;

    @Enumerated(EnumType.STRING)
    @Column(name = "role", nullable = false)
    private ProjectMemberRole role;

    @Column(name = "joined_at", nullable = false, updatable = false)
    private LocalDateTime joinedAt;

    public ProjectMember() {}

    @PrePersist protected void onCreate() { this.joinedAt = LocalDateTime.now(); }
}

// in Project
@OneToMany(mappedBy = "project", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
private List<ProjectMember> members = new ArrayList<>();

// in Developer
@OneToMany(mappedBy = "developer", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
private List<ProjectMember> projectMemberships = new ArrayList<>();
```
Entity classes go in the **model** package.

---

## 6. Enums
- Fixed set of named constants (roles, project status, skill category); stops arbitrary strings.
- **Default storage = ordinal** (ADMIN 0, MENTOR 1, MEMBER 2): reordering the enum silently corrupts data.
- `@Enumerated(EnumType.STRING)` stores the **name** ("ADMIN").

---

## 7. Unique constraint on a combination
"A developer can be in a project only once" → `(developer_id, project_id)` must be unique.
- Single-column uniqueness → `@Column(unique = true)`.
- **Combination** → `@Table(uniqueConstraints = @UniqueConstraint(columnNames = {"developer_id", "project_id"}))`. Several `@UniqueConstraint`s can be listed, comma-separated.

---

## 8. Cascade & fetch types

### Cascading: what happens to children when you act on the parent
A foreign key already stops you deleting a referenced parent row while children point to it; cascade decides what the ORM does to children automatically.
| CascadeType | Effect |
|---|---|
| `PERSIST` | save parent → also save children |
| `MERGE` | update parent → also update children |
| `REMOVE` | delete parent → also delete children |
| `REFRESH` | reload parent from DB → also children |
| `DETACH` | detach parent from the persistence context → also children |
| `ALL` | all of the above |

| Relationship | Cascade? | Why |
|---|---|---|
| Developer → ownedProjects | `ALL` | developer deleted → their projects go too |
| Project → members | `ALL` | project deleted → membership rows are meaningless |
| Developer → skills (M:N) | **none** | other developers share the same skills |
Typically used on 1:N, rarely on M:N (never `REMOVE` there).

### Fetch types: **when** Hibernate loads related data
- **EAGER:** loading a developer also loads skills immediately:
  ```sql
  SELECT * FROM developers WHERE id = 1;
  SELECT * FROM developer_skills WHERE developer_id = 1;
  SELECT * FROM skills WHERE id IN (1, 2, 3);
  ```
  → loading 100 developers fires many extra queries even when skills aren't needed.
- **LAZY:** only the first query runs; Hibernate puts a **proxy** in `skills` and fires queries 2–3 when `developer.getSkills()` is called.

| Annotation | Default fetch |
|---|---|
| `@OneToMany`, `@ManyToMany` (collections) | **LAZY** |
| `@ManyToOne`, `@OneToOne` (single object) | **EAGER** |
Override per use case.

---

## Homework
- Have the **code repository locally** and be able to explain its structure (attendance depends on it).
- Implement `Skill`, `ProjectMember`, `ProjectMemberRole`, project status enum; fix getters/setters (use `add…` methods for lists).
- Re-walk the flow controller → service → repository: which new repository methods are needed? Need a `SkillRepository` for skill search?

**Interview tip from class:** never put skill ratings (★★★★★) on a résumé; only list what you can defend, and answer honestly.

---

## 9. ⚠️ Watch out: mistakes in the transcript
| Said | Correct |
|---|---|
| "One-to-many" for Developer–Skill (a student answer) | **Many-to-many**: a skill belongs to many developers. |
| "On the many side it's mandatory… on the one side it's mandatory" (garbled) | `@ManyToOne` on the many (FK) side is required; `@OneToMany(mappedBy)` on the one side is **optional**. |
| "With a FK you can't delete a child while a parent references it" | Reversed: you can't delete the **referenced (parent) row** while **child rows** still point to it. |
| "Inverse join column names the FK coming from the inverse table" plus "`@InverseJoinColumn` annotation" (flashcard) | It's the **`inverseJoinColumns`** attribute of `@JoinTable`, holding `@JoinColumn`s; there is no `@InverseJoinColumn` annotation. |
| "If fetch is eager, Hibernate executes all three queries" vs a JOIN | Eager may use **one JOIN query or several selects**; the issue is loading data you don't need (and N+1 with many parents). |
| Project member "1:N from developer… one developer can be a member multiple times? No" | Correct rule: a developer appears in **many** ProjectMember rows, but at most **once per project** (the unique constraint). |
| "`@ElementCollection` with `List<Skill>`" | Once Skill is an entity, use `@ManyToMany` + `@JoinTable`, not `@ElementCollection`. |
