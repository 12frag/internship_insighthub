# InsightHub — Production-Ready Full-Stack Blog

A complete internship-ready blog platform built with React, Node.js, Express.js and MongoDB.

## Features
- Responsive mobile-first React interface
- JWT authentication and Admin/User role-based access control
- Admin create, edit, publish, draft and delete workflows
- SEO-friendly unique post slugs
- Search, category filtering, sorting and backend pagination
- Mongoose validation, Zod request validation and structured errors
- Helmet, CORS, rate limiting, HPP and MongoDB sanitization
- Layered routes/controllers/models/middleware architecture
- Production environment variables, health endpoint and graceful shutdown

## Folder structure
```
backend/src/{config,controllers,middleware,models,routes,utils}
frontend/src/{components,context,pages,services}
```

## Run locally
1. Install Node.js 20+ and MongoDB.
2. Copy `backend/.env.example` to `backend/.env`; set MongoDB, JWT and admin values.
3. Copy `frontend/.env.example` to `frontend/.env`.
4. Run:
```bash
npm install
npm run install:all
npm run dev
```
5. Seed admin and sample posts:
```bash
npm --prefix backend run seed
```
6. Open `http://localhost:5173`. API: `http://localhost:5000/api`.

## Production deployment
- Frontend: build with `npm --prefix frontend run build`; deploy `frontend/dist` to Vercel/Netlify.
- Backend: deploy `backend` to Render/Railway. Set `NODE_ENV=production`, `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL`.
- Database: MongoDB Atlas; allow only required network access and use a dedicated database user.
- Update `VITE_API_URL` to the deployed backend `/api` URL before building.

## API endpoints
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/posts` with `page`, `limit`, `search`, `category`, `tag`, `sort`
- `GET /api/posts/:slug`
- Admin: `POST /api/posts`, `PATCH /api/posts/:id`, `DELETE /api/posts/:id`, `GET /api/posts/admin/stats`
- `GET /api/categories`, `GET /api/health`

## Submission checklist
This project satisfies role-based access, secure CRUD, slug routing, middleware authorization, sanitization/validation, REST conventions, and modular scalability requirements.
