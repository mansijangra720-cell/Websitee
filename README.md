# Trace – A Student Guide to Forensic Science

Trace is a full-stack web app that teaches the basics of forensic science. Explore six pieces of crime scene evidence, read about the branches of forensics, and take a quiz. Quiz answers are checked by the server, and scores are saved to a leaderboard.

## Features
- Interactive crime scene board with six evidence markers
- Branches of forensic science and the steps from scene to courtroom
- 5-question quiz. The answers stay on the server, so they cannot be read in the browser
- Leaderboard with the top 5 scores
- Responsive design for phone, tablet and laptop

## Tech used
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js and Express
- **Storage:** JSON files (`data.json` for content, `scores.json` for scores)

## Project structure
```
trace-fullstack/
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── data.json
│   └── scores.json
└── README.md
```

## How to run
You need Node.js (version 18 or newer).

1. Open a terminal in the `backend` folder:
   ```
   cd backend
   ```
2. Install the packages:
   ```
   npm install
   ```
3. Start the server:
   ```
   npm start
   ```
4. Open **http://localhost:3000** in your browser.

The backend also serves the frontend, so you do not need to run anything else.

## API
| Method | Route | What it does |
|--------|-------|--------------|
| GET | `/api/evidence` | Returns all evidence items |
| GET | `/api/questions` | Returns quiz questions (no answers) |
| POST | `/api/quiz/check` | Checks one answer. Body: `{ "id": 1, "choice": 0 }` |
| GET | `/api/scores` | Returns the top 5 scores |
| POST | `/api/scores` | Saves a score. Body: `{ "name": "Mansi", "score": 4 }` |

## Author
Made by Mansi, B.Sc. (Hons.) Forensic Science student.
