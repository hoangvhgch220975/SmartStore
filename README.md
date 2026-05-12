# SmartStore

SmartStore is a full-stack e-commerce web application developed for the COMP1842 coursework. The system provides a shopping experience for customers and an administration panel for managing products, orders, users, and store content.

The project is built with the MEVN stack: MongoDB, Express.js, Vue.js, and Node.js.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [API Modules](#api-modules)
- [License](#license)

## Overview

SmartStore focuses on electronic devices, service packages, and product combos. It includes a client-facing storefront and a separate admin interface, both connected to a Node.js/Express backend and MongoDB database.

Key goals of the application:

- Provide a clear catalog browsing and product detail experience.
- Support cart, checkout, and order history workflows.
- Allow administrators to manage devices, packages, combos, users, and orders.
- Provide authentication and role-based access for customers and administrators.
- Include support services such as chatbot assistance, contact email, and image upload.

## Features

### Customer

- Browse devices, packages, and combos.
- Search products and view detailed product information.
- Add items to cart and complete checkout.
- View order history and order details.
- Register, log in, update profile, and change password.
- Contact the store and use the built-in chatbot assistant.

### Administrator

- View dashboard information and top-selling devices.
- Create, update, view, and manage devices.
- Create, update, view, and manage packages.
- Create, update, view, and manage combos.
- Manage users and view user information.
- Manage customer orders and inspect order details.
- Upload and serve product or profile images.

## Technology Stack

### Frontend

- Vue.js 2
- Vue Router
- Pinia
- Axios
- Bootstrap 5
- Semantic UI CSS
- Font Awesome
- Fuse.js

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token authentication
- BcryptJS
- Multer
- Nodemailer
- CORS
- Dotenv

## Project Structure

```text
COMP1842/
+-- client/                 # Vue.js frontend application
|   +-- public/             # Static public assets
|   +-- src/
|       +-- api/            # Frontend API service modules
|       +-- assets/         # Images, styles, and media
|       +-- components/     # Reusable Vue components
|       +-- pages/          # Client and admin pages
|       +-- router/         # Client and admin route definitions
+-- server/                 # Express.js backend application
|   +-- api/
|   |   +-- controllers/    # Request handlers
|   |   +-- middleware/     # Authentication and authorization middleware
|   |   +-- models/         # Mongoose models
|   |   +-- routes/         # API route definitions
|   +-- template/           # Email template files
|   +-- upload/             # Uploaded files served by the backend
|   +-- server.js           # Backend entry point
+-- LICENSE
+-- README.md
```

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- MongoDB database connection

### Installation

Clone the repository:

```bash
git clone https://github.com/hoangvhgch220975/SmartStore.git
cd SmartStore
```

Install backend dependencies:

```bash
cd server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### Configuration

The backend entry point is `server/server.js`. By default, the server uses:

- Backend port: `3333`
- Static upload path: `/uploads`
- API upload route prefix: `/api`

For a production-ready setup, store sensitive values such as database connection strings, JWT secrets, and email credentials in a `.env` file instead of hard-coding them in source code.

Example `.env` file for the backend:

```env
PORT=3333
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
MAIL_USER=your_email_address
MAIL_PASS=your_email_app_password
```

### Running the Application

Start the backend server:

```bash
cd server
npm start
```

Start the frontend development server in a separate terminal:

```bash
cd client
npm run serve
```

Default local URLs:

- Backend: `http://localhost:3333`
- Frontend: shown in the terminal after running `npm run serve`

## Available Scripts

### Client

```bash
npm run serve
npm run build
npm run lint
```

### Server

```bash
npm start
```

The server start script runs `nodemon server.js`.

## API Modules

The backend is organized around the following modules:

- Devices
- Packages
- Combos
- Users
- Cart
- Bills and orders
- Mail/contact service
- File upload

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.


