[Managing a Spring Boot Application](https://www.coursera.org/learn/spring-framework-for-java-development/lecture/cyeLi/managing-a-spring-boot-application?trk_ref=coach_copy)  May 14, 2026

This lecture focuses on managing a Spring Boot application effectively by covering configuration, packaging, versioning, dependencies, exception handling, and deployment options.

Application Configuration and Packaging

- Configure application settings using properties or YAML files, with YAML offering better readability for complex configurations.
- Package applications into JAR files using Maven or Gradle, including managing versioning to track changes and ensure compatibility.

Dependency Management and Exception Handling

- Manage external libraries (dependencies) automatically with Maven or Gradle to ensure project stability.
- Implement robust exception handling using @ExceptionHandler for specific cases and @ControllerAdvice for global handling.

Deployment and Server Options

- Understand embedded servers like Tomcat, Jetty, and Undertow that run within the application for easy deployment.
- Choose between embedded servers for simplicity and external servers (e.g., Apache Tomcat, WildFly) for centralized resource management based on deployment needs.
## Exception handling
Custom exception first
```java
public class CustomException extends RuntimeException {

    public CustomException(String message) {
        super(message);
    }

}
```
add Exception handler to controller
```java
@RestController
public class MyController {

    @GetMapping("/example")
    public String example() {
        throw new CustomException("This is a custom exception message.");
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }
}
```
Global handler example
```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }

@ExceptionHandler(CustomException.class)
public ResponseEntity<String> handleCustomException(CustomException ex) {
    return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
}

@ExceptionHandler(Exception.class)
public ResponseEntity<String> handleGeneralException(Exception ex) {
    return new ResponseEntity<>(
        "An error occurred: " + ex.getMessage(),
        HttpStatus.INTERNAL_SERVER_ERROR
    );
}
```