# 🔬 Science Explorer

An interactive science learning app for elementary school children (Grades 1–5), built around NCERT science topics. Kids explore diagrams, hear magical first-person stories ("I am a tiny seed..."), chat with **Curio the owl**, and answer fun, adaptive quiz questions.

Kids explore science topics through stories, chat, and quizzes — all running right in the browser.

---

## ✨ Features

- **AI Storyteller** — turns any science diagram into an enchanting, grade-appropriate story.
- **Curio the Science Companion** — a friendly owl chatbot that answers kids' questions and encourages curiosity.
- **Adaptive Quizzes** — questions (multiple choice, true/false, arrange-the-steps) that get harder as the child's score grows.

---

## 🚀 Getting Started

### Prerequisites

You only need **[Node.js](https://nodejs.org/)** (version 18 or newer).

Check if it's installed by running:

```bash
node -v
```

If you see a version number, you're good. If not, install it from the link above.

### Installation

**1. Open a terminal in the project folder:**

```bash
cd science-explorer
```

**2. Install the dependencies:**

```bash
npm install
```

**3. Start the app:**

```bash
npm run dev
```

Then open **[http://localhost:3000](http://localhost:3000)** in your browser. 🎉

---

## 📁 Project Structure

```
science-explorer/
├── server.ts          # Express backend — story, chat, and quiz endpoints
├── package.json       # Dependencies and scripts
└── src/               # React frontend (Vite + Tailwind)
```

### The backend has three endpoints:

- `POST /api/ai/story` — returns a story for a diagram/part.
- `POST /api/ai/chat` — powers the Curio chatbot.
- `POST /api/ai/question` — returns an adaptive quiz question.

---

## 🛠️ Available Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the app in development mode (http://localhost:3000) |
| `npm run build` | Build the app for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Type-check the code with TypeScript |
| `npm run clean` | Delete the build output folder |

---

## 🧰 Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS, Framer Motion, Lucide icons
- **Backend:** Express, TypeScript

---

## ❓ Troubleshooting

**Port 3000 is already in use.**
Stop whatever else is using it, or change the `PORT` value near the top of `server.ts`.

**`npm install` fails.**
Make sure you're on Node.js 18+ (`node -v`), then try again.
