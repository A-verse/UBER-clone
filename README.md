Uber Clone – Full Stack Ride Booking Platform

A scalable full-stack Uber Clone built using Node.js, Express, MongoDB, Socket.io, React (Vite), and Tailwind CSS.

This project simulates real-world ride booking with real-time driver tracking, authentication, fare calculation, and role-based flows (User & Captain).


# 🚗 Uber-Clone

 └── vite.config.js




Role-based dashboards

Ride booking UI

Captain ride acceptance panel

Real-time location tracking

Protected routes

Responsive design (Tailwind)

🚀 Core Features 
👤 Authentication

Register / Login (User & Captain)

JWT-based auth

Password hashing using bcrypt

Token blacklisting on logout


🚕 Ride Flow


User requests ride

Fare calculated

Nearby captains notified (Socket.io)

Captain accepts ride

OTP verification


Ride starts

Ride completes

📍 Maps Integration

Address → Coordinates

Distance & duration calculation


Fare estimation based on vehicle type



Live tracking using WebSockets


🛠️ Tech Stack
Backend

Node.js

Express.js

MongoDB

Mongoose

JWT

bcrypt

Socket.io

Frontend

React (Vite)

Tailwind CSS

Context API

Axios

Socket.io Client

⚙️ Installation Guide
🔹 Backend Setup
cd Backend
npm install

Create .env file:

PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
GOOGLE_MAPS_API_KEY=your_maps_key

Start server:

npm start

🔹 Frontend Setup
cd frontend
npm install
npm run dev

🔐 Environment Variables
Variable	Description
MONGO_URI	MongoDB connection string
JWT_SECRET	JWT signing secret
GOOGLE_MAPS_API_KEY	Maps API key
PORT	Server port
