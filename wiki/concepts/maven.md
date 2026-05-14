---
title: Maven
type: concept
tags: [java, maven, build-tool, dependency-management, project-management]
sources: [spring-framework-coursework-notes]
created: 2026-05-13
updated: 2026-05-13
---

# Maven

Project management and build automation tool for Java. Automates dependency downloading, compilation, testing, and packaging — and standardizes project layout so any Maven project looks the same. The central config file is `pom.xml` (Project Object Model). See [[entities/java]] for the JDK/JRE foundation and [[entities/spring]] for the main ecosystem that uses Maven.

---

## Standard Project Structure

```
my-project/
├── src/
│   ├── main/
│   │   ├── java/        # application source
│   │   └── resources/   # config files (application.properties, applicationContext.xml)
│   └── test/
│       ├── java/        # test classes
│       └── resources/
└── pom.xml
```

---

## pom.xml Structure

### Coordinates (required)
Every artifact is uniquely identified by `groupId:artifactId:version`.

```xml
<groupId>com.example</groupId>
<artifactId>spring-demo</artifactId>
<version>1.0-SNAPSHOT</version>
<packaging>jar</packaging>
```

### Dependencies
Maven downloads declared dependencies from Maven Central (or custom repos) and puts them on the classpath.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <version>2.7.0</version>
    </dependency>
</dependencies>
```

### Build / Plugins
Configures the compile phase and other build plugins.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.1</version>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Repositories
If a dependency isn't in Maven Central, declare its repo here.

```xml
<repositories>
    <repository>
        <id>spring-releases</id>
        <url>https://repo.spring.io/release</url>
    </repository>
</repositories>
```

### Properties
Reusable values that can be referenced elsewhere in the POM as `${property.name}`.

```xml
<properties>
    <java.version>1.8</java.version>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

### Profiles
Environment-specific config activated via CLI flag.

```xml
<profiles>
    <profile>
        <id>dev</id>
        <properties>
            <env>development</env>
        </properties>
    </profile>
</profiles>
```
Activate with: `mvn clean install -Pdev`

---

## CLI Commands

| Command | What it does |
|---------|-------------|
| `mvn archetype:generate` | Scaffold a new project from a template |
| `mvn compile` | Compile source to `target/classes/` |
| `mvn test` | Run unit tests |
| `mvn package` | Compile + test + produce JAR/WAR in `target/` |
| `mvn clean install` | Clean, build, and install artifact to local repo (`~/.m2/`) |
| `mvn exec:java -Dexec.mainClass="com.example.Main"` | Run a class directly |
| `mvn spring-boot:run` | Start a Spring Boot app (requires Spring Boot Maven plugin) |

### Create a new Maven project from CLI
```bash
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-project \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

---

## Build Lifecycle Phases (in order)

`validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy`

Running a later phase automatically runs all earlier phases. `mvn package` also runs `validate`, `compile`, and `test`.

---

## IntelliJ Integration

- **Create project**: New Project → Maven
- **Add dependency**: Edit `pom.xml` and use autocomplete (IntelliJ fetches index from Maven Central)
- **Run goal**: Maven panel (right sidebar) → Lifecycle → double-click goal
- **Manage plugins**: Add inside `<build><plugins>` and reload Maven

---

## Minimal Spring Boot pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.2.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

> [!gap] Not yet covered: Maven wrapper (`./mvnw`), multi-module projects, dependency scopes (`compile`, `test`, `provided`, `runtime`), BOM (Bill of Materials) imports.
