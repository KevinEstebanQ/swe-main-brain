[Understanding Spring Boot Structure](https://www.coursera.org/learn/spring-framework-for-java-development/lecture/aYV41/understanding-spring-boot-structure?trk_ref=coach_copy)  May 14, 2026

This lecture explains the structure and key components of a Spring Boot project, highlighting how it simplifies Java application development.

Spring Boot Project Structure

- The project includes essential files like pom.xml or build.gradle for dependency and build management.
- Source code is organized into packages such as controller, service, repository, and model, each serving specific roles.

Core Spring Boot Annotations

- @SpringBootApplication marks the main class and combines configuration, auto-configuration, and component scanning.
- Other important annotations include @RestController for web controllers, @Service for business logic, @Repository for data access, and @Entity for database entities.

Configuration and Real-World Example

- Configuration files like application.properties centralize settings such as database connections and server ports, enabling environment-specific customization.
- A practical example of an online bookstore demonstrates how controllers, services, repositories, and entities work together in a Spring Boot application.
- [Creating a Spring Boot Application](https://www.coursera.org/learn/spring-framework-for-java-development/lecture/3Xxoa/creating-a-spring-boot-application?trk_ref=coach_copy)  May 14, 2026

This lecture explains how to create a Spring Boot application step-by-step, covering project setup, development, configuration, and testing.

Project Setup and Structure

- Use Spring Initializr (start.spring.io) to generate a Maven-based Spring Boot project with Java, specifying metadata like group, artifact, and dependencies such as Spring Web.
- Understand the project structure including source folders for Java code and resources, and the pom.xml file for managing dependencies and build configurations.

Developing the Application

- Create a REST controller (e.g., BookController) using annotations like @RestController and @GetMapping to handle HTTP requests and return responses.
- Use Java classes with private variables and provide access through getters and setters to encapsulate data (e.g., a Book model class).

Configuration and Running

- Configure application settings such as server port in application.properties.
- Run the application in an IDE like Eclipse and test endpoints via a browser.

Logging and Testing

- Add logging using Spring Boot’s default logging framework (logback) and slf4j to track execution flow and aid debugging.
- Verify logging output by restarting the application and checking console logs when accessing endpoints.

These steps provide a foundation for building and expanding Spring Boot applications with essential features and best practices.

## Logging
in application.properties
```java
# setting logging level for packages
logging.level.org.springframework=INFO
logging.level.com.example.bookfinder=DEBUG

# Custom log pattern
logging.pattern.console=$d{yyyy-MM-dd HH:mm:ss} - %msg%n
```

## logging a controller
inside ie book class
```java
private static final Logger logger = LoggerFactory.getLogger(BookController.class);

@getMapping("/book")
public String getBook(){
}
```