# LMS - Learning Management System

A full-stack Learning Management System (LMS) built with React, Node.js, Express, Clerk Authentication, MongoDB, Cloudinary, and Stripe. The platform enables students to explore courses, enroll in programs, watch video lessons, and track their learning progress through a modern and responsive interface.

## 🚀 Features

* Secure User Authentication with Clerk
* Browse and Search Courses
* Course Enrollment System
* Video-Based Learning Experience
* Student Learning Dashboard
* Admin Course Management
* Cloudinary Media Storage
* Stripe Payment Integration
* Responsive Design for All Devices

## 🛠️ Tech Stack

### Frontend

* React.js
* Vite
* React Router DOM
* Axios
* Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Authentication

* Clerk

### Media Management

* Cloudinary

### Payments

* Stripe

## 📂 Project Structure

```text
Learning-Management-System-Website/
│
├── client/
│   ├── public/
│   ├── src/
│   ├── .gitignore
│   ├── README.md
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   ├── vercel.json
│   └── vite.config.js
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
│   └── vercel.json
│
└── README.md
```

## ⚙️ Installation

```bash
git clone https://github.com/shiva6203/Learning-Management-System-Website.git

cd Learning-Management-System-Website

cd client
npm install

cd ../server
npm install
```

## 🔑 Environment Variables

### Server (.env)

```env
CURRENCY=USD

# MongoDB Setup
MONGODB_URI=your_mongodb_uri

# Cloudinary Setup
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

# Clerk Setup
CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Stripe Setup
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
```

### Client (.env)

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_BACKEND_URL=your_backend_url
VITE_CURRENCY=$
```

## ▶️ Run Locally

### Start Backend

```bash
cd server
npm start
```

### Start Frontend

```bash
cd client
npm run dev
```

## 🌐 Deployment

* Frontend: Vercel
* Backend: Vercel

## 👨‍💻 Author

**Baikani Shiva**

GitHub: https://github.com/shiva6203

```
```
