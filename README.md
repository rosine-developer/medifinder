# MedFinder

MedFinder lets people find, compare and reserve medicines at participating pharmacies in Rwanda. The React frontend calls an Express API backed by PostgreSQL.

## Local development

Follow the [backend setup](backend/README.md) to configure the database and start the API. In a second terminal, run `npm install` and `npm run dev` from `frontend/`. Vite forwards `/api` to port 4000.

## Vercel

Deploy the two directories as separate projects from the same repository.

- The Express project uses `backend/` as its root. Set `DATABASE_URL` in the backend's production environment to the pooled PostgreSQL connection. Use `DIRECT_URL` when running migrations. The install step generates Prisma Client.
- The Vite project uses `frontend/` as its root. Its [rewrites](frontend/vercel.json) forward `/api/*` to `https://searchmedicalbackend.vercel.app/api/*` and serve React routes from `index.html`. Browser requests and session cookies stay on the frontend domain.
- The production frontend is `https://searchmedical.vercel.app` and the API is `https://searchmedicalbackend.vercel.app`. The backend allows both origins for the frontend proxy and Swagger UI. Set `APP_BASE_URL` if the frontend domain changes and `CORS_ORIGIN` for any additional trusted origins.

Check [API health](https://searchmedicalbackend.vercel.app/api/health) and [health through the frontend](https://searchmedical.vercel.app/api/health). Both should return `{"status":"ok"}`. The [medicine catalog](https://searchmedical.vercel.app/api/catalog/medicines) also checks database access and should return JSON with an `items` array. Swagger UI is available at [the backend docs](https://searchmedicalbackend.vercel.app/api/docs/).
