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
## Designing interfaces and abstract classes

## Creating an interface

| Description | Example |
| --- | --- |
| Declare an `Animal` interface. | ``` 1interface Animal { ``` |
| Include a method `sound()`. Any class that implements this interface must provide an implementation of `sound()`. | ``` 1    void sound(); ``` |
| Close curly braces to end the interface definition. | ``` 1} ``` |

| Description | Example |
| --- | --- |
| Create a `Dog` class that implements the `Animal` interface. | ``` 1class Dog implements Animal { ``` |
| Include a `sound()` method for the class. | ``` 1    public void sound() { ``` |
| Calling `sound()` prints "Bark" to the console using the `System.out.println()` function. | ``` 1    System.out.println("Bark"); ``` |
| Close curly braces to end the `Dog` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| Create a `Cat` class that implements the `Animal` interface. | ``` 1class Cat implements Animal { ``` |
| Include a `sound()` method for the class. | ``` 1    public void sound() { ``` |
| Calling `sound()` prints "Meow" to the console using the `System.out.println()` function. | ``` 1    System.out.println("Meow"); ``` |
| Close curly braces to end the `Cat` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Create the `Dog` object and assign it to the variable `dog`. | ``` 1        Animal dog = new Dog(); ``` |
| Create the `Cat` object and assign it to the variable `cat`. | ``` 1        Animal cat = new Cat(); ``` |
| Call `sound()` on the `dog` object. This prints the message "Bark". | ``` 1        dog.sound(); ``` |
| Call `sound()` on the `cat` object. This prints the message "Meow". | ``` 1        cat.sound(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, we define an interface `Animal` with a method `sound()`. The `Dog` and `Cat` classes implement the `Animal` interface and provide their own versions of the `sound()` method. In the `Main` class, we create instances of `Dog` and `Cat`, calling the `sound()` method on each to demonstrate polymorphism.

## Creating an abstract class

| Description | Example |
| --- | --- |
| Create an abstract class `Shape` that cannot be instantiated directly. | ``` 1abstract class Shape { ``` |
| Include an abstract method `draw()` that must be implemented by any subclass. | ``` 1    abstract void draw(); ``` |
| Include a concrete method `display()` that has a default implementation. | ``` 1    void display() { ``` |
| Calling the `display()` method prints "This is a shape." to the console using the `System.out.println()` function. | ``` 1    System.out.println("This is a shape."); ``` |
| Close curly braces to end the `Dog` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| Create a `Circle` class that extends the `Shape` class. | ``` 1class Circle extends Shape { ``` |
| Include a `draw()` method for the class. | ``` 1    public void draw() { ``` |
| Calling the `draw()` method prints "Drawing Circle" to the console using the `System.out.println()` function. | ``` 1    System.out.println("Drawing Circle"); ``` |
| Close curly braces to end the `Dog` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| The `shape` object is instantiated from the `Shape` class but it refers to a `Circle` object. | ``` 1        Shape shape = new Circle(); ``` |
| Calling `draw()` on the `shape` object prints "Drawing Circle". | ``` 1        shape.draw(); ``` |
| Calling `display()` on the `shape` object prints "This is a shape." | ``` 1        shape.display(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, we define an abstract class `Shape` with an abstract method `draw()` and a concrete method `display()`. The `Circle` class extends the `Shape` class and provides an implementation for the `draw()` method. In the `Main` class, we create an instance of `Circle` using the `Shape` reference type to show how it works. The `draw()` method executes the overridden version from `Circle`. The `display()` method is inherited from `Shape` and is called as is.