# Website Architecture
Our website is developed based on webservices architecture which involve server and client. Webservices are created on server side and consumed by the client on client side were the client application is built. The communication between them is based on http request and response messages.

Four webservices has been created in our website: 
* User webservice “UserWS” which has two functions: login that matches the provided username and password with the available username and password in the database. Register that takes username, password, full name, email and phone number from the user and add them as a record in database.
* Book webservice “BookWS” which has five functions: add book that takes book information from the user and add records in database correspond to it. Update book which takes ISBN, book assigned to a user and status in attempt to change the status of the book. View all books available which views all books having the status available to a user. Top books ordered which lists top 5 ordered books. View user book list which lists all books for a specific user.
* Search webservice “SearchWS” which has one function that takes search category and search value and returns list of books. 
* Order webservice “OrderWS” which has three functions: create new order which takes ISBN, username associated with the created order as well as current date and time and add a record to the database correspond to it. Update order status which takes order ID, ISBN and user name to update the order status to order complete and change the book assignment to the user who created the order. View orders which lists all orders on the user’s assigned books


# Database Design and Architecture
Database schema including tables (User, Book, and Order), attributes and the relation between them. For the implementation of our database we have used Java DB  database that is available in Netbeans IDE 

“Working with the Java DB (Derby) Database - NetBeans IDE Tutorial.” [Online]. Available [https://netbeans.org/kb/docs/ide/java-db.html](https://netbeans.org/kb/docs/ide/java-db.html). 


