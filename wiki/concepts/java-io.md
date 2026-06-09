---
title: Java I/O
type: concept
tags: [java, io, file-handling, byte-streams, character-streams, nio, directories]
sources: [java-io-notes]
created: 2026-05-07
updated: 2026-05-07
---

# Java I/O

Java's I/O system lives in two packages: `java.io` (classic) and `java.nio.file` (NIO — New I/O, Java 7+, preferred for new code). See [[entities/java]] for ecosystem context and [[concepts/java-oop]] for exception handling patterns used throughout I/O code.

---

## java.io.File — Path Representation

`File` represents a file or directory path. It does not open or read — it describes a location and provides metadata methods.

```java
import java.io.File;
File myFile = new File("Example.txt");

if (myFile.exists()) { ... }
myFile.delete();       // returns false if non-empty directory
myFile.mkdirs();       // creates directory + all missing parents
String[] contents = myFile.list();  // null if empty or non-directory
```

---

## Character Streams — Text Files

Use `FileWriter`/`FileReader` wrapped in buffers for efficient line-level text I/O.

### Writing

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

FileWriter writer = new FileWriter("filename.txt");
BufferedWriter bufferedWriter = new BufferedWriter(writer);

bufferedWriter.write("hello world");
bufferedWriter.newLine();
bufferedWriter.close();
```

`FileWriter` creates or overwrites the file. Wrap it in `BufferedWriter` for efficient writes — avoids a disk flush on every character.

### Reading

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

FileReader reader = new FileReader("filename.txt");
BufferedReader bufferedReader = new BufferedReader(reader);

String line;
while ((line = bufferedReader.readLine()) != null) {
    System.out.println(line);
}
bufferedReader.close();
```

Alternatively with `Scanner`:

```java
Scanner fileScanner = new Scanner(new FileReader("filename.txt"));
while (fileScanner.hasNext()) {
    System.out.println(fileScanner.nextLine());
}
```

---

## Byte Streams — Binary Files

Use `FileInputStream`/`FileOutputStream` (and their `Buffered` wrappers) for raw binary data: images, videos, serialization, network data.

Unlike character streams, byte streams handle raw bytes — no encoding/decoding.

### Reading

```java
FileInputStream fileInputStream = null;
try {
    fileInputStream = new FileInputStream("Example.txt");
    int byteData;
    while ((byteData = fileInputStream.read()) != -1) {
        System.out.println((char) byteData);
    }
} catch (IOException e) {
    e.printStackTrace();
} finally {
    try {
        if (fileInputStream != null) fileInputStream.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

### Writing

```java
FileOutputStream fileOutputStream = null;
try {
    fileOutputStream = new FileOutputStream("Example.txt");
    String data = "hello world";
    byte[] byteData = data.getBytes();
    fileOutputStream.write(byteData);
} catch (IOException e) {
    e.printStackTrace();
} finally {
    try {
        if (fileOutputStream != null) fileOutputStream.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

### File Copy (common pattern)

```java
public class FileCopy {
    public static void main(String[] args) {
        FileInputStream in = null;
        FileOutputStream out = null;
        try {
            in = new FileInputStream("source.txt");
            out = new FileOutputStream("destination.txt");
            int byteData;
            while ((byteData = in.read()) != -1) {
                out.write(byteData);
            }
            System.out.println("File copied successfully!");
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            try {
                if (in != null) in.close();
                if (out != null) out.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```

> [!note] For large files use a byte buffer (`byte[] buffer = new byte[1024]`) instead of reading one byte at a time — far more efficient.

---

## Directory Management — java.io.File

```java
import java.io.File;

// Create (including parents)
File directory = new File("project/java");
if (!directory.exists()) {
    boolean created = directory.mkdirs();
}

// List contents
String[] contents = directory.list();
if (contents != null) {
    for (String fileName : contents) {
        System.out.println(fileName);
    }
}

// Delete (must be empty)
if (directory.exists()) {
    boolean deleted = directory.delete();
}
```

---

## Directory Management — Java NIO (Preferred)

NIO (`java.nio.file`) offers better performance, richer error reporting (throws `IOException` instead of returning `boolean`), and platform-independent `Path` objects.

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.io.IOException;

// Create directory (including parents) — no-op if already exists
Path path = Paths.get("Projects/NioExample");
try {
    Path created = Files.createDirectories(path);
    System.out.println("Created: " + created);
} catch (IOException e) {
    System.out.println("Failed: " + e.getMessage());
}

// List contents
Files.list(path).forEach(System.out::println);

// Delete (must be empty)
Files.delete(path);
```

### java.io.File vs NIO

| | `java.io.File` | `java.nio.file` |
|--|----------------|-----------------|
| Return on failure | `false` (silent) | Throws `IOException` |
| Path representation | `File` object | `Path` object (platform-independent) |
| Performance | Adequate | Better for large directory trees |
| Prefer for | Legacy code | New code |

---

## Practical Pattern: Try-With-Resources

Eliminates the verbose `finally` close pattern:

```java
try (FileWriter writer = new FileWriter("data.csv");
     FileInputStream in = new FileInputStream("source.bin")) {
    // resources auto-closed when block exits, even on exception
}
```

---

> [!gap] Not covered: `java.io.ObjectInputStream`/`ObjectOutputStream` for serialization, `RandomAccessFile` for seek-based reads, NIO channels and buffers (`FileChannel`, `ByteBuffer`), watching directories (`WatchService`).
