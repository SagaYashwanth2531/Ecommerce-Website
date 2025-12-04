# Ecommerce-Website 🛒

A full-stack MERN (MongoDB, Express, React, Node.js) e-commerce application with user authentication, product catalog, shopping cart, order management, and admin dashboard.

## ✨ Features

- **User Authentication** – JWT-based login/signup with secure password hashing
- **Product Management** – Browse products with filters and search functionality
- **Shopping Cart** – Add/remove items, update quantities
- **Order Management** – Place orders, view order history and status
- **Admin Dashboard** – Manage products, users, orders, and view sales analytics
- **Role-Based Access** – Admin and customer roles with different permissions
- **Responsive Design** – Works seamlessly on desktop, tablet, and mobile devices

## 🛠 Tech Stack

**Frontend:**
- React.js
- Redux (state management)
- HTML5, CSS3, Bootstrap
- Axios (HTTP client)

**Backend:**
- Node.js
- Express.js
- MongoDB (database)
- JWT (authentication)
- bcrypt (password encryption)

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/SagaYashwanth2531/Ecommerce-Website.git
cd Ecommerce-Website

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

## ⚙️ Configuration

Create a `.env` file in the `server/` directory:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
NODE_ENV=development
```

## ▶️ Running the Application

```bash
# From the root directory
# Terminal 1 - Start backend
cd server
npm run dev

# Terminal 2 - Start frontend
cd client
npm start
```

- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:5000

## 📁 Project Structure

```
Ecommerce-Website/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── redux/         # Redux store & slices
│   │   └── App.js
│   └── package.json
├── server/                 # Node/Express backend
│   ├── models/            # MongoDB schemas
│   ├── routes/            # API routes
│   ├── controllers/       # Route controllers
│   ├── middleware/        # Auth & error handling
│   └── server.js
└── README.md
```

## 🔐 API Endpoints

**Authentication:**
- `POST /api/auth/signup` – Register new user
- `POST /api/auth/login` – Login user
- `GET /api/auth/logout` – Logout user

**Products:**
- `GET /api/products` – Get all products
- `GET /api/products/:id` – Get product by ID
- `POST /api/products` – Create product (admin only)
- `PUT /api/products/:id` – Update product (admin only)
- `DELETE /api/products/:id` – Delete product (admin only)

**Orders:**
- `POST /api/orders` – Create new order
- `GET /api/orders` – Get user's orders
- `GET /api/orders/:id` – Get order details

## 🌟 Key Highlights

- Secure user authentication with JWT tokens
- RESTful API design with proper error handling
- Clean separation of concerns (frontend/backend)
- Responsive UI for all devices
- Admin controls for product and order management

## 🚀 Future Enhancements

- Payment gateway integration (Stripe/Razorpay)
- Product reviews and ratings
- Wishlist feature
- Order tracking with email notifications
- Advanced filtering and sorting
- Unit and integration tests

## 📝 License

This project is for educational and portfolio purposes.

---

**Built with ❤️ using MERN Stack**
