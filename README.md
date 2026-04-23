# Multi-Vendor Marketplace

A production-ready full-stack multi-vendor marketplace web application built with the MERN stack (MongoDB, Express, React, Node.js).

## Features

- **Authentication & Authorization**: JWT-based secure authentication with Role-based access control (Admin, Vendor, User).
- **Admin Dashboard**: Overview of total platform metrics (users, vendors, orders, commission revenue).
- **Vendor Dashboard**: Vendors can manage their own product catalog, track pending orders, and view earnings.
- **User Features**: Browse products, filter and search, shopping cart, and order tracking (mocked frontend).
- **Premium UI**: Designed with a sleek, custom CSS (glassmorphism, dark mode, modern typography) without relying on TailwindCSS.

## Project Structure

The project is divided into two independent applications:
- `/frontend`: React application (Vite).
- `/backend`: Node.js & Express REST API.

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js installed
- MongoDB installed locally or MongoDB Atlas URI

### 1. Backend Setup

1. Open a terminal and navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure Environment Variables:
   A `.env` file is already created. You can update the `MONGO_URI` if needed.
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/multivendor_db
   JWT_SECRET=supersecretjwtkey123
   CLIENT_URL=http://localhost:5173
   ```
4. Start the backend server:
   ```bash
   npm run dev
   ```

### 2. Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
4. The frontend will be running at `http://localhost:5173`.

---

## 🛠 Deployment to Vercel

### Backend
1. In Vercel, import the `backend` folder as a new project.
2. In the project settings, set the Build Command to `npm install`.
3. Add the environment variables (`MONGO_URI`, `JWT_SECRET`, `CLIENT_URL`).
4. Ensure `server.js` exports the express app for serverless function compatibility if required by Vercel.

### Frontend
1. In Vercel, import the `frontend` folder.
2. The framework preset should automatically detect "Vite".
3. Deploy!

## Usage Flow
1. **Register** a new account as a "Customer".
2. **Register** another account as a "Vendor".
3. Log in as the vendor and navigate to the **Dashboard** to create products.
4. Log out and log in as the customer to view the new products on the **Products** page.
