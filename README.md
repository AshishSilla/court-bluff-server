# Court Bluff (Server)

Authoritative Socket.IO server for a hidden-influence bluffing game (Coup-like). 
Built with Node.js, TypeScript, and Zod. 
Handles game state, rules, hidden information, and fairness.

---

## 🎯 Motivation
This project was built as a weekend learning + portfolio project 
to explore how GenAI tools can accelerate full-stack product development. 
It validates the game mechanics of Coup in a free-to-play, browser-based format.

---

## ✨ Features
- Create/join/start rooms
- State machine (lobby → dealing → turns → responses → resolution → game over)
- Hidden card management + redacted state per player
- Socket.IO event contracts
- Challenge/Block resolution logic

---

## 🛠️ Tech Stack
- Node.js, TypeScript, Socket.IO, Zod (validation), Vitest (testing)

---

## 🚀 Getting Started
```bash
git clone https://github.com/<your-username>/court-bluff-server.git
cd court-bluff-server
npm install
npm run dev
