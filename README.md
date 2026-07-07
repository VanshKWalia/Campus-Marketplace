# Campus Marketplace

A full-stack campus marketplace platform built with **Node.js/Express** backend and **React** frontend, allowing students to buy and sell items within their university community.

## 📋 Project Overview

Campus Marketplace is a comprehensive e-commerce platform designed specifically for campus communities. It enables students to:
- Post items for sale
- Browse available listings
- Initiate and manage purchase transactions
- Track buying and selling history
- Manage user profiles and preferences

This is a project with separate backend and frontend directories.

---

## 🗂️ Project Structure

```
campus-marketplace/
├── backend/                 # Express.js backend server
│   ├── src/
│   │   ├── server.js       # Main server entry point
│   │   ├── config/
│   │   │   └── database.js # MongoDB connection
│   │   ├── controllers/    # Business logic
│   │   │   ├── authController.js
│   │   │   ├── listingController.js
│   │   │   ├── transactionController.js
│   │   │   ├── uploadController.js
│   │   │   └── userController.js
│   │   ├── middleware/     # Express middleware
│   │   │   ├── authenticateToken.js
│   │   │   └── uploadMiddleware.js
│   │   ├── models/         # MongoDB schemas
│   │   │   ├── User.js
│   │   │   ├── Listing.js
│   │   │   └── Transaction.js
│   │   └── routes/         # API endpoints
│   │       ├── authRoutes.js
│   │       ├── listingRoutes.js
│   │       ├── transactionRoutes.js
│   │       ├── uploadRoutes.js
│   │       └── userRoutes.js
│   ├── uploads/            # Uploaded files storage
│   └── package.json
│
├── frontend/                # React.js frontend application
│   ├── src/
│   │   ├── components/     # Reusable React components
│   │   │   ├── BuyModal.js
│   │   │   ├── Header.js
│   │   │   ├── ListingsList.js
│   │   │   ├── LoginProfile.js
│   │   │   ├── MyListings.js
│   │   │   ├── PendingRequests.js
│   │   │   ├── ProtectedRoute.js
│   │   │   ├── SellForm.js
│   │   │   ├── TransactionHistory.js
│   │   │   └── UserHistory.js
│   │   ├── pages/          # Page components
│   │   │   ├── Dashboard.js
│   │   │   ├── Login.js
│   │   │   └── Signup.js
│   │   ├── services/       # API integration
│   │   │   └── api.js
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   ├── public/
│   │   ├── index.html
│   │   └── _redirects
│   ├── tailwind.config.js
│   └── package.json
│
├── README.md               # This file
└── .gitignore
```

---

## 🎯 Features

### Frontend Features
- **User Authentication**: Secure login and signup with JWT token-based authentication
- **Browse Listings**: View all available items posted by other students
- **Create Listings**: Post new items for sale with descriptions and images
- **Buy & Sell**: Initiate purchase requests and manage buying/selling transactions
- **User Profile**: View and manage your profile information
- **Transaction History**: Track all buy and sell transactions
- **Responsive UI**: Tailwind CSS for modern, mobile-friendly design
- **Protected Routes**: Secure access to authenticated pages

### Backend Features
- **RESTful API**: Complete API for all marketplace operations
- **JWT Authentication**: Secure token-based authentication system
- **MongoDB Integration**: Persistent data storage with Mongoose ORM
- **File Upload**: Handle image uploads for listings
- **Email Notifications**: Send transactional emails via Nodemailer
- **Password Security**: Bcryptjs for secure password hashing
- **OOP Architecture**: Clean, organized code structure

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Node.js** (v14 or higher)
- **npm** or **yarn** package manager
- **MongoDB** (local or MongoDB Atlas cloud)
- **Git** for version control

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd campus-marketplace
```

### 2. Backend Setup

Navigate to the backend directory and install dependencies:

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory with:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/campus-marketplace
JWT_SECRET=your_secret_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
NODE_ENV=development
```

Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### 3. Frontend Setup

In a new terminal, navigate to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env.local` file in the frontend directory:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm start
```

The frontend will open at `http://localhost:3000`

---

## 📦 Backend Dependencies

### Runtime Dependencies
- **express** (4.18.2): Web framework
- **mongoose** (8.0.3): MongoDB object modeling
- **jsonwebtoken** (9.0.2): JWT authentication
- **bcryptjs** (3.0.3): Password hashing
- **multer** (1.4.5-lts.1): File upload handling
- **cors** (2.8.5): Cross-Origin Resource Sharing
- **dotenv** (16.3.1): Environment variable management
- **nodemailer** (7.0.11): Email sending

### Development Dependencies
- **nodemon** (3.0.1): Auto-restart server on changes

---

## 📦 Frontend Dependencies

### Runtime Dependencies
- **react** (18.2.0): UI library
- **react-dom** (18.2.0): React DOM rendering
- **react-router-dom** (6.30.2): Client-side routing
- **axios** (1.13.2): HTTP client

### Development Dependencies
- **tailwindcss** (3.3.5): Utility-first CSS framework
- **postcss** (8.4.30): CSS transformation
- **autoprefixer** (10.4.15): Vendor prefix automation

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - Create new user account
- `POST /api/auth/login` - Login user and get JWT token

### Listings
- `GET /api/listings` - Get all listings
- `GET /api/listings/:id` - Get specific listing
- `POST /api/listings/create` - Create new listing (protected)
- `PUT /api/listings/:id` - Update listing (protected)
- `DELETE /api/listings/:id` - Delete listing (protected)

### Transactions
- `GET /api/transactions` - Get all transactions (protected)
- `POST /api/transactions/create` - Create new transaction (protected)
- `PUT /api/transactions/:id` - Update transaction status (protected)

### Users
- `GET /api/users/:id` - Get user profile
- `GET /api/users/profile` - Get current user profile (protected)
- `PUT /api/users/:id` - Update user profile (protected)

### Upload
- `POST /api/upload` - Upload image file (protected)

---

## 📚 Available Scripts

### Backend Scripts

```bash
# Start development server (with auto-restart)
npm run dev

# Start production server
npm start
```

### Frontend Scripts

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Eject configuration (one-way operation)
npm run eject
```

---

## 🔐 Environment Variables

### Backend (.env)
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/campus-marketplace
JWT_SECRET=your_secret_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
NODE_ENV=development
```

### Frontend (.env.local)
```env
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: bcryptjs for password hashing
- **File Upload**: Multer middleware
- **Email**: Nodemailer
- **CORS**: Cross-Origin Resource Sharing support

### Frontend
- **Framework**: React 18.2
- **Routing**: React Router DOM 6.30
- **HTTP Client**: Axios 1.13
- **Styling**: Tailwind CSS 3.3
- **CSS Processing**: PostCSS with Autoprefixer

---

## 🚀 Deployment

### Deploy Backend

#### Heroku Deployment
```bash
# Install Heroku CLI
npm install -g heroku

# Login and create app
heroku login
heroku create your-app-name

# Set environment variables
heroku config:set MONGODB_URI=<your-mongo-uri>
heroku config:set JWT_SECRET=<your-secret>

# Deploy
git push heroku main
```

#### Railway.app Deployment
- Connect GitHub repository
- Set environment variables in dashboard
- Deploy automatically

### Deploy Frontend

#### Netlify Deployment
```bash
# Build the project
npm run build

# Connect GitHub to Netlify
# Netlify will auto-deploy on push
```

#### Vercel Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## 📝 License

This project is licensed under the **MIT License** - see the LICENSE file for details.








