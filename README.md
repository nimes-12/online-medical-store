# Online Medical Store

A full-stack online medical store built with React + Vite, Express, Firebase Auth, Firestore, and Firebase Storage.

## Project Structure

```text
client/  React frontend
server/  Express backend API
```

## Features

- Firebase Email/Password authentication with backend JWT verification
- Medicine catalog, search, category filtering, and product details
- Cart, checkout, simulated payment, delivery fee calculation, and order history
- Prescription upload to Firebase Storage through the backend
- Admin dashboard for adding, updating, deleting, and monitoring low-stock medicines
- Toast notifications and responsive UI

## Firebase Setup

Create a Firebase project and enable:

- Authentication: Email/Password
- Firestore Database
- Storage

Firestore collections used by the app:

- `users`
- `medicines`
- `orders`
- `prescriptions`

Example medicine document:

```json
{
  "name": "Paracetamol",
  "price": 100,
  "stock": 50,
  "category": "Pain Relief",
  "description": "Pain and fever relief",
  "requiresPrescription": false,
  "imageUrl": ""
}
```

## Local Setup

Copy the env examples:

```bash
cp client/.env.example client/.env
cp server/.env.example server/.env
```

Install dependencies if needed:

```bash
cd client
npm install
cd ../server
npm install
```

Run the backend:

```bash
cd server
npm run dev
```

Run the frontend:

```bash
cd client
npm run dev
```

## Admin Access

Admin-only medicine routes accept either:

- Firebase custom claim: `admin: true`
- Firestore user profile: `users/{uid}` with `"role": "admin"`

## Team Module Division

1. Authentication & User Management
2. Medicine Catalog & Search
3. Prescription Upload
4. Cart & Order System
5. Payment & Delivery Simulation
6. Admin Dashboard & Inventory
