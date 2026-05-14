[Defining Spring Projects](https://www.coursera.org/learn/spring-framework-for-java-development/lecture/XiL3y/defining-spring-projects?trk_ref=coach_copy)  May 13, 2026

Defining a Spring project involves setting up the development environment, creating a Maven project, understanding the project structure, adding dependencies, and building a basic Spring application.

Setting Up Environment and Creating Project

- Install Java Development Kit (JDK) and Apache Maven, then verify installations using terminal commands.
- Create a Maven project via command line or an IDE like IntelliJ IDEA or Eclipse, specifying group ID and artifact ID.

Project Structure and Dependencies

- Maven projects have a standard structure with src/main for application code, src/test for tests, and a pom.xml file for project configuration.
- Add necessary Spring dependencies in pom.xml and run Maven commands to download them.

Building and Running a Basic Spring Application

- Define a configuration class with @Configuration and beans with @Bean annotations.
- Create a main class to initialize the Spring context, retrieve beans, and run the application, which prints "Hello World" to confirm functionality.
## example pom.xml for sprig
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>MyFirstProj</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <repositories>
        <repository>
            <id>mvn_repo_spring_context</id>
            <url>https://mvnrepository.com/artifact/org.springframework/spring-context</url>
            <releases>
                <enabled>false</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>

    <dependencies>
        <!-- Spring Context Dependency -->
        <!-- https://mvnrepository.com/artifact/org.springframework/spring-beans -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-beans</artifactId>
            <version>6.2.3</version>
        </dependency>

        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.2.3</version> <!-- Use the latest stable version -->
        </dependency>
    </dependencies>


</project>
```

## example applicationContext.xml
#### goes inside resources file
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- Define a bean for HelloWorld -->
    <bean id="helloWorld" class="org.example.HelloWorld">
        <property name="message" value="Hello, World from XML!"/>
    </bean>
</beans>
```

## Example HelloWorld for DI
``` java
package org.example;

public class HelloWorld {
    private String message;

    // Setter method for dependency injection
    public void setMessage(String message) {
        this.message = message;
    }

    // Method to print the message
    public void printMessage() {
        System.out.println("Message: " + message);
    }
}
```

## Example Main file for Spring app
``` java
package org.example;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Main {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
        HelloWorld helloWorld = (HelloWorld) context.getBean("helloWorld");
        helloWorld.setMessage("Hello World!");
        helloWorld.printMessage();
    }
}
```