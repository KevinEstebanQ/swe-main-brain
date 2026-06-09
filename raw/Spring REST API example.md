calling an endpoint with query param, returning ResponseEntity for structured output, using Optional to filter if object was found or not
```java
@GetMapping("/books/{id}")

public ResponseEntity<Book> getBookById(@PathVariable Long id) {

Optional<Book> book = libraryService.getBookById(id);

logger.info("The book returned"+book);

return book.map(value -> new ResponseEntity<>(value, HttpStatus.OK))

.orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));

}
```

using Request body
``` java
@PostMapping("/books")

public ResponseEntity<Book> addBook(@RequestBody Book book) {

libraryService.addBook(book);

logger.info("The book was added");

return new ResponseEntity<>(book, HttpStatus.CREATED);

}
```

PathVariable and Request body for a put operation
```java
// Update a book

@PutMapping("/books/{id}")

public ResponseEntity<Book> updateBook(@PathVariable Long id, @RequestBody Book updatedBook) {

if (!libraryService.getBookById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

updatedBook.setId(id);

libraryService.updateBook(updatedBook);

logger.info("The book has been updated "+updatedBook);

return new ResponseEntity<>(updatedBook, HttpStatus.OK);

}
```

Delete operation using Optional.IsPresent()
```java
@DeleteMapping("/books/{id}")

public ResponseEntity<Void> deleteBook(@PathVariable Long id) {

if (!libraryService.getBookById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

libraryService.deleteBook(id);

logger.info("The book has been deleted ");

return new ResponseEntity<>(HttpStatus.NO_CONTENT);

}
```

## extra resources
```java
package com.example.library.controller;

  

import com.example.library.model.Book;

import com.app.library.model.Member;

import com.app.library.model.BorrowingRecord;

import com.app.library.service.LibraryService;

  

import org.slf4j.Logger;

import org.slf4j.LoggerFactory;

  

import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.http.HttpStatus;

import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.annotation.*;

  

import java.net.http.HttpResponse;

import java.time.LocalDate;

import java.util.List;

import java.util.Optional;

  

@RestController

@RequestMapping("/api")

public class LibraryController {

  

// Create a logger instance

private static final Logger logger = LoggerFactory.getLogger(LibraryController.class);

  

@Autowired

private LibraryService libraryService;

  

// ==================== Book Endpoints ====================

  

// Get all books

@GetMapping("/books")

public ResponseEntity<List<Book>> getAllBooks() {

List<Book> books = libraryService.getAllBooks();

logger.info("The list of books returned"+books);

return new ResponseEntity<>(books, HttpStatus.OK);

}

  

// Get a book by ID

@GetMapping("/books/{id}")

public ResponseEntity<Book> getBookById(@PathVariable Long id) {

Optional<Book> book = libraryService.getBookById(id);

logger.info("The book returned"+book);

return book.map(value -> new ResponseEntity<>(value, HttpStatus.OK))

.orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));

}

  

// Add a new book

@PostMapping("/books")

public ResponseEntity<Book> addBook(@RequestBody Book book) {

libraryService.addBook(book);

logger.info("The book was added");

return new ResponseEntity<>(book, HttpStatus.CREATED);

}

  

// Update a book

@PutMapping("/books/{id}")

public ResponseEntity<Book> updateBook(@PathVariable Long id, @RequestBody Book updatedBook) {

if (!libraryService.getBookById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

updatedBook.setId(id);

libraryService.updateBook(updatedBook);

logger.info("The book has been updated "+updatedBook);

return new ResponseEntity<>(updatedBook, HttpStatus.OK);

}

  

// Delete a book

@DeleteMapping("/books/{id}")

public ResponseEntity<Void> deleteBook(@PathVariable Long id) {

if (!libraryService.getBookById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

libraryService.deleteBook(id);

logger.info("The book has been deleted ");

return new ResponseEntity<>(HttpStatus.NO_CONTENT);

}

  

// ==================== Member Endpoints ====================

  

// Get all members

@GetMapping("/members")

public ResponseEntity<List<Member>> getAllMembers() {

List<Member> members = libraryService.getAllMembers();

logger.info("The members in the system " + members);

return new ResponseEntity<>(members, HttpStatus.OK);

}

  

// Get a member by ID

@GetMapping("/members/{id}")

public ResponseEntity<Member> getMemberById(@PathVariable Long id) {

Optional<Member> member = libraryService.getMemberById(id);

logger.info("The member you retrieved "+member);

return member.map(value -> new ResponseEntity<>(value, HttpStatus.OK))

.orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));

}

  

// Add a new member

@PostMapping("/members")

public ResponseEntity<Member> addMember(@RequestBody Member member) {

libraryService.addMember(member);

logger.info("The member has been added ");

return new ResponseEntity<>(member, HttpStatus.CREATED);

}

  

// Update a member

@PutMapping("/members/{id}")

public ResponseEntity<Member> updateMember(@PathVariable Long id, @RequestBody Member updatedMember) {

if (!libraryService.getMemberById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

updatedMember.setId(id);

libraryService.updateMember(updatedMember);

logger.info("The member has been updated "+updatedMember);

return new ResponseEntity<>(updatedMember, HttpStatus.OK);

}

  

// Delete a member

@DeleteMapping("/members/{id}")

public ResponseEntity<Void> deleteMember(@PathVariable Long id) {

if (!libraryService.getMemberById(id).isPresent()) {

return new ResponseEntity<>(HttpStatus.NOT_FOUND);

}

libraryService.deleteMember(id);

logger.info("The member has been deleted "+id);

return new ResponseEntity<>(HttpStatus.NO_CONTENT);

}

  

// ==================== BorrowingRecord Endpoints ====================

  

// Get all borrowing records

@GetMapping("/borrowing-records")

public ResponseEntity<List<BorrowingRecord>> getAllBorrowingRecords() {

List<BorrowingRecord> records = libraryService.getAllBorrowingRecords();

logger.info("The records has been retrieved "+records);

return new ResponseEntity<>(records, HttpStatus.OK);

}

  

// Borrow a book

@PostMapping("/borrow")

public ResponseEntity<BorrowingRecord> borrowBook(@RequestBody BorrowingRecord record) {

// Set borrow date and due date (e.g., due date = borrow date + 14 days)

record.setBorrowDate(LocalDate.now());

record.setDueDate(LocalDate.now().plusDays(14));

libraryService.borrowBook(record);

logger.info("The book has been borrowed "+record);

return new ResponseEntity<>(record, HttpStatus.CREATED);

}

  

// Return a book

@PutMapping("/return/{recordId}")

public ResponseEntity<Void> returnBook(@PathVariable Long recordId) {

libraryService.returnBook(recordId, LocalDate.now());

logger.info("The book has been retrieved "+recordId);

return new ResponseEntity<>(HttpStatus.OK);

}

@GetMapping("/books/author/{author}")

public ResponseEntity<Book> returnBookByAuthor(@PathVariable String author) {

Optional<Book> foundByAuthor = libraryService.getBookByAuthor(author);

logger.info("the book has been retrieved ");

return foundByAuthor.map( value -> new ResponseEntity<>(value, HttpStatus.OK))

.orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));

}

}
```

