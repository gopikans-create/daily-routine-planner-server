# Daylight JSON Server

This is the lightweight JSON Server backend for the planner.

## Start
```bash
npm install
npm start
```

JSON Server runs at `http://localhost:5000`.

## Endpoints
- `GET /tasks`
- `POST /tasks`
- `PATCH /tasks/:id`
- `DELETE /tasks/:id`
- `GET /habits`
- `POST /habits`
- `PATCH /habits/:id`
- `DELETE /habits/:id`

The frontend Vite development server proxies `/api/*` requests to this server.
