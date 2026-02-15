# openGPT 🚀

A lightweight full‑stack chat app that uses the OpenAI API. The project includes a Node + Express + MongoDB backend and a Vite + React frontend. It stores chat threads and messages in MongoDB and forwards user messages to OpenAI for assistant replies.

---

## Tech stack 🔧

- Backend: `Node.js`, `Express`, `Mongoose` (MongoDB)
- Frontend: `React` + `Vite`
- OpenAI for assistant replies (see `utils/openai.js`)

---

## Features ✅

- Persistent chat **threads** stored in MongoDB
- Conversation history per thread (`Thread` model)
- OpenAI-powered assistant replies
- Simple REST API for threads & messages

---

## Quick start (local) — 2 minutes ✨

1. Install dependencies

```bash
# backend
cd Backend && npm install

# frontend
cd ../Frontend && npm install
```

2. Create a `.env` in `Backend/` with the following keys:

```env
MONGODB_URI=your_mongodb_connection_string
OPENAI_API_KEY=sk-...
```

> Note: backend server listens on port `8080` (hard-coded in `server.js`).

3. Run the app

```bash
# start backend (from Backend/)
npm start

# start frontend (from Frontend/)
npm run dev
```

Open the frontend at the Vite URL (usually `http://localhost:5173`).

---

## API — endpoints (`/api`) 🔗

- GET `/api/thread` — list all threads
- GET `/api/thread/:threadId` — get messages for a thread
- DELETE `/api/thread/:threadId` — delete a thread
- POST `/api/chat` — send message and receive assistant reply
  - body: `{ "threadId": "<id>", "message": "<text>" }`
  - response: `{ "reply": "<assistant text>" }`
- POST `/api/test` — sample thread create (dev)

Example curl to send a message:

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"threadId":"thread-1","message":"Hello"}'
```

---

## Database schema (summary)

Model: `Thread` (see `Backend/models/Thread.js`)

- `threadId` (unique)
- `title`
- `messages`: array of `{ role: "user" | "assistant", content, timestamp }`
- `createdAt`, `updatedAt`

---

## Configuration & customization ⚙️

- OpenAI model used in `Backend/utils/openai.js` — change `model` if needed (`gpt-4o-mini` by default).
- MongoDB connection via `MONGODB_URI` in `Backend/.env`.
- Backend port is `8080` (change in `server.js` if required).

---

## Troubleshooting & tips 🛠️

- "Failed to connect to database": check `MONGODB_URI` and network/Atlas whitelist.
- Missing OpenAI replies: ensure `OPENAI_API_KEY` is valid and has quota.
- Frontend doesn't load: run `npm run dev` in `Frontend/` and check console for Vite port.

---

## Scripts

- Backend: `npm start` (runs `node server.js`)
- Frontend: `npm run dev`, `npm run build`, `npm run preview`

---

## Contributing

- Create issues or PRs. Keep changes small and add notes about the behavior you changed.

---

## 🧑‍💻 Author

**[MD Atif Alam](https://www.linkedin.com/in/atifx17/)**  
Full Stack Developer | MERN | AI Integration Enthusiast  
[LinkedIn](https://www.linkedin.com/in/atifx17/) • [GitHub](https://github.com/atifx17)

## 💡 Future Enhancements

🧠 Voice-chat

☁️ Cloud sync with MongoDB

🔒 User login/authentication
