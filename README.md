# QuickNotes Pro

A minimal full-stack **MERN** starter project used as a lab-exam baseline. Students extend this project by adding Create/Update/Delete APIs, search, filtering, pagination, forms, and routing.

```
quicknotes-pro/
├── server/   # Node.js + Express + MongoDB (port 5000)
└── client/   # React + Material UI      (port 3000)
```

---

## Prerequisites

- **Node.js** >= 16
- **MongoDB** running locally at `mongodb://127.0.0.1:27017`
  - macOS (Homebrew): `brew services start mongodb-community`
  - Or use Docker: `docker run -d -p 27017:27017 --name mongo mongo:7`

---

## Backend (`/server`)

### Install & Run

```bash
cd server
npm install
npm start
```

The server will:
- Connect to `mongodb://127.0.0.1:27017/quicknotes`
- Seed 3 sample notes (only if the collection is empty)
- Listen on `http://localhost:5000`

### Endpoints

| Method | Path          | Description                                           |
| ------ | ------------- | ----------------------------------------------------- |
| GET    | `/health`     | Returns `"OK"`                                        |
| GET    | `/api/notes`  | Returns all notes sorted by `createdAt` (newest first) |

### Data Model — `Note`

| Field       | Type   | Notes                                |
| ----------- | ------ | ------------------------------------ |
| `title`     | String | required, trimmed                    |
| `content`   | String | required, trimmed                    |
| `category`  | String | optional, defaults to `""`           |
| `createdAt` | Date   | defaults to current timestamp        |

---

## Frontend (`/client`)

### Install & Run

```bash
cd client
npm install
npm start
```

The React dev server runs on `http://localhost:3000` and fetches notes from the backend via `fetch()`.

### Structure

```
client/
├── public/index.html
└── src/
    ├── index.js
    ├── App.js                    # useState + useEffect, renders NotesTable
    ├── api.js                    # fetchNotes()
    └── components/
        └── NotesTable.jsx        # MUI table of notes
```

---

## What NOT to implement (reserved for students)

- POST / PUT / DELETE endpoints
- Search, filter, or pagination
- Forms or routing (react-router)

---

## Quick smoke test

With both servers running:

```bash
curl http://localhost:5000/health           # OK
curl http://localhost:5000/api/notes        # JSON array of notes
open http://localhost:3000                  # Table of notes in browser
```
