# Open Source Buddy

**Open Source Buddy** is a beginner-friendly web app that helps developers find and contribute to open-source projects. It uses AI to fetch, rank, summarize, and classify GitHub issues by difficulty — so you spend less time searching and more time contributing.

**Live demo:** [open-source-ai.onrender.com](https://open-source-ai.onrender.com)

---

## Features

- **GitHub OAuth Login** — Authenticate securely with your GitHub account.
- **AI-Powered Issue Discovery** — Fetches open GitHub issues filtered by your preferred programming languages, issue categories, and difficulty level.
- **Difficulty Classification** — Each issue is classified as Easy, Medium, or Challenging using GPT-4, with label-based shortcuts for `good first issue` and `help wanted`.
- **AI Issue Summaries** — GPT-3.5-turbo generates a concise, actionable summary for every issue so you can quickly decide if it's a good fit.
- **AI Debugging Tips** — Open an issue's detail page to get AI-generated debugging tips tailored to that specific problem.
- **Step-by-Step Contribution Plan** — Each issue detail page walks you through cloning the repo, setting up the environment, writing a fix, testing, and submitting a PR.
- **Infinite Scroll Explore Page** — Browse issues with infinite scrolling and filter by difficulty in real time.
- **Save Issues** — Bookmark issues you want to come back to; saved issues appear on your dashboard.
- **User Preferences** — Choose your preferred languages (JavaScript, Python, Go, and more) and issue categories (Bug, Feature Request, Documentation) to personalize the issue feed.
- **Contribution Tracker** — Track your open-source pull requests with Merged / Pending / Rejected status filters.
- **How to Contribute Guide** — An in-app guide covering forking, branching, committing, and opening a pull request with links to official documentation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Tailwind CSS, Ant Design, React Router v7 |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose), MongoDB Atlas |
| Auth | GitHub OAuth (Passport.js), JWT (HttpOnly cookies) |
| AI | OpenAI GPT-4, GPT-3.5-turbo |
| Security | Helmet, express-rate-limit, express-mongo-sanitize, CORS |
| Logging | Winston, Morgan |

---

## Project Structure

```
open-source-ai/
├── client/          # React frontend
│   └── src/
│       ├── api/         # Axios API clients
│       ├── components/  # Reusable UI components
│       ├── context/     # Auth and SavedIssues context
│       └── pages/       # Dashboard, Explore, HowToContribute, MainPage
└── server/          # Express backend
    ├── config/          # Database, Passport, logger config
    ├── controllers/     # Preferences, saved issues, auth controllers
    ├── middleware/       # Auth middleware, error handler
    ├── models/          # User, SavedIssue, UserPreference schemas
    ├── routes/          # API route definitions
    ├── services/        # GitHub API and OpenAI integrations
    └── utils/           # Issue ranking, classification, summary helpers
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) v14+
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account
- GitHub account with an [OAuth App](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) configured
- OpenAI API key

### 1. Clone the repository

```bash
git clone https://github.com/ayushrajsd/open-source-ai.git
cd open-source-ai
```

### 2. Install dependencies

```bash
# Backend
cd server && npm install

# Frontend
cd ../client && npm install
```

### 3. Configure environment variables

Copy the example file and fill in the values:

```bash
cp server/.env.example server/.env
```

| Variable | Description |
|---|---|
| `PORT` | Port for the Express server (default: `8000`) |
| `MONGO_URI` | MongoDB Atlas connection string |
| `GITHUB_CLIENT_ID` | GitHub OAuth App client ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App client secret |
| `GITHUB_CALLBACK_URL` | OAuth callback URL (e.g. `http://localhost:8000/auth/github/callback`) |
| `SESSION_SECRET` | Secret for signing sessions |
| `JWT_SECRET` | Secret for signing JWTs |
| `OPENAI_API_KEY` | OpenAI API key |
| `NODE_ENV` | Set to `development` locally |

### 4. Run the app

```bash
# Terminal 1 — backend (http://localhost:8000)
cd server && npm run dev

# Terminal 2 — frontend (http://localhost:3000)
cd client && npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser and log in with GitHub.

---

## How It Works

1. **Login** with GitHub OAuth — the server stores a GitHub access token in a secure HttpOnly cookie and issues a JWT for session management.
2. **Set preferences** on the Dashboard — choose your preferred languages and issue categories.
3. **Explore issues** — the backend queries the GitHub Search API with your preferences, applies progressive filter relaxation to always return results, then runs each issue through GPT-4 (difficulty) and GPT-3.5-turbo (summary).
4. **Save issues** you want to tackle; they appear in your Dashboard.
5. **Open an issue** to see a step-by-step contribution plan and AI-generated debugging tips.
6. **Track contributions** — once you submit PRs, your contribution history shows up in the Dashboard.

---

## Contributing

Contributions are welcome. Please open an issue first to discuss any change you'd like to make, then submit a pull request against `main`.

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
