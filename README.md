# Grocery App (MERN)

Online grocery store with two parts:

| Folder | What it is | Default URL |
|---|---|---|
| `backend/` | Node.js + Express + MongoDB API | http://localhost:5000 |
| `frontend/` | React + Vite + Tailwind website | http://localhost:5173 |

## Requirements

- Node.js 18+ and npm
- MongoDB running locally on `mongodb://localhost:27017`

## 1. Backend

```bash
cd backend
cp .env.example .env     # first time only, then edit values if needed
npm install              # first time only
npm run dev
```

Backend starts on **http://localhost:5000** and prints `MongoDB conntected` when the database is ready.

## 2. Frontend

Open a second terminal:

```bash
cd frontend
cp .env.example .env     # first time only
npm install              # first time only
npm run dev
```

Open the URL Vite prints (usually **http://localhost:5173**; if that port is busy it uses 5174, 5175...).
The backend allows any `localhost` port, so any of them works.

## Logins

### User login (customer)

- Open the website, click **Login** in the navbar, then **Sign up**.
- Enter name, email and password to create an account. Use the same email and password to log in later.
- A user can browse products, add to cart, save an address and place orders.

### Admin login (seller)

- Open **http://localhost:5173/seller** (use your actual frontend port).
- **Email:** `admin@gmail.com`
- **Password:** `admin123`
- These come from `SELLER_EMAIL` and `SELLER_PASSWORD` in `backend/.env`. Change them there and restart the backend.
- Admin pages:
  - `/seller/add-product` - add a product with images
  - `/seller/product-list` - list products and change stock
  - `/seller/orders` - see all orders

## Payments

- **Cash On Delivery** works with no extra setup.
- **Online Payment** needs real Stripe test keys in `backend/.env` (`STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`). Test card: `4242 4242 4242 4242`.

## Product images

Product images are saved in `backend/upload/` and served at `/images/<filename>`.
Product pictures used by the seed data are in `frontend/src/assets/`.