```java
package com.example.library.service;

  

import com.example.library.model.Book;

import com.example.library.model.Member;

import com.example.library.model.BorrowingRecord;

  

import java.time.LocalDate;

import java.util.ArrayList;

import java.util.List;

import java.util.Optional;

  

import org.springframework.stereotype.Service;

  

@Service

public class LibraryService {

  

// In-memory storage using ArrayList

private List<Book> books = new ArrayList<>();

private List<Member> members = new ArrayList<>();

private List<BorrowingRecord> borrowingRecords = new ArrayList<>();

  

// ==================== Book Methods ====================

  

// Get all books

public List<Book> getAllBooks() {

return books;

}

  

// Get a book by ID

public Optional<Book> getBookById(Long id) {

return books.stream()

.filter(book -> book.getId().equals(id))

.findFirst();

}

  

public Optional<Book> getBookByAuthor(String author){

return books.stream().filter(book -> book.getAuthor().equals(author))

.findFirst();

}

  

// Add a new book

public void addBook(Book book) {

books.add(book);

}

  

// Update a book

public void updateBook(Book updatedBook) {

for (int i = 0; i < books.size(); i++) {

Book book = books.get(i);

if (book.getId().equals(updatedBook.getId())) {

books.set(i, updatedBook);

break;

}

}

}

  

// Delete a book by ID

public void deleteBook(Long id) {

books.removeIf(book -> book.getId().equals(id));

}

  

// ==================== Member Methods ====================

  

// Get all members

public List<Member> getAllMembers() {

return members;

}

  

// Get a member by ID

public Optional<Member> getMemberById(Long id) {

return members.stream()

.filter(member -> member.getId().equals(id))

.findFirst();

}

  

// Add a new member

public void addMember(Member member) {

members.add(member);

}

  

// Update a member

public void updateMember(Member updatedMember) {

for (int i = 0; i < members.size(); i++) {

Member member = members.get(i);

if (member.getId().equals(updatedMember.getId())) {

members.set(i, updatedMember);

break;

}

}

}

  

// Delete a member by ID

public void deleteMember(Long id) {

members.removeIf(member -> member.getId().equals(id));

}

  

// ==================== BorrowingRecord Methods ====================

  

// Get all borrowing records

public List<BorrowingRecord> getAllBorrowingRecords() {

return borrowingRecords;

}

  

// Borrow a book (create a new borrowing record)

public void borrowBook(BorrowingRecord record) {

// Set borrow date and due date (e.g., due date = borrow date + 14 days)

record.setBorrowDate(LocalDate.now());

record.setDueDate(LocalDate.now().plusDays(14));

borrowingRecords.add(record);

  

// Decrease the available copies of the book

Book book = record.getBook();

book.setAvailableCopies(book.getAvailableCopies() - 1);

}

  

// Return a book (update the borrowing record with the return date)

public void returnBook(Long recordId, LocalDate returnDate) {

for (BorrowingRecord record : borrowingRecords) {

if (record.getId().equals(recordId)) {

record.setReturnDate(returnDate);

  

// Increase the available copies of the book

Book book = record.getBook();

book.setAvailableCopies(book.getAvailableCopies() + 1);

break;

}

}

}

}
```
```java
package com.example.library.model;

  

public class Book {

  

private Long id;

  

private String title;

private String author;

private int publicationYear;

private String genre;

private int availableCopies;

  

// Default constructor

public Book() {}

  

// Parameterized constructor

public Book(String title, String author, int publicationYear, String genre, int availableCopies) {

this.title = title;

this.author = author;

this.publicationYear = publicationYear;

this.genre = genre;

this.availableCopies = availableCopies;

}

  

// Getters and Setters

public Long getId() {

return id;

}

  

public void setId(Long id) {

this.id = id;

}

  

public String getTitle() {

return title;

}

  

public void setTitle(String title) {

this.title = title;

}

  

public String getAuthor() {

return author;

}

  

public void setAuthor(String author) {

this.author = author;

}

  

public int getPublicationYear() {

return publicationYear;

}

  

public void setPublicationYear(int publicationYear) {

this.publicationYear = publicationYear;

}

  

public String getGenre() {

return genre;

}

  

public void setGenre(String genre) {

this.genre = genre;

}

  

public int getAvailableCopies() {

return availableCopies;

}

  

public void setAvailableCopies(int availableCopies) {

this.availableCopies = availableCopies;

}

  

// toString

@Override

public String toString() {

return "Book{" +

"id=" + id +

", title='" + title + '\'' +

", author='" + author + '\'' +

", publicationYear=" + publicationYear +

", genre='" + genre + '\'' +

", availableCopies=" + availableCopies +

'}';

}

}
```

