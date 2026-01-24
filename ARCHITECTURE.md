# ScopeDocs Architecture Guide


---

## 🎯 What This App Does (The Big Picture)

ScopeDocs pulls data from **Linear** (tickets), **GitHub** (PRs), and **Slack** (messages), stores it in a **database**, and connects them together so you can see the full context of any project.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Linear    │     │   GitHub    │     │    Slack    │
│  (tickets)  │     │   (PRs)     │     │ (messages)  │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │    API calls      │                   │
       │   (pull data)     │                   │
       ▼                   ▼                   ▼
┌─────────────────────────────────────────────────────┐
│                    scripts/                         │
│   pull_linear.py   pull_github.py   pull_slack.py   │
│                                                     │
│   These fetch data from APIs and store it           │
└─────────────────────────┬───────────────────────────┘
                          │
                          │ INSERT/UPDATE
                          ▼
┌─────────────────────────────────────────────────────┐
│              Supabase (PostgreSQL)                  │
│                                                     │
│   linear_issues  │  github_prs  │  slack_messages   │
│                                                     │
│                      links                          │
│            (connections between them)               │
└─────────────────────────┬───────────────────────────┘
                          │
                          │ SELECT (read)
                          ▼
┌─────────────────────────────────────────────────────┐
│              scripts/simple_api.py                  │
│                                                     │
│   Serves data over HTTP so you can view it          │
│   http://localhost:8000/stats                       │
│   http://localhost:8000/context/ENG-123             │
└─────────────────────────────────────────────────────┘
```

---

## 📁 Folder Structure Explained

```
scopedocs/
│
├── scripts/           ← 🔧 STANDALONE TOOLS (run these directly)
│   ├── setup_database.py     # Creates tables in Supabase
│   ├── pull_linear.py        # Fetches Linear tickets → database
│   ├── pull_github.py        # Fetches GitHub PRs → database  
│   ├── pull_slack.py         # Fetches Slack messages → database
│   └── simple_api.py         # Starts a web server to view data
│
├── backend/           ← 🏗️ REUSABLE CODE (imported by scripts)
│   ├── server.py             # Full API server (more complex)
│   ├── models.py             # Data structures (what a "ticket" looks like)
│   ├── storage/
│   │   └── postgres.py       # Database connection code
│   ├── integrations/
│   │   └── oauth/            # OAuth login flows (for other teams)
│   └── sync/                 # Sync logic (alternative to scripts/)
│
├── db/                ← 🗄️ DATABASE SCHEMA
│   └── schema.sql            # SQL that creates tables
│
└── venv/              ← 📦 PYTHON PACKAGES (ignore this)
```

---

## 🔄 How Data Flows (Step by Step)

### Step 1: Setup Database
```bash
python scripts/setup_database_psycopg.py
```

**What happens:**
1. Script reads `POSTGRES_DSN` from `backend/.env`
2. Connects to Supabase
3. Runs SQL to create 4 tables:
   - `linear_issues` - stores tickets
   - `github_prs` - stores pull requests
   - `slack_messages` - stores message threads
   - `links` - connects them together

### Step 2: Pull Data from Linear
```bash
python scripts/pull_linear.py
```

**What happens:**
1. Script reads `LINEAR_API_KEY` from `backend/.env`
2. Calls Linear's GraphQL API to fetch your issues
3. For each issue, INSERTs a row into `linear_issues` table
4. Scans descriptions for references (like "ENG-123") and creates `links`

```
Linear API  →  scripts/pull_linear.py  →  Supabase (linear_issues table)
```

### Step 3: Pull Data from GitHub
```bash
python scripts/pull_github.py --repo your-org/your-repo
```

**What happens:**
1. Script reads `GITHUB_TOKEN` from `backend/.env`
2. Calls GitHub's REST API to fetch PRs
3. INSERTs rows into `github_prs` table
4. Scans PR titles/descriptions for issue refs → creates `links`

### Step 4: Pull Data from Slack
```bash
python scripts/pull_slack.py --channel team-core
```

**What happens:**
1. Script reads `SLACK_BOT_TOKEN` from `backend/.env`
2. Calls Slack's API to fetch messages
3. Groups messages into threads
4. INSERTs rows into `slack_messages` table
5. Scans for issue/PR refs → creates `links`

### Step 5: View Your Data
```bash
python scripts/simple_api.py
```

**What happens:**
1. Starts a web server on http://localhost:8000
2. You can now make HTTP requests:
   - `GET /stats` → counts of all data
   - `GET /linear/issues` → list all tickets
   - `GET /context/ENG-123` → ticket + linked PRs + Slack discussions

---

## 🔌 What's an API? (Beginner Explainer)

An **API** (Application Programming Interface) is a way for programs to talk to each other.

When you run `python scripts/pull_linear.py`, it:
1. Makes an **HTTP request** to Linear's servers
2. Linear's servers respond with **JSON data** (your issues)
3. Your script parses that data and saves it

```
Your Script                          Linear's Servers
    │                                      │
    │  POST https://api.linear.app/graphql │
    │  Headers: Authorization: lin_api_xxx │
    │  Body: { query: "{ issues { ... } }" │
    │─────────────────────────────────────>│
    │                                      │
    │  Response: { data: { issues: [...] } │
    │<─────────────────────────────────────│
    │                                      │
```

**API Keys** are like passwords that prove who you are.

---

## 🗄️ What's a Database? (Beginner Explainer)

A **database** stores data in **tables** (like spreadsheets).

```
┌────────────────────────────────────────────────────────┐
│                    linear_issues                        │
├──────────┬─────────────────┬────────────┬──────────────┤
│ id       │ identifier      │ title      │ status       │
├──────────┼─────────────────┼────────────┼──────────────┤
│ abc123   │ ENG-1           │ Fix login  │ In Progress  │
│ def456   │ ENG-2           │ Add auth   │ Done         │
└──────────┴─────────────────┴────────────┴──────────────┘
```

**Supabase** is a service that hosts a PostgreSQL database for you.

The `POSTGRES_DSN` (connection string) tells your code where the database is:
```
postgresql://username:password@host:port/database
```

---

## 📝 The .env File

The `backend/.env` file stores **secrets** that shouldn't be in code:

```bash
# Database connection
POSTGRES_DSN=postgresql://user:pass@host:5432/postgres

# API keys (like passwords for each service)
LINEAR_API_KEY=lin_api_xxxxxx
GITHUB_TOKEN=ghp_xxxxxx
SLACK_BOT_TOKEN=xoxb-xxxxxx
```

Scripts load these using `python-dotenv`:
```python
from dotenv import load_dotenv
load_dotenv('backend/.env')

token = os.environ.get('LINEAR_API_KEY')  # Gets the value
```

---

## 🆚 scripts/ vs backend/

| `scripts/`                          | `backend/`                              |
|-------------------------------------|----------------------------------------|
| **Standalone tools**                | **Reusable library code**              |
| Run directly: `python scripts/x.py` | Imported by scripts                    |
| Simple, one purpose each            | More complex, organized by feature     |
| Good for testing/MVP                | Good for production API                |

**Current state**: You're using `scripts/` for the MVP. The `backend/` folder has more advanced code for later (OAuth flows, full API server, etc.)

---

## 🔗 How Links Work (The Magic)

When you write a PR with "Fixes ENG-123" in the description:

1. `pull_github.py` fetches the PR
2. It scans the text and finds "ENG-123"
3. It creates a row in the `links` table:

```
┌────────────────────────────────────────────────────────┐
│                        links                            │
├─────────────┬───────────┬─────────────┬────────────────┤
│ source_type │ source_id │ target_type │ target_id      │
├─────────────┼───────────┼─────────────┼────────────────┤
│ github_pr   │ repo#42   │ linear_issue│ ENG-123        │
└─────────────┴───────────┴─────────────┴────────────────┘
```

Now when you call `/context/ENG-123`, the API:
1. Fetches the issue from `linear_issues`
2. Finds all links where `target_id = 'ENG-123'`
3. Fetches linked PRs and Slack messages
4. Returns everything together!

---

## 🚀 Quick Command Reference

```bash
# 1. Setup (run once)
python scripts/setup_database_psycopg.py

# 2. Pull data (run periodically)
python scripts/pull_linear.py
python scripts/pull_github.py --repo org/repo
python scripts/pull_slack.py --channel team-core

# 3. View data (start server)
python scripts/simple_api.py
# Then open: http://localhost:8000/docs
```

---

## ❓ Common Questions

**Q: Why are there two venv folders?**
A: Accident during setup. Use the one in the root: `source venv/bin/activate`

**Q: What's the difference between scripts/simple_api.py and backend/server.py?**
A: `simple_api.py` is minimal (just viewing data). `server.py` is the full app with OAuth, more features.

**Q: Where do I add new API keys?**
A: Edit `backend/.env` - this file is gitignored so secrets stay local.

**Q: How do I see what's in the database?**
A: Go to Supabase dashboard → Table Editor. Or use the API: http://localhost:8000/stats

---

## 🎓 Next Steps

1. **Get Slack working**: Add the right scopes, get new token
2. **Check Supabase**: Go to Table Editor, see your data
3. **Try the API**: Run `simple_api.py`, visit http://localhost:8000/docs
4. **Build features**: The data is there, now build what you need!

