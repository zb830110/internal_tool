# 🚀 Onboarding Guide: `workforce_platform`

Welcome! This guide will help you set up the `Decode-Origin/workforce_platform` repo locally and get your first code change merged.

---

# 📌 Overview

This repository is a **SaaS platform for expert data generation**, consisting of multiple services:

* `backend` — core APIs / services
* `frontend` / `web-dashboard` — UI layer
* `baltimore` — data/AI pipeline components
* `jupyterhub` — notebook-based workflows
* `docker` — local/dev environment
* `scripts` — utilities
* `shared-storage` — shared configs/data

---

# 🧰 1. Prerequisites

Make sure you have:

* GitHub account
* Access to `Decode-Origin/workforce_platform`
* Git installed
* VS Code (recommended)
* Terminal access

### Recommended tools

* Node.js (v18+)
* Python (3.10+)
* Docker + Docker Compose

---

# 🔐 2. GitHub Access & Setup

## Configure Git identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@company.com"
```

---

## Set up SSH (recommended)

```bash
ssh-keygen -t ed25519 -C "your_email@company.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Add the key to GitHub:

* Settings → SSH Keys → New Key

Test:

```bash
ssh -T git@github.com
```

---

# 📥 3. Clone the Repository

```bash
git clone git@github.com:Decode-Origin/workforce_platform.git
cd workforce_platform
```

Verify:

```bash
git branch
git remote -v
```

---

# 📂 4. Project Structure

```
workforce_platform/
├── backend/
├── baltimore/
├── docker/
├── docs/
├── frontend/
├── jupyterhub/
├── scripts/
├── shared-storage/
├── web-dashboard/
├── .env
```

Start with:

* `docs/`
* `README.md`
* `docker/` (for local setup)

---

# 🔑 5. Environment Setup

## Create `.env`

```bash
cp .env.example .env
```

If no example exists:

* Request `.env` from team
* Or use internal secret manager

⚠️ **Important**

* Never commit `.env`
* Never use production credentials locally

---

# 📦 6. Install Dependencies

## Backend (Python)

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Frontend (Node)

```bash
cd frontend
npm install
```

(Repeat for `web-dashboard` if needed)

---

# 🐳 7. Run with Docker (Recommended)

From root:

```bash
docker compose up --build
```

This should start all services.

---

# ▶️ 8. Run Without Docker (Optional)

## Backend

```bash
cd backend
uvicorn main:app --reload
```

## Frontend

```bash
cd frontend
npm run dev
```

---

# ✅ 9. Verify Setup

You should be able to:

* Start services without errors
* Open UI (if applicable)
* Hit backend endpoints
* Run basic commands:

```bash
git status
```

Optional:

```bash
pytest
npm test
```

---

# 🌱 10. Create Your First Branch

Never work on `main`.

```bash
git checkout main
git pull origin main
git checkout -b yourname/feature-name
```

Example:

```bash
git checkout -b bin/onboarding-doc
```

---

# ✏️ 11. Make Changes

* Update code
* Follow project conventions
* Run tests / lint if available

---

# 💾 12. Commit Changes

```bash
git add .
git commit -m "Add onboarding documentation"
```

---

# 🚀 13. Push Your Branch

```bash
git push --set-upstream origin yourname/feature-name
```

---

# 🔁 14. Open Pull Request

In GitHub:

1. Go to repo
2. Click **Compare & pull request**
3. Add:

   * Summary
   * What changed
   * How tested

Request reviewers.

---

# 🔄 15. Sync with Main

```bash
git checkout main
git pull origin main
git checkout your-branch
git merge main
```

(or `rebase` if preferred)

---

# 🧪 16. Development Workflow

Daily flow:

```bash
git checkout main
git pull origin main
git checkout -b yourname/task
# code...
git add .
git commit -m "..."
git push
```

---

# 🚨 17. Common Issues

## Permission denied

* SSH key not added
* No repo access

## App not starting

* Missing `.env`
* Dependencies not installed
* Docker not running

## Push rejected

* Trying to push to `main`
* Missing permissions

---

# 🧭 18. First Day Checklist

* [ ] Repo access granted
* [ ] Git + SSH configured
* [ ] Repo cloned
* [ ] `.env` configured
* [ ] Dependencies installed
* [ ] App runs locally
* [ ] First branch created
* [ ] First PR opened

---

# 🧠 19. Best Practices

* Use feature branches only
* Keep PRs small
* Write clear commit messages
* Pull latest changes often
* Never commit secrets
