This lecture explains the concept and use of byte streams in Java for handling raw binary data.

Key Classes and Their Roles

- InputStream and OutputStream are abstract base classes for reading and writing byte data.
- Common subclasses include FileInputStream and FileOutputStream for file operations, and BufferedInputStream and BufferedOutputStream for performance optimization.

Reading and Writing Files with Byte Streams

- FileInputStream reads bytes one at a time, returning -1 at the end of the file, and requires closing the stream to free resources.
- FileOutputStream writes bytes or byte arrays to files and also needs to be closed properly to release resources.

Applications and Comparison with Character Streams

- Byte streams are used for binary files like images, videos, network data transmission, serialization, and multimedia processing.
- Unlike character streams (Reader and Writer) that handle text with encoding, byte streams handle raw bytes without encoding, making them suitable for binary data.

Example Use Case

- Copying a file involves reading bytes from a source file using FileInputStream and writing them to a destination file using FileOutputStream until the end of the file is reached.

Importance of Byte Streams

- Byte streams are essential for efficient handling of non-text data in Java, especially when working with large binary files or multimedia content.

And if you want to continue exploring this topic, try one of these follow-up questions:

## Read Files
``` java
fileInputStream = null;
try{
	fileInputStream = new FileInputStream("Example.txt");
	int byteData;
	while( (byteData = fileInputStream.read()) != -1 ){
		System.out.println( (char) byteData ) // read data as a character
		
	}
} catch (IOException e) {
	 e.printStacktrace();
 } finally {
	 try {
		 if(fileInputStream != null){
			 fileInputStream.close();
			 }
	 } catch(IOException e) {
		 e.printStacktrace();
	 }
	 
 
 }
```

### Write Files

``` java
fileOutputStream = null;
try{
	fileOutputStream = new FileOutputStream("Example.txt");
	String data = "hello world";
	byte[] byteData = data.getBytes();
	fileOutputStream.write(byteData);
	 
} catch (IOException e) {
	 e.printStacktrace();
 } finally {
	 try {
		 if(fileInputStream != null){
			 fileInputStream.close();
			 }
	 } catch(IOException e) {
		 e.printStacktrace();
	 }
	 
 
 }

```

## Copy example
```java
public class FileCopy {
    public static void main(String[] args) {
        FileInputStream inputFile = null;
        FileOutputStream outputFile = null;

        try {
            // Create FileInputStream to read from "source.txt"
            inputFile = new FileInputStream("source.txt");
            // Create FileOutputStream to write to "destination.txt"
            outputFile = new FileOutputStream("destination.txt");

            int byteData;
            // Read bytes from source and write them to destination
            while ((byteData = inputFile.read()) != -1) {
                outputFile.write(byteData);
            }

            System.out.println("File copied successfully!");

        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            // Close both streams
            try {
                if (inputFile != null) inputFile.close();
                if (outputFile != null) outputFile.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
```