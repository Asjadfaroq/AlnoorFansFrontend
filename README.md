<div align="center">

# Al Noor Fans — Frontend

**Live URL:** [https://alnoorfans.com/](https://alnoorfans.com/)

**Web app for [Al Noor Fans](https://alnoorfans.com/)** — customer storefront (catalog, cart, checkout, account) and admin dashboard for products, categories, orders, stock, banners, and messages.

<br />

[![Live Store](https://img.shields.io/badge/Store-alnoorfans.com-1a1a2e?style=for-the-badge&logo=google-chrome&logoColor=white)](https://alnoorfans.com/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)

<br />

<sub>Built with Vite · React Router · Redux Toolkit · MUI · Tailwind · Axios</sub>

</div>

---

## Overview

This app is the **Al Noor Fans** single-page frontend: public pages under a shared layout, auth flows (login, signup, password reset, email verification), and a protected **admin** area for managing the catalog and operations. It talks to the backend over REST using a configurable base URL (`VITE_BACKEND_DOMAIN_NAME`).

---

## Live application

| Resource | URL |
|----------|-----|
| **Production site** | [https://alnoorfans.com/](https://alnoorfans.com/) |
| **Author email** | [asjadfarooq22@gmail.com](mailto:asjadfarooq22@gmail.com) |

---

## Tech stack

| Layer | Technologies |
|-------|----------------|
| **Build** | Vite |
| **UI** | React 18, React Router, MUI, Tailwind CSS, Emotion, styled-components |
| **State** | Redux Toolkit, Redux Persist |
| **HTTP** | Axios, `fetch` |
| **Forms & validation** | Formik, Yup |
| **Charts & media** | Chart.js, Recharts, Framer Motion, Splide, react-slick |

---

## Routes (high level)

| Area | Examples |
|------|----------|
| **Storefront** | `/`, `/about`, `/contact`, `/products`, `/products/product/:id`, `/categories`, `/cart`, `/checkout`, `/term` |
| **Auth** | `/login`, `/signup`, `/forgotPass`, `/emailverification`, `/reset-password/:token`, … |
| **Admin** (role `admin`) | `/admin`, `/admin/dashboard`, `/admin/allproduct`, `/admin/orders`, `/admin/messages`, … |

SPA routing is configured for static hosting (e.g. Vercel rewrites to `/`).

---

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- Running [Al Noor Fans backend](https://alnoorfans.com/) (or local API) for full functionality

### Installation

```bash
git clone <your-repo-url>
cd AlnoorFansFrontend
npm install
```

### Environment variables

Create a `.env` in the project root (do not commit it). Vite exposes only variables prefixed with `VITE_`:

| Variable | Description |
|----------|-------------|
| `VITE_BACKEND_DOMAIN_NAME` | Backend origin **without** trailing slash (e.g. `https://api.example.com` or `http://localhost:3000`). Used as the base for `/api/...` calls. |

Example:

```bash
VITE_BACKEND_DOMAIN_NAME=https://your-api.example.com
```

### Run

```bash
# development
npm run dev

# production build
npm run build

# preview production build locally
npm run preview
```

---

## Project layout

```
src/
├── Api/              # API URL helpers
├── Admin/            # Admin pages and components
├── customer/         # Storefront pages, sections, components
├── redux/            # Store, slices (user, cart, products, …)
├── assets/           # Fonts, images
├── App.jsx           # Routes
└── main.jsx          # Entry
```

---

<div align="center">

## Author

**Asjad Farooq** — Full‑Stack Engineer

**Email:** [asjadfarooq22@gmail.com](mailto:asjadfarooq22@gmail.com)

[![Portfolio](https://img.shields.io/badge/Portfolio-asjadfarooq.netlify.app-000000?style=flat-square&logo=netlify)](https://asjadfarooq.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/asjadfarooqconnect)
[![Email](https://img.shields.io/badge/Email-asjadfarooq22@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:asjadfarooq22@gmail.com)

<br />

<sub>© 2024 Al Noor Fans frontend. All rights reserved.</sub>

</div>
