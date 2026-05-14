---
title: Spring Framework
type: entity
tags: [java, spring, spring-boot, spring-mvc, enterprise, web-framework, dependency-injection, maven]
sources: [java-spring-notes, spring-framework-coursework-notes]
created: 2026-05-13
updated: 2026-05-13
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

> [!gap] Not yet covered: Spring Data JPA (entity mapping, repositories, @Transactional), Spring Security config (filter chain, OAuth2, JWT), testing with @SpringBootTest / @MockBean, Spring Cloud patterns (service discovery, config server, circuit breakers).
