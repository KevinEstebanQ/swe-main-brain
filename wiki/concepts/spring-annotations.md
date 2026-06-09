---
title: Spring Annotations
type: concept
tags: [java, spring, spring-boot, annotations, dependency-injection, spring-mvc]
sources: [spring-framework-coursework-notes]
created: 2026-05-13
updated: 2026-05-13
---

# Spring Annotations

Metadata labels that instruct the Spring container how to manage components, inject dependencies, handle HTTP requests, and configure the application — replacing XML-based configuration. See [[entities/spring]] for the framework overview and [[concepts/java-oop]] for the underlying Java class model these annotations operate on.

---

## Classification by Placement

| Level | Examples |
|-------|---------|
| **Class-level** | `@Component`, `@Controller`, `@RestController`, `@Configuration`, `@Scope` |
| **Method-level** | `@Bean`, `@RequestMapping`, `@GetMapping`, `@ResponseBody` |
| **Field-level** | `@Autowired`, `@Value` |
| **Parameter-level** | `@PathVariable`, `@RequestParam` |

---

## Core / Container Annotations

### `@Component`
Declares a class as a Spring-managed bean — auto-detected during classpath scanning and registered in the application context.

```java
@Component
public class BookService {
    public void listBooks() {
        System.out.println("Listing all books");
    }
}
```

### `@Configuration`
Marks a class as a source of bean definitions. Equivalent to Spring XML `<beans>` block. Always paired with `@Bean` methods.

```java
@Configuration
public class AppConfig {
    @Bean
    public BookService bookService() {
        return new BookService();
    }
}
```

### `@Bean`
Applied to a method inside a `@Configuration` class. The method's return value is registered as a bean in the Spring container.

### `@Scope`
Overrides the default singleton bean lifecycle. Common values: `"singleton"` (default) and `"prototype"` (new instance per injection point).

```java
@Component
@Scope("prototype")
public class Book { }
```

---

## Dependency Injection

### `@Autowired`
Triggers automatic dependency injection — Spring resolves the bean by type and injects it. Can be applied to fields, constructors, or setter methods.

```java
@Controller
public class BookController {
    @Autowired
    private BookService bookService;

    public void displayBooks() {
        bookService.listBooks();
    }
}
```

### `@Value`
Injects a value from `application.properties` (or an environment variable) into a field.

```java
@Component
public class Library {
    @Value("${library.name}")
    private String libraryName;
}
```

### `@Qualifier`
Used alongside `@Autowired` when multiple beans of the same type exist — specifies which one to inject.

---

## Web / MVC Annotations

### `@Controller`
Specialized `@Component` for Spring MVC. Marks a class as a web controller; methods return view names resolved by a `ViewResolver`.

```java
@Controller
public class BookController {
    @GetMapping("/books")
    public String showBooks() {
        return "books"; // view name
    }
}
```

### `@RestController`
Combines `@Controller` + `@ResponseBody`. Every method's return value is serialized directly to the HTTP response body (JSON by default). The standard annotation for REST APIs.

```java
@RestController
public class BookRestController {
    @GetMapping("/api/books")
    public List<String> getAllBooks() {
        return Arrays.asList("Spring Boot", "Spring Cloud");
    }
}
```

### `@RequestMapping`
Maps HTTP requests to a class or method. Accepts `value` (path), `method` (HTTP verb), `produces`, and `consumes`.

```java
@Controller
public class BookController {
    @RequestMapping("/books")
    public String getBooks() {
        return "books";
    }
}
```

**HTTP-method shortcuts** (preferred over `@RequestMapping`):

| Annotation | Equivalent |
|-----------|-----------|
| `@GetMapping` | `@RequestMapping(method = GET)` |
| `@PostMapping` | `@RequestMapping(method = POST)` |
| `@PutMapping` | `@RequestMapping(method = PUT)` |
| `@DeleteMapping` | `@RequestMapping(method = DELETE)` |
| `@PatchMapping` | `@RequestMapping(method = PATCH)` |

### `@PathVariable`
Extracts a segment from the URI path and binds it to a method parameter.

```java
@GetMapping("/books/{id}")
public String getBookById(@PathVariable("id") String bookId) {
    System.out.println("Book ID: " + bookId);
    return "bookDetails";
}
```

### `@RequestParam`
Extracts a query parameter from the URL (`?title=Spring`).

```java
@GetMapping("/api/book")
public String getBookByTitle(@RequestParam("title") String title) {
    return "Book title: " + title;
}
```

### `@ResponseBody`
Tells Spring to write the method's return value directly to the HTTP response body (bypassing view resolution). Already included in `@RestController`.

---

## Decision: `@Controller` vs `@RestController`

| Use `@Controller` when… | Use `@RestController` when… |
|------------------------|----------------------------|
| Returning HTML views (Thymeleaf, JSP) | Building a REST/JSON API |
| Some methods return views, others return data | All methods return data |

---

> [!note] `@Service`, `@Repository`, `@RequestBody`, and `ResponseEntity` usage in full CRUD controllers is covered in [[concepts/spring-rest-api]]. `@ExceptionHandler` and `@ControllerAdvice` exception patterns are in [[entities/spring]].

> [!gap] Not yet covered: `@Transactional` (transaction management), `@Aspect` / `@Around` / `@Before` (AOP), `@Entity` (JPA entity mapping), `@SpringBootApplication` (meta-annotation combining `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`), `@Valid` (Bean Validation trigger).
