# Product Management System

## Project Overview

The **Product Management System** is a full-stack web application designed to manage products, inventory, stock levels, and product-related reports efficiently.

The application provides an interactive dashboard where users can add, view, update, delete, search, and manage products. It uses Spring Boot for backend development, MySQL for database management, and Bootstrap 5 with JavaScript for the frontend.

## Key Features

- Interactive dashboard with product statistics.
- Add new products with validation.
- Display all available products.
- Update existing product information.
- Delete products.
- Search products by name.
- Filter products by category and stock status.
- Sort products by name and price.
- Inventory and stock management.
- Automatic stock status calculation.
- Category-wise product reports.
- Price-wise product reports.
- Stock-wise product reports.
- Pagination and configurable display settings.
- RESTful API integration.
- MySQL database connectivity.

## Technologies Used

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Backend | Java 17, Spring Boot 3 |
| ORM | Spring Data JPA, Hibernate |
| Database | MySQL 8 |
| Testing | JUnit, MockMvc, H2 |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git and GitHub |
| Deployment | Render, Railway MySQL |
| Containerization | Docker |

## Application Modules

### 1. Dashboard
- Displays total products.
- Shows inventory value.
- Displays stock statistics.
- Provides recently added products.

### 2. Product Management
- Add products.
- View product details.
- Update product information.
- Delete products.
- Search and filter products.

### 3. Inventory Management
- Monitor available quantities.
- Update stock quantities.
- Identify low-stock products.
- View category summaries.

### 4. Reports
- Category-wise reports.
- Price-wise reports.
- Stock-wise reports.

### 5. Settings
- Change display currency.
- Configure rows per page.

## Database Configuration

The application uses MySQL 8 as its database.

**Database Name:** `product_management_db`

**Table Name:** `Products`

### Database Fields

| Field | Data Type |
|---|---|
| ProductID | INT (Primary Key) |
| ProductName | VARCHAR(100) |
| Category | VARCHAR(100) |
| Description | VARCHAR(500) |
| Price | DECIMAL(10,2) |
| Quantity | INT |
| StockStatus | VARCHAR(20) |
| CreatedAt | TIMESTAMP |

The database and tables are automatically created using Spring Boot and Hibernate configuration.

### Environment Variables

Configure the following variables before running the application:

| Variable | Description |
|---|---|
| DB_URL | MySQL database connection URL |
| DB_USERNAME | Database username |
| DB_PASSWORD | Database password |
| SERVER_PORT | Application port (default 8080) |

Never upload actual database passwords or private credentials to GitHub.

## Installation and Execution

### Prerequisites

- Java JDK 17 or newer.
- Maven 3.8 or newer.
- MySQL 8.
- Git.
- IDE (Eclipse, IntelliJ IDEA, or VS Code).

### Step 1: Clone the Repository

```bash
git clone https://github.com/Manojkumar0803/Product_Managament_System.git
```

### Step 2: Navigate to the Project

```bash
cd Product_Managament_System
```

### Step 3: Configure MySQL

Start your MySQL server and configure your database credentials in:

`src/main/resources/application.properties`

Alternatively, configure the environment variables.

### Step 4: Build the Application

```bash
mvn clean install
```

### Step 5: Run the Application

```bash
mvn spring-boot:run
```

### Step 6: Open the Application

Open your browser and visit:

```text
http://localhost:8080
```

## REST API Endpoints

## REST API Endpoints

