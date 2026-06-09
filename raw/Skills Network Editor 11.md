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
## Parsing Dates from Strings in Java

## Parsing dates with DateTimeFormatter

| Description | Example |
| --- | --- |
| Import the `LocalDate` and `DateTimeFormatter` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone and define a pattern for parsing and formatting dates. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; ``` |
| Create a public class `DateParsingExample` that contains the Java `main` method and define a string variable `dateString` to represent date in the format "yyyy-MM-dd". Create a date formatter using the `DateTimeFormatter.ofPattern("yyyy-MM-dd")` method. Use `LocalDate.parse(dateString, formatter)` to convert the `dateString` into a `LocalDate` object and print the parsed date. | ``` 1public class DateParsingExample {     public static void main(String[] args) {         // Define a date string to parse         String dateString = "2025-01-23";          // Create a DateTimeFormatter to define the expected format         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");          // Parse the string into a LocalDate object         LocalDate date = LocalDate.parse(dateString, formatter);          // Output the parsed date         System.out.println("Parsed date: " + date); ``` |
| Close curly braces to end the `DateParsingExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to parse a date string into a `LocalDate` object using the `DateTimeFormatter` class.

## Using custom date formats

| Description | Example |
| --- | --- |
| Import the `LocalDate` and `DateTimeFormatter` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone and define a pattern for parsing and formatting dates. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; ``` |
| Create a public class `CustomDateParsing` that contains the Java `main` method and define a string variable `dateString` to represent date in the format "dd/MM/yyyy". Create a date formatter using the `DateTimeFormatter.ofPattern("dd/MM/yyyy")` method. Use `LocalDate.parse(dateString, formatter)` to convert the `dateString` into a `LocalDate` object and print the parsed date. | ``` 1public class CustomDateParsing {     public static void main(String[] args) {         String dateString = "23/01/2025";          // Define the pattern for parsing         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");          LocalDate date = LocalDate.parse(dateString, formatter);          System.out.println("Parsed date: " + date); ``` |
| Close curly braces to end the `CustomDateParsing` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to parse a date string with a custom format into a `LocalDate` object using the `DateTimeFormatter` class.

## Parsing LocalDateTime

| Description | Example |
| --- | --- |
| Import the `LocalDateTime` and `DateTimeFormatter` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone and define a pattern for parsing and formatting dates. | ``` 1import java.time.LocalDateTime; import java.time.format.DateTimeFormatter; ``` |
| Create a public class `DateTimeParsingExample` that contains the Java `main` method and define a string variable `dateString` to represent date in the "yyyy-MM-dd" format. Create a date formatter using the `DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")` method. Use `LocalDateTime.parse(dateTimeString, formatter)` to convert the `dateTimeString` into a `LocalDateTime` object using the formatter and print the parsed date. | ``` 1public class DateTimeParsingExample {     public static void main(String[] args) {         String dateTimeString = "2025-01-23 15:30";          // Define the pattern for date and time         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");          LocalDateTime dateTime = LocalDateTime.parse(dateTimeString, formatter);          System.out.println("Parsed date and time: " + dateTime); ``` |
| Close curly braces to end the `DateTimeParsingExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to parse a date string with a custom format into a `LocalDateTime` object using the `DateTimeFormatter` class.

## Example of extracting date from a simple sentence

| Description | Example |
| --- | --- |
| Import the `LocalDate`, `DateTimeFormatter`, and `DateTimeParseException` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone, define a pattern for parsing and formatting dates, and handle errors if the date format is incorrect. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; import java.time.format.DateTimeParseException; ``` |
| Create a public class `ExtractDateFromSentence` that contains the Java `main` method and define a sentence containing a date formatted as "yyyy-MM-dd". Extract the date substring using `sentence.substring(sentence.indexOf("on") + 3, sentence.indexOf("."))`. The `sentence.indexOf("on") + 3` method finds the position of "on" and moves three characters forward to skip "on " (with the space), `sentence.indexOf(".")` identifies the position of the period (".") at the end of the date, and `substring(...)` extracts the portion of the string that contains the date. Parse the extracted date using `LocalDate.parse(dateString, formatter)` and convert the extracted string into a `LocalDate` object. The `try-catch` block prints the extracted date if successful. If parsing fails due to an incorrect format, the block catches `DateTimeParseException` and displays an error message. | ``` 1public class ExtractDateFromSentence {     public static void main(String[] args) {         String sentence = "The event will take place on 2025-01-23.";          // Define the date pattern         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");          // Extract the date part from the string         String dateString = sentence.substring(sentence.indexOf("on") + 3, sentence.indexOf("."));          try {             LocalDate date = LocalDate.parse(dateString, formatter);             System.out.println("Extracted date: " + date);         } catch (DateTimeParseException e) {             System.out.println("Error parsing date: " + e.getMessage());         } ``` |
| Close curly braces to end the `ExtractDateFromSentence` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program extracts a date from a given sentence, parses it into a `LocalDate` object, and displays it in a structured format. It also gracefully handles potential parsing errors.

## Example of extracting multiple dates from a text string

| Description | Example |
| --- | --- |
| Import the `LocalDate`, `DateTimeFormatter`, and `DateTimeParseException` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone, define a pattern for parsing and formatting dates, and handle errors if the date format is incorrect. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; import java.time.format.DateTimeParseException; ``` |
| Create a public class `ExtractMultipleDates` that contains the Java `main` method and define a `text` string containing three dates in the "yyyy-MM-dd" format. These dates are separated by commas and the word "and". Define the date format using `DateTimeFormatter.ofPattern("yyyy-MM-dd")`. Use regular expressions `(", \| and ")` to split the string by comma followed by a space (", ") and the word "and" followed by a space ("and "). This extracts the date strings from the text. Iterate over the extracted parts and parse dates. For each extracted part, `trim()` removes any leading or trailing spaces and `LocalDate.parse(part.trim(), formatter)` converts the string into a `LocalDate` object. If parsing is successful, it prints the extracted date. If parsing fails, the catch block handles the error and prints an error message. | ``` 1public class ExtractMultipleDates {     public static void main(String[] args) {         String text = "Important dates: 2025-01-23, 2025-02-14, and 2025-03-01.";          // Define the date pattern         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");          // Split the string to find dates         String[] parts = text.split(", \| and ");          for (String part : parts) {             try {                 LocalDate date = LocalDate.parse(part.trim(), formatter);                 System.out.println("Extracted date: " + date);             } catch (DateTimeParseException e) {                 System.out.println("Error parsing date: " + part.trim());             }         } ``` |
| Close curly braces to end the `ExtractMultipleDates` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program extracts multiple dates from a given text, parses them into `LocalDate` objects, and prints them in a structured format. It also handles potential errors if any part of the text is not in the expected date format.

## Example of extracting dates from mixed content

| Description | Example |
| --- | --- |
| Import the `LocalDate`, `DateTimeFormatter`, and `DateTimeParseException` classes, which are part of the Java Date and Time API class and used to represent dates without a time zone, define a pattern for parsing and formatting dates, and handle errors if the date format is incorrect. | ``` 1import java.time.LocalDate; import java.time.format.DateTimeFormatter; import java.time.format.DateTimeParseException; ``` |
| Create a public class `ExtractDatesFromMixedContent` that contains the Java `main` method and define a string named `mixedContent` containing a mixture of text and two dates (2025-01-23 and 2025-02-28). The dates are in the "yyyy-MM-dd" format. These dates are separated by commas and the word "and". Define the date format using `DateTimeFormatter.ofPattern("yyyy-MM-dd")`. Splits the input string by spaces into individual words. The resulting `words[]` array contains both text and possible date strings. Iterate over each word using the regex `word.matches("\\d{4}-\\d{2}-\\d{2}")` and check if it matches the date pattern (yyyy-MM-dd). If a word matches the pattern, attempt to parse it into a LocalDate using the previously defined formatter. If parsing is successful, prints the extracted date. If there is a parsing error (invalid date), the `try-catch` block handles it and prints an error message. | ``` 1public class ExtractDatesFromMixedContent {     public static void main(String[] args) {         String mixedContent = "Please note that our deadlines are on 2025-01-23 and 2025-02-28.";          // Define the date pattern         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");          // Split based on spaces and check each part         String[] words = mixedContent.split(" ");          for (String word : words) {             if (word.matches("\\d{4}-\\d{2}-\\d{2}")) { // Check if it matches a date pattern                 try {                     LocalDate date = LocalDate.parse(word, formatter);                     System.out.println("Extracted date: " + date);                 } catch (DateTimeParseException e) {                     System.out.println("Error parsing date: " + word);                 }             }         } ``` |
| Close curly braces to end the `ExtractDatesFromMixedContent` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program extracts dates from a string containing mixed content (text and dates), parses them into `LocalDate` objects, and prints the valid dates. If any date format is invalid, it gracefully handles the error.

## Author(s)

Ramanujam Srinivasan  
Lavanya Thiruvali Sunderarajan

![SN IBM Footer](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/jrorbnz20h5VzD06sTlolg/ibmsn-footer-blue.png "SN IBM Footer")