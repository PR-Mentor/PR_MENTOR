# PR Mentor

PR Mentor helps beginner open-source contributors understand and improve GitHub pull requests. It brings static analysis, AI-assisted explanations, and hands-on exercises into one review workspace. You can trace a finding to a changed line, understand why it matters, and practice the underlying concept in Learning Lab.

## Features

- **Demo and live reviews.** Demo mode displays curated sample findings. Live mode analyzes an accessible GitHub pull request and offers Quick and Full review options.
- **Review evidence and suggested fixes.** Inspect findings alongside the diff and see which tool or AI provider contributed them. Eligible Python fixes can be checked with static validation.
- **Learning Lab.** Explore concepts and exercises based on review findings, save drafts, and track your progress.
- **GitHub and team workflows.** Connect GitHub to browse accessible repositories, branches, and pull requests. Reopen previous reviews, save PR links, and share reviews in team workspaces.

## Run locally

You’ll need Git, Python 3.12, Node.js 24 with npm, and a Supabase project for sign-in. Python 3.12 matches the backend CI workflow. Node.js 24 matches the frontend package configuration.

```bash
git clone https://github.com/PR-Mentor/PR_MENTOR.git
cd PR_MENTOR
```

### 1. Start the backend

From the repository root, open a terminal and create a virtual environment.

```bash
cd backend
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` in the API terminal’s environment. If your project uses a legacy anon key, set `SUPABASE_ANON_KEY` in place of `SUPABASE_PUBLISHABLE_KEY`. The API reads process environment variables. [Backend environment example](backend/.env.example)

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

The API serves interactive documentation at `http://127.0.0.1:8000/docs`. Use `http://127.0.0.1:8000/api/health/ready` to check database readiness.

### 2. Start the frontend

Create `frontend/.env.local` with the values below. Use the same Supabase project as the backend and supply a publishable or legacy anon key. [Frontend environment example](frontend/.env.example)

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-publishable-or-anon-key
```

From the repository root, run the frontend in a second terminal.

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173` and sign in. Enter a GitHub pull request URL and select **Demo** to explore sample findings or **Live analysis** to analyze a PR the backend can access.

### Optional integrations

| Feature | Configuration |
| --- | --- |
| Database | SQLite is the local default. Set `PR_MENTOR_STORAGE=mongodb` and `MONGODB_URI` to use MongoDB. |
| GitHub | Set `GITHUB_TOKEN` to raise the GitHub API rate limit for public reviews. To browse repositories through your own account, configure the Supabase GitHub provider, callback URLs, and backend token encryption. |
| AI assistance | Configure an available provider with `GEMINI_API_KEY`, `DEEPSEEK_API`, `GROQ_API`, or `NVIDIA_API`. The backend example lists routing and fallback options. |
| Custom origins | Point `VITE_API_BASE_URL` at your API and include the frontend origin in `PR_MENTOR_CORS_ORIGINS` on the backend. |

Keep GitHub credentials, AI provider keys, and OAuth secrets in the backend environment. [Backend setup and GitHub OAuth](backend/README.md) · [Frontend setup](frontend/README.md)

## Project structure

| Path | Contents |
| --- | --- |
| [frontend/](frontend/) | React, TypeScript, and Vite app with review, repository, and learning screens |
| [backend/app/](backend/app/) | FastAPI routes, GitHub integration, review orchestration, and persistence |
| [backend/app/languages/](backend/app/languages/) | Static analysis adapters for Python, C, C++, and Java |
| [backend/tests/](backend/tests/) | Backend unit and integration tests |
| [.github/workflows/](.github/workflows/) | Backend PR tests and GitHub Pages deployment |

## Tests and deployment

- From `backend/`, run `python -m pytest -q`.
- From `frontend/`, run `npm test`. Use `npm run build` to type-check and build the frontend.

The deployment guide covers the Vercel frontend, Render API, and Supabase settings. The repo also includes a GitHub Pages deployment workflow. [Deployment guide](DEPLOYMENT.md) · [GitHub Pages workflow](.github/workflows/deploy.yml)
