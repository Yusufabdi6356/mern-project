# Finance Tracker (MERN)

Keep track of your income and expenses and see where your money goes every month. A full-stack app with a secured REST API and a React dashboard.

## Features

- **Accounts:** register and log in with JWT authentication, and a profile with an uploaded picture (Cloudinary).
- **Transactions:** add, edit and delete income and expense entries, each with a category.
- **Categories:** create and manage your own categories.
- **Dashboard:** an overview of totals plus a monthly summary of income against spending.
- **Admin area:** admin-only routes and pages for managing the app.
- **API docs:** interactive Swagger documentation at `/docs`.

## Tech stack

| Part | Built with |
|---|---|
| Backend | Node.js, Express, MongoDB (Mongoose), JWT, Zod validation, Cloudinary uploads, Swagger |
| Frontend | React, Vite, React Router, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, Axios |

## API overview

| Route group | Examples |
|---|---|
| `/auth` | `POST /register`, `POST /login`, `GET /profile` |
| `/transactions` | list, create, `PUT /:id`, `DELETE /:id`, `GET /overview`, `GET /monthly-summary` |
| `/categories` | list, create, update, delete |
| `/upload` | `POST /profile-picture` |
| `/admin` | admin-only routes |
| `/docs` | Swagger UI |

## Project structure

```
backend/   controllers, middlewares, models (User, Transaction, Category), routes, schemas, utils
frontend/  src/pages: auth, dashboard, transactions, categories, profile, admin
```

## Getting started

Copy `backend/.env.example` to `backend/.env` and fill in `MONGO_URI`, `JWT_SECRET` and the Cloudinary keys, then:

```bash
npm install
npm run install-all
npm run dev
```

The frontend runs on http://localhost:5173 and the API on http://localhost:3000 (Swagger at http://localhost:3000/docs).
