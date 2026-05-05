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
## Inheritance in Java

## Creating a superclass

| Description | Example |
| --- | --- |
| Create a superclass named `Animal`, which serves as a base class for other classes that might inherit from it. | ``` 1class Animal { ``` |
| Define a String variable `name` to store the name of the animal. | ``` 1    String name; ``` |
| Include a method `eat()` to print the message that the animal is eating. | ``` 1    void eat() { ``` |
| Print the message to the console using the `System.out.println()` function. The animal `name` is displayed dynamically. | ``` 1    System.out.println(name + " is eating."); ``` |
| Close curly braces to end the `Animal` class definition. | ``` 1    } } ``` |

## Creating a subclass

| Description | Example |
| --- | --- |
| The `Dog` class inherits from the `Animal` class, meaning it automatically gets all properties and methods from `Animal`. | ``` 1class Dog extends Animal { ``` |
| Include a method `bark()` to print the message that the dog is barking. | ``` 1    void bark() { ``` |
| Print the message to the console using the `System.out.println()` function. The animal `name` is displayed dynamically. | ``` 1    System.out.println(name + " says woof!"); ``` |
| Close curly braces to end the `Animal` class definition. | ``` 1    } } ``` |

## Using inheritance

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Creates an instance of the `Dog` class. The `Dog` class inherits from the `Animal` class. | ``` 1    Dog myDog = new Dog(); ``` |
| Assigns "Buddy" to the `name` variable inherited from `Animal`. | ``` 1    myDog.name = "Buddy"; ``` |
| Calls the `eat()` method from the `Animal` class, which prints "Buddy is eating.". | ``` 1    myDog.eat(); ``` |
| Calls the `bark()` method from the `Dog` class, which prints "Buddy says woof!". | ``` 1    myDog.bark(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

## Using multilevel inheritance

| Description | Example |
| --- | --- |
| The `Puppy` class inherits from the `Dog` class. Since `Dog` already inherits from `Animal`, `Puppy` indirectly inherits all properties and methods from `Animal` as well. | ``` 1class Puppy extends Dog { ``` |
| This method adds a new behavior specific to the `Puppy` class. | ``` 1    void weep() { ``` |
| Print the message to the console using the `System.out.println()` function. The animal `name` is displayed dynamically. | ``` 1    System.out.println(name + " is weeping."); ``` |
| Close curly braces to end the `Puppy` class definition. | ``` 1    } } ``` |

**Explanation:** This is an example of multilevel inheritance. Animal (Superclass) → Dog (Subclass) → Puppy (Subclass of Dog). The `Animal` class has attribute `name` and method `eat()`. The `Dog` class inherits from `Animal` and adds the `bark()` method. `Puppy` inherits from `Dog` and adds the `weep()` method.

## Using hierarchical inheritance

| Description | Example |
| --- | --- |
| The `Cat` class inherits from the `Animal` class. Since `Animal` contains the `name` variable and `eat()` method, `Cat` inherits those properties. | ``` 1class Cat extends Animal { ``` |
| This method adds a new behavior specific to the `Cat` class. | ``` 1    void meow() { ``` |
| Print the message to the console using the `System.out.println()` function. The animal `name` is displayed dynamically. | ``` 1    System.out.println(name + " says meow!"); ``` |
| Close curly braces to end the `Cat` class definition. | ``` 1    } } ``` |

**Explanation:** This is an example of hierarchical inheritance because multiple subclasses (`Dog` and `Cat`) inherit from the same superclass (`Animal`). `Animal` has attribute `name` and method `eat()`. `Dog` and `Cat` inherit from `Animal`, but each adds unique behaviors. `Dog` adds the `bark()` method and `Cat` adds the `meow()` method.

## Method overriding

| Description | Example |
| --- | --- |
| Create a superclass named `Animal`, which serves as a base class for other classes that might inherit from it. | ``` 1class Animal { ``` |
| Include a `sound()` method. This method is meant to be overridden by subclasses that define more specific behavors. | ``` 1    void sound() { ``` |
| Print the message "Animal makes a sound" to the console using the `System.out.println()` function. | ``` 1    System.out.println("Animal makes a sound"); ``` |
| Close curly braces to end the `Animal` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| The `Dog` class inherits from the `Animal` class. | ``` 1class Dog extends Animal { ``` |
| `Dog` overrides the `sound()` method to provide a specific implementation: "Dog barks". The @Override annotation tells the compiler that this method replaces the `sound()` method from `Animal`. | ``` 1    @Override ``` |
| Include a `sound()` method to print the message "Dog barks". | ``` 1    void sound() { ``` |
| Print the message to the console using the `System.out.println()` function. | ``` 1    System.out.println("Dog barks"); ``` |
| Close curly braces to end the `Dog` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, `Dog` provides its own implementation of `sound()`, replacing the one in `Animal`. Method overriding occurs when a subclass provides a specific implementation of a method already defined in its superclass. The method in the subclass must have the same name, return type, and parameters as the method in the superclass.

## Using overridden methods

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Creates an instance of `Animal` and stores it in a variable `myAnimal`. | ``` 1    Animal myAnimal = new Animal(); ``` |
| The `Dog` object is stored in an `Animal` reference. Since Dog overrides the sound() method, Java uses dynamic method dispatch to call the overridden method in `Dog`, not in `Animal`. | ``` 1    Animal myDog = new Dog(); ``` |
| Since `myAnimal` is a regular `Animal` object, calling `myAnimal.sound()` executes the `sound()` method from the `Animal` class. | ``` 1    myAnimal.sound(); ``` |
| Since `myDog` refers to a `Dog` object (even though it's declared as Animal), it calls the overridden `sound()` method in `Dog` due to polymorphism. | ``` 1    myDog.sound(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** The `Dog` class inherits from `Animal`, meaning it gets all non-private properties and methods of `Animal`. `Dog` overrides the `sound()` method from `Animal`, providing a more specific implementation. Even though `myDog` is declared as an `Animal`, Java determines the method to call at runtime, not compile time. When calling `myDog.sound()`, Java looks at the actual object type (Dog) and calls `sound()` from `Dog`, not `Animal`.