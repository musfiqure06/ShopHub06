🛍️ ShopHub — Modern Full-Stack E-commerce Platform

A production-ready, scalable, and feature-rich e-commerce platform built with React, TypeScript, Vite, and modern web technologies. Designed for performance, security, and real-world usability.

🚀 Live Demo: (Add your link here)
📦 Repository: (Add repo link)

✨ Highlights

⚡ Fast & modern UI (React 19 + Vite)

🛒 Full shopping experience (Cart, Wishlist, Checkout)

🔐 Secure authentication & role-based access

📊 Admin dashboard with analytics

💳 Payment integration ready (Stripe + COD)

📱 Fully responsive & mobile-friendly

🎨 Clean, scalable, production-ready architecture

🧑‍💻 User Features

🔐 User Registration & Login

🔎 Product Search, Filters & Categories

📄 Product Details Page

🛒 Persistent Shopping Cart

❤️ Wishlist System

🧾 Multi-Step Checkout

📦 Order Tracking

👤 Profile & Account Management

📜 Order History

🛠️ Admin Dashboard Features

🧑‍💼 Secure Admin Panel

📦 Product CRUD Management

🗂️ Category Management

📊 Sales Analytics & Charts

📬 Order Management

👥 User Management

📈 Real-Time Stats

📉 Stock & Inventory Control

💳 Payment & Order System

💳 Stripe Integration (Ready)

🚚 Cash on Delivery

🧾 Invoice Generation

🎟️ Coupon & Discount Support

✅ Payment Verification

📩 Order Confirmation

📣 Marketing & Tracking

📌 Facebook Pixel

📊 Google Tag Manager

📈 Event Tracking

📉 Conversion Monitoring

🔐 Security Features

🔑 JWT Authentication (Simulated)

🛡️ Role-Based Access Control

🚧 Protected Routes

🧪 Input Validation

🔒 Secure Environment Variables

🧱 Tech Stack
Category	Tech
Frontend	React 19, TypeScript
Bundler	Vite
Styling	Tailwind CSS 4
Routing	React Router DOM 7
Animations	Framer Motion
Icons	Lucide React
Charts	Recharts
State	React Context API
Storage	LocalStorage (MongoDB ready)
📁 Project Structure
src/
├── components/
│   ├── admin/
│   ├── cart/
│   ├── checkout/
│   ├── layout/
│   ├── products/
│   └── ui/
├── contexts/
├── lib/
├── pages/
├── App.tsx
├── main.tsx
└── index.css

🚀 Getting Started
📌 Prerequisites

Node.js 18+

npm or yarn

📥 Installation
git clone <repository-url>
cd shophub
npm install
npm run dev

🔑 Demo Credentials
👤 User
Email: user@shop.com
Password: user123

🛡️ Admin
Email: admin@shop.com
Password: admin123

🎟️ Available Coupons
Code	Discount
SAVE10	10% off
FLAT20	$20 off
WELCOME15	15% off
⚙️ Environment Setup

Create .env in root:

VITE_API_URL=http://localhost:5000/api
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
VITE_GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
VITE_FACEBOOK_PIXEL_ID=xxxxx
VITE_GA_MEASUREMENT_ID=G-xxxxx

🏗️ Build for Production
npm run build


Output will appear in dist/.

🌍 Deployment Options
▲ Vercel
npm install -g vercel
vercel

🚄 Railway

Connect GitHub

Configure build

Deploy

📡 API Endpoints Overview
Auth
POST /api/auth/register
POST /api/auth/login
GET  /api/auth/me
POST /api/auth/logout

Products
GET /api/products
POST /api/products (Admin)

Orders
GET /api/orders
POST /api/orders

🎨 Customization Guide

🎨 Edit Tailwind colors in tailwind.config.js

📄 Add pages in src/pages/

🧭 Add routes in App.tsx

📱 Responsive Design

Mobile-first

Tablet & Desktop optimized

Touch-friendly UI

📜 License

MIT License — Free for personal & commercial use.

🤝 Contributing

Fork repo

Create a branch

Commit changes

Push

Open PR

🙏 Credits

React

Tailwind CSS

Lucide Icons

Recharts

❤️ Built With Passion by Musfiqure Rahman

If you like this project, ⭐ star it — it motivates future updates!
