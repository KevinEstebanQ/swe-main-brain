[[raw/Java|Java]]
#### Coach

This course item introduces the concept of exceptions in Java, explaining their purpose, types, and handling mechanisms.

Definition and Role of Exceptions

- An exception is an event that disrupts the normal flow of a program, causing errors during execution.
- Exceptions allow programs to handle errors gracefully without crashing, by catching and managing them appropriately.

Types of Exceptions and Errors

- Checked exceptions are verified by the compiler at compile time and must be handled or declared.
- Unchecked exceptions are not checked at compile time and usually indicate programming errors.
- Errors represent serious, unrecoverable conditions related to the runtime environment and should generally not be caught.

Exception Handling Mechanism in Java

- Java uses try, catch, and finally blocks to manage exceptions.
- The try block contains code that may throw exceptions; catch blocks handle specific exceptions; finally block executes code regardless of exceptions, often for cleanup.
- Custom exceptions can be created by extending existing exception classes to represent application-specific error conditions.

IllegalArgumentException	An unchecked exception that occurs when an illegal or inappropriate argument is passed to a method.
IllegalStateException	An unchecked exception that occurs when a method is invoked at an inappropriate time.
IllegalThreadStateException	An unchecked exception that occurs when a thread is in an inappropriate state for the requested operation.
IndexOutOfBoundsException	A superclass of exceptions that occur when accessing an index out of the valid range for an array or list.
Infinite loop	A loop that runs indefinitely due to a missing or incorrect termination condition.
InputMismatchException	An unchecked exception that occurs when input does not match the expected data type.
InterruptedException	A checked exception that occurs when a thread is interrupted while waiting or sleeping.
Logical error	An error in a program that causes incorrect results but does not throw an exception.
Multi-catch block	A catch block that handles multiple exception types using a single catch block.
NegativeArraySizeException	An unchecked exception that occurs when an attempt is made to create an array with a negative size.
Nested try block	A try block inside another try block, allowing for more specific exception handling.
NullPointerException	An unchecked exception that occurs when trying to access a method or field of a null object.
NumberFormatException	An unchecked exception that occurs when attempting to convert a string to a number, but the string is invalid.
OutOfMemoryError	An error that occurs when the Java Virtual Machine (JVM) runs out of heap memory.
Recursion	A programming technique where a method calls itself to solve a problem.
StackOverflowError	An error that occurs when the call stack exceeds its limit due to deep or infinite recursion.
StringIndexOutOfBoundsException	An unchecked exception that occurs when accessing an invalid index in a string.