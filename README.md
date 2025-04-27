📚 Library Management System - Java Swing + MySQL

Project Overview

The Library Management System is a Java Swing based GUI application connected to a MySQL database that enables library administrators to efficiently manage books, staff, and administrative activities.  
The project focuses on providing CRUD (Create, Read, Update, Delete) functionalities through an intuitive interface for seamless library operations.

Key Features

- Java Swing-based responsive GUI.
- Secure Login system for authentication.
- CRUD operations for Books and Staff management.
- Admin management (edit login details).
- Database connectivity using JDBC.
- Real-time data fetching and display.
- Error handling with meaningful feedback to users.
- User-friendly interface with clean navigation.
- Modular Code Structure: Each functionality encapsulated in its own Java class.

Database Structure (MySQL)

1 Database Name: `library`
2 Main Tables:
  - admin (username, password)
  - books (book_id, name, author, genre, quantity)
  - staff (staff_id, name, role, contact)

Modules and Functionalities

Login Page (`loginpage.java`) :Authenticates the user (admin) by verifying credentials from the database.
                               Grants access to the Dashboard upon successful login.
                               Ensures security by restricting unauthorized access. 
                               
Dashboard (`dashboard.java`) : Centralized control panel accessible after login.
                               Provides navigation to manage Books, Staff, and Admin settings.
                               Improves user experience by providing a hub for all operations. 
                               
Add Books (`add_books.java`) :  Allows admin to add new books to the library database.
                               Inputs include Book ID, Book Name, Author, Genre, and Quantity.
                               Validates input before inserting into the `books` table. 
                               
Remove Books (`remove_books.java`) : Enables admin to delete books based on Book ID or Book Name.
                               Deletes the corresponding record from the `books` table.
                               Displays success/failure messages based on action outcome.
                               
Books Available (`books_available.java`) : Displays the list of all books currently available in the library.
                               Fetches real-time data from the `books` table.
                               Helps admins monitor inventory and manage book stocks.
                               
Add Staff (`add_staff.java`) : Facilitates the addition of new library staff members.
                               Staff details such as Staff ID, Name, Role, and Contact are recorded in the `staff` table.
                               Ensures a smooth onboarding process. 
                               
Remove Staff (`remove_staff.java`) : Allows removal of staff members by Staff ID or Name.
                               Deletes staff records from the `staff` table.
                               Provides feedback for successful or failed deletion.
                               
Staff Details (`staff_details.java`) : Displays a detailed list of all current library staff.
                               Provides real-time visibility into the staff database.
                               Useful for administrative tracking and record maintenance.
                               
Edit Admin Details (`edit_admin.java`) : Allows the logged-in admin to update their username or password.
                               Provides a secure way to manage admin credentials and improve system security. 

---

Technologies Used
1 Java (Swing)
2 MySQL (Database)
3 JDBC (Java Database Connectivity)


Future Enhancements (Optional ideas you can mention)

1 Implement Role-based access control (Admin vs Staff).
2 Add Book Issue/Return module with fine calculation.

Conclusion
This project demonstrates my skills in:
1 Java GUI development (Swing)
2 Database handling (MySQL + JDBC)
3 Building scalable CRUD applications


Prerequisites
Java JDK(at least version 8)
MySQL Database

License

This project is open-source and available under the [MIT License](LICENSE).

Contributors
Shashwati Jha (Main Developer)


