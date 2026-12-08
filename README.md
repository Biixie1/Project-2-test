# Project-2-test

## ✨ About

Arcana is a fullstack web app for tarot readings. Draw a daily card, pick a spread for a specific question, and save your readings in a personal journal so you can look back at patterns over time.

Arcana is for fun and reflection. It does not predict the future 🌙

## 🃏 Features

### Core
- **Daily card:** one free draw per day, with upright or reversed meaning
- **Spreads:** single card, three cards (past · present · future) and the Celtic Cross (10 cards)
- **Card flip animation:** cards are dealt face down and flipped one by one
- **Card library:** all 78 cards (Major and Minor Arcana) with meanings, keywords and imagery
- **Reading journal:** save readings with your question and your own notes
- **Accounts:** sign up and log in to keep your journal across devices

### Planned
- 📊 **Insights:** most drawn cards, suit distribution and streaks
- 🤝 **Read for a friend:** share a live reading room where a friend watches the cards flip in real time
- 🔗 **Shareable readings:** a public link to a single reading
- 🤖 **AI interpretation:** a summary that ties the cards in a spread together
- 🌗 **Themes:** switch between card decks and light/dark mode

## 🛠️ Tech stack

| Layer     | Technology                         |
|-----------|------------------------------------|
| Frontend  | React (Vite), TypeScript, Tailwind |
| Backend   | Node.js, Express                   |
| Database  | PostgreSQL + Prisma                |
| Auth      | JWT (httpOnly cookies)             |
| Real-time | Socket.IO (friend readings)        |
| Hosting   | Vercel (frontend), Render (API)    |

## 📸 Screenshots

| Daily card | Three-card spread | Journal |
|:---:|:---:|:---:|
| _screenshot_ | _screenshot_ | _screenshot_ |

## 🚀 Getting started

### Prerequisites
- Node.js 20+
- PostgreSQL 15+
