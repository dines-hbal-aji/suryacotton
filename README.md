Surya Cottons
Sales & E-Commerce Platform
Detailed Project Documentation
🌐 Live URL
sales.suryacottons.com	👨‍💻 Developer
Dinesh Balaji	⚙️ Stack
PHP · MySQL · HTML/CSS/JS	📅 Duration
Sep 2025 – Dec 2025

1. PROJECT OVERVIEW

Surya Cottons is a complete end-to-end e-commerce web application developed as a freelance project for Surya Cotton Textiles — a well-established menswear retailer based in Madurai, Tamil Nadu, with over 13 years of experience in the garment industry and a manufacturing unit in Bangalore.
The platform was built to take the client's business online, enabling customers to browse their full product catalogue, add items to cart, and complete purchases through a secure payment gateway — all from their phone or computer.

Business Problem Solved
Before this platform, Surya Cotton Textiles operated entirely as a physical store with no online presence.
Customers could not browse products or buy remotely. The owner had no digital way to manage inventory or track orders.
This platform solved all three problems — online storefront, order management, and admin control — in one system.

2. CLIENT PROFILE


Business Name	Surya Cotton Textiles
Location	Madurai, Tamil Nadu (Store)  |  Bangalore (Manufacturing Unit)
Industry	Menswear Retail & Textile Manufacturing
Experience	13+ years in the garment industry
Products	Formal Shirts, Jeans, Cotton Pants, Vesti, Innerwear, Towels, Lowers & Shorts
USP	Unbeatable prices — formal shirts cheaper than any shop in Madurai
Target Audience	Men of all ages — daily wear, office wear, and special occasions
Live Website	https://sales.suryacottons.com

3. TECHNOLOGY STACK

The project was built using a classic LAMP-style stack — lightweight, fast, and perfectly suited for small-to-medium e-commerce workloads.

Layer	Technology	Purpose
Frontend	HTML5, CSS3, JavaScript	Page structure, styling, interactivity, responsive layout
Backend	PHP (Server-side)	Business logic, session management, routing, API calls
Database	MySQL	Products, users, orders, cart, inventory data storage
Payment	Payment Gateway API	Secure online transactions and order confirmation
Version Control	Git & GitHub	Source code management and collaboration
Deployment	Web Hosting (cPanel)	Live production server for sales.suryacottons.com

4. KEY FEATURES & MODULES

The platform is divided into two major sides — the Customer-facing Storefront and the Admin Panel. Together they form a complete e-commerce ecosystem.

4.1  Customer-Facing Storefront

🛍️  Product Catalogue
Displays all available products organized by categories — Formal Shirts, Jeans, Cotton Pants, Vesti, Innerwear, Towels, and more. Each product shows image, name, price, and available sizes.

🔍  Product Search & Filtering
Customers can search by product name or filter by category, price range, and size — making it easy to find exactly what they need.

🛒  Shopping Cart
Full cart functionality — customers can add multiple products, change quantities, remove items, and see a live running total before checkout.

🔐  User Authentication
Secure register and login system for customers. Sessions are maintained so cart data persists across pages. Passwords are hashed for security.

💳  Secure Payment Gateway
Integrated a payment gateway API so customers can pay online with cards, UPI, or net banking. Orders are confirmed automatically after successful payment.

📱  Fully Responsive Design
The website works perfectly on mobile phones, tablets, and desktops. Built with CSS Flexbox and Grid to ensure a smooth shopping experience on any screen size.

📋  Order History
Registered customers can view their past orders — with order date, items purchased, amount paid, and delivery status — from their account dashboard.

4.2  Admin Panel

📦  Product Management
Admin can add new products with images, description, price, size options, and stock count. Existing products can be edited or deleted anytime.

🗃️  Inventory Tracking
Each product has a stock level. When a customer orders, the stock is automatically reduced. Admin gets alerts when products run low.

📊  Order Management Dashboard
Admin can see all incoming orders in real time — with customer details, ordered items, total amount, and payment status. Orders can be marked as Shipped or Delivered.

👥  Customer Management
Admin can view registered customers, their order history, and contact details — useful for follow-ups, offers, and customer support.

5. SYSTEM ARCHITECTURE & DATABASE DESIGN

5.1  Application Flow
The application follows a traditional MVC-inspired PHP architecture:
•	Browser sends HTTP request → PHP router receives it
•	PHP processes business logic (session check, DB query, validation)
•	MySQL returns data → PHP formats and sends HTML response
•	JavaScript handles front-end interactivity (cart updates, form validation) without full page reload

