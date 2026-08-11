# GroMart — Grocery Store Inventory Management System

GroMart is a full-stack Grocery Store Inventory Management System designed to help small grocery and kirana store owners move from manual inventory tracking to a centralized digital workflow.

The system manages product information, inventory, sales, and operational alerts from both the admin and user sides.

## Overview

Many small grocery stores still rely on notebooks, spreadsheets, or manual processes to keep track of their products and sales. This makes it difficult to monitor stock levels, identify low-stock products, track sales, and maintain accurate records.

GroMart was designed as a practical software solution for grocery and kirana stores that want to automate these operations through a centralized digital platform.

## Key Features

### Admin Side

- Centralized product and inventory management
- Add, update, and manage products
- Monitor inventory and stock levels
- Low-stock and inventory alerts
- Monitor product sales
- Sales and inventory-related alerts
- Dashboard for operational monitoring
- Manage product availability and pricing
- Centralized access to product and store information

### User Side

- Browse available grocery products
- Search for products
- View product information
- Add products to cart
- Manage the shopping workflow
- Place orders
- User authentication

## System Highlights

- Dashboard-based inventory monitoring
- Automated alerts for important inventory and sales events
- Centralized product database
- Separate admin and user workflows
- Product and stock management
- Sales monitoring
- Shopping cart and ordering functionality
- Designed specifically with small grocery and kirana stores in mind
- Full-stack architecture connecting the frontend, backend, and database

## Target Users

GroMart is primarily designed for:

- Small grocery stores
- Kirana stores
- Local retail shops
- Store owners currently managing inventory manually

The goal is to provide these businesses with an accessible digital system for managing products, inventory, sales, and day-to-day store operations.

## Technology Stack

### Frontend

- React
- JavaScript
- HTML5
- CSS3
- Vite

### Backend

- Node.js
- Express.js
- REST APIs

### Database

- PostgreSQL

### Other Technologies & Tools

- Git
- GitHub
- Postman
- Cloudinary
- npm
- VS Code

The React frontend communicates with the Node.js/Express backend through REST APIs. The backend handles application logic, authentication, inventory operations, product management, sales-related operations, and database communication.

## How to Run the Project Locally

GroMart consists of two separate applications:

- `server` — Backend API
- `client` — React frontend

Both applications need to be running simultaneously.

### 1. Clone the Repository

```bash
git clone <repository-url>
cd GroMart
```

### 2. Start the Backend Server

Open a terminal in the project root and navigate to the server directory:
```bash
cd server
npm install
npm run dev
```
Keep this terminal running while using the application.

The backend should start successfully and establish the required API and database connections.


### 3. Start the Frontend

Open a new terminal while keeping the backend server running.

Navigate to the client directory:
```bash
cd client
```
Install the frontend dependencies:
```bash
npm install
```
Start the Vite development server:
```bash
npm run dev
```
Vite will display a local development URL in the terminal, usually:
```bash
http://localhost:5173/
```
Open the displayed URL in a web browser to access the GroMart application.


### Running the Project
```text
The complete workflow is:

Clone Repository
      ↓
Install Backend Dependencies
      ↓
Start Backend Server
      ↓
Verify API / Database Connection
      ↓
Open a New Terminal
      ↓
Install Frontend Dependencies
      ↓
Start Vite Development Server
      ↓
Open Frontend in Browser
```

### Terminal 1 — Backend
```bash
cd GroMart
cd server
npm install
npm run dev
```

### Terminal 2 - frontend
```bash
cd GroMart
cd client
npm install
npm run dev
```

### Environment Variables

GroMart uses environment variables for configuration.

Separate .env files are maintained for the frontend and backend:
```text
GroMart
│
├── client
│   └── .env
│
└── server
    └── .env
```
Make sure the required environment variables are configured before starting the application.

Typical configuration may include:

1. Database connection details
2. API configuration
3. Authentication secrets
4. Cloudinary configuration
5. Payment service configuration

Security: Never commit sensitive credentials such as database passwords, API keys, authentication secrets, Stripe keys, or Cloudinary credentials to the repository.

Development Notes

The frontend is built using React and Vite and is started with:
```bash
npm run dev
```
The backend is built using Node.js and Express and is started independently with:
```bash
npm run dev
```
During development, both applications must remain running simultaneously.

The backend provides the APIs required by the React frontend, while the frontend provides the user and admin interfaces for interacting with the system.

### Future Improvements

Potential future improvements include:

Advanced sales analytics
Inventory forecasting
Automated purchase recommendations
Advanced role-based access control
Invoice and billing improvements
Cloud deployment
Mobile-friendly store management
Detailed business intelligence dashboards
Automated stock replenishment suggestions
Project Goal

The primary goal of GroMart is to help small grocery and kirana stores transition from manual inventory and sales management to a centralized digital workflow.

By combining product management, inventory monitoring, sales tracking, alerts, and customer-facing shopping functionality, GroMart aims to make everyday grocery store operations more organized, efficient, and automated.

GroMart — A digital inventory and store management solution for modern grocery businesses.
