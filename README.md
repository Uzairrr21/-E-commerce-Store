# E-commerce Store

A full-stack ecommerce application built with the MERN stack. The project includes a React frontend, an Express and MongoDB backend, JWT-based authentication, protected admin workflows, cart and checkout flows, order history, and a product management dashboard.

## Overview

The application is organized as two independently runnable parts:

- `backend/` exposes a REST API for products, users, and orders.
- `frontend/` provides the customer-facing shopping experience and the admin interface.

The backend is secured with Helmet, CORS restrictions, MongoDB input sanitization, request rate limiting, and route-level authorization checks. The frontend uses React Router, Bootstrap, and a shared context layer for auth and cart state.

## Key Capabilities

- Product browsing with featured product landing content.
- Shopping cart persistence in local storage.
- Checkout flow with shipping details and payment method selection.
- User registration, login, profile updates, and order history.
- Admin-only product management for create, edit, and delete operations.
- Order creation, order lookup, payment status updates, and delivery status updates.
- Backend health endpoint for operational checks.

## Technology Stack

**Frontend**

- React 18
- React Router v6
- Axios
- Bootstrap 5 and React Bootstrap

**Backend**

- Node.js
- Express
- MongoDB with Mongoose
- JSON Web Tokens for auth
- bcryptjs for password hashing
- Helmet, CORS, rate limiting, and MongoDB sanitization

## Repository Structure

```text
E-commerce-Store/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
└── README.md
```

## Backend Architecture

The backend is split into the usual Express layers:

- `server.js` wires middleware, routes, security controls, and the health endpoint.
- `config/db.js` connects to MongoDB using `MONGODB_URI`.
- `controllers/` contain business logic for products, users, and orders.
- `routes/` expose the HTTP API.
- `middleware/` handles authentication, admin authorization, 404s, and structured error responses.
- `models/` define the `User`, `Product`, and `Order` schemas.

### Backend Behavior

- Authentication is JWT-based and stored as a bearer token.
- Admin access is enforced on protected product and delivery endpoints.
- Failed login attempts are rate-limited and temporarily locked out.
- Product responses normalize stock into a `countInStock` field for frontend compatibility.
- Order creation validates items, shipping data, and product IDs before saving.

## Frontend Architecture

The frontend is a single-page app with shared app state and route protection.

- `src/context/AppContext.js` centralizes auth, cart, order, and request state.
- `src/App.js` defines routes for the storefront, checkout flow, profile pages, order pages, and admin pages.
- `Header` renders the user menu, cart badge, and admin entry point.
- `Checkout` calculates totals locally and submits orders to the backend.
- `AdminPanel` handles product management for admin users.

### Frontend Pages

- Home / featured products
- Cart
- Login and register
- Profile
- Order history
- Checkout
- Order confirmation
- Admin panel
- Product create and edit screens
- Not found page

## API Endpoints

All protected endpoints expect `Authorization: Bearer <token>`.

### Health

- `GET /api/health` - service and middleware health check.

### Products

- `GET /api/products` - list products with optional `keyword` and `pageNumber` query params.
- `GET /api/products/featured` - fetch featured products.
- `GET /api/products/:id` - fetch a single product.
- `POST /api/products` - create a product, admin only.
- `PUT /api/products/:id` - update a product, admin only.
- `DELETE /api/products/:id` - delete a product, admin only.

### Users

- `POST /api/users/login` - authenticate a user.
- `POST /api/users` - register a new user.
- `GET /api/users/profile` - get the current user profile.
- `PUT /api/users/profile` - update the current user profile.
- `POST /api/users/admin` - create an admin user, admin only.

### Orders

- `POST /api/orders` - create a new order.
- `GET /api/orders/myorders` - list the authenticated user’s orders.
- `GET /api/orders/:id` - fetch an order by ID.
- `GET /api/orders` - list all orders, admin only.
- `PUT /api/orders/:id/pay` - mark an order as paid.
- `PUT /api/orders/:id/deliver` - mark an order as delivered, admin only.

## Environment Variables

### Backend

Create `backend/.env` with:

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
FRONTEND_URL=http://localhost:3000
```

### Frontend

Create `frontend/.env` with:

```env
REACT_APP_API_URL=http://localhost:5000
```

## Local Development

### Prerequisites

- Node.js 18 or newer
- MongoDB instance or MongoDB Atlas connection string

### Install Dependencies

```bash
cd backend
npm install

cd ../frontend
npm install
```

### Run the Backend

```bash
cd backend
npm run server
```

For production-style execution:

```bash
cd backend
npm start
```

### Run the Frontend

```bash
cd frontend
npm start
```

The React app runs on `http://localhost:3000` by default, and the backend runs on `http://localhost:5000` unless `PORT` is changed.

## Available Scripts

### Backend

- `npm start` - start the API with Node.js.
- `npm run server` - start the API with Nodemon for development.

### Frontend

- `npm start` - start the React development server.
- `npm run build` - create a production build.
- `npm test` - run the React test runner.
- `npm run eject` - eject from Create React App.

## Security Notes

- Passwords are hashed with bcrypt before storage.
- JWTs are used for authenticated requests.
- The backend applies Helmet, CORS allow-listing, MongoDB query sanitization, and request limiting.
- Login and registration endpoints use additional rate limiting.
- Admin-only operations are enforced on the server, not just in the UI.

## Implementation Notes

- Product models support categories, featured flags, searchable text fields, and stock tracking.
- Checkout currently captures a payment method and order totals, but it does not integrate with an external payment processor.
- The frontend persists user and cart state to local storage for session continuity.
- The app is designed to work as a decoupled frontend and backend, so the frontend API base URL must match the backend deployment target.

## Deployment Considerations

- Set `FRONTEND_URL` to the deployed frontend origin so CORS continues to work.
- Set `REACT_APP_API_URL` to the deployed backend URL before building the frontend.
- Ensure `MONGODB_URI` and `JWT_SECRET` are configured in production.

## License

No explicit license file is included in this repository.