5.2  Core Database Tables

Table	Key Columns	Purpose
users	id, name, email, password_hash, phone, address	Stores customer account data
products	id, name, category, price, stock, image_url, description	Full product catalogue
categories	id, name, slug	Product categories for filtering
cart	id, user_id, product_id, quantity, size	Temporary cart items per user session
orders	id, user_id, total_amount, status, payment_id, created_at	All placed orders
order_items	id, order_id, product_id, quantity, price	Line items inside each order
payments	id, order_id, gateway_ref, status, method, paid_at	Payment transaction records

6. HOW IT WORKS — END-TO-END USER JOURNEY

6.1  Customer Journey (Buying Flow)
1.	Customer visits sales.suryacottons.com on their phone or laptop.
2.	Homepage displays featured products and category banners (Shirts, Jeans, Vesti, etc.).
3.	Customer browses the catalogue, uses search or category filter to find a product.
4.	Clicks on a product → sees full details: image, price, size chart, stock availability.
5.	Selects size and quantity → clicks "Add to Cart".
6.	Reviews cart → proceeds to checkout (login required — register if new).
7.	Enters delivery address → clicks "Pay Now".
8.	Payment gateway opens → customer pays via UPI / card / net banking.
9.	On success → order is confirmed, email sent, stock is reduced automatically.
10.	Customer can track order status from their dashboard (Pending → Shipped → Delivered).

6.2  Admin Journey (Management Flow)
1.	Admin logs in to the secure admin panel (separate from customer login).
2.	Dashboard shows today's orders, revenue, and low-stock alerts at a glance.
3.	Admin adds new products — uploads image, sets price, stock count, and category.
4.	Incoming orders appear in real time — admin can view item details and customer info.
5.	Admin marks orders as Shipped or Delivered — customer sees updated status.
6.	Inventory is tracked automatically — no manual stock counting needed.

7. SECURITY IMPLEMENTATION

Security was a critical requirement since the platform handles customer data and financial transactions.

🔒  Password Hashing
All customer passwords are hashed using PHP's password_hash() with bcrypt — never stored in plain text.

🛡️  SQL Injection Prevention
All database queries use PHP PDO prepared statements — user input is never directly inserted into SQL queries.

🔑  Session Security
PHP sessions are used for login state. Sessions expire on logout. Admin routes are protected with role-based access control.

💳  Payment Security
Payment processing is handled entirely by the payment gateway provider (PCI-DSS compliant). Card details never touch our server.

✅  Input Validation
All form inputs are validated on both client-side (JavaScript) and server-side (PHP) to prevent invalid or malicious data.

8. CHALLENGES FACED & SOLUTIONS


Challenge	Solution
Payment gateway integration — mapping success/failure callbacks correctly	Used webhook endpoints to verify payment status server-side before confirming the order
Responsive layout for very small mobile screens (360px)	Used CSS media queries with mobile-first design and tested on multiple viewport sizes
Real-time stock sync — two users buying the last item simultaneously	Implemented MySQL transactions with row-level locking to prevent overselling
Admin panel security — preventing customer accounts from accessing admin routes	Role-based middleware checks on every admin page load; non-admin users are redirected
Image uploads — managing large file sizes for product photos	Added server-side image compression with PHP GD library to optimize file sizes

9. PROJECT OUTCOME & IMPACT

The project was delivered within the 4-month timeline (September to December 2025) and is currently live and serving real customers.

Key Results
✅  Online presence established — Surya Cotton Textiles now has a live e-commerce website.
✅  Customers can shop from home — no need to visit the physical store.
✅  Admin can manage products, stock, and orders without technical knowledge.
✅  Cross-device — works seamlessly on Android phones, iPhones, tablets, and desktops.
✅  Increased reach — customers outside Madurai can now discover and order from the brand.
✅  Automated order flow — payment → confirmation → stock update happens without manual effort.

10. SKILLS DEMONSTRATED THROUGH THIS PROJECT


Frontend	Backend	Soft Skills
• HTML5 & CSS3
• Responsive Design
• CSS Flexbox & Grid
• JavaScript DOM
• Form Validation
• UI/UX Design	• PHP Server-Side
• MySQL & SQL Queries
• PDO Prepared Statements
• Session Management
• REST API Integration
• Payment Gateway	• Client Communication
• Requirement Gathering
• Project Planning
• Time Management
• Freelance Delivery
• Documentation

Dinesh Balaji  —  Full Stack Web Developer
dineshbalaji.techmerise.com  |  github.com/dines-hbal-aji  |  dineshbalaji26012006@gmail.com


