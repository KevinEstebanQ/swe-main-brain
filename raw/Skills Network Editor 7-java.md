---
title: "Skills Network Editor"
source: "https://author-ide.skills.network/render?token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZF9pbnN0cnVjdGlvbnNfdXJsIjoiaHR0cHM6Ly9jZi1jb3Vyc2VzLWRhdGEuczMudXMuY2xvdWQtb2JqZWN0LXN0b3JhZ2UuYXBwZG9tYWluLmNsb3VkL2NZYlhpbzk5S1RNNkplejZqM3p2VEEvQ29kaW5nJTIwQ2hlYXQlMjBTaGVldC12MS5tZCIsInRvb2xfdHlwZSI6InRoZWlhIiwiYXRsYXNfZmlsZV9pZCI6Mjk1MjI1LCJhZG1pbiI6ZmFsc2UsImlhdCI6MTc0MjMxMjk3MX0.d22mx7pWLO49Aiju1JotQ6-1nzOUTlhQ1k6TWwLkr7s"
author:
published:
created: 2026-05-07
description: "Skills Network Author IDE"
tags:
  - "clippings"
---
## Formatting Dates in Java

## Formatting a date using LocalDate

| Description | Example |
| --- | --- |
| Import the `LocalDate` class to represent a date (year, month, day) without time or a time zone and `DateTimeFormatter` class to define a custom format for displaying dates. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; ``` |
| Define a public class `DateFormattingExample` that contains the Java `main` method. Use `LocalDate.now()` to retrieve the current date in the "YYYY-MM-DD" format, which is the default format of `LocalDate()`. Define a date format using `DateTimeFormatter.ofPattern("dd/MM/yyyy")`. Format the date using `currentDate.format(formatter)` to convert the current date into the specified format and print the formatted date to the console. | ``` 1public class DateFormattingExample {     public static void main(String[] args) {         // Get the current date         LocalDate currentDate = LocalDate.now();          // Define the format         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");          // Format the date         String formattedDate = currentDate.format(formatter);          // Print the formatted date         System.out.println("Formatted Date: " + formattedDate); ``` |
| Close curly braces to end the `DateFormattingExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to format a date using DateTimeFormatter from the java.time package. It formats dates into a human-friendly format.

## Real World example of formatting birthdates in a User Registration System

| Description | Example |
| --- | --- |
| Import the `LocalDate` class to represent a date (year, month, day) without time or a time zone, the `DateTimeFormatter` class to define a custom format for displaying dates, and the `Scanner` class to get user input. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; import java.util.Scanner; ``` |
| Define a public class `UserRegistration` that contains the Java `main` method. Create a `Scanner` object to read user input. Get the user name and store it in the `name` variable. Get the user birthdate in the "YYYY-MM-DD" format. The input string `birthdateInput` is converted into a `LocalDate` object using `LocalDate.parse()`. Format the birthdate using the "EEEE, MMM dd, yyyy" pattern, where EEE is the full weekday name, such as "Monday"; MMM is the abbreviated month name, such as Mar, dd is the two-digit day, such as 11, and "yyyy" is the four-digit year, such as 2025. Use the `birthdate.format(formartter)` method to convert the date into a readable format. Print a personalized message with the formatted birthdate and close the scanner. | ``` 1public class UserRegistration {     public static void main(String[] args) {         Scanner scanner = new Scanner(System.in);          // Get user's name         System.out.print("Enter your name: ");         String name = scanner.nextLine();          // Get user's birthdate         System.out.print("Enter your birthdate (yyyy-MM-dd): ");         String birthdateInput = scanner.nextLine();          // Parse the input string into a LocalDate object         LocalDate birthdate = LocalDate.parse(birthdateInput);          // Define the desired output format         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("EEEE, MMM dd, yyyy");          // Format the birthdate using the defined formatter         String formattedBirthdate = birthdate.format(formatter);          // Display the result         System.out.println("Hello " + name + "! Your birthdate is: " + formattedBirthdate);          // Close the scanner         scanner.close(); ``` |
| Close curly braces to end the `UserRegistration` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program prompts the user to enter their name and birthdate, then formats and displays the birthdate in a more readable format.