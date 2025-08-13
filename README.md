# Node + Express + Sequelize (MySQL) — Step 1

Minimal starter to get your API running with a health check and working database connection.

## Features
- Express server with `/health` route
- Sequelize configured for MySQL
- Environment-based config via `dotenv`
- ESLint + Prettier preconfigured
- Useful NPM scripts (dev, start, db:create, db:migrate, db:seed)

## Prerequisites
- Node.js 18+
- MySQL running locally (or remote)
- Git (for pushing to GitHub)

## Setup

```bash
# 1) Install deps
npm install

# 2) Create .env from example and fill DB creds
cp .env.example .env

# 3) Create database (uses Sequelize CLI)
npm run db:create

# 4) Run in dev mode
npm run dev
```

Open: <http://localhost:3000/health>

## GitHub (push)
```bash
git init
git branch -M main
git add .
git commit -m "step-1: scaffold Node + Express + Sequelize (MySQL) with health check"
# Create a new repository on GitHub, then:
git remote add origin <YOUR_REPO_URL>
git push -u origin main
```
