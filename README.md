# 🛍️ E-Commerce – Full Stack Shopping Application

A Myntra-inspired fashion e-commerce web application built using React.js, Node.js, Express.js and MySQL. The application provides a responsive shopping experience, allowing users to browse products, manage their cart, place orders and manage their profiles.

## ✨ Features

- User registration and login with JWT authentication
- Password hashing using bcryptjs
- Men's, women's and kids' fashion collections
- Product listing and individual product details
- Shopping cart with quantity updates and item removal
- Checkout with delivery details and form validation
- Cash on Delivery (COD) checkout option
- Order confirmation, order history and cancellation
- User profile management
- Protected routes and REST API integration
- Responsive UI using Material UI

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React.js, JavaScript, Vite, Material UI |
| Navigation | React Router DOM |
| State Management | React Context API |
| Backend | Node.js, Express.js |
| Database | MySQL, mysql2 |
| Authentication | JWT, bcryptjs |
| API Integration | Axios, REST APIs |
| Development Tools | Git, GitHub, ESLint, Nodemon |

## 📁 Project Structure

```text
E-Commerce/
├── Backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── public/
│   ├── package.json
│   └── server.js
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
├── products.sql
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js 22.12+ (or a newer compatible LTS release) and npm
- MySQL 8.0
- Git

### 1. Clone the repository

Clone this repository using the URL available under GitHub's **Code** button, then open the project directory.

### 2. Configure the database

Create a MySQL database:

```sql
CREATE DATABASE ecommerce;
```

Import the provided `products.sql` file using MySQL Workbench or the MySQL command line to load the sample products. Use a fresh database, as the SQL file replaces the products table.

The backend creates the required application tables on startup.

### 3. Set up the backend

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` directory:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=ecommerce
DB_PORT=3306
JWT_SECRET=your_long_random_secret
FRONTEND_URL=http://localhost:5173
```

Ensure the environment variables are loaded before the database connection is initialized (for example, import `dotenv/config` at the top of `config/db.js`). Remove any hardcoded database credentials from the source code.

Start the backend:

```bash
npm run dev
```

Backend URL: http://localhost:5000

### 4. Set up the frontend

Open a new terminal from the project root:

```bash
cd Frontend
npm install
```

Create a `.env` file inside the `Frontend` directory:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Frontend URL: http://localhost:5173

## 🔗 REST API Endpoints

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Register a user | No |
| POST | `/api/auth/login` | Log in | No |
| GET | `/api/auth/profile` | Get user profile | Yes |
| PUT | `/api/auth/profile` | Update user profile | Yes |
| GET | `/api/products` | Get products | No |
| GET | `/api/products/:id` | Get product details | No |
| GET | `/api/cart` | Get shopping cart | Yes |
| POST | `/api/cart` | Add item to cart | Yes |
| PUT | `/api/cart/:id` | Update item quantity | Yes |
| DELETE | `/api/cart/:id` | Remove cart item | Yes |
| DELETE | `/api/cart` | Clear cart | Yes |
| POST | `/api/orders` | Place an order | Yes |
| GET | `/api/orders` | Get order history | Yes |
| PUT | `/api/orders/cancel/:id` | Cancel an order | Yes |

Protected endpoints require an `Authorization: Bearer <token>` header.

## 🗄️ Database Design

| Table | Purpose |
| --- | --- |
| `users` | User accounts and authentication details |
| `products` | Product names, prices, categories and images |
| `cart` | User cart items and quantities |
| `orders` | Order details, delivery information and status |
| `order_items` | Products and quantities associated with orders |

## ⚙️ Application Workflow

```mermaid
flowchart TD
    A[Browse Products] --> B[View Product Details]
    B --> C[Add to Cart]
    C --> D[Login or Register if Required]
    D --> E[Checkout]
    E --> F[Place Order]
    F --> G[Order Confirmation]
    G --> H[Order History]
```

## 📦 Production Build

```bash
cd Frontend
npm run build
```

The production frontend build is generated in `Frontend/dist`. For deployment, configure `VITE_API_URL` with the deployed backend URL, set the backend environment variables and configure the allowed frontend origin. The backend can be started using `npm start` from `Backend`.

## 🔮 Future Enhancements

- Online payment gateway integration
- Admin dashboard and inventory management
- Wishlist functionality
- Product ratings and reviews
- Shipment tracking

## 🔒 Security Notes

Do not commit `.env` files, database credentials, JWT secrets or `node_modules` to GitHub. Use environment variables for sensitive configuration and rotate any credentials previously exposed in source code or Git history.

## 👨‍💻 Author

**Srinath P**

---

If you find this project useful, consider giving the repository a ⭐.
