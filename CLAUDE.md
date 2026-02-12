# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

A MERN-stack (MongoDB, Express, React, Node.js) implementation of the 2048 puzzle game with persistent high-score tracking. The application serves a vanilla JavaScript 2048 game and provides a REST API for leaderboard management.

## Repository Structure

```
2048-mern/
├── client/                    # Frontend application
│   ├── public/                # Static game files served directly
│   │   ├── index.html         # Main game HTML entry point
│   │   ├── scores.html        # Dedicated high scores page
│   │   ├── js/                # Vanilla JS game engine (ES5, prototype-based OOP)
│   │   │   ├── application.js         # Game bootstrap
│   │   │   ├── game_manager.js        # Core game logic & state
│   │   │   ├── grid.js                # 4x4 grid data structure
│   │   │   ├── tile.js                # Tile class
│   │   │   ├── html_actuator.js       # DOM rendering
│   │   │   ├── keyboard_input_manager.js  # Input handling (keyboard + touch)
│   │   │   ├── local_storage_manager.js   # localStorage + API score submission
│   │   │   └── *_polyfill.js          # Browser compatibility polyfills
│   │   └── style/             # SCSS/CSS styles + Clear Sans fonts
│   ├── src/                   # React source files
│   │   ├── index.js           # React entry point
│   │   ├── components/
│   │   │   ├── App.js         # Router setup with navigation (/game, /highscores, /)
│   │   │   └── HighScores.js  # Score leaderboard component (fetches from API)
│   │   └── App.test.js        # Test placeholder
│   └── package.json           # Client dependencies (React 18, CRA 5)
├── server/                    # Backend application
│   ├── server.js              # Express entry point, MongoDB connection, static serving
│   ├── models/
│   │   └── Score.js           # Mongoose schema: { name, score, date }
│   ├── routes/
│   │   └── scores.js          # REST endpoints: GET/POST /api/scores
│   ├── .env                   # Environment config (PORT, MONGO_URI)
│   └── package.json           # Server dependencies (Express 4, Mongoose 8)
├── package.json               # Root: proxy config + shared deps (axios, react-router-dom)
└── README.md                  # Project documentation (French)
```

## Architecture

**Dual frontend approach:** React Router handles app-level navigation while the actual 2048 game runs as vanilla JavaScript loaded in an iframe (`<iframe src="/game">`). This decouples the legacy game engine from the modern React layer.

**Data flow for scores:**
1. Game ends -> `local_storage_manager.js` calls `submitScore()` via fetch POST to `/api/scores`
2. Express route validates input, saves to MongoDB via Mongoose
3. `HighScores.js` React component fetches top 10 scores via GET `/api/scores`

**Static serving:** Express serves the built React app from `client/build/` and handles API routes at `/api/scores`.

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React 18.3, React Router 6, Axios  |
| Game       | Vanilla JavaScript (ES5, prototype-based) |
| Build      | Create React App (react-scripts 5)  |
| Backend    | Express 4.21, Node.js              |
| Database   | MongoDB via Mongoose 8.6            |
| Monitoring | Prometheus (express-prom-bundle)    |
| Dev tools  | nodemon                             |

## Common Commands

### Client

```bash
cd client
npm install          # Install dependencies
npm run start        # Dev server (port 3000, proxies API to :5000)
npm run build        # Production build to client/build/
npm test             # Run tests (Jest via react-scripts)
```

### Server

```bash
cd server
npm install          # Install dependencies
npm run start        # Production server (node server.js)
npm run dev          # Dev server with auto-reload (nodemon)
```

### Full Stack Development

```bash
# Terminal 1: Start server
cd server && npm run dev

# Terminal 2: Start client
cd client && npm start
```

The client proxies API requests to `http://localhost:5000` via the root `package.json` proxy setting.

## Environment Variables

Set in `server/.env`:

| Variable    | Description                    | Default                                        |
|-------------|--------------------------------|------------------------------------------------|
| `PORT`      | Server port                    | `5000`                                         |
| `MONGO_URI` | MongoDB connection string      | `mongodb://admin:secret@localhost:27017/admin`  |

## API Endpoints

| Method | Endpoint       | Description                        | Body                           |
|--------|----------------|------------------------------------|--------------------------------|
| GET    | `/api/scores`  | Top 10 scores (sorted desc)       | -                              |
| POST   | `/api/scores`  | Submit a new score                 | `{ name: string, score: number }` |

## Database Schema

**Score** (collection: `scores`):
- `name`: String, required, trimmed
- `score`: Number, required, min 0
- `date`: Date, defaults to now

## Code Conventions

### Game Engine (client/public/js/)
- **ES5 prototype-based OOP** — do not convert to ES6 classes
- **2-space indentation** (per CONTRIBUTING.md)
- Event-driven architecture with pub/sub pattern in `KeyboardInputManager`
- DOM manipulation via `querySelector`
- No module system — scripts loaded via `<script>` tags in order

### React Code (client/src/)
- Functional components with hooks (`useState`, `useEffect`)
- React Router v6 for routing
- Axios for HTTP requests
- ESLint extends `react-app` and `react-app/jest`

### Server Code (server/)
- CommonJS modules (`require`/`module.exports`)
- Express Router for route organization
- Async/await for database operations
- MongoDB connection with automatic retry every 10 seconds

## Testing

Testing is minimal in this project:
- **Client:** Jest + React Testing Library available but only boilerplate test exists (`App.test.js`)
- **Server:** No test suite — `npm test` outputs an error placeholder
- Run client tests: `cd client && npm test`

## Key Files to Know

| File | Purpose |
|------|---------|
| `server/server.js` | Express app setup, MongoDB connection, static file serving |
| `server/routes/scores.js` | Score API logic and validation |
| `server/models/Score.js` | Mongoose schema definition |
| `client/src/components/App.js` | React routing and navigation |
| `client/src/components/HighScores.js` | Leaderboard UI component |
| `client/public/js/game_manager.js` | Core game logic (move, merge, win/lose) |
| `client/public/js/local_storage_manager.js` | Game persistence + score API submission |
| `client/public/js/html_actuator.js` | Game DOM rendering |
| `client/public/index.html` | Game HTML entry point |

## Important Notes

- The game engine in `client/public/js/` is adapted from the original open-source 2048. Be conservative with changes to core game logic.
- SCSS source is in `client/public/style/main.scss` — edit SCSS, not the compiled `main.css`.
- The server includes Prometheus metrics middleware (excludes static asset routes).
- MongoDB connection has a 5-second timeout and retries every 10 seconds on failure.
- No authentication — score submission is anonymous (name provided by client).
- The `.env` file is committed to the repo with development credentials; do not add production secrets to it.
