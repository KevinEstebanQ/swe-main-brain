---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL2FPRHVEcG5xLVpORFlLU3pTclhaQlEvQ29kaW5nJTIwQ2hlYXQlMjBTaGVldC12MS5tZD90PTE3NjIxNTkxOTYiLCJ0b29sX3R5cGUiOiJ0aGVpYSIsImF0bGFzX2ZpbGVfaWQiOjI5MDE5OCwiYWRtaW4iOmZhbHNlLCJpYXQiOjE3NjIxNTkxOTd9.9tVtAofMvhswkjlRdk5rr63XtjnhbEd_JpVdRSH5ZKY"
author:
published:
created: 2026-05-07
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Managing Directories in Java

## Creating a directory

| Description | Example |
| --- | --- |
| Import the `java.io.File` package to represent file and directory paths. | ``` 1import java.io.File; ``` |
| Define a class `CreateDirectory` that contains the Java `main` method. The `String directoryPath = "Projects/Java"` specifies the directory to be created. This means that the program will try to create a folder named "Java" inside a folder named "Projects". Create a `File` object for the directory by calling the `File(directoryPath)` method. The File object represents the directory but does not create it yet. The `if (!directory.exists())` method ensures the directory is created only if it does not already exist. The method `mkdirs()` ensures all parent directories are also created. If creation is successful, the message "Directory created successfully: Projects/Java" is printed to the console. If creation fails, the message "Failed to create directory" is printed to the console. If the directory already exists, the message "Directory aready exists: Projects/Java" is printed to the console. | ``` 1public class CreateDirectory {     public static void main(String[] args) {         // Define the directory path         String directoryPath = "Projects/Java";          // Create a File object         File directory = new File(directoryPath);          // Create the directory         if (!directory.exists()) {             boolean created = directory.mkdirs(); // Use mkdirs() to create nested directories             if (created) {                 System.out.println("Directory created successfully: " + directoryPath);             } else {                 System.out.println("Failed to create directory.");             }         } else {             System.out.println("Directory already exists: " + directoryPath);         } ``` |
| Close curly braces to end the `CreateDirectory` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program creates a directory (including nested directories) if it does not already exist. It handles success and failure cases gracefully.

## Listing directory contents

| Description | Example |
| --- | --- |
| Import the `java.io.File` package to represent file and directory paths. | ``` 1import java.io.File; ``` |
| Define a class `ListDirectoryContents` that contains the Java `main` method. The `String directoryPath = "Projects/Java"` specifies the directory whose contents will be listed. Create a `File` object for the directory by calling the `File(directoryPath)` method. The File object represents the directory but does not perform any operations yet. The `directory.list()` method returns an array of filenames that exist in the directory. If the directory does not exist or is empty, list() returns null. The `if (contents != null)` method ensures the directory exists and is not empty before proceeding. If contents is null, it prints: "The directory is empty or does not exist." If the directory contains files/subdirectories, the program prints "Contents of Projects/Java:", iterates through the `contents` array and prints each filename. | ``` 1public class ListDirectoryContents {     public static void main(String[] args) {         String directoryPath = "Projects/Java";         File directory = new File(directoryPath);          // List all files and directories in the specified directory         String[] contents = directory.list();          if (contents != null) {             System.out.println("Contents of " + directoryPath + ":");             for (String fileName : contents) {                 System.out.println(fileName);             }         } else {             System.out.println("The directory is empty or does not exist.");         } ``` |
| Close curly braces to end the `ListDirectoryContents` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program lists all files and subdirectories inside a directory and handles cases where the directory is empty or does not exist  
It uses the `File.list()` method to retrieve directory contents efficiently.

## Deleting a directory

| Description | Example |
| --- | --- |
| Import the `java.io.File` package to represent file and directory paths. | ``` 1import java.io.File; ``` |
| Define a class `ListDirectoryContents` that contains the Java `main` method. The `String directoryPath = "Projects/Java"` specifies the directory to be deleted. Create a `File` object for the directory by calling the `File(directoryPath)` method. The File object represents the directory but does not perform any operations yet. The `if (directory.exists()` method ensures the directory exists before attempting deletion. The `.delete()` method deletes the directory only if it is empty. If successful, it prints "Directory deleted successfully: Projects/Java". If it fails (for example, because it contains files/subdirectories), it prints "Failed to delete directory. It may not be empty.". If the directory is missing, it prints: "Directory does not exist: Projects/Java". | ``` 1public class ListDirectoryContents {     public static void main(String[] args) {         String directoryPath = "Projects/Java";         File directory = new File(directoryPath);          // List all files and directories in the specified directory         String[] contents = directory.list();          if (contents != null) {             System.out.println("Contents of " + directoryPath + ":");             for (String fileName : contents) {                 System.out.println(fileName);             }         } else {             System.out.println("The directory is empty or does not exist.");         } ``` |
| Close curly braces to end the `ListDirectoryContents` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program uses the `File.delete()` method to delete a specified directory if it exists. The program handles success and failure cases gracefully.

## Creating a directory with NIO