```java
package com.example.library.model;

  

import java.time.LocalDate;

  

public class BorrowingRecord {

  

private Long id;

private Book book;

private Member member;

  

private LocalDate borrowDate;

private LocalDate returnDate;

private LocalDate dueDate;

  

// Default constructor

public BorrowingRecord() {}

  

// Parameterized constructor

public BorrowingRecord(Book book, Member member, LocalDate borrowDate, LocalDate dueDate) {

this.book = book;

this.member = member;

this.borrowDate = borrowDate;

this.dueDate = dueDate;

}

  

// Getters and Setters

public Long getId() {

return id;

}

  

public void setId(Long id) {

this.id = id;

}

  

public Book getBook() {

return book;

}

  

public void setBook(Book book) {

this.book = book;

}

  

public Member getMember() {

return member;

}

  

public void setMember(Member member) {

this.member = member;

}

  

public LocalDate getBorrowDate() {

return borrowDate;

}

  

public void setBorrowDate(LocalDate borrowDate) {

this.borrowDate = borrowDate;

}

  

public LocalDate getReturnDate() {

return returnDate;

}

  

public void setReturnDate(LocalDate returnDate) {

this.returnDate = returnDate;

}

  

public LocalDate getDueDate() {

return dueDate;

}

  

public void setDueDate(LocalDate dueDate) {

this.dueDate = dueDate;

}

  

// toString

@Override

public String toString() {

return "BorrowingRecord{" +

"id=" + id +

", book=" + book +

", member=" + member +

", borrowDate=" + borrowDate +

", returnDate=" + returnDate +

", dueDate=" + dueDate +

'}';

}

}
```

```java
package com.example.library.model;

  

import java.time.LocalDate;

  

public class Member {

  

private Long id;

private String name;

private String email;

private String phoneNumber;

private LocalDate startDate;

private LocalDate endDate;

  

// Default constructor

public Member() {}

  

// Parameterized constructor

public Member(String name, String email, String phoneNumber, LocalDate startDate, LocalDate endDate) {

this.name = name;

this.email = email;

this.phoneNumber = phoneNumber;

this.startDate = startDate;

this.endDate = endDate;

}

  

// Getters and Setters

public Long getId() {

return id;

}

  

public void setId(Long id) {

this.id = id;

}

  

public String getName() {

return name;

}

  

public void setName(String name) {

this.name = name;

}

  

public String getEmail() {

return email;

}

  

public void setEmail(String email) {

this.email = email;

}

  

public String getPhoneNumber() {

return phoneNumber;

}

  

public void setPhoneNumber(String phoneNumber) {

this.phoneNumber = phoneNumber;

}

  

public LocalDate getStartDate() {

return startDate;

}

  

public void setStartDate(LocalDate startDate) {

this.startDate = startDate;

}

  

public LocalDate getEndDate() {

return endDate;

}

  

public void setEndDate(LocalDate endDate) {

this.endDate = endDate;

}

  

// toString

@Override

public String toString() {

return "Member{" +

"id=" + id +

", name='" + name + '\'' +

", email='" + email + '\'' +

", phoneNumber='" + phoneNumber + '\'' +

", membershipStartDate=" + startDate +

", membershipEndDate=" + endDate +

'}';

}

}
```