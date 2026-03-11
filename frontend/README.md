Uber Clone – Frontend

Modern React frontend for the Uber Clone application, built using React + Vite + Tailwind CSS, with real-time ride tracking powered by Socket.io.

⚡ Tech Stack

React (Vite)

Tailwind CSS

Context API

Axios

Socket.io Client

React Router DOM

📁 Project Structure
frontend/
 ├── public/
 ├── src/
 │    ├── components/   # Reusable UI components
 │    ├── pages/        # User & Captain pages
 │    ├── context/      # Global state management
 │    ├── utils/        # Helper functions (optional)
 │    ├── App.jsx
 │    └── main.jsx
 ├── index.html
 ├── vite.config.js
 └── package.json
🚀 Features
👤 Authentication Flow

User & Captain login/signup

JWT-based authentication

Protected routes

Auto redirect if not authenticated

🚕 Ride Flow (User Side)

Enter pickup & destination

Get fare estimate

Select vehicle type

Confirm ride

Live ride tracking

Ride completion screen

🧑‍✈️ Captain Flow

Login

Receive ride request (real-time)

Accept ride

Start ride

Complete ride

🔄 Real-Time Communication

Using Socket.io Client for:

Ride request broadcast

Ride acceptance

Ride status updates

Live tracking

🛠 Installation
cd frontend
npm install
npm run dev

App runs on:

http://localhost:5173
⚙️ Environment Variables

Create a .env file inside frontend/:

VITE_BASE_URL=http://localhost:5000

Access in code:

import.meta.env.VITE_BASE_URL
🔐 Authentication Handling

JWT stored in localStorage

Attached to requests via Axios interceptor

Redirect if token invalid

Logout clears token + socket disconnect

🎨 Styling

Built using Tailwind CSS

Responsive layout

Mobile-first design

Utility-based styling

Reusable component structure

🧠 Architecture Overview
Pages → Components → Context → API (Axios) → Backend
                     ↓
                  Socket.io

Context API manages global state

Axios handles REST API communication

Socket.io manages real-time updates

🧪 Future Improvements

Add Redux Toolkit for scalability

Add Skeleton loaders

Add Error boundary

Add Toast notifications

Add Dark mode

Add Map animations

Add Geolocation auto-detect

Add Performance optimization (memo, lazy loading)

🌍 Production Deployment

Build for production:

npm run build

Deploy to:

Vercel

Netlify

AWS Amplify