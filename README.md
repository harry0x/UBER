<h1 align="center">🚕 Uber Clone: Ride Booking App (MERN)</h1>

<p align="center">
  <strong>A full-stack ride booking app inspired by Uber, with separate flows for riders (users) and drivers (captains).</strong><br/>
  Built with React, Tailwind CSS and GSAP on the front end, and Node.js, Express and MongoDB on the back end.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=black" alt="GSAP" />
  <img src="https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Status-Work%20in%20progress-orange" alt="Work in progress" />
</p>

---

## ✨ Features

### 🔐 Auth for riders and captains
- Separate **sign up / login** for users (riders) and captains (drivers)
- Captain sign up also saves the **vehicle**: color, plate, capacity and type (car, motorcycle or auto)
- Passwords hashed with **bcrypt**, sessions with **JWT** (cookie or `Authorization` header)
- **Logout** puts the token on a blacklist that expires after 24 hours
- Request validation with **express-validator**
- **Protected routes** on the front end for the rider and captain home pages

### 🗺️ Ride booking flow (rider UI)
- "Find a trip" panel with pick-up and destination inputs
- Animated slide-up panels with **GSAP**: location search → choose a vehicle → confirm ride → looking for a driver → waiting for driver
- Vehicle options with price and arrival time, ride summary with fare and payment method

> **Status:** auth for both roles and the rider UI flow are done. The ride panels use sample data for now; live maps, fare calculation and real-time driver matching (Socket.io) are the next steps.

## 🛠 Tech Stack

| Part | Used |
|---|---|
| Front end | React 18, Vite 6, React Router 7, Context API |
| Styling and animation | Tailwind CSS 4, GSAP (`@gsap/react`), Remix Icon |
| HTTP | Axios |
| Back end | Node.js, Express 4 |
| Database | MongoDB + Mongoose (User, Captain, BlacklistToken) |
| Auth and validation | JWT, bcrypt, cookie-parser, express-validator |

## 📡 API Endpoints

| Method | Endpoint | Auth | What it does |
|---|---|---|---|
| `POST` | `/users/register` | – | Register a rider |
| `POST` | `/users/login` | – | Rider login |
| `GET` | `/users/profile` | Rider | Rider profile |
| `GET` | `/users/logout` | Rider | Rider logout |
| `POST` | `/captains/register` | – | Register a captain with vehicle details |
| `POST` | `/captains/login` | – | Captain login |
| `GET` | `/captains/profile` | Captain | Captain profile |
| `GET` | `/captains/logout` | Captain | Captain logout |

Full request and response examples: [`Backend/README.md`](Backend/README.md).

## 🗺️ Front-end Pages

| Route | Page |
|---|---|
| `/` | Start screen |
| `/login`, `/signup` | Rider auth |
| `/captain-login`, `/captain-signup` | Captain auth |
| `/home` | Rider home with the booking flow (protected) |
| `/captain-home` | Captain home (protected) |
| `/user/logout` | Rider logout |

## 📁 Project Structure

```
UBER/
├── Backend/
│   ├── server.js, app.js
│   ├── db/            # MongoDB connection
│   ├── models/        # user, captain, blacklistToken
│   ├── routes/        # user.routes, captain.routes
│   ├── controllers/
│   ├── services/
│   └── middlewares/   # auth (user and captain)
└── Frontend/
    └── src/
        ├── pages/       # Start, auth pages, Home, CaptainHome, protect wrappers
        ├── components/  # LocationSearchPanel, VehiclePanel, ConfirmRide, LookingForDriver, WaitingForDriver
        └── context/     # UserContext, CaptainContext
```

## 🚀 Run Locally

**Requirements:** Node.js 18+ and MongoDB.

### Back end

```bash
cd Backend
npm install
node server.js        # http://localhost:3000
```

`Backend/.env`:

| Variable | What it is |
|---|---|
| `PORT` | Server port (default `3000`) |
| `DB_CONNECT` | MongoDB connection string |
| `JWT_SECRET` | Secret for signing JWTs |

### Front end

```bash
cd Frontend
npm install
npm run dev
```

`Frontend/.env`:

| Variable | What it is |
|---|---|
| `VITE_BASE_URL` | Back-end URL, e.g. `http://localhost:3000` |

## 👤 Developer

**Hari Krishan** ([@harry0x](https://github.com/harry0x)), Full-Stack Developer
