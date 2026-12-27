# Node.js Homework 01 — Express

A minimal Express HTTP API for notes, without a database.

## Setup

1. Install dependencies: `npm install`.
2. Create a local `.env` file from `.env.example`.
3. Start the server: `npm run dev` (development) or `npm start`.

By default the API runs at http://localhost:3000.

## Routes

| Method | Path | Status |
| --- | --- | --- |
| GET | /notes | 200 |
| GET | /notes/:noteId | 200 |
| GET | /test-error | 500 (intentional error) |
| Any | Unknown route | 404 |

## Lint

`npm run lint`

## Deployment

Deploy the `01-express` branch to Render as a Node web service.
Build command: `npm ci`. Start command: `npm start`.
The server uses the `PORT` environment variable.
