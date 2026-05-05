[[raw/Java|Java]]
### SQL connection and error handling
```java
import java.sql.Connection;  
import java.sql.DriverManager;  
import java.sql.SQLException;  
public class DatabaseConnectionCorrectUsage {  
public static void main(String[] args) {  
Connection connection = null;  
try {  
connection = DriverManager.getConnection("jdbc![:mysql:](https://www.webpagefx.com/tools/emoji-cheat-sheet/graphics/emojis/mysql.png ":mysql:")//localhost:3306/mydb", "user", "password");  
// Perform database operations  
} catch (SQLException e) {  
System.out.println("Database error: " + e.getMessage());  
} finally {  
try {  
if (connection != null) {  
connection.close();  
System.out.println("Database connection closed.");  
}  
} catch (SQLException e) {  
System.out.println("Error closing connection: " + e.getMessage());  
}  
}  
}
```
