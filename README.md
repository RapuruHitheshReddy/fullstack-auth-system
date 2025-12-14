<h1 align="center">Advanced MERN Authentication System 🔐</h1>

<p align="center">
A production-ready authentication system built using the MERN stack, implementing secure user
authentication, authorization, email verification, password recovery, and protected routes.
</p>

---

## 🚀 Project Overview

This project demonstrates a **complete authentication and authorization workflow** commonly used
in real-world web applications. It focuses on **security, scalability, and clean separation
between frontend and backend**.

The system is designed to handle the full user lifecycle — from signup and email verification
to login, protected dashboard access, and password recovery.

---

## ✨ Key Features

### 🔐 Authentication & Authorization
- Secure user signup and login
- JWT-based authentication
- Protected routes for authenticated users
- Authentication status validation

### 📧 Email Verification & Recovery
- Email verification workflow after signup
- Secure password reset using email-based tokens
- Email templates for verification and recovery

### 🧠 Backend Functionality
- RESTful authentication APIs
- MongoDB-based user persistence
- Token-based session handling
- Logout and session invalidation

### 🎨 Frontend Functionality
- User-friendly signup and login interfaces
- Email verification UI
- Protected dashboard access
- Forgot password and reset password flow

---

## 🛠️ Tech Stack

**Frontend**
- React
- Vite
- CSS / UI Components

**Backend**
- Node.js
- Express.js
- MongoDB
- JWT Authentication

**Other Tools**
- Mailtrap (Email testing)
- Environment-based configuration

---

## 📁 Environment Variables

Create a `.env` file inside the **backend** directory and configure:

```env
MONGO_URI=your_mongo_uri
PORT=5000
JWT_SECRET=your_secret_key
NODE_ENV=development

MAILTRAP_TOKEN=your_mailtrap_token
MAILTRAP_ENDPOINT=https://send.api.mailtrap.io/

CLIENT_URL=http://localhost:5173
```

### Run this app locally

```shell
npm run build
```

### Start the app

```shell
npm run start
```
