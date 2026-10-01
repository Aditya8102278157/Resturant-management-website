# 🍽️ Restaurant Management Website

A modern and responsive **Restaurant Management Website** designed to provide a smooth online dining experience. The website allows customers to explore the menu, place food orders, manage their profiles, and track their orders, while administrators can manage food items, users, orders, and restaurant operations.

## 🌐 Live Demo

🔗 **Live Website:** `Add your deployed website link here`

## 📸 Screenshots

### 🏠 Home Page

Add your homepage screenshot here.

### 🍕 Menu Page

Add your menu screenshot here.

### 🛒 Cart & Checkout

Add your cart/checkout screenshot here.

### 👨‍💼 Admin Dashboard

Add your admin dashboard screenshot here.

---

## ✨ Features

### 👤 Customer Features

* 🔐 User Registration & Login
* 🍽️ Browse Restaurant Menu
* 🔎 Search and filter food items
* 🛒 Add food items to cart
* ➕ Increase/decrease food quantity
* 💳 Checkout and order placement
* 📦 View order history
* 👤 Manage user profile
* 📱 Fully responsive design

### 👨‍💼 Admin Features

* 🔐 Admin Login
* 📊 Admin Dashboard
* 🍔 Add new food items
* ✏️ Update food details
* 🗑️ Delete food items
* 📦 Manage customer orders
* 👥 Manage users
* 📈 View restaurant/order information

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* React.js
* Bootstrap / Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* JWT Authentication
* Password Hashing

### Tools

* Git
* GitHub
* VS Code
* Postman
* MongoDB Atlas

---

## 📂 Project Structure

```text
Restaurant-Management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🔄 Website Workflow

```text
Customer
   │
   ▼
Register / Login
   │
   ▼
Browse Menu
   │
   ▼
Select Food
   │
   ▼
Add to Cart
   │
   ▼
Checkout
   │
   ▼
Place Order
   │
   ▼
Order Confirmation
```

### Admin Workflow

```text
Admin Login
     │
     ▼
Admin Dashboard
     │
 ┌───┼───────────────┐
 ▼   ▼               ▼
Food Users          Orders
Management           Management
     │
     ▼
Add / Update / Delete
Food Items
```

---

## 🗄️ Database

The application uses **MongoDB** to store:

* 👤 User information
* 🍔 Food/menu information
* 🛒 Cart information
* 📦 Order information
* 👨‍💼 Admin information

Example collections:

```text
users
foods
orders
admins
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/restaurant-management.git
```

### 2. Navigate to the Project

```bash
cd restaurant-management
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 4. Install Backend Dependencies

```bash
cd ../backend
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 6. Start Backend

```bash
npm start
```

### 7. Start Frontend

```bash
cd frontend
npm run dev
```

The application will now be available locally.

---

## 🔐 Authentication

The website uses **JWT-based authentication** to secure user and admin accounts.

Users can:

* Register
* Login
* Access protected pages
* Manage their profile
* Place orders

Admi
