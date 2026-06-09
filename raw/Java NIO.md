This lecture focuses on managing directories in Java, explaining key operations and their practical applications.

Directory Management Importance

- Directories organize files and other folders, helping maintain a clear and efficient data structure.
- Proper directory management prevents confusion and errors in software development by ensuring data is easy to find and access.

Java APIs for Directory Operations

- The java.io.File class and java.nio.file package provide methods to create, list, and delete directories.
- The makeDirs method creates directories along with any missing parent directories, while the list method retrieves directory contents safely.

Handling Directory Deletion and Java NIO Advantages

- Deleting a directory requires it to be empty; the delete method confirms successful removal or notifies if deletion fails.
- Java NIO offers improved performance and better error handling compared to java.io, using Path objects and Files.createDirectories for flexible directory management.

Real-World Application Example

- A document management system uses directories to categorize documents, allowing users to create, list, and delete directories to keep files organized and accessible.

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.io.IOException;

public class CreateDirectoryNIO {
    public static void main(String[] args) {
        Path path = Paths.get("Projects/NioExample");

        try {
            // Create the directory using NIO
            Path createdDir = Files.createDirectories(path);

            System.out.println("Directory created successfully: " + createdDir.toString());
        } catch (IOException e) {
            System.out.println("An error occurred while creating the directory.");
            e.printStackTrace();
        }
    }
}
```

## List Dir
```java 
private static void listDirectory(Scanner scanner) {
    System.out.print("Directory to list: ");
    Path path = Paths.get(BASE_DIRECTORY, scanner.nextLine());

    try {
        Files.list(path).forEach(System.out::println);
    } catch (IOException e) {
        System.err.println("Error: " + e.getMessage());
    }
}
```

## Delete
```java
private static void deleteDirectory(Scanner scanner) {
    System.out.print("Directory to delete: ");

    Path path = Paths.get(BASE_DIRECTORY, scanner.nextLine());

    try {
        Files.delete(path);
        System.out.println("Deleted: " + path);
    } catch (IOException e) {
        System.err.println("Error: " + e.getMessage());
    }
}
```