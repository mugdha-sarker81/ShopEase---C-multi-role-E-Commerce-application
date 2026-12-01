# 🛒 ShopEase - C++ E-Commerce Management System

A console-based multi-role E-Commerce application built with **Object-Oriented Programming** in C++.  
Supports three user roles: **Buyer**, **Seller**, and **Admin**.

This project is intentionally designed as a **bridge** between OOP learning and real-world **Backend Development**.

---

## 📌 Project Overview

ShopEase demonstrates core OOP concepts while introducing many fundamental ideas used in modern Backend systems:

- Inheritance, Polymorphism, Abstraction & Encapsulation
- Role-based Access Control (Buyer / Seller / Admin)
- Fuzzy Search (spelling mistake handling using Levenshtein Distance)
- File-based Data Persistence
- Order Lifecycle Management
- Business Logic Separation

---

## 🎯 User Roles

| Role       | Main Responsibilities                                      |
|------------|------------------------------------------------------------|
| **Buyer**  | Browse, Fuzzy Search, Add to Cart, Place Order, View History |
| **Seller** | Add / Update / Remove own products, View sales             |
| **Admin**  | Manage all users & products, View orders, Low stock alerts, Reports |

---

## 🧠 Backend Learning Focus

This project helps you understand many core Backend concepts even though it is a console application:

| Backend Concept                    | How it is implemented in this project                  | Next Step (Real Backend)                  |
|------------------------------------|--------------------------------------------------------|-------------------------------------------|
| Authentication & Authorization     | Login + Role-based access (Buyer/Seller/Admin)         | JWT / Session + Middleware                |
| Data Modeling                      | Person → Buyer/Seller/Admin + Product hierarchy        | Database Schema Design                    |
| Business Logic Layer               | Cart, Order, SearchEngine, Discount logic              | Service Layer                             |
| Search & Filtering                 | Fuzzy Search + Category/Price/Rating filters           | Elasticsearch / Full-text search          |
| Data Persistence                   | Custom FileHandler (users, products, orders)           | SQL / NoSQL Database                      |
| State Management                   | OrderStatus (Pending → Confirmed → Shipped → Delivered)| State Machine / Saga                      |
| Validation & Error Handling        | Stock checks, invalid input, custom exceptions         | Input validation + Proper error responses |
| Separation of Concerns             | Presentation → Business Logic → Data layer             | Clean Architecture / MVC                  |

---

## 🗂️ Project Structure

```text
ShopEase/
│
├── Headers/
│   ├── Person.h
│   ├── Buyer.h
│   ├── Seller.h
│   ├── Admin.h
│   ├── Product.h
│   ├── Cart.h
│   ├── Order.h
│   ├── SearchEngine.h
│   └── FileHandler.h
│
├── Sources/
│   ├── Person.cpp
│   ├── Buyer.cpp
│   ├── Seller.cpp
│   ├── Admin.cpp
│   ├── Product.cpp
│   ├── Cart.cpp
│   ├── Order.cpp
│   ├── SearchEngine.cpp
│   ├── FileHandler.cpp
│   └── main.cpp
│
├── Data/
│   ├── buyers.txt
│   ├── sellers.txt
│   ├── products.txt
│   └── orders.txt
│
└── README.md


```
ignore 



🛣️ Development Roadmap (Progress Tracker)কাজ শেষ হলে - [ ] কে - [x] করে দাও।

Phase 1: Foundation (Basic Structure)

 Create project folder structure
 
 Create all .h header files
 
 Implement Person abstract base class
 
 Implement Buyer, Seller, and Admin classes
 
 Basic constructors, getters, and setters

 
Phase 2: Core Features

 Fully implement Product class
 
 Implement Cart and CartItem
 
 Implement Order class + OrderStatus enum
 
 Buyer: Add to Cart, View Cart, Place Order
 
 Seller: Add / Update / Remove Product

 
Phase 3: User System & Menu

 Registration system (Buyer + Seller)
 
 Login system with role selection
 
 Role-based Dashboards
 
 Buyer Dashboard
 
 Seller Dashboard
 
 Admin Dashboard

 Logout functionality

 
Phase 4: Advanced Features

 Fuzzy Search (Levenshtein Distance)
 
 Exact + Fuzzy search by name
 
 Filter by Category
 
 Filter by Price Range
 
 Sort by Price / Rating
 
 Low Stock Alert (Admin + Seller)

 
Phase 5: Data Persistence

 Create FileHandler class
 
 Save & Load Buyers
 
 Save & Load Sellers
 
 Save & Load Products
 
 Save & Load Orders
 
 Test data persistence after restart

 
Phase 6: Extra Polish (Recommended)

 Coupon / Discount system
 
 Order Status update flow
 
 Simple Recommendation (same category)
 
 Basic password validation / masking
 
 Proper Exception Handling everywhere
 
 Code cleanup + meaningful comments

 
Phase 7: Finalization

 Complete testing of all roles
 
 Add sample data for demo
 
 Final bug fixing
 
 Update documentation
 
 Upload to GitHub

 
🚀 How to Compile & RunBashg++ Sources/*.cpp -o ShopEase -std=c++17
./ShopEase


📚 Recommended Learning Path After This Project

Finish this C++ project properly (especially Fuzzy Search + File Handling)

Rebuild the same system as a REST API using:

Python (FastAPI) or

Node.js (Express) or

Java (Spring Boot)


Replace file storage with a real database (PostgreSQL / MongoDB)

Add JWT Authentication

Later explore Microservices architecture
