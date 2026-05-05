---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL29FcDdnNVkyM2loRWlpUjNJQ2s2bWcvQ29kaW5nJTIwQ2hlYXQlMjBTaGVldC12MS5tZCIsInRvb2xfdHlwZSI6InRoZWlhIiwiYXRsYXNfZmlsZV9pZCI6MjkwMTQyLCJhZG1pbiI6ZmFsc2UsImlhdCI6MTc0MTczNjEyNH0.NxS-IEc-w8f1Me15dc-ZsfFb1OYgBwGxus4Lo1Vze6I"
author:
published:
created: 2026-04-26
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Inner classes in Java

## Creating inner classes

| Description | Example |
| --- | --- |
| Create an `OuterClass` that works as a container for the inner class. | ``` 1class OuterClass { ``` |
| Set the value of the `int` `outerVariable` to 10. | ``` 1    int outerVariable = 10; ``` |
| Create a classs `InnerClass` inside the `OuterClass`. | ``` 1    class InnerClass { ``` |
| Include a method `display()` that accesses `OuterVariable` from the outer class. Inner classes have direct access to the outer class's members (including private ones). | ``` 1    void display(); ``` |
| Calling the `display()` method prints the `outerVariable` value to the console using the `System.out.println()` function. The `outerVariable` value is generated dynamically. | ``` 1       System.out.println("Outer variable value: " + outerVariable); ``` |
| Close curly braces to end the `OuterClass` class definition. | ``` 1        }     } } ``` |

**Explanation:** In this example, `OuterClass` contains a variable `outerVariable`. `InnerClass` is defined inside `OuterClass` and has a method `display()`. This method can access `outerVariable` directly.

## Using inner classes

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Create an instance of the `OuterClass`. This is necessary because non-static inner classes require an instance of the outer class to be created first. | ``` 1        OuterClass outer = new OuterClass(); ``` |
| Create a classs `InnerClass` inside the `OuterClass`. Since `InnerClass` is a non-static inner class, it must be created using an instance of `OuterClass`. | ``` 1        OuterClass.InnerClass inner = outer.new InnerClass(); ``` |
| Call the `display()` method inside `InnerClass`. | ``` 1        inner.display(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, `InnerClass` is nested inside `OuterClass` and has access to all outer class's members. The `display()` method will print the value of the `outerVariable`. The code demonstrates encapsulation in Java.

## Creating a static nested classes

| Description | Example |
| --- | --- |
| Create an `OuterClass` that works as a container for the inner class. | ``` 1class OuterClass { ``` |
| Set the value of the `int` `outerVariable` to 20. | ``` 1    static int staticVariable = 20; ``` |
| Create a classs `InnerClass` inside the `OuterClass`. | ``` 1    static class StaticNestedClass { ``` |
| Include a method `show()` that accesses `OuterVariable` from the outer class. Inner classes have direct access to the outer class's members (including private ones). | ``` 1    void show(); ``` |
| Calling the `show()` method prints the `outerVariable` value to the console using the `System.out.println()` function. The `outerVariable` value is generated dynamically. | ``` 1        System.out.println("Static variable value: " + staticVariable); ``` |
| Close curly braces to end the `OuterClass` class definition. | ``` 1        }     } } ``` |

**Explanation:** In this example, `OuterClass` contains a static variable named `staticVariable` with a value of 20. Since the variable is static, it belongs to the class itself rather than an instance. Static nested classes do not require an instance of the outer class. It can access `staticVariable` without an instance of `OuterClass`. The nested class keeps related logic inside `OuterClass`, improving organization.

## Using a static nested classes

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Create an instance of `StaticNestedClass` inside the `OuterClass`. | ``` 1        OuterClass.StaticNestedClass nested = new OuterClass.StaticNestedClass(); ``` |
| Include a method `nested.show()` that prints the value of the `staticVariable` from `OuterClass`. | ``` 1    nested.show(); ``` |
| Close curly braces to end the `OuterClass` class definition. | ``` 1        }     } } ``` |

## Creating a method-local inner class

| Description | Example |
| --- | --- |
| Create an `OuterClass` with a method myMethod() that will define and use a method-local inner class. | ``` 1class OuterClass {     void myMethod() { ``` |
| Define a class `MethodLocalInner` inside `myMethod()`. `MethodLocalInner` is local to the method, meaning that it cannot be accessed outside of `myMethod()`. Calling `MethodLocalInner` prints the message "Inside Method Local Inner Class" to the console using the `System.out.println()` function. | ``` 1        class MethodLocalInner {         void display() {             System.out.println("Inside Method Local Inner Class");         }     } ``` |
| The inner class is instantiated within the method where it is defined. | ``` 1    MethodLocalInner inner = new MethodLocalInner(); ``` |
| `inner.display()` calls the `display()` method, printing "Inside Method Local Inner Class". | ``` 1    inner.display(); ``` |
| Close curly braces to end the `OuterClass` class definition. | ``` 1    } } ``` |

## Creating an anonymous inner class

| Description | Example |
| --- | --- |
| The `Greeting` interface defines a single method `greet()`, which must be implemented by any class that uses this interface. | ``` 1interface Greeting { void greet(); } ``` |
| This creates an anonymous inner class that implements the `Greeting` interface. The anonymous class provides an implementation for the `greet()` method at the moment of object creation. | ``` 1public class Main {     public static void main(String[] args) {     Greeting greeting = new Greeting() {         public void greet() {         System.out.println("Hello from Anonymous Inner Class!");         }     }; ``` |
| This calls the overridden `greet()` method in the anonymous inner class, printing "Hello from Anonymous Inner Class!". | ``` 1    greeting.greet(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

## Using inner classes in the real world

| Description | Example |
| --- | --- |
| The `Library` class represents a library and has a private variable `libraryName` to store its name. A constructor initializes `libraryName`. | ``` 1class Library {     private String libraryName;     public Library(String name) {     this.libraryName = name;     } ``` |
| Nested inside `Library`, this class represents a book. It has two private attributes: `title` and `author`. The `Book` class has a constructor to initialize these attributes. The `displayBookInfo()` method prints the book's title and author. It also accesses `libraryName` from `Library`, demonstrating how inner classes can access private members of the outer class. | ``` 1class Book {     private String title;     private String;     public Book(String title, String) {     this.title = title;     this.=;     }     public void displayBookInfo() {     System.out.println("Library: " + libraryName);     System.out.println("Book Title: " + title);     System.out.println("Author: " +);     } } ``` |
| This creates a `Library` instance named "City Library" and creates a `Book` instance associated with that library. Since `Book` is a non-static inner class, it must be created using an instance of Library. The `displayBookInfo()` method in the `Book` inner class prints out the name of the library along with the book's title and author. | ``` 1public class Main {     public static void main(String[] args) {     Library myLibrary = new Library("City Library");     Library.Book myBook = myLibrary.new Book("1984", "George Orwell");     myBook.displayBookInfo(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

## Author(s)

Ramanujam Srinivasan  
Lavanya Thiruvali Sunderarajan

![SN IBM Footer](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/jrorbnz20h5VzD06sTlolg/ibmsn-footer-blue.png "SN IBM Footer")