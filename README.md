# Inventory Management System

A console-based **Product Inventory Management System** built with **Java 19**, **Hibernate ORM 6**, **Jakarta Persistence (JPA)**, and **PostgreSQL**, implementing the Data Access Object (DAO) pattern for persistent CRUD operations.

---

## Features

- **Add Product:** Persist new products (`id`, `name`, `category`, `price`, `quantity`) to PostgreSQL via Hibernate `Session.persist()`.
- **View Products:** Query and display all stored inventory records using HQL (`from Product`).
- **Update Product:** Modify price and quantity for an existing product by ID with `Session.merge()`.
- **Delete Product:** Remove discontinued or out-of-stock products by ID with `Session.remove()`.
- **Automatic Schema Sync:** Configured with `hibernate.hbm2ddl.auto=update` to manage the `product` table automatically.

---

## Technologies Used

- **Language:** Java 19
- **Build Tool:** Apache Maven
- **ORM / Persistence:** Hibernate ORM `6.6.1.Final`, Jakarta Persistence API `3.1.0`
- **Database:** PostgreSQL (`postgresql` JDBC driver `42.7.4`)

---

## Project Structure

```text
InventoryManagement/
├── pom.xml
├── .gitignore
├── README.md
└── src/
    ├── main/
    │   ├── java/com/inventory/InventoryManagement/
    │   │   ├── HibernateUtil.java   # Singleton Hibernate SessionFactory helper
    │   │   ├── MainProgram.java     # Interactive CLI menu and user input loop
    │   │   ├── Product.java         # JPA @Entity mapped to "product" table
    │   │   └── ProductDAO.java      # CRUD operations using Hibernate sessions
    │   └── resources/
    │       └── hibernate.cfg.xml    # PostgreSQL & Hibernate configuration
    └── test/
        └── java/com/inventory/InventoryManagement/
            └── AppTest.java
```

---

## Setup & Installation

### Prerequisites

- **JDK 19+**
- **Apache Maven 3.8+**
- **PostgreSQL** running locally

### 1. Create the Database

Create a PostgreSQL database named `inventorydb`:

```sql
CREATE DATABASE inventorydb;
```

### 2. Configure Database Connection

Update `src/main/resources/hibernate.cfg.xml` with your PostgreSQL port, username, and password (configured by default for `jdbc:postgresql://localhost:5433/inventorydb`).

### 3. Build & Run

```bash
mvn clean compile
mvn exec:java -Dexec.mainClass="com.inventory.InventoryManagement.MainProgram"
```

---

## Example Output

```text
===== PRODUCT INVENTORY SYSTEM =====
1. Add Product
2. View Products
3. Update Product
4. Delete Product
5. Exit
Enter your choice: 1
Enter Product ID: 101
Enter Product Name: Wireless Keyboard
Enter Category: Peripherals
Enter Price: 1499.0
Enter Quantity: 25
Product added successfully!
```

---

## Future Improvements

- Externalize database credentials using environment variables instead of `hibernate.cfg.xml`.
- Add input validation and exception handling for non-numeric CLI inputs (`InputMismatchException`).
- Add JUnit 5 integration tests for `ProductDAO` using an in-memory H2 or Testcontainers PostgreSQL instance.
- Expose a REST API layer using Spring Boot.
