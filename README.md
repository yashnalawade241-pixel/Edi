# SkillSync — Training Management System

A modern, responsive Training Management System built with **React + Vite**. Features role-based access control (Admin, Trainer, Trainee), clean SaaS-style UI, and dynamic dashboards.

## Tech Stack

- **React 19** — UI framework
- **Vite 8** — Build tool
- **React Router 7** — Client-side routing
- **Lucide React** — Icons
- **Vanilla CSS** — Design system with CSS custom properties

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Production build
npm run build

# Preview production build locally
npm run preview
```

## Sample Login Credentials

| Role     | Email              | Password |
| -------- | ------------------ | -------- |
| Admin    | admin@test.com     | 1234     |
| Trainer  | trainer@test.com   | 1234     |
| Trainee  | trainee@test.com   | 1234     |

## Deploy to Vercel

### Option 1 — Git Integration (Recommended)

1. Push this repository to GitHub / GitLab / Bitbucket.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Vercel auto-detects the Vite framework — no extra config needed.
4. Click **Deploy**.

### Option 2 — Vercel CLI

```bash
# Install the CLI globally
npm i -g vercel

# Deploy (follow the prompts)
vercel

# Deploy to production
vercel --prod
```

### Environment Variables

Set these in **Vercel Dashboard → Project Settings → Environment Variables** if needed:

| Variable             | Description                        | Required |
| -------------------- | ---------------------------------- | -------- |
| `VITE_APP_NAME`      | Application display name           | No       |
| `VITE_API_BASE_URL`  | Backend API base URL (future use)  | No       |

> **Note:** Variables prefixed with `VITE_` are exposed to the client. Never put secrets in `VITE_` variables.

See `.env.example` for a full template.

## Project Structure

```
src/
├── components/
│   ├── Auth/          # ProtectedRoute, Auth.css
│   ├── Layout/        # Sidebar, Header, AppLayout
│   └── UI/            # Card, Table, Badge, Button
├── contexts/
│   └── AuthContext.jsx # Authentication state management
├── pages/
│   ├── Login.jsx      # Login page
│   ├── Dashboard.jsx  # Role-based dashboard
│   ├── Courses.jsx    # Course management
│   ├── Trainees.jsx   # Trainee directory
│   ├── Schedule.jsx   # Training schedule
│   └── Reports.jsx    # Analytics & reports
├── App.jsx            # Root component with routing
├── main.jsx           # Entry point
└── index.css          # Global design system
```

## License

MIT
