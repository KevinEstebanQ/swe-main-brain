[Learning Spring Annotations](https://www.coursera.org/learn/spring-framework-for-java-development/lecture/ccH6U/learning-spring-annotations?trk_ref=coach_copy)  May 13, 2026

This course item explains the role and classification of Spring Annotations in configuring Java applications using the Spring Framework.

Spring Annotations Overview

- Annotations act like labels that help Spring manage components, dependencies, and application configuration automatically.
- Common annotations include @Component, @Controller, @Autowired, @Configuration, @Bean, @RequestMapping, @PathVariable, @RestController, @RequestParam, @ResponseBody, @Value, and @Scope.

Annotation Purposes and Examples

- @Component declares a class as a Spring-managed bean for dependency injection.
- @Controller marks a class as a web controller handling HTTP requests in MVC applications.
- @Autowired enables automatic injection of dependencies into fields or constructors.
- @Configuration and @Bean define configuration classes and methods that create Spring beans.
- @RequestMapping and @GetMapping map HTTP requests to controller methods.
- @PathVariable and @RequestParam extract values from URI paths and query parameters.
- @RestController combines @Controller and @ResponseBody for RESTful APIs.
- @Value injects property or environment values into beans.
- @Scope controls the lifecycle and visibility of beans.

Annotation Classification by Code Placement

- Class-level annotations (e.g., @Component, @Controller) define Spring-managed beans.
- Method-level annotations (e.g., @Bean, @RequestMapping) configure method behavior.
- Field-level annotations (e.g., @Autowired, @Value) inject dependencies or values.
- Constructor and parameter-level annotations ensure correct dependency injection in complex classes.