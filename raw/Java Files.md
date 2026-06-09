This lecture introduces the fundamentals of file handling in Java, focusing on how to read from and write to files to ensure data persistence beyond program execution.

File Handling Basics

- File handling in Java uses classes from the java.io package to read and write data to files, preventing data loss when programs close.
- The File class represents file or directory paths and provides methods to create, delete, and check file properties but does not perform file operations itself.

Writing to Files

- Writing data involves creating a FileWriter object (which creates or overwrites files) wrapped by a BufferedWriter to improve writing efficiency.
- Data is written using the write method, followed by closing the writer to save data and release resources, with exception handling to manage errors.

Reading from Files

- Reading data uses FileReader wrapped by BufferedReader for efficient line-by-line reading.
- A loop reads each line until the end of the file, printing the content, and the reader is closed afterward, with exception handling for errors.

Key Java File Handling Classes

- File: Represents file or directory paths and manages file properties.
- FileReader and BufferedReader: Used together for efficient reading of text files.
- FileWriter and BufferedWriter: Used together for efficient writing of text files, especially for large data volumes.
# readfile using Scanner
``` java
 Scanner fileScanner = new Scanner(new FileReader(scanner.nextLine()));
            // Loop through the file line by line
            while(fileScanner.hasNext()) {
                // Read the next line from the file
                String fileLine = fileScanner.nextLine();
                // Print the line to the console
                System.out.println(fileLine);
            }
```
## File Handling
```java
import java.io.File;
File myFile = new File("Example.txt");

if( myFile.exists()){
 ......
}
 .......
```

## Writing to files
``` java
import java.io.BufferedWriter
import java.io.FileWriter
import java.io.IOException

FileWriter writer = new FileWriter("filename.txt")
BufferedWriter bufferedWriter = new BufferedWriter(writer)

bufferedWriter.write("hello world")
bufferedWriter.newLine()
bufferedWriter.close()

```

## Reading From file
``` java
import java.io.BufferedReader
import java.io.FileReader
import java.io.IOException

FileReader reader = new FileReader("filename.txt")
BufferedReader bufferedReader = new BufferedReader(reader)

String line;
while((line = bufferedReader.readeLine()) != null){
	System.out.println(line)
}
bufferedReader.close()

bufferedWriter.write("hello world")
bufferedWriter.newLine()
bufferedWriter.close()

```