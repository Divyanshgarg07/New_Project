# AI Campus Assistant

A natural-language campus assistant that answers questions about timetables,
attendance, events, placements, and notes — and automates common student tasks.

## Stack
- **Backend:** Node.js + Express (rule-based NLU, swappable for an LLM)
- **Frontend:** React + Vite
- **Data:** Mock JSON (swap for your college DB / ERP API in `server/data.js`)

## Run it (two terminals)

### 1. Backend
```bash
cd server
npm install
npm start
```
Runs on http://localhost:5000

### 2. Frontend
```bash
cd client
npm install
npm run dev
```
Runs on http://localhost:5173 (proxies `/api` calls to the backend)

Open http://localhost:5173 and start chatting — try:
- "What's my timetable today?"
- "Show my attendance in Computer Networks"
- "Any placement drives coming up?"
- "What events are happening this week?"
- "Show me notes for Data Structures"

## How it works
1. User types a question in the chat UI.
2. Frontend POSTs it to `POST /api/chat`.
3. `server/nlu.js` detects intent (timetable / attendance / events / placements / notes)
   using keyword matching, and extracts entities like subject or day.
4. `server/responder.js` builds a natural-language answer + structured data
   from `server/data.js`.
5. Frontend renders the text reply plus a rich card/table for the data.

## Extending this for a real campus (post-hackathon)
- **Real data:** replace the arrays in `server/data.js` with calls to your
  college's ERP/database (attendance systems, timetable APIs, etc).
- **Smarter NLU:** swap `detectIntent()` in `server/nlu.js` for an LLM call
  (see the commented example at the bottom of that file) to handle open-ended
  phrasing, follow-up questions, and multi-intent queries.
- **Authentication:** add login so attendance/timetable are personalized per student.
- **Task automation:** add write endpoints — e.g. "apply for this placement drive",
  "remind me before this deadline" — using the same intent-routing pattern.
- **Notifications:** push reminders for low attendance or upcoming deadlines.
- **Voice input:** add the Web Speech API to the frontend for voice queries.

## Project structure
```
campus-assistant/
├── server/
│   ├── index.js       # Express app, API routes
│   ├── nlu.js          # Intent detection
│   ├── responder.js    # Builds answers from data + intent
│   ├── data.js          # Mock campus data (swap for real sources)
│   └── package.json
└── client/
    ├── src/
    │   ├── App.jsx        # Chat UI + quick actions
    │   ├── ResultCard.jsx # Renders tables/cards for each data type
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── vite.config.js
    └── package.json
```
