---
title: Spring REST API Patterns
type: concept
tags: [java, spring, spring-boot, rest-api, responseeentity, crud, service-layer, optional]
sources: [spring-boot-advanced-notes]
created: 2026-05-15
updated: 2026-05-15
---

# Spring REST API Patterns

Practical patterns for building REST APIs with Spring Boot — covering the controller/service/model separation, `ResponseEntity` response wrapping, `Optional<T>` for missing resources, and full CRUD endpoint structure. See [[entities/spring]] for the framework overview, [[concepts/spring-annotations]] for the annotation reference, and [[concepts/rest-api]] for HTTP/REST principles these patterns implement.

---

## Project Package Layout

Standard convention for a Spring Boot REST app:

```
src/main/java/com/example/app/
  controller/     ← @RestController classes — handle HTTP in/out
  service/        ← @Service classes — business logic
  repository/     ← @Repository classes — data access (DB / in-memory)
  model/          ← POJO classes — data structures
  AppApplication.java  ← @SpringBootApplication entry point
src/main/resources/
  application.properties   (or application.yml)
```

Each layer has one job. Controllers only call service methods; services hold all logic; repositories handle storage.

---

## ResponseEntity

Wraps the response body **and** the HTTP status code — the standard return type for REST controllers in Spring.

```java
// 200 OK with body
return new ResponseEntity<>(book, HttpStatus.OK);

// 201 Created with body
return new ResponseEntity<>(book, HttpStatus.CREATED);

// 404 Not Found, no body
return new ResponseEntity<>(HttpStatus.NOT_FOUND);

// 204 No Content (DELETE success)
return new ResponseEntity<>(HttpStatus.NO_CONTENT);
```

---

## Optional\<T\> for Missing Resources

Use `Optional<T>` from the service layer to handle 404 cleanly without null checks:

```java
@GetMapping("/books/{id}")
public ResponseEntity<Book> getBookById(@PathVariable Long id) {
    Optional<Book> book = libraryService.getBookById(id);
    return book.map(value -> new ResponseEntity<>(value, HttpStatus.OK))
               .orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));
}
```

Service method using stream search:

```java
public Optional<Book> getBookById(Long id) {
    return books.stream()
                .filter(book -> book.getId().equals(id))
                .findFirst();
}
```

---

## Full CRUD Endpoint Pattern

```java
@RestController
@RequestMapping("/api")
public class LibraryController {

    private static final Logger logger = LoggerFactory.getLogger(LibraryController.class);

    @Autowired
    private LibraryService libraryService;

    // GET all
    @GetMapping("/books")
    public ResponseEntity<List<Book>> getAllBooks() {
        List<Book> books = libraryService.getAllBooks();
        return new ResponseEntity<>(books, HttpStatus.OK);
    }

    // GET by ID
    @GetMapping("/books/{id}")
    public ResponseEntity<Book> getBookById(@PathVariable Long id) {
        Optional<Book> book = libraryService.getBookById(id);
        return book.map(value -> new ResponseEntity<>(value, HttpStatus.OK))
                   .orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));
    }

    // POST — create
    @PostMapping("/books")
    public ResponseEntity<Book> addBook(@RequestBody Book book) {
        libraryService.addBook(book);
        return new ResponseEntity<>(book, HttpStatus.CREATED);
    }

    // PUT — update
    @PutMapping("/books/{id}")
    public ResponseEntity<Book> updateBook(@PathVariable Long id, @RequestBody Book updatedBook) {
        if (!libraryService.getBookById(id).isPresent()) {
            return new ResponseEntity<>(HttpStatus.NOT_FOUND);
        }
        updatedBook.setId(id);
        libraryService.updateBook(updatedBook);
        return new ResponseEntity<>(updatedBook, HttpStatus.OK);
    }

    // DELETE
    @DeleteMapping("/books/{id}")
    public ResponseEntity<Void> deleteBook(@PathVariable Long id) {
        if (!libraryService.getBookById(id).isPresent()) {
            return new ResponseEntity<>(HttpStatus.NOT_FOUND);
        }
        libraryService.deleteBook(id);
        return new ResponseEntity<>(HttpStatus.NO_CONTENT);
    }
}
```

---

## Service Layer Pattern

Service holds the business logic and in-memory (or DB-backed) state. Annotate with `@Service`; inject with `@Autowired` in the controller.

```java
@Service
public class LibraryService {
    private List<Book> books = new ArrayList<>();

    public List<Book> getAllBooks() { return books; }

    public Optional<Book> getBookById(Long id) {
        return books.stream().filter(b -> b.getId().equals(id)).findFirst();
    }

    public void addBook(Book book) { books.add(book); }

    public void updateBook(Book updated) {
        for (int i = 0; i < books.size(); i++) {
            if (books.get(i).getId().equals(updated.getId())) {
                books.set(i, updated);
                break;
            }
        }
    }

    public void deleteBook(Long id) {
        books.removeIf(b -> b.getId().equals(id));
    }
}
```

---

## Model (POJO) Pattern

Plain Java objects — private fields, no-arg constructor, parameterized constructor, getters/setters, `toString`.

```java
public class Book {
    private Long id;
    private String title;
    private String author;

    public Book() {}

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    // getters and setters ...

    @Override
    public String toString() {
        return "Book{id=" + id + ", title='" + title + "'}";
    }
}
```

> [!note] For persistence (JPA), add `@Entity` to the class and `@Id` / `@GeneratedValue` to the `id` field. In-memory lists suffice for prototyping; swap in a `@Repository` interface when adding a database.

---

## Key Annotations (Quick Reference)

| Annotation | Level | Purpose |
|-----------|-------|---------|
| `@RestController` | Class | Marks REST controller; all methods return response body |
| `@RequestMapping("/api")` | Class | Base path for all endpoints in the class |
| `@GetMapping("/books")` | Method | Maps GET /books |
| `@PostMapping("/books")` | Method | Maps POST /books |
| `@PutMapping("/books/{id}")` | Method | Maps PUT /books/{id} |
| `@DeleteMapping("/books/{id}")` | Method | Maps DELETE /books/{id} |
| `@PathVariable` | Parameter | Extracts `{id}` from the URI |
| `@RequestBody` | Parameter | Deserializes JSON body to Java object |
| `@RequestParam` | Parameter | Extracts `?key=value` query parameter |
| `@Autowired` | Field | Injects service bean |
| `@Service` | Class | Marks service bean |

See [[concepts/spring-annotations]] for full annotation reference.

---

## Maven CLI Run Commands

```bash
# Build and package (produces target/*.jar)
mvn clean install

# Run directly via exec plugin (no Spring Boot parent required)
mvn exec:java -Dexec.mainClass="com.example.app.AppApplication"

# Spring Boot shortcut (preferred when spring-boot-maven-plugin is in pom.xml)
mvn spring-boot:run
```

`mvn clean install` stages:
- `clean` — deletes `target/` directory (compiled classes, old JARs)
- `compile` → `test` → `package` → `install` (into local Maven cache)

See [[concepts/maven]] for full lifecycle phase reference and pom.xml structure.

---

> [!gap] Not yet covered: Spring Data JPA repositories (`JpaRepository<T, ID>`), `@Transactional` for multi-step operations, input validation with `@Valid` + Bean Validation annotations, DTOs vs entity exposure at the controller layer, pagination with `Pageable`.
