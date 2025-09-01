🛒 E-commerce Backend (Node.js + Express + MongoDB)

A production-ready backend for an e-commerce platform built with Node.js, Express, and MongoDB using the MVC design pattern.
Includes authentication, product management, cart, orders, reviews, coupons, wishlist, filtering, search, pagination, and more.

🚀 Features
🔑 Authentication & Security

JWT-based authentication

Password hashing with bcrypt

Role-based access control (user/admin)

🛍️ E-commerce Core

User profiles & addresses

Brands, categories, and subcategories

Product management (CRUD)

Cart & wishlist system

Coupons & discounts

Orders & order tracking

Reviews & ratings

⚡ Advanced API Features

Filtering (e.g., by category, brand, price range)

Search (keyword-based product search)

Pagination (efficient browsing for large product sets)

Sorting (by price, rating, date, etc.)

🛠️ Custom Utilities

Global error handler

Async wrapper (catchAsync)

API response handler

File upload middleware

Centralized error middleware

🛠️ Tech Stack

Node.js

Express.js

MongoDB + Mongoose

JWT & bcrypt

Multer (file uploads)

⚡ Getting Started
1️⃣ Clone the repository
git clone https://github.com/MohamedAwadCS/ecommerce-backend-nodejs.git
cd ecommerce-backend-nodejs

2️⃣ Install dependencies
npm install

3️⃣ Configure environment variables

Create a .env file in the root folder (or copy .env.example):

PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_KEY=your_secret_key

4️⃣ Run the project
npm start


(or with nodemon:)

npm run dev