**Base URL:** `https://product-managament-system.onrender.com/api/v1/products`

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | `/api/v1/products` | Add Product |
| GET | [View All Products](https://product-managament-system.onrender.com/api/v1/products) | Display Products |
| GET | [Get Product by ID](https://product-managament-system.onrender.com/api/v1/products/1) | Get Product by ID |
| PUT | `/api/v1/products/{id}` | Update Product |
| DELETE | `/api/v1/products/{id}` | Delete Product |
| GET | [Search Products](https://product-managament-system.onrender.com/api/v1/products/search?name=mouse) | Search Products |
| GET | [Get Categories](https://product-managament-system.onrender.com/api/v1/products/categories) | Get Categories |
| GET | [Dashboard Statistics](https://product-managament-system.onrender.com/api/v1/products/stats) | Dashboard Statistics |
| GET | [Category Report](https://product-managament-system.onrender.com/api/v1/products/reports/category) | Category Report |
| GET | [Price Report](https://product-managament-system.onrender.com/api/v1/products/reports/price) | Price Report |
| GET | [Stock Report](https://product-managament-system.onrender.com/api/v1/products/reports/stock) | Stock Report |

### Validation and Error Handling

- **HTTP 400** – Invalid input data.
- **HTTP 404** – Product not found.
- **HTTP 409** – Duplicate product.
- **HTTP 500** – Internal server or database error.

### Validation and Error Handling

- HTTP 400 – Invalid input data.
- HTTP 404 – Product not found.
- HTTP 409 – Duplicate product.
- HTTP 500 – Internal server or database error.

## Testing

The project includes automated integration tests using:

- JUnit.
- Spring MockMvc.
- H2 in-memory database.

Run the tests using:

```bash
mvn test
```

Postman can also be used to test all REST API endpoints.

Import the collection available in:

`docs/Product-Management.postman_collection.json`

## Docker Deployment

Build and start the application using:

```bash
docker compose up --build
```

Stop the application using:

```bash
docker compose down
```

## Live Demo

**Deployed Application:** [https://product-managament-system.onrender.com/]

## Screenshots

### 1. Dashboard

\<a href="./screenshots/DashBoard.png">   \<img src="./https://github.com/Manojkumar0803/Product_Managament_System/blob/master/DashBoard.png" alt="Dashboard" width="100%"> \</a>

### 2. All Products

\<a href="./screenshots/Allproduct.png">   \<img src="./https://github.com/Manojkumar0803/Product_Managament_System/blob/master/Allproduct.png" alt="All Products" width="100%"> \</a>

### 3. Add Product

\<a href="./screenshots/AddProduct.png">   \<img src="./https://github.com/Manojkumar0803/Product_Managament_System/blob/master/AddProduct.png" alt="Add Product" width="100%"> \</a>

### 4. Edit Product

\<a href="./screenshots/Edit.png">   \<img src="./https://github.com/Manojkumar0803/Product_Managament_System/blob/master/Edit.png" alt="Edit Product" width="100%"> \</a>

### 5. Delete Product

\<a href="./screenshots/Delete.png"> \<img src="./https://github.com/Manojkumar0803/Product_Managament_System/blob/master/Delete.png" alt="Delete Product" width="100%">\</a>
##Dashboard
<img width="1517" height="727" alt="DashBoard" src="https://github.com/user-attachments/assets/1424b1b7-6039-4115-870c-0b5f76494933" />
##AllProduct
<img width="1535" height="730" alt="Allproduct" src="https://github.com/user-attachments/assets/3d75790a-f035-4287-9daa-9829643a1caf" />
##AddProduct
<img width="1532" height="731" alt="AddProduct" src="https://github.com/user-attachments/assets/f85415f5-381f-40a9-9df3-bc0a9e551475" />
##Edit
<img width="1535" height="731" alt="Edit" src="https://github.com/user-attachments/assets/4de431e9-90ad-40df-862c-9e285c5e0da2" />
##Delete
<img width="1535" height="727" alt="Delete" src="https://github.com/user-attachments/assets/e62f0e7f-a6a4-4641-82ef-1b827ce5e283" />



## Future Enhancements

- User authentication and authorization.
- Role-based access control.
- Export reports to PDF and Excel.
- Advanced inventory analytics.
- Email notifications for low stock.
- Improved security and audit logging.

## Author Details

**Name:** Manojkumar Annigeri

**USN:** 4AL24CS123

**GitHub:** [Manojkumar0803](https://github.com/Manojkumar0803)

**Email:** manu08450317@gmail.com

---

**Project:** Product Management System

**Developed using:** Java, Spring Boot, MySQL and Bootstrap 5.
