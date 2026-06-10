from pathlib import Path

readme = """# AgroStore

AgroStore is a PHP-based e-commerce website developed for the agricultural sector. The main purpose of this project is to help farmers sell their farm products directly to customers through an online platform. Customers can view products, place orders, and make secure payments.

## Project Definition

AgroStore connects farmers and buyers in one digital marketplace. Farmers can sell products like vegetables, fruits, and seeds without depending too much on middlemen. This helps farmers get fair prices and makes shopping easy for customers.

The system supports online ordering, product availability, customer management, and secure payment features.

## Objectives

- To provide fresh and good-quality agricultural products.
- To give farmers a fair price.
- To deliver products to the customer's home.
- To make shopping easy and simple.
- To show real-time product availability.
- To promote healthy eating.
- To create employment opportunities.

## Features

### Customer Side

- User registration and login
- View agricultural products
- Search and browse products
- Add products to cart
- Place orders online
- Cash on Delivery / online payment option
- View order details

### Admin Side

- Admin login
- Manage products
- Add, update, and delete products
- Manage customers
- Manage orders
- View order status
- Manage feedback

### Supplier/Farmer Side

- Supplier login
- Add product details
- View received orders
- Update product availability
- Manage uploaded product images

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Server:** XAMPP / Apache
- **Payment Gateway:** Razorpay
- **PDF Invoice:** mPDF

## Database Tables

The project can include tables such as:

- `users`
- `product`
- `orders`
- `order_detail`
- `order_status`
- `suppliers`
- `feedback`

## Project Modules

1. **User Module**  
   Handles customer registration, login, product browsing, cart, and order placement.

2. **Admin Module**  
   Allows the admin to manage products, customers, orders, suppliers, and feedback.

3. **Supplier Module**  
   Allows suppliers or farmers to upload products and manage product availability.

4. **Payment Module**  
   Provides secure payment options for customers.

5. **Feedback Module**  
   Allows customers to share their feedback about products and services.

## Installation Steps

1. Install XAMPP on your system.
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Copy the project folder into the `htdocs` directory.
4. Open phpMyAdmin.
5. Create a database for the project.
6. Import the SQL database file.
7. Open the project in your browser using:

```text
http://localhost/agrostore/
