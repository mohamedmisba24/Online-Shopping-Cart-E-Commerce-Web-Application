# Online Shopping Cart (E-Commerce Web Application)

**Developer:** Mohamed Misba (GitHub: mohamedmisba24)

A Java web application for selling electronic products online.

## Features
- Users can register, log in, search and filter products, manage a cart and place orders.
- Admins can add, update and remove products, manage stock and mark orders as shipped.
- Email messages for registration, orders, shipping and restocked items.
- The payment page is a demo only. No real payment gateway is connected.

## Technologies
- Front end: HTML, CSS, JavaScript, Bootstrap
- Back end: Java 8+, JDBC, Servlets, JSP
- Database: MySQL
- Build and server: Maven, Apache Tomcat 8 or 9

## Setup
1. Install JDK 8+, Maven, Tomcat, MySQL and Eclipse EE.
2. Run `databases/mysql_query.sql` in MySQL.
3. In `application.properties`, set your database username and password. For email, add your address and a Gmail app password. Do not upload real passwords to GitHub.
4. Import the project into Eclipse as a Maven project.
5. Run `mvn clean install`, then run it on Tomcat.
6. Open `localhost:8080/shopping-cart/`

## Demo logins
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@gmail.com | admin |
| User | guest@gmail.com | guest |

## Credits
Based on an open-source project by Shashi Raj, used under the Apache License 2.0 (see `LICENSE`).
