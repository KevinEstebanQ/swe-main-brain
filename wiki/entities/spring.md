---
title: Spring Framework
type: entity
tags: [java, spring, spring-boot, spring-mvc, enterprise, web-framework, dependency-injection, maven]
sources: [java-spring-notes, spring-framework-coursework-notes, spring-boot-advanced-notes]
created: 2026-05-13
updated: 2026-05-15
---

# Spring Framework

Java application framework created by Rod Johnson in 2003 to simplify enterprise development by replacing complex Enterprise JavaBeans (EJB) with lighter-weight dependency injection. The Spring ecosystem now spans web, security, data, cloud, and rapid bootstrapping. See [[entities/java]] for the underlying JVM platform, [[concepts/rest-api]] for REST design principles Spring MVC implements, [[concepts/spring-annotations]] for the full annotation reference, and [[concepts/maven]] for the build tool used to manage Spring projects.

---

## Core Concepts

### Beans

Objects managed by Spring's IoC container. Beans are registered in the **Application Context** (the central container) and retrieved or injected where needed. A bean can be declared with `@Component` (auto-detected) or `@Bean` inside a `@Configuration` class.

### Application Context

The central IoC container — manages the entire lifecycle of beans: instantiation, wiring, and destruction. Two common implementations:
- `AnnotationConfigApplicationContext` — for annotation-based config (modern)
- `ClassPathXmlApplicationContext` — for XML-based config (legacy)

### Dependency Injection (DI)

Spring Core's primary feature. Instead of objects creating their own dependencies, Spring *injects* them at runtime — promoting loose coupling and testability.

- **Constructor injection** — dependencies passed via constructor (preferred for required deps)
- **Setter injection** — dependencies set after construction
- **Field injection** — `@Autowired` directly on a field (convenient but harder to test)

### Autowiring

Automatically resolves and injects the correct bean by type (or name) without explicit wiring. `@Autowired` triggers this. When multiple beans of the same type exist, use `@Qualifier("beanName")` to disambiguate.

### Inversion of Control (IoC)

The framework takes over control of object creation and lifecycle management — application code just declares *what* it needs, not *how* to obtain it. Spring is the IoC container.

### Aspect-Oriented Programming (AOP)

Separates cross-cutting concerns (logging, security, transactions) from business logic without modifying the target class. A concern that would otherwise be scattered across many classes is defined once in an *aspect*.

---

## Ecosystem Components

| Module | Purpose |
|--------|---------|
| **Spring Core** | DI container + AOP foundation |
| **Spring MVC** | Model-View-Controller pattern for web apps; separates business logic, view, and input processing |
| **Spring Boot** | Rapid development — auto-configuration, embedded server (Tomcat), opinionated defaults; no XML config |
| **Spring Security** | Authentication and authorization; session management, OAuth2, JWT integration |
| **Spring Data** | Unified data access layer across SQL (JPA/Hibernate) and NoSQL databases |
| **Spring Cloud** | Distributed systems patterns — service discovery, config server, circuit breakers |

---

## Industry Use Cases

- **E-commerce** — transaction management, inventory + order systems
- **Banking / Finance** — secure, auditable transaction processing
- **Healthcare** — data access with compliance requirements
- **Microservices** — Spring Boot + Spring Cloud is the dominant Java microservices stack; see [[entities/microservices]] and [[entities/kubernetes]] for deployment

---

## Spring Boot

Opinionated layer on top of Spring Framework that prioritizes speed and simplicity over fine-grained control.

### Key Features

