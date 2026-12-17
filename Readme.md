 <div align="center">

<img src="Frontend\screenshots\banner.png" alt="E-Commerce Website Banner" width="100%"/>

<br/>

![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build_Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.x-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

<br/>

## 🎥 Project Demo

<p align="center">

Watch the complete working demonstration of the **E-Commerce Website** by clicking the button below.
<p><strong>🎥 Click the button below to watch the complete working demonstration of this Image Slider project.</strong></p>

<a href="https://drive.google.com/file/d/1r0iuneh4jRV4dC9Pvuh_gDJXP3S1zbeg/view?usp=sharing" target="_blank">

<img src="https://img.shields.io/badge/▶️%20Watch%20Project%20Demo-Click%20Here-red?style=for-the-badge&logo=googleplay&logoColor=white">

</a>

</p>

**A Modern, Responsive & Full-Stack E-Commerce Experience**

A complete online shopping application built with React, Node.js, Express.js and MongoDB Atlas. Explore product collections, browse categories, manage shopping carts and experience user authentication through a modern web interface.

<br/>

[🖼️ Screenshots](#-screenshots) &nbsp;·&nbsp; [🚀 Quick Start](#-quick-start) &nbsp;·&nbsp; [🏗️ Architecture](#️-architecture) &nbsp;·&nbsp; [📁 Project Structure](#-project-structure) &nbsp;·&nbsp; [📡 API Reference](#-backend-api-reference)

</div>

---

<p align="center">
  <img src="screenshots/00-demo-overview.png" alt="E-Commerce Website Overview" width="90%"/>
</p>

## 📖 Table of Contents

<details open>
<summary><b>Explore Documentation</b></summary>

- [📌 Overview](#-overview)
- [✨ Highlights](#-highlights)
- [🖼️ Screenshots](#️-screenshots)
- [🛠️ Technology Stack](#️-technology-stack)
- [🏗️ Architecture](#️-architecture)
- [📁 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🔐 Environment Variables](#-environment-variables)
- [⚛️ Frontend Features](#️-frontend-features)
- [🔑 Authentication System](#-authentication-system)
- [🛒 Shopping Cart System](#-shopping-cart-system)
- [📡 Backend API Reference](#-backend-api-reference)
- [🗄️ Database Structure](#️-database-structure)
- [🩺 Troubleshooting](#-troubleshooting)
- [❓ Frequently Asked Questions](#-frequently-asked-questions)
- [🗺️ Development Roadmap](#️-development-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👨‍💻 Author](#-author)

</details>

---

## 📌 Overview

**E-Commerce Website** is a full-stack online shopping platform developed to provide a structured and user-friendly shopping experience.

The application combines a React-based frontend with a Node.js and Express.js backend, connected to MongoDB Atlas for database management.

It includes product browsing, category management, shopping cart functionality, user registration, secure password hashing and JWT-based authentication.

### 🎯 Core Objectives

- Develop a modern online shopping interface.
- Create reusable React components.
- Connect frontend pages with backend REST APIs.
- Store product, category and user information in MongoDB.
- Implement user registration and login.
- Maintain user sessions using JWT verification.
- Manage shopping cart state using React Context API.
- Build a maintainable full-stack application structure.

---

## ✨ Highlights

<table>
<tr>
<td width="33%" valign="top">

### 🛍️ Product Browsing

Explore product collections, categories and product listings through organized pages.

</td>
<td width="33%" valign="top">

### 🛒 Smart Shopping Cart

Add products, update quantities, remove items and calculate cart totals.

</td>
<td width="33%" valign="top">

### 🔐 User Authentication

Register and log in using email and password with JWT-based authentication.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🗄️ Cloud Database

MongoDB Atlas integration for persistent application data.

</td>
<td width="33%" valign="top">

### ⚡ REST API

Express.js backend APIs for users, products and categories.

</td>
<td width="33%" valign="top">

### 💾 Persistent Data

Maintain shopping cart data and login sessions using browser Local Storage.

</td>
</tr>
</table>

### ⭐ Key Capabilities

| Feature | Implementation |
|---|---|
| User Registration | React + Express API |
| User Login | Email and password |
| Password Security | bcryptjs hashing |
| Authentication | JSON Web Token |
| Session Verification | Protected Profile API |
| Product Data | MongoDB + Mongoose |
| Category Data | MongoDB + Mongoose |
| Cart State | React Context API |
| Cart Persistence | Local Storage |
| UI Framework | Bootstrap + Custom CSS |

---

## 🖼️ Screenshots

> Add your actual screenshots to the `screenshots/` directory. The image filenames below are suggested placeholders.

<details open>
<summary><b>🏠 Home & Navigation</b></summary>
<br/>

<table>
<tr>
<td align="center" width="50%">
<img src="Frontend\screenshots\01-home.png" alt="Home Page"/>
<br/><sub><b>Home Page</b> — Main shopping interface</sub>
</td>
<td align="center" width="50%">
<img src="Frontend\screenshots\02-header.png" alt="Website Header"/>
<br/><sub><b>Header</b> — Navigation and account status</sub>
</td>
</tr>
</table>
</details>

<details open>
<summary><b>📦 Collections & Products</b></summary>
<br/>

<table>
<tr>
<td align="center" width="50%">
<img src="Frontend\screenshots\03-collection.png" alt="Collection Page"/>
<br/><sub><b>Collection Page</b> — Product categories</sub>
</td>
<td align="center" width="50%">
<img src="Frontend\screenshots\04-products.png" alt="Product Listing"/>
<br/><sub><b>Product Listing</b> — Product browsing</sub>
</td>
</tr>
</table>
</details>

<details open>
<summary><b>🛒 Shopping Cart</b></summary>
<br/>

<table>
<tr>
<td align="center" width="50%">
<img src="Frontend\screenshots\05-cart.png" alt="Shopping Cart"/>
<br/><sub><b>Shopping Cart</b> — Added products</sub>
</td>
<td align="center" width="50%">
<img src="Frontend\screenshots\06-cart-summary.png" alt="Cart Summary"/>
<br/><sub><b>Cart Summary</b> — Quantity and total</sub>
</td>
</tr>
</table>
</details>

<details open>
<summary><b>👤 Account & Authentication</b></summary>
<br/>

<table>
<tr>
<td align="center" width="50%">
<img src="Frontend\screenshots\07-account.png" alt="Account Page"/>
<br/><sub><b>Account Page</b> — Registration and login</sub>
</td>
<td align="center" width="50%">
<img src="Frontend\screenshots\08-profile.png" alt="User Profile"/>
<br/><sub><b>User Profile</b> — Authenticated account</sub>
</td>
</tr>
</table>
</details>

<details open>
<summary><b>⚙️ Admin & Database</b></summary>
<br/>

<table>
<tr>
<td align="center" width="50%">
<img src="Frontend\screenshots\09-admin.png" alt="Admin Product Page"/>
<br/><sub><b>Add Product</b> — Product management</sub>
</td>
<td align="center" width="50%">
<img src="Frontend\screenshots\10-mongodb.png" alt="MongoDB Atlas"/>
<br/><sub><b>MongoDB Atlas</b> — Database collections</sub>
</td>
</tr>
</table>
</details>

---

## 🛠️ Technology Stack

### Frontend Technologies

| Technology | Purpose |
|---|---|
| [React.js](https://react.dev/) | Component-based user interface |
| [Vite](https://vite.dev/) | Frontend development and build tool |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Application logic |
| [HTML5](https://developer.mozilla.org/en-US/docs/Web/HTML) | Page structure |
| [CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS) | Custom styling |
| [Bootstrap](https://getbootstrap.com/) | Responsive layouts |
| [React Router DOM](https://reactrouter.com/) | Client-side navigation |
| [React Icons](https://react-icons.github.io/react-icons/) | UI icons |
| [Axios](https://axios-http.com/) | HTTP requests |
| React Context API | Global cart state |

### Backend Technologies

| Technology | Purpose |
|---|---|
| [Node.js](https://nodejs.org/) | JavaScript runtime |
| [Express.js](https://expressjs.com/) | Backend web framework |
| [MongoDB Atlas](https://www.mongodb.com/atlas) | Cloud database |
| [Mongoose](https://mongoosejs.com/) | MongoDB object modeling |
| [bcryptjs](https://www.npmjs.com/package/bcryptjs) | Password hashing |
| [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) | JWT authentication |
| [dotenv](https://www.npmjs.com/package/dotenv) | Environment configuration |
| [CORS](https://www.npmjs.com/package/cors) | Cross-origin resource sharing |
| [Nodemon](https://nodemon.io/) | Automatic server restart |

---

## 🏗️ Architecture

The application follows a client-server architecture with a separate frontend, backend and database.

### System Architecture

```mermaid
flowchart TD
    U[User] --> F[React Frontend]
    F --> R[React Router]
    R --> P[Pages and Components]
    P --> C[Cart Context]
    P --> API[API Requests]
    API --> E[Express.js Server]
    E --> M[Authentication Middleware]
    E --> DBAPI[API Routes]
    M --> DBAPI
    DBAPI --> MOD[Mongoose Models]
    MOD --> DB[(MongoDB Atlas)]
    DB --> MOD
    MOD --> DBAPI
    DBAPI --> E
    E --> API
    API --> F
```

### Application Request Flow

1. User opens the React application.
2. React Router loads the requested page.
3. Components display products and categories.
4. Frontend sends API requests to Express.
5. Express processes incoming requests.
6. Mongoose communicates with MongoDB Atlas.
7. Database returns the requested information.
8. Frontend displays the response.

### Authentication Architecture

```mermaid
sequenceDiagram
    actor User
    participant Frontend as React Frontend
    participant Backend as Express Backend
    participant DB as MongoDB

    User->>Frontend: Enter Login Details
    Frontend->>Backend: POST /login
    Backend->>DB: Find User by Email
    DB-->>Backend: User Record
    Backend->>Backend: Verify Password with bcrypt
    Backend->>Backend: Generate JWT
    Backend-->>Frontend: Token and User Data
    Frontend->>Frontend: Save Token in Local Storage
    Frontend-->>User: Display Account

    User->>Frontend: Refresh Page
    Frontend->>Backend: GET /profile with JWT
    Backend->>Backend: Verify JWT
    Backend->>DB: Fetch User Profile
    DB-->>Backend: User Data
    Backend-->>Frontend: Verified Profile
    Frontend-->>User: Maintain Login Session
```

### Shopping Cart Architecture

```mermaid
flowchart TD
    A[Browse Products] --> B[Add to Cart]
    B --> C[Cart Context]
    C --> D[Update Cart State]
    D --> E[Update Header Count]
    D --> F[Save to Local Storage]
    F --> G[Open Cart Page]
    G --> H[Change Quantity]
    H --> I[Remove Product if Required]
    I --> J[Calculate Cart Total]
```

---

## 📁 Project Structure

```text
E-Commerce/
│
├── Backend/
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   └── User.js
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── Frontend/
│   │
│   ├── public/
│   │   └── images/
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   └── Footer.jsx
│   │   │
│   │   ├── context/
│   │   │   └── CartContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Account.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Collection.jsx
│   │   │   ├── Catalog.jsx
│   │   │   ├── Cartlayout.jsx
│   │   │   ├── Cart.jsx
│   │   │   ├── Sale.jsx
│   │   │   ├── Blog.jsx
│   │   │   └── AboutUs.jsx
│   │   │
│   │   ├── Admin/
│   │   │   └── pages/
│   │   │       └── Addproduct.jsx
│   │   │
│   │   ├── ui/
│   │   │   ├── Account.css
│   │   │   └── Header.css
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── screenshots/
│
├── .gitignore
├── README.md
└── LICENSE
```

> This is a representative structure. Add or adjust filenames to match the actual repository before publishing.

---

## 🚀 Quick Start

### Prerequisites

Make sure the following tools are installed:

| Requirement | Description |
|---|---|
| Node.js | JavaScript runtime |
| npm | Package manager |
| MongoDB Atlas | Cloud database account |
| Visual Studio Code | Recommended code editor |
| Git | Version control |

### 1. Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

```bash
cd E-Commerce
```

### 2. Install Backend Dependencies

```bash
cd Backend
npm install
```

### 3. Install Frontend Dependencies

Open another terminal:

```bash
cd Frontend
npm install
```

### 4. Configure Environment Variables

Create the backend `.env` file and configure your database connection and JWT secret.

See [Environment Variables](#-environment-variables).

### 5. Start Backend

```bash
cd Backend
npm run dev
```

Expected output:

```text
Server Running on port 5000
DB Connected
```

### 6. Start Frontend

Open a separate terminal:

```bash
cd Frontend
npm run dev
```

Open the URL displayed by Vite, usually:

```text
http://localhost:5173
```

<details>
<summary><b>📌 Development Commands</b></summary>

**Frontend**

```bash
npm run dev
npm run build
npm run preview
```

**Backend**

```bash
npm run dev
```

</details>

---

## 🔐 Environment Variables

Create a `.env` file inside the `Backend` directory.

```env
PORT=5000

MONGODB_URI=your_mongodb_atlas_connection_string

JWT_SECRET=your_strong_random_secret
```

### Variable Reference

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGODB_URI` | MongoDB Atlas connection string |
| `JWT_SECRET` | Secret used to sign and verify JWT tokens |

<blockquote>

<text color="danger" weight="semibold">Security Reminder</text>

- Never upload `.env` to GitHub.
- Never share database credentials.
- Use a strong, randomly generated JWT secret.
- Keep authentication tokens private.

</blockquote>

---

## ⚛️ Frontend Features

### 1. Navigation System

The Header component provides:

- Home navigation
- Collection navigation
- Catalog navigation
- Sale page
- Blog page
- About Us page
- Account access
- Wishlist link
- Currency selector
- Search interface
- Shopping cart count

### 2. Product & Category Pages

- Browse product categories.
- Display product information.
- Load category data from the backend.
- Organize products through collection pages.

### 3. Account Management

- Create a new account.
- Login using email and password.
- Display authenticated user information.
- Maintain session after refreshing.
- Logout from the account.

### 4. Admin Product Management

The application includes an Add Product page for product entry and management.

### 5. Cart Context

The Cart Context provides shared cart state across components.

- Add products.
- Update product quantities.
- Remove products.
- Calculate cart total.
- Update Header cart count.
- Persist cart data.

---

## 🔑 Authentication System

The authentication system uses bcryptjs and JSON Web Tokens.

### Registration Process

1. User enters name, email and password.
2. Frontend sends registration data to the backend.
3. Backend checks required fields and duplicate email.
4. Password is hashed using bcryptjs.
5. User information is stored in MongoDB.
6. Registration confirmation is returned.

### Login Process

1. User enters email and password.
2. Backend searches for the registered user.
3. bcryptjs verifies the password.
4. Backend generates a JWT token.
5. Frontend stores the token.
6. User profile is displayed.

### Persistent Login

- Token is stored in browser Local Storage.
- On refresh, frontend calls `/profile`.
- Backend verifies the JWT token.
- Valid tokens return the user profile.
- Invalid or expired tokens clear the saved session.

### Authentication API Summary

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Create a user account |
| POST | `/login` | Authenticate user |
| GET | `/profile` | Verify token and retrieve profile |

---

## 🛒 Shopping Cart System

The shopping cart is managed using React Context API.

### Main Operations

| Operation | Description |
|---|---|
| Add to Cart | Add a product |
| Increase Quantity | Increase selected product quantity |
| Decrease Quantity | Reduce selected product quantity |
| Remove Item | Remove product from cart |
| Cart Count | Display total cart item quantity |
| Cart Total | Calculate the total price |
| Persistence | Save cart state in Local Storage |

### Cart Workflow

```mermaid
flowchart TD
    A[Product Page] --> B[Add to Cart]
    B --> C[Cart Context]
    C --> D[Update Cart]
    D --> E[Update Header]
    D --> F[Local Storage]
    F --> G[Cart Page]
    G --> H[Quantity Management]
    H --> I[Cart Total]
```

---

## 📡 Backend API Reference

**Base URL**

```text
http://localhost:5000
```

### Authentication Routes

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/register` | Register new user | Public |
| POST | `/login` | User login | Public |
| GET | `/profile` | Fetch authenticated profile | Protected |

### Category Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/allcat` | Fetch all categories |

### Product Routes

| Method | Endpoint | Description |
|---|---|---|
| POST | `/addproduct` | Add a new product |
| GET | `/getproducts` | Fetch all products |

### Testing Route

| Method | Endpoint | Description |
|---|---|---|
| GET | `/test` | Check backend status |

### Example: Registration

**Request**

```http
POST /register
Content-Type: application/json
```

```json
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "test12345"
}
```

### Example: Login

**Request**

```http
POST /login
Content-Type: application/json
```

```json
{
  "email": "test@example.com",
  "password": "test12345"
}
```

### Example: Profile

**Request**

```http
GET /profile
Authorization: Bearer YOUR_JWT_TOKEN
```

The profile endpoint requires a valid JWT token.

---

## 🗄️ Database Structure

The project uses MongoDB Atlas with Mongoose.

**Database Name:** `ecommerce`

### User Model

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique user ID |
| `name` | String | User's name |
| `email` | String | User email |
| `password` | String | Hashed password |
| `createdAt` | Date | Account creation time |
| `updatedAt` | Date | Last update time |

### Category Model

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique category ID |
| `categoryname` | String | Category name |
| `img` | String | Category image |
| `description` | String | Category description |

### Product Model

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique product ID |
| `name` | String | Product name |
| `image` | String | Product image |
| `stock` | Number | Available stock |
| `price` | Number | Product price |
| `category` | ObjectId | Related category |
| `createdAt` | Date | Creation date |
| `updatedAt` | Date | Update date |

---

## 🩺 Troubleshooting

<details>
<summary><b>❌ MongoDB Connection Failed</b></summary>

- Check the MongoDB Atlas connection string.
- Verify database username and password.
- Check Atlas Network Access settings.
- Ensure the cluster is available.
- Verify the `.env` configuration.

</details>

<details>
<summary><b>❌ Backend Server Not Starting</b></summary>

- Run `npm install`.
- Check `server.js` for errors.
- Verify the `.env` file.
- Check whether port `5000` is already in use.
- Run the server using `npm run dev`.

</details>

<details>
<summary><b>❌ Frontend Cannot Connect to Backend</b></summary>

- Ensure backend is running.
- Check API URL configuration.
- Verify CORS middleware.
- Check browser console and Network tab.

</details>

<details>
<summary><b>❌ Login or Registration Failed</b></summary>

- Verify user email and password.
- Check MongoDB connectivity.
- Check duplicate email registration.
- Inspect the backend API response.

</details>

<details>
<summary><b>❌ Cart Data Not Updating</b></summary>

- Verify `CartProvider` wraps the App component.
- Check Cart Context functions.
- Inspect browser Local Storage.
- Verify Header uses `useCart()`.

</details>

<details>
<summary><b>❌ Product Image Not Displaying</b></summary>

- Verify image URL or path.
- Check image information in MongoDB.
- Inspect browser Network tab.
- Ensure image files exist in the correct folder.

</details>

---

## ❓ Frequently Asked Questions

<details>
<summary><b>1. Which technologies are used?</b></summary>

React, Vite, Bootstrap, Node.js, Express.js, MongoDB Atlas and Mongoose.

</details>

<details>
<summary><b>2. Is user authentication implemented?</b></summary>

Yes. The application supports registration, login, bcrypt password hashing and JWT authentication.

</details>

<details>
<summary><b>3. Does login persist after page refresh?</b></summary>

Yes. The frontend verifies the saved JWT through the backend `/profile` endpoint.

</details>

<details>
<summary><b>4. Where is cart information stored?</b></summary>

Cart information is managed using React Context API and persisted in browser Local Storage.

</details>

<details>
<summary><b>5. Which database is used?</b></summary>

MongoDB Atlas is used as the cloud database.

</details>

<details>
<summary><b>6. Can more products and categories be added?</b></summary>

Yes. The backend includes product and category APIs for application data management.

</details>

---

## 🗺️ Development Roadmap

### Completed

- [x] React frontend setup
- [x] Vite development environment
- [x] Responsive website navigation
- [x] Product collection pages
- [x] Category-based product browsing
- [x] MongoDB Atlas connection
- [x] Category API integration
- [x] Product API integration
- [x] Add Product page
- [x] User registration
- [x] User login
- [x] Password hashing
- [x] JWT authentication
- [x] Protected profile API
- [x] Persistent login verification
- [x] Header login status
- [x] Logout functionality
- [x] Shopping cart with Context API
- [x] Cart quantity management
- [x] Cart persistence

### Future Enhancements

- [ ] Checkout functionality
- [ ] Online payment integration
- [ ] Order management
- [ ] Order history
- [ ] Wishlist functionality
- [ ] Product reviews and ratings
- [ ] Advanced search and filters
- [ ] Shipping address management
- [ ] Email notifications
- [ ] Admin dashboard improvements

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Push your branch.
6. Open a Pull Request.

---

## 📄 License

This project is developed for educational and learning purposes.

Add the appropriate license file to the repository before publishing.

---

## 👨‍💻 Author

<div align="center">

### **Shabbir**

Full-Stack Web Development Project

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/)

[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shabbirhathiyari583@gmail.com)

<br/>

**Built with ❤️ using React, Node.js & MongoDB**

⭐ If you like this project, consider giving it a star!

</div>


<!-- THIS IS A README FILE -->

































<!-- AN I SHOW THE OUTPUT NOW............ -->