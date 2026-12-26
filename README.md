<div align="center">

# 🛒 MERN E-commerce Store

**A full-stack watch and clock store with a customer storefront, admin panel and Braintree sandbox checkout**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)
![Braintree](https://img.shields.io/badge/Payments-Braintree_Sandbox-0070BA)

![Home page](docs/screenshots/home.png)

</div>

## ✨ Features

| 🛍️ Shoppers | 🧑‍💼 Admins |
|---|---|
| Browse with "load more" pagination | Create, edit and delete categories |
| Filter by category and price | Create, edit and delete products with photos |
| Keyword search | View all orders |
| Product details with similar items | Update order status |
| Cart that survives page refresh | Role-protected dashboard |
| Card / PayPal checkout (sandbox) | |
| Profile and order history | |
| Password reset with a security question | |

## 📸 Screenshots

| Catalogue and filters | Product details |
|---|---|
| ![Catalogue](docs/screenshots/catalogue.png) | ![Product](docs/screenshots/product.png) |
| **Cart** | **Admin: categories** |
| ![Cart](docs/screenshots/cart.png) | ![Admin](docs/screenshots/admin.png) |
| **Login** | **Register** |
| ![Login](docs/screenshots/login.png) | ![Register](docs/screenshots/register.png) |

<sub>Captured from the production build with demo data.</sub>

## 🏗️ Architecture

![Architecture](docs/architecture.png)

## 🔄 Key workflows

### Login and protected routes

```mermaid
sequenceDiagram
    actor U as User
    participant R as React
    participant A as Express
    participant D as MongoDB
    U->>R: Email and password
    R->>A: POST /auth/login
    A->>D: Find user
    A->>A: Compare bcrypt hash
    A-->>R: JWT (7 days) and profile
    R->>A: Request with Authorization header
    A->>A: Verify JWT, check role for admin routes
    A-->>R: Protected data
```

### Checkout

```mermaid
sequenceDiagram
    actor U as Shopper
    participant R as React
    participant A as Express
    participant B as Braintree
    participant D as MongoDB
    R->>A: GET /product/braintree/token
    A->>B: Generate client token
    A-->>R: Token
    U->>R: Enter payment details
    R->>B: Tokenise card or PayPal
    B-->>R: Payment nonce
    R->>A: Nonce and cart
    A->>D: Look up current prices
    A->>B: Charge the server-calculated total
    B-->>A: Result
    A->>D: Save order
    A-->>R: Success
```

## 🗄️ Data model

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER }o--o{ PRODUCT : contains
    CATEGORY ||--o{ PRODUCT : groups
    USER {
        string name
        string email UK
        string password "bcrypt hash"
        number role "1 = admin"
    }
    PRODUCT {
        string name
        string slug
        number price
        number quantity
        buffer photo
    }
    CATEGORY {
        string name
        string slug
    }
    ORDER {
        object payment
        string status
        date createdAt
    }
```

## 🔌 API reference

Base path: `/api/v1`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register`, `/auth/login` | Public | Sign up, sign in |
| POST | `/auth/forgot-password` | Public | Reset password |
| PUT | `/auth/profile` | User | Update profile |
| GET | `/auth/orders` | User | Own orders |
| GET | `/auth/all-orders` | Admin | All orders |
| PUT | `/auth/order-status/:orderId` | Admin | Update status |
| GET | `/category/get-category`, `/category/single-category/:slug` | Public | Read categories |
| POST / PUT / DELETE | `/category/create-category`, `update-category/:id`, `delete-category/:id` | Admin | Manage categories |
| GET | `/product/get-product`, `get-product/:slug`, `product-list/:page` | Public | Read products |
| GET | `/product/search/:keyword`, `related-product/:pid/:cid`, `product-category/:slug` | Public | Discover products |
| GET | `/product/product-photo/:pid`, `product-count` | Public | Photos and count |
| POST | `/product/product-filters` | Public | Filter products |
| POST / PUT / DELETE | `/product/create-product`, `update-product/:pid`, `delete-product/:pid` | Admin | Manage products |
| GET | `/product/braintree/token` | Public | Payment client token |
| POST | `/product/braintree/payment` | User | Checkout |

## 🚀 Getting started

**Prerequisites:** Node.js 18+, a MongoDB database and a free Braintree sandbox account.

```bash
git clone https://github.com/BhaveshRawat/Ecommerce_MERN_Website.git
cd Ecommerce_MERN_Website
npm install
cp .env.example .env   # then fill in your values
npm start
```

Open **http://localhost:8080**. To create an admin, register a user and set its `role` field to `1` in MongoDB.

## 📂 Project structure

```text
├── server.js        # Express entry point
├── config/          # Database connection
├── controllers/     # Business logic
├── routes/          # API routes
├── middlewares/     # JWT and admin checks
├── models/          # Mongoose schemas
├── helpers/         # Password hashing
├── client/src/      # React source
└── client/build/    # Production build served by Express
```

## 🛣️ Roadmap

- [ ] Restore the React project manifest for local frontend development
- [ ] Request validation and rate limiting
- [ ] Email-based password reset
- [ ] Stock updates on purchase
- [ ] Automated tests and CI
- [ ] Docker and cloud deployment

## 🙏 Credits

Project scaffold credited to **Techinfoyt** (see `package.json`).

## 👨‍💻 Maintainer

**Bhavesh Rawat** · [GitHub](https://github.com/BhaveshRawat)