| Feature | What it does |
|---------|-------------|
| **Auto-configuration** | Detects classpath dependencies and wires up components automatically (e.g., adds Jackson if it's on the classpath) |
| **Embedded server** | Packages Tomcat (or Jetty/Undertow) inside the JAR — no external app server needed; run with `java -jar` |
| **Actuator** | Exposes management endpoints (`/actuator/health`, `/actuator/metrics`) for monitoring without extra code |
| **Externalized config** | `application.properties` / `application.yml` separate settings from code; override per-environment |

### Spring Framework vs Spring Boot

| | Spring Framework | Spring Boot |
|---|-----------------|-------------|
| **Config** | Manual XML or annotation config | Auto-configured from classpath |
| **Server** | Deploy WAR to external app server | Embedded server — ship a fat JAR |
| **Best for** | Complex enterprise apps, legacy integration, custom infrastructure | Microservices, rapid development, cloud-native, greenfield |
| **Control** | Maximum flexibility | Opinionated defaults (override when needed) |

### Quick Start Pattern

```java
@SpringBootApplication          // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}

@RestController
@RequestMapping("/api")
public class MyController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello, World!";
    }
}
```

---

## Project Structure

Standard Maven project layout generated by Spring Initializr:

```
src/main/java/com/example/app/
  controller/          ← @RestController — HTTP layer
  service/             ← @Service — business logic
  repository/          ← @Repository — data access
  model/               ← POJOs / @Entity classes
  AppApplication.java  ← @SpringBootApplication entry point
src/main/resources/
  application.properties   (or application.yml)
  static/              ← served static assets
  templates/           ← Thymeleaf templates (if using MVC views)
pom.xml
```

Key package-level annotations: `@RestController` (controller layer), `@Service` (service layer), `@Repository` (data layer), `@Entity` (JPA model). See [[concepts/spring-rest-api]] for full CRUD patterns using this structure.

---

## Application Configuration

Centralize settings in `application.properties` (key-value) or `application.yml` (indented YAML — better for nested config):

```properties
# application.properties
server.port=9090
logging.level.org.springframework=INFO
logging.level.com.example.app=DEBUG
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} - %msg%n
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
```

```yaml
# application.yml equivalent
server:
  port: 9090
logging:
  level:
    org.springframework: INFO
    com.example.app: DEBUG
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
```

YAML is preferred for complex configs with many nested keys. Both formats coexist — Spring merges them. Override per-environment with `application-{profile}.properties` and activate with `spring.profiles.active=prod`.

> [!note] Externalizing config to environment-specific property files follows [[concepts/twelve-factor-app]] Factor III (Config): "config in the environment", not hardcoded in the app.

---

## Logging

Spring Boot ships with **Logback** as the default logging implementation, bridged via **SLF4J** (the facade API your code imports). No extra dependencies needed.

```java
// In any Spring-managed class
private static final Logger logger = LoggerFactory.getLogger(MyController.class);

// Usage
logger.info("Request received for id: {}", id);
logger.debug("Full book object: {}", book);
logger.error("Failed to process: {}", ex.getMessage());
```

Control log verbosity per-package in `application.properties`:
```properties
logging.level.org.springframework=INFO      # framework internals
logging.level.com.example.app=DEBUG         # your code
```

---

## Exception Handling

### Method-level: `@ExceptionHandler`

Handle a specific exception type within a single controller:

```java
@RestController
public class BookController {
    @GetMapping("/books/{id}")
    public String getBook(@PathVariable String id) {
        throw new BookNotFoundException("Book " + id + " not found");
    }

    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<String> handleNotFound(BookNotFoundException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
    }
}
```

### Global: `@ControllerAdvice`

Apply exception handlers across **all** controllers. Best practice for production apps — centralizes error responses:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<String> handleNotFound(BookNotFoundException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneral(Exception ex) {
        return new ResponseEntity<>(
            "An error occurred: " + ex.getMessage(),
            HttpStatus.INTERNAL_SERVER_ERROR
        );
    }
}
```

Custom exception (extend `RuntimeException` for unchecked):

```java
public class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(String message) { super(message); }
}
```

Return standard HTTP status codes in `ResponseEntity` — see [[concepts/rest-api]] for the full status code reference (404 Not Found, 400 Bad Request, 500 Internal Server Error, etc.).

---

## Embedded Servers

Spring Boot bundles a server inside the JAR — no external Tomcat install needed. Run with `java -jar app.jar`.

| Server | Default? | Strength |
|--------|---------|---------|
| **Tomcat** | Yes (spring-boot-starter-web) | Stable, widely used, best community support |
| **Jetty** | No — swap starter | Smaller footprint, memory-efficient |
| **Undertow** | No — swap starter | High-performance, large concurrent connections (JBoss) |

**Why embedded over standalone WAR:**
- Runs directly from IDE or CLI — no external server config
- All devs/prod use identical server config → no "works on my machine" drift
- Ships as a single fat JAR → Docker-friendly (`java -jar`) — see [[entities/docker]] for Dockerfile patterns
- Each microservice owns its server → no shared-server contention — see [[entities/microservices]]

Configure via `application.properties`:
```properties
server.port=9090
server.ssl.key-store=classpath:keystore.jks
server.ssl.key-store-password=secret
server.tomcat.max-threads=200
```

---

## Maven Run Commands

```bash
# Build and package (produces target/app.jar)
mvn clean install

# Run main class directly via exec plugin
mvn exec:java -Dexec.mainClass="com.example.app.AppApplication"

# Spring Boot shortcut (requires spring-boot-maven-plugin in pom.xml)
mvn spring-boot:run

# Run the packaged JAR
java -jar target/app-1.0.jar
```

`mvn clean install` breakdown: `clean` → deletes `target/`; then `compile → test → package → install` (copies JAR to `~/.m2/` local cache). See [[concepts/maven]] for full lifecycle reference.

---

## Spring Initializr

Web-based project generator at **start.spring.io**. Generates a ready-to-import ZIP with correct POM, directory structure, and selected starters in seconds.

**Workflow:**
1. Go to `start.spring.io`
2. Choose **Project** (Maven / Gradle), **Language** (Java / Kotlin / Groovy), **Spring Boot version**
3. Set metadata: Group, Artifact, Name, Description, Package name
4. Click **Add Dependencies** → select starters (e.g., Spring Web, Spring Data JPA, Spring Security)
5. Click **Generate** → download ZIP
6. Extract and open in IntelliJ: File → Open → select folder
7. Run `./mvnw spring-boot:run` or press Run in IDE

See [[concepts/maven]] for pom.xml structure after generation.

---

## Maven Project Setup

Spring projects use Maven for dependency management. Minimal setup to run a plain Spring (non-Boot) app:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.2.3</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-beans</artifactId>
        <version>6.2.3</version>
    </dependency>
</dependencies>
```

### Hello World with XML-based DI (legacy pattern)

`resources/applicationContext.xml`:
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="helloWorld" class="org.example.HelloWorld">
        <property name="message" value="Hello, World from XML!"/>
    </bean>
</beans>
```

`Main.java`:
```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
HelloWorld helloWorld = (HelloWorld) context.getBean("helloWorld");
helloWorld.printMessage();
```

### Hello World with annotation-based DI (modern pattern)

```java
@Configuration
public class AppConfig {
    @Bean
    public HelloWorld helloWorld() { return new HelloWorld(); }
}

public class MainApp {
    public static void main(String[] args) {
        ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
        HelloWorld hw = context.getBean(HelloWorld.class);
        hw.sayHello();
    }
}
```

---

> [!gap] Not yet covered: Spring Data JPA (entity mapping, `JpaRepository<T,ID>`, `@Transactional`), Spring Security config (filter chain, OAuth2, JWT), testing with `@SpringBootTest` / `@MockBean`, Spring Cloud patterns (service discovery, config server, circuit breakers), input validation with `@Valid` + Bean Validation, Actuator endpoint customization.
