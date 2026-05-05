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
## Polymorphism in Java

## Compile-time polymorphism

| Description | Example |
| --- | --- |
| Create a class `MathOperations` that contains multiple methods for performing addition. | ``` 1class MathOperations { ``` |
| Include an `add` method that accepts two `int` values (a and b). | ``` 1    int add(int a, int b) { ``` |
| Add the values of `a` and `b` and return the sum to the calling method as an `int`. | ``` 1    return a + b; ``` |
| Close curly braces to end the method. | ``` 1    } ``` |
| Include an `add` method that accepts three `int` values (a, b, and c). | ``` 1    int add(int a, int b, int c) { ``` |
| Add the values of `a`, `b`, and `c` and return the sum to the calling method as an `int`. This method overloads the first `add()` method because it has different number of parameters. | ``` 1    return a + b + c; ``` |
| Close curly braces to end the method. | ``` 1    } ``` |
| Include an `add` method that accepts two `double` values (a and b). | ``` 1    int add(double a, double b) { ``` |
| Add the values of `a` and `b` and return the sum to the calling method as a `double`. This method overloads both of the previous `add()` methods, but it works with double values instead of int. | ``` 1    return a + b; ``` |
| Close curly braces to end the method and the `MathOperations` class definition. | ``` 1    } } ``` |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Create an instance of the `MathOperations` class and assign it to the `math` object. | ``` 1      MathOperations math = new MathOperations(); ``` |
| Calls the method `add(int a, int b)` to add two integers (2 + 3) and print the result to the console. | ``` 1      System.out.println("Sum of 2 and 3: " + math.add(2, 3)); ``` |
| Calls the method `add(int a, int b, int c)` to add three integers (2 + 3 + 4) and print the result to the console. | ``` 1      System.out.println("Sum of 2, 3 and 4: " + math.add(2, 3, 4)); ``` |
| Calls the method `add(double a, double b)` to add two double values (2.5 + 3.5) and print the result to the console. | ``` 1      System.out.println("Sum of 2.5 and 3.5: " + math.add(2.5, 3.5)); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** The `add()` method is overloaded three times in the `MathOperations` class. Different number of parameters (int a, int b) versus (int a, int b, int c) and different types of parameters (int versus double). In Java, overloading is based on the method signature, which includes the number and types of parameters. It does not depend on the return type. The correct method is selected at compile time based on the arguments passed to the `add()` method. This is an example of compile-time polymorphism (or static polymorphism).

## Using compile-time polymorphism

| Description | Example |
| --- | --- |
| Create a class `MathOperations` that contains multiple methods for performing addition. | ``` 1class MathOperations { ``` |
| Include an `add` method that accepts two `int` values (a and b). | ``` 1    int add(int a, int b) { ``` |
| Add the values of `a` and `b` and return the sum to the calling method as an `int`. | ``` 1    return a + b; ``` |
| Close curly braces to end the method. | ``` 1    } ``` |
| Include an `add` method that accepts two `double` values (a and b). | ``` 1    int add(double a, double b) { ``` |
| Add the values of `a` and `b` and return the sum to the calling method as a `double`. This method overloads both of the previous `add()` methods, but it works with double values instead of int. | ``` 1    return a + b; ``` |
| Close curly braces to end the method. | ``` 1    } ``` |
| Include an `add` method that accepts three `int` values (a, b, and c). | ``` 1    int add(int a, int b, int c) { ``` |
| Add the values of `a`, `b`, and `c` and return the sum to the calling method as an `int`. This method overloads the first `add()` method because it has different number of parameters. | ``` 1    return a + b + c; ``` |
| Close curly braces to end the method and the `MathOperations` class definition. | ``` 1    } } ``` |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Create an instance of the `MathOperations` class and assign it to the `math` object. | ``` 1      MathOperations math = new MathOperations(); ``` |
| Calls the method `add(int a, int b)` to add two integers (2 + 3) and print the result to the console. | ``` 1      System.out.println("Sum of 2 and 3: " + math.add(2, 3)); ``` |
| Calls the method `add(double a, double b)` to add two double values (2.5 + 3.5) and print the result to the console. | ``` 1      System.out.println("Sum of 2.5 and 3.5: " + math.add(2.5, 3.5)); ``` |
| Calls the method `add(int a, int b, int c)` to add three integers (2 + 3 + 4) and print the result to the console. | ``` 1      System.out.println("Sum of 1, 2 and 3: " + math.add(2, 3, 4)); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, the `MathOperations` class has three overloaded `add` methods. Depending on the number and type of arguments passed to `add`, Java determines which method to invoke at compile time. This makes our code more flexible and easier to read.

## Using runtime polymorphism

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

| Description | Example |
| --- | --- |
| The `Cat` class inherits from the `Animal` class. | ``` 1class Cat extends Animal { ``` |
| `Cat` overrides the `sound()` method to provide a specific implementation: "Cat meows". The @Override annotation tells the compiler that this method replaces the `sound()` method from `Animal`. | ``` 1    @Override ``` |
| Include a `sound()` method to print the message "Cat meows". | ``` 1    void sound() { ``` |
| Print the message to the console using the `System.out.println()` function. | ``` 1    System.out.println("Cat meows"); ``` |
| Close curly braces to end the `Cat` class definition. | ``` 1    } } ``` |

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Creates an instance of `Animal` and stores it in a variable `myAnimal`. | ``` 1    Animal myAnimal = new Animal(); ``` |
| The `Dog` object is stored in an `Animal` reference. Since Dog overrides the sound() method, Java uses dynamic method dispatch to call the overridden method in `Dog`, not in `Animal`. | ``` 1    myAnimal = new Dog(); ``` |
| Since `myAnimal` is a regular `Animal` object, calling `myAnimal.sound()` executes the `sound()` method from the `Animal` class. | ``` 1    myAnimal.sound(); ``` |
| The `Cat` object is stored in an `Animal` reference. Since Cat overrides the sound() method, Java uses dynamic method dispatch to call the overridden method in `Cat`, not in `Animal`. | ``` 1    myAnimal = new Cat(); ``` |
| Since `myAnimal` is a regular `Animal` object, calling `myAnimal.sound()` executes the `sound()` method from the `Animal` class. | ``` 1    myAnimal.sound(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, `Animal` is a superclass with a method called `sound()`. Both `Dog` and `Cat` classes extend `Animal`, providing their own implementation of the `sound()` method. When we create an `Animal` reference and assign it to different subclasses (Dog and Cat), the appropriate `sound()` method is called at runtime based on the object type. This allows for more dynamic and flexible code.

## Creating virtual methods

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

| Description | Example |
| --- | --- |
| A Java class named `Main` with a `main` method. The `main` method is the entry point of the program. | ``` 1public class Main { ``` |
| The `main` method is declared using `public static void main(String[] args)`. This method is required for execution in Java programs. | ``` 1    public static void main(String[] args) { ``` |
| Creates an instance of `Animal` and stores it in a variable `myAnimal`. | ``` 1    Animal myAnimal = new Dog(); ``` |
| Since `myAnimal` is a regular `Animal` object, calling `myAnimal.sound()` executes the `sound()` method from the `Animal` class. | ``` 1    myAnimal.sound(); ``` |
| Close curly braces to end the `Main` class definition. | ``` 1    } } ``` |

**Explanation:** In this example, even though `myAnimal` is an `Animal`, the `sound()` method from the `Dog` class is called, demonstrating virtual method behavior.