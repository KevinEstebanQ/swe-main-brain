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
## Using Timezones in Java

## Creating a ZoneId

| Description | Example |
| --- | --- |
| Import `ZoneId` which is part of the Java Date and Time API class to represent a time zone, such as "America/New\_York", "Asia/Tokyo", and "Europe/London". | ``` 1import java.time.ZoneId; ``` |
| Define a public class `TimeZoneExample` that contains the Java `main` method. Use `ZoneId.of("America/New_York")` to create a `ZoneId` object for New York and display the Time Zone ID to the console. | ``` 1public class TimeZoneExample {     public static void main(String[] args) {         // Creating a ZoneId for New York         ZoneId newYorkZone = ZoneId.of("America/New_York");         System.out.println("Time Zone ID: " + newYorkZone); ``` |
|  |  |
| Close curly braces to end the `TimeZoneExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to create and display a time zone ID using the `java.time` package.

## Creating a ZoneDateTime

| Description | Example |
| --- | --- |
| Import the `ZonedDateTime` and `ZoneId` classes which are part of the Java Date and Time API class to represent a date-time with a time zone. | ``` 1import java.time.ZonedDateTime; import java.time.ZoneId; ``` |
| Create a time zone object for New York by calling `ZoneId.of("America/New_York")` and retrieve the current date and time in that time zone. Display the current date and time in New York. | ``` 1public class ZonedDateTimeExample {     public static void main(String[] args) {         // Getting the current date and time in New York         ZonedDateTime newYorkTime = ZonedDateTime.now(ZoneId.of("America/New_York"));         System.out.println("Current Date and Time in New York: " + newYorkTime); ``` |
| Close curly braces to end the `ZoneDateTimeExample` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program demonstrates how to create and display a time zone ID using the `java.time` package.

## Real World example of Scheduling Meeting across Time Zones

| Description | Example |
| --- | --- |
| Import the `ZonedDateTime`, `ZoneId`, and `DateTimeFormatter` classes which are part of the Java Date and Time API class to represent a date-time with a time zone and format the date-time in a custom pattern. | ``` 1import java.time.ZonedDateTime; import java.time.ZoneId; import java.time.format.DateTimeFormatter; ``` |
| Define the meeting time in UTC. `ZonedDateTime.parse("2024-12-30T15:00:00Z")` parses the fixed UTC time (2024-12-30 15:00:00 UTC) into a `ZonedDateTime` object. Create an array of time zones for participants in New York, London, Kolkata, and Sydney. These time zones are later used to convert the UTC time to each participant's local time. Create a custom formatter for displaying the date and time in the pattern: `DateTimeFormatter.ofPattern("yyyy-MM-dd HH꞉mm꞉ss z")`. Print the meeting time in UTC using the defined format. For each time zone, use `meetingTimeUTC.withZoneSameInstant(ZoneId.of(timeZone))` to convert the meeting time from UTC to the local time of that participant's time zone and print the meeting time in the participant's local time zone using the custom formatter. | ``` 1public class ConferenceScheduler {     public static void main(String[] args) {         // Define the meeting time in UTC         ZonedDateTime meetingTimeUTC = ZonedDateTime.parse("2024-12-30T15:00:00Z");          // Define participant time zones         String[] participantTimeZones = {             "America/New_York", // Eastern Standard Time (EST)             "Europe/London",    // Greenwich Mean Time (GMT)             "Asia/Kolkata",     // Indian Standard Time (IST)             "Australia/Sydney"  // Australian Eastern Daylight Time (AEDT)         };          // Format for displaying the date and time         DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss z");          // Print the meeting time in each participant's local time zone         System.out.println("Meeting Time in UTC: " + meetingTimeUTC.format(formatter));         for (String timeZone : participantTimeZones) {             ZonedDateTime localTime = meetingTimeUTC.withZoneSameInstant(ZoneId.of(timeZone));             System.out.println("Meeting Time in " + timeZone + ": " + localTime.format(formatter));         } ``` |
| Close curly braces to end the `ConferenceScheduler` class definition. | ``` 1    } } ``` |

**Explanation:** This Java program simulates scheduling a meeting across different time zones. It converts a fixed UTC meeting time to the local times of participants in various time zones and displays it in a formatted way.