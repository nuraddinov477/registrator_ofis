<h1 align="center">SmartJadval</h1>

<p align="center">
  A university registrar system that builds a conflict-free class timetable automatically.<br>
  <sub>web · React + Vite · Node.js / Express · Prisma · SQLite / PostgreSQL</sub>
</p>

<p align="center"><a href="https://edujadval.uz"><b>Live demo</b></a> · <a href="#part-2-for-engineers">For engineers</a></p>

---

# Part 1: the product

## Building a timetable by hand takes weeks

A registrar office has to fit hundreds of groups, teachers, subjects and rooms into a 5-day week.
Done in spreadsheets, the result has clashes: a teacher in two rooms at once, a group with two
lessons in the same slot, a lecture hall that is too small. Every change breaks something else.

SmartJadval keeps all of this data in one system and generates the timetable with an algorithm that
respects the hard rules, then lets the registrar adjust it by hand and track every change.

## Generate the timetable in seconds

<img src="docs/readme/home.jpg" alt="SmartJadval landing page with a sample weekly timetable for one group and zero hard-constraint violations" width="100%">

The scheduling engine first places lessons with a greedy algorithm, then improves the result with
simulated annealing and a repair step. The goal shown on the page is **0 hard-constraint violations**.
The finished timetable can be exported to PDF and Excel.

## Everything the registrar office works with

Faculties, departments, specialties, teachers, subjects, academic groups, lecture streams (potok),
buildings and rooms, teaching workloads and requests: each section supports create, edit and delete.

## Roles, audit log and an AI assistant

Users sign in with roles and permissions. Every change is written to an audit log. An AI assistant
(Claude API) answers questions about the schedule data.

---

# Part 2: for engineers

## How it fits together

- **Frontend** (`src/`): React 18, Vite, Tailwind CSS, React Router, Recharts, `jspdf` and `xlsx` for exports.
- **API** (`server/src/`): Express, Prisma ORM, JWT auth with role permissions, `zod` validation,
  `helmet` and `express-rate-limit`.
- **Scheduling engine** (`server/src/engine/`): constraints, greedy placement, simulated annealing (`anneal.js`),
  repair and a job runner. Tests: `server/test/engine.test.js`.
- **Deploy files:** `docker-compose.yml`, `Dockerfile.web`, `server/Dockerfile`, `render.yaml`, `vercel.json`.

## Run it locally

```bash
git clone https://github.com/nuraddinov477/registrator_ofis.git
cd registrator_ofis

# API (http://localhost:4000)
cd server
cp .env.example .env
npm install
npm run db:migrate      # creates the database, tables and seed data
npm run dev

# Frontend (http://localhost:5173), in a second terminal
cd ..
cp .env.example .env
npm install
npm run dev
```

Run the engine tests: `cd server && npm test`.

## Deploy

See [DEPLOY.md](DEPLOY.md).
</content>
</invoke>
