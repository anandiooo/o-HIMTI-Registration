# HIMTI Registration App

A web app for joining HIMTI. Applicants create an account, fill in their profile, and apply to a division. Admins review the applications.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router |
| Backend | Node.js, Express 5, Zod |
| Database | PostgreSQL, using `pg` with no ORM |
| Auth | JWT and bcrypt |
| Tests | Jest and Supertest |

## Getting started

You need Node.js 18 or newer and PostgreSQL 14 or newer.

**Backend** (port 5000)

```bash
cd backend
npm install
cp .env.example .env    # set DATABASE_URL, JWT_SECRET, and the admin login
npm run migrate
npm run seed
npm run dev
```

**Frontend** (port 5173)

```bash
cd frontend
npm install
npm run dev
```

To run the backend tests, use `npm test` in `backend/`.

## Documentation

- [Backend guide](backend/README.md)
- [Database schema](backend/DB_SCHEMA.md)
- Postman collection: `backend/postman_collection.json`

This is a fork of [CaydenEM/himti-registration-app](https://github.com/CaydenEM/himti-registration-app).
