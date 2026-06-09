---
title: Java Date & Time API
type: concept
tags: [java, datetime, java-time, timezone, formatting, parsing]
sources: [java-datetime-notes]
created: 2026-05-07
updated: 2026-05-07
---

# Java Date & Time API

The `java.time` package (Java 8+) replaced the old `java.util.Date`/`Calendar` API. All classes are immutable. Lives in `java.time` — already listed in [[entities/java]] standard library packages table. See [[concepts/java-oop]] for why immutability matters in Java design.

---

## Core Classes

| Class | Represents | Has timezone? |
|-------|-----------|---------------|
| `LocalDate` | Date only (year/month/day) | No |
| `LocalTime` | Time only (hour/minute/second/nano) | No |
| `LocalDateTime` | Date + time | No |
| `ZonedDateTime` | Date + time + timezone | Yes |
| `ZoneId` | Timezone identifier (e.g. `"America/New_York"`) | — |

```java
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.LocalDateTime;
import java.time.ZonedDateTime;
import java.time.ZoneId;

LocalDate today = LocalDate.now();               // 2025-01-23
LocalTime now   = LocalTime.now();               // 14:30:00.123
LocalDateTime dt = LocalDateTime.now();          // 2025-01-23T14:30:00.123
ZonedDateTime zdt = ZonedDateTime.now();         // 2025-01-23T14:30:00.123-05:00[America/New_York]

// Specific timezone
ZonedDateTime nyTime = ZonedDateTime.now(ZoneId.of("America/New_York"));
```

Default `toString()` formats: `LocalDate` → `YYYY-MM-DD`, `LocalTime` → `HH:mm:ss.SSS`, `LocalDateTime` → ISO-8601 with `T` separator.

---

## DateTimeFormatter — Formatting & Parsing

`DateTimeFormatter` converts between date objects and strings. Always use `java.time.format.DateTimeFormatter`.

### Formatting (date → string)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

LocalDate date = LocalDate.now();
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String formatted = date.format(formatter);  // "23/01/2025"
```

### Parsing (string → date)

```java
String dateString = "23/01/2025";
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
LocalDate date = LocalDate.parse(dateString, formatter);

// LocalDateTime parsing
String dtString = "2025-01-23 15:30";
DateTimeFormatter dtFormatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");
LocalDateTime dateTime = LocalDateTime.parse(dtString, dtFormatter);
```

### Common Pattern Tokens

| Token | Meaning | Example |
|-------|---------|---------|
| `yyyy` | 4-digit year | 2025 |
| `MM` | 2-digit month | 01 |
| `MMM` | Abbreviated month | Jan |
| `dd` | 2-digit day | 23 |
| `EEEE` | Full weekday name | Monday |
| `HH` | Hour (24h) | 14 |
| `mm` | Minute | 30 |
| `ss` | Second | 00 |
| `z` | Timezone abbreviation | EST |

Example: `"EEEE, MMM dd, yyyy"` → `"Thursday, Jan 23, 2025"`

### Handling Parse Errors

```java
import java.time.format.DateTimeParseException;

try {
    LocalDate date = LocalDate.parse(userInput, formatter);
} catch (DateTimeParseException e) {
    System.out.println("Invalid date format: " + e.getMessage());
}
```

---

## Timezone Handling

Use `ZoneId` named zone IDs (IANA format: `"Region/City"`). Avoid deprecated 3-letter abbreviations like `"EST"` — they're ambiguous.

```java
ZoneId nyZone = ZoneId.of("America/New_York");
ZoneId tokyoZone = ZoneId.of("Asia/Tokyo");

// Convert between timezones — same instant, different offset
ZonedDateTime utcMeeting = ZonedDateTime.parse("2024-12-30T15:00:00Z");
ZonedDateTime nyMeeting = utcMeeting.withZoneSameInstant(ZoneId.of("America/New_York"));
ZonedDateTime londonMeeting = utcMeeting.withZoneSameInstant(ZoneId.of("Europe/London"));
```

### Meeting Scheduler Pattern

```java
import java.time.ZonedDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

public class ConferenceScheduler {
    public static void main(String[] args) {
        ZonedDateTime meetingUTC = ZonedDateTime.parse("2024-12-30T15:00:00Z");
        String[] zones = {"America/New_York", "Europe/London", "Asia/Kolkata", "Australia/Sydney"};
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss z");

        System.out.println("UTC: " + meetingUTC.format(fmt));
        for (String tz : zones) {
            ZonedDateTime local = meetingUTC.withZoneSameInstant(ZoneId.of(tz));
            System.out.println(tz + ": " + local.format(fmt));
        }
    }
}
```

---

## Parsing Dates from Text

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

// Extract a single date from a sentence
String sentence = "The event will take place on 2025-01-23.";
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd");
String dateStr = sentence.substring(sentence.indexOf("on") + 3, sentence.indexOf("."));
LocalDate date = LocalDate.parse(dateStr, fmt);

// Extract dates from mixed content using regex match
String[] words = mixedContent.split(" ");
for (String word : words) {
    if (word.matches("\\d{4}-\\d{2}-\\d{2}")) {
        try {
            LocalDate d = LocalDate.parse(word, fmt);
            System.out.println("Found: " + d);
        } catch (DateTimeParseException e) {
            // not a valid date despite matching the pattern
        }
    }
}
```

---

## Combining LocalDate + LocalTime → ZonedDateTime

```java
LocalDate date = LocalDate.parse("2025-06-15");
LocalTime time = LocalTime.parse("10:00");
ZoneId zone    = ZoneId.of("America/New_York");

LocalDateTime localDT  = LocalDateTime.of(date, time);
ZonedDateTime zonedDT  = ZonedDateTime.of(localDT, zone);
```

---

> [!gap] Not covered: `Duration`/`Period` for date arithmetic, `Instant` (machine timestamp), `ChronoUnit` for date differences, `Clock` for testable time injection, `java.time.temporal` package, date comparison (`isBefore`/`isAfter`/`isEqual`).