| Description | Example |
| --- | --- |
| Import Java classes `java.nio.file.Files` for file and directory operations, `java.nio.file.Path` to represent file and directory paths in a platform-independent way, `java.nio.file.Paths` to create `Path` instances, and `java.io.IOException` to handle potential I/O errors. | ``` 1import java.nio.file.Files; import java.nio.file.Path; import java.nio.file.Paths; import java.io.IOException; ``` |
| Define a class `CreateDirectoryNIO` that contains the Java `main` method. The method `Paths.get("Projects/NioExample")` creates a `Path` object representing the directory to be created. The `try` block uses `Files.createDirectories()` instead of `File.mkdirs()` to creates all necessary parent directories if they don't exist. It does not throw an error if the directory already exists and stores the created directory path in `createdDir`. The program prints "Directory created successfully: Projects/NioExample" if it is successful. The `catch` block catches `IOException` if directory creation fails (for example, insufficient permissions) and prints an error message: "Failed to create directory: <error\_message>". | ``` 1public class CreateDirectoryNIO {     public static void main(String[] args) {         // Define the directory path         Path path = Paths.get("Projects/NioExample");          try {             // Create the directory using NIO             Path createdDir = Files.createDirectories(path);             System.out.println("Directory created successfully: " + createdDir);         } catch (IOException e) {             System.out.println("Failed to create directory: " + e.getMessage());         }     } } ``` |
|  |  |
| Close curly braces to end the `CreateDirectory` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program creates a directory using Java NIO (New Input/Output) instead of the traditional File class. It handles success and failure cases gracefully and works cross-platform.

## Real World example of Document Management System

| Description | Example |
| --- | --- |
| Import Java class `java.nio.file.Files` for file and directory operations, `java.nio.file.Path` to represent file and directory paths in a platform-independent way, `java.nio.file.Paths` to create `Path` instances, `java.io.IOException` to handle potentila I/O errors, and `java.util.Scanner` for handling user input. | ``` 1import java.nio.file.Files; import java.nio.file.Path; import java.nio.file.Paths; import java.io.IOException; import java.util.Scanner; ``` |
| Define a class `DocumentManagementSystem` that contains the Java `main` method. All directory operations will occur within the "Documents" folder defined by the String `BASE_DIRECTORY`. The `main` method continuously prompts the user to choose an option and calls the corresponding method based on user input: "1" creates a new directory inside "Documents", "2" lists contents of a specified directory, "3" deletes a specified directory, and "4" exits the program. | ``` 1public class DocumentManagementSystem {     private static final String BASE_DIRECTORY = "Documents";      public static void main(String[] args) {         Scanner scanner = new Scanner(System.in);         String command;          while (true) {             System.out.println("1. Create directory\n2. List documents\n3. Delete directory\n4. Exit");             command = scanner.nextLine();              switch (command) {                 case "1": createDirectory(scanner); break;                 case "2": listDirectory(scanner); break;                 case "3": deleteDirectory(scanner); break;                 case "4": scanner.close(); return;                 default: System.out.println("Invalid choice.");              }         }     } ``` |
| The `createDirectory()` method creates a new directory and reads directory name from user input. It uses `Files.createDirectories(path)` to create the directory (including missing parent directories). If successful, it prints "Created: path". If an error occurs, it prints "Error: message". | ``` 1    private static void createDirectory(Scanner scanner) {         System.out.print("New directory name: ");         Path path = Paths.get(BASE_DIRECTORY, scanner.nextLine());         try {              System.out.println("Created: " + Files.createDirectories(path));          } catch (IOException e) {              System.err.println("Error: " + e.getMessage());          }     } ``` |
| The `listDirectory()` method lists the contents of a directory and reads directory name from user input. It uses `Files.list(path)` to retrieve the directory and prints each file/subdirectory. If the directory doesn't exist or an error occurs, it prints "Error: message". | ``` 1    private static void listDirectory(Scanner scanner) {         System.out.print("Directory to list: ");         Path path = Paths.get(BASE_DIRECTORY, scanner.nextLine());         try {               Files.list(path).forEach(System.out::println);          } catch (IOException e) {              System.err.println("Error: " + e.getMessage());          }     } ``` |
| The `deleteDirectory()` method deletes a directory and reads directory name from user input. It uses `Files.delete(path)` to delete the specified directory. If successful, it prints "Deleted: path". The `Files.delete(path)` will fail if the directory is not empty. It only works on empty directories. | ``` 1    private static void deleteDirectory(Scanner scanner) {         System.out.print("Directory to delete: ");         Path path = Paths.get(BASE_DIRECTORY, scanner.nextLine());         try {              Files.delete(path);              System.out.println("Deleted: " + path);         } catch (IOException e) {              System.err.println("Error: " + e.getMessage());          } ``` |
| Close curly braces to end the `main` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program provides a simple command-line interface for managing directories inside a "Documents" folder. It allows users to create, list, and delete directories using Java NIO (New Input/Output).

## Author(s)

Ramanujam Srinivasan  
Lavanya Thiruvali Sunderarajan

![SN IBM Footer](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/jrorbnz20h5VzD06sTlolg/ibmsn-footer-blue.png "SN IBM Footer")