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
## Using Java Date and Time Classes

## Using the LocalDate class

| Description | Example |
| --- | --- |
| Import the `LocalDate` class, which is part of the Java Date and Time API. | ``` 1import java.time.LocalDate; ``` |
| Define a public class `LocalDateExample` that contains the Java `main` method. Use `LocalDate.now()` to retrieve the current date and print it in the "YYYY-MM-DD" format, which is the default format of `LocalDate.toString()`. | ``` 1public class LocalDateExample {     public static void main(String[] args) {         LocalDate today = LocalDate.now();         System.out.println("Today's date: " + today); ``` |
| Close curly braces to end the `LocalDateExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates the use of the `LocalDate` class from the `java.time` package to get and display the current date.

## Using the LocalTime class

| Description | Example |
| --- | --- |
| Import the `LocalTime` class, which is part of the Java Date and Time API. | ``` 1import java.time.LocalTime; ``` |
| Define a public class `LocalTimeExample` that contains the Java `main` method. Use `LocalTime.now()` to retrieve the current system time and print it in the "HH:mm:ss.SSS" (hours, minutes, seconds, and milliseconds/nanoseconds) format, which is the default format of `LocalTime.toString()`. | ``` 1public class LocalTimeExample {     public static void main(String[] args) {         LocalTime currentTime = LocalTime.now();         System.out.println("Current time: " + currentTime); ``` |
| Close curly braces to end the `LocalTimeExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates the use of the `LocalTime` class from the `java.time` package to get and display the current time.

## Using the LocalDateTime class

| Description | Example |
| --- | --- |
| Import the `LocalDateTime` class, which is part of the Java Date and Time API. | ``` 1import java.time.LocalDateTime; ``` |
| Define a public class `LocalDateTimeExample` that contains the Java `main` method. Use `LocalDateTime.now()` to retrieve the current system date and time. Print the current date and time in the default format "YYYY-MM-DDTHH:MM:SS.SSS" (year, month, day, hours, minutes, seconds, and milliseconds/nanoseconds), which is the default format of `LocalDateTime.toString()`. | ``` 1public class LocalDateTimeExample {     public static void main(String[] args) {         LocalDateTime now = LocalDateTime.now();         System.out.println("Current date and time: " + now); ``` |
| Close curly braces to end the `LocalDateTimeExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates the use of the `LocalDateTime` class from the `java.time` package to get and display the current date and time. `LocalDateTime` is an immutable class that represents both date and time without a time zone.

## Using the ZonedDateTime class

| Description | Example |
| --- | --- |
| Import the `ZonedDateTime` class, which is part of the Java Date and Time API. | ``` 1import java.time.ZonedDateTime; ``` |
| Define a public class `ZonedDateTimeExample` that contains the Java `main` method. Use `ZonedDateTime.now()` to retrieve the current system date and time, including the time zone. Print the current date, time, and zone in the default ISO-8601 format. | ``` 1public class ZonedDateTimeExample {     public static void main(String[] args) {         ZonedDateTime zonedNow = ZonedDateTime.now();         System.out.println("Current date and time with zone: " + zonedNow); ``` |
| Close curly braces to end the `ZonedDateTimeExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to use the `ZonedDateTime` class from the `java.time` package to retrieve and display the current date and time along with the time zone. It is useful when working with time zones in applications such as scheduling, logging, and internationalization.

## Real World example of an Event Management System

| Description | Example |
| --- | --- |
| Import the `LocalDate`, `LocalTime`, `LocalDateTime`, `ZoneId`, `ZonedDateTime`, and `Scanner` classes that are part of the Java Date and Time API. | ``` 1import java.time.LocalDate; import java.time.LocalDateTime; import java.time.LocalTime; import java.time.ZoneId; import java.time.ZonedDateTime; import java.util.Scanner; ``` |
| Define an `EventManagement` class to represent an event with `name`, `date`, `time`, and `timeZone`. The method `getEventDateTime()` converts `LocalDate` and `LocalTime` into `LocalDateTime`. Then converts `LocalDateTime` into `ZonedDateTime` using the specified time zone. | ``` 1public class EventManagement {      static class Event {         String name;         LocalDate date;         LocalTime time;         ZoneId timeZone;          public Event(String name, LocalDate date, LocalTime time, ZoneId timeZone) {             this.name = name;             this.date = date;             this.time = time;             this.timeZone = timeZone;         }         public ZonedDateTime getEventDateTime() {             LocalDateTime localDateTime = LocalDateTime.of(date, time);             return ZonedDateTime.of(localDateTime, timeZone);         }     } ``` |
|  |  |
| Define a public class with the Java `main` method and use it to accept user input for event details. This class captures `name`, `date`, `time`, and `timeZone` from user input. The method `Event(name, date, time, timeZone)` creates an event object via user input. The method `getEventDateTime()` displays the event date an time in the specified time zone. The method `ZonedDateTime` converts `eventDateTime` to the system's local time zone. The method `scanner.close()` closes the scanner to free up resources. | ``` 1    public static void main(String[] args) {         Scanner scanner = new Scanner(System.in);          // Input event details         System.out.println("Enter event name:");         String name = scanner.nextLine();          System.out.println("Enter event date (YYYY-MM-DD):");         String dateInput = scanner.nextLine();         LocalDate date = LocalDate.parse(dateInput);          System.out.println("Enter event time (HH:MM):");         String timeInput = scanner.nextLine();         LocalTime time = LocalTime.parse(timeInput);          System.out.println("Enter time zone (e.g., America/New_York):");         String zoneInput = scanner.nextLine();         ZoneId timeZone = ZoneId.of(zoneInput);          // Create the event         Event event = new Event(name, date, time, timeZone);          // Display event details         System.out.println("Event created: " + event.name);         ZonedDateTime eventDateTime = event.getEventDateTime();         System.out.println("Event Date and Time: " + eventDateTime);                  // Display in system's default time zone         ZonedDateTime defaultZonedDateTime = eventDateTime.withZoneSameInstant(ZoneId.systemDefault());         System.out.println("Event Date and Time in your local time zone: " + defaultZonedDateTime);          scanner.close(); ``` |
| Close curly braces to end the `EventManagement` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program is a simple event management system that allows users to enter an event's details, including its name, date, time, and time zone. It then converts and displays the event time in both the specified time zone and the system's default time zone.