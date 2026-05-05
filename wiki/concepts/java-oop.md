---
title: Java OOP
type: concept
tags: [java, oop, inheritance, polymorphism, interfaces, abstract-classes, inner-classes]
sources: [java-coursework-notes]
created: 2026-04-26
updated: 2026-04-26
---

# Java OOP

Four pillars of Java OOP: **encapsulation**, **inheritance**, **polymorphism**, **abstraction**. Java supports single-class inheritance with multiple interface implementation. See [[entities/java]] for ecosystem and dev workflow.

---

## Inheritance

A subclass (`extends`) inherits all non-private fields and methods from its superclass. Java supports only single-class inheritance — a class can extend one class but implement many interfaces.

```java
class Animal {
    String name;
    void eat() { System.out.println(name + " is eating."); }
}

class Dog extends Animal {
    void bark() { System.out.println(name + " says woof!"); }
}
```

### Inheritance Types

| Type | Structure | Example |
|------|-----------|---------|
| Single | A → B | `Dog extends Animal` |
| Multilevel | A → B → C | `Puppy extends Dog extends Animal` |
| Hierarchical | A → B, A → C | `Dog extends Animal`, `Cat extends Animal` |
| Multiple (interfaces only) | B, C → D | `class D implements B, C` |

---

## Method Overriding

A subclass provides its own implementation of a method defined in its superclass. Requirements: same name, same return type, same parameters. Use `@Override` to signal intent to the compiler.

```java
class Dog extends Animal {
    @Override
    void sound() { System.out.println("Dog barks"); }
}
```

**Dynamic method dispatch** (runtime polymorphism): even when a `Dog` is stored in an `Animal` reference, the `Dog` version of the method is called at runtime — not the `Animal` version.

```java
Animal myDog = new Dog();
myDog.sound();  // calls Dog.sound(), not Animal.sound()
```

---

## Polymorphism

### Compile-time (Static) — Method Overloading

Multiple methods with the same name but different parameter signatures in the same class. The correct method is resolved at compile time based on argument types/count.

```java
class MathOperations {
    int add(int a, int b)           { return a + b; }
    int add(int a, int b, int c)    { return a + b + c; }
    double add(double a, double b)  { return a + b; }
}
```

> Return type alone does not distinguish overloads — the signature is name + parameter types/count.

### Runtime (Dynamic) — Method Overriding

The JVM determines which overridden method to call based on the actual object type at runtime, not the declared reference type. This is the mechanism behind the Animal/Dog example above.

---

## Interfaces vs Abstract Classes

| | Interface | Abstract Class |
|--|-----------|----------------|
| Instantiate? | No | No |
| Methods | All abstract by default (Java 8+: `default` and `static` methods allowed) | Mix of abstract and concrete |
| Fields | `public static final` constants only | Any field types |
| Inheritance | A class can `implement` multiple | A class can `extend` one only |
| Use when | Defining a contract across unrelated classes | Sharing state or behavior within a class hierarchy |

```java
// Interface — defines a contract
interface Animal {
    void sound();  // any implementing class must define this
}
class Dog implements Animal {
    public void sound() { System.out.println("Bark"); }
}

// Abstract class — partial implementation
abstract class Shape {
    abstract void draw();                                    // subclass must implement
    void display() { System.out.println("This is a shape."); }  // concrete default
}
class Circle extends Shape {
    public void draw() { System.out.println("Drawing Circle"); }
}
```

---

## Inner Classes

Classes defined inside another class. Used to logically group code and enable access to the enclosing class's private members.

### 1. Member Inner Class (non-static)

Has direct access to all outer class members including private ones. Requires an instance of the outer class to instantiate.

```java
OuterClass outer = new OuterClass();
OuterClass.InnerClass inner = outer.new InnerClass();
```

### 2. Static Nested Class

Does not require an outer class instance. Can only access `static` members of the outer class.

```java
OuterClass.StaticNestedClass nested = new OuterClass.StaticNestedClass();
```

### 3. Method-Local Inner Class

Defined inside a method. Only accessible within that method scope. Instantiate and use within the same method.

### 4. Anonymous Inner Class

One-shot implementation of an interface or abstract class at the point of instantiation. No class name — useful for callbacks and short adapters.

```java
Greeting greeting = new Greeting() {
    public void greet() { System.out.println("Hello from Anonymous Inner Class!"); }
};
greeting.greet();
```

---

> [!gap] Not yet covered: Java generics, functional interfaces + lambdas (`Function`, `Predicate`, `Consumer`), `Optional`, sealed classes (Java 17+), records (Java 16+), `enum` deep-dive.
