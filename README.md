# Node.js Basic API

A lightweight Node.js + Express API featuring a root endpoint, runtime info endpoint, and a `/health` check endpoint.

## Video tutorial (Urdu/Hindi)

- [Node.js Dockerfile in 7 lines](https://youtu.be/Vlc7FGKyPlk) on the Rasa CloudOps YouTube channel
- [Full Docker playlist](https://www.youtube.com/playlist?list=PLTVmyyjIguXI)

## Endpoints

- `GET /` — Welcome message and available routes
- `GET /health` — Service health status, uptime, and timestamp
- `GET /api/info` — Application and Node.js runtime details

## Run Locally

```bash
npm install
npm start
```

The server listens on `http://localhost:3000` (or the `PORT` environment variable).
