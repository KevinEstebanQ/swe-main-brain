[[raw/Java|Java]]
Packages and Their Purpose

- Packages in Java act like folders or namespaces that group related classes and interfaces, helping organize large projects.
- They prevent naming conflicts by allowing classes with the same name to exist in different packages and control access levels.

Creating Packages and Using Imports

- To create a package, use the package keyword at the top of a Java file followed by a unique package name, often using a reverse domain name format.
- Imports allow you to include classes or entire packages in your code, making it easier to use those classes without typing full package names repeatedly.

Common Java Packages

- java.lang: Core classes like String, Math, and System, automatically imported.
- java.util: Collections and data structures like ArrayList and HashMap.
- java.io: Input/output operations including file handling.
- java.net: Networking classes for communication and web access.
- java.sql: Database connectivity and SQL execution.
- java.time: Modern date and time API classes.

Best Practices

- Use unique, clear package names and group related classes logically.
- Import only what you need to keep code clean and maintainable, avoiding wildcard imports when possible.