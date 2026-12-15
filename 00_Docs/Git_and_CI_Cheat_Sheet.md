# Git and CI Cheat Sheet

One page for how code moves in this course. It summarizes the existing docs and links to them; if anything here disagrees with them, the linked doc wins.

## 1. The Map

```
upstream (AI-Maker-Space/AIE11, course-managed)
    │  git pull upstream main
    ▼
local (your clone)  ── git push origin main ──▶  origin (your GitHub repo)
```

- **Upstream:** the course materials. You pull from it and never push to it.
- **Origin:** your copy on GitHub. Pushing here is how you submit.
- **Local:** your machine, where you edit files.

Details: [Version Control](Prerequisites/Initial_Setup/3_Version_Control/README.md)

## 2. Course Repo (your `AIE11` clone)

**One-time setup** ([full steps](Prerequisites/Initial_Setup/2_Set_Up_Initial_Repos/README.md)):

```bash
git clone git@github.com:<you>/AIE11.git     # your new, empty repo (no README)
cd AIE11
git remote add upstream git@github.com:AI-Maker-Space/AIE11.git
git pull upstream main --allow-unrelated-histories   # first sync only
git push origin main
```

**Every week** ([full steps](Prerequisites/Initial_Setup/4_Your_Weekly_Git_Workflow/README.md)):

```bash
git pull upstream main     # get new materials
# ...do the assignment...
git add .
git commit -m "Completed lesson X assignment"
git push origin main       # this is your submission
```

You work directly on `main` here.

## 3. App Repos (Session 1 and later projects)

Your own app repos have only `origin`, and they use a feature-branch flow ([Session 1, Steps 7-8](Prerequisites/The_AI_Engineer_Onramp/Session_01_AI_Assisted_Development/Assignment.md)):

```bash
git switch main && git pull origin main
git switch -c feature/your-feature-name
git add . && git commit -m "feat: add dark mode toggle"
git push -u origin feature/your-feature-name
# On GitHub: open a pull request -> Merge pull request -> Delete branch
git switch main && git pull origin main
```

## 4. What "CI" Means Here

| | Course repo | App repos |
|---|---|---|
| Automation on push | None | Vercel redeploys when `main` changes |
| Tests / lint checks | None documented | None documented (ESLint config ships with the frontends but is not run automatically) |

- There are no GitHub Actions workflows, required checks, or branch protection in the course docs. Submitting means your work is on `origin/main`, and nothing verifies it.
- Vercel is the only CI/CD in the course: merge to `main`, and a new deployment starts within a minute or two.
- `scripts/check.sh` and `scripts/check.ps1` verify your *machine setup* (they run `setup --check`). They do not check your assignment.

## 5. Where Learners Get Stuck (from the course docs)

| Symptom | Fix in the docs |
|---|---|
| Push fails with an authentication error | Add your SSH key to GitHub. Check `git remote -v`. As a fallback, switch the remote to HTTPS. |
| `npm install` fails, or the Vercel build fails after it | `npm install --legacy-peer-deps`, `npm uninstall vaul`, commit `package.json` and `package-lock.json`, redeploy. |
| Deployed app errors but local works | Check `OPENAI_API_KEY` and `NEXT_PUBLIC_BACKEND_URL` in Vercel → Settings → Environment Variables. |
| CORS errors | Make sure the backend allows the frontend's origin. |
| Merge conflicts | Review the conflicted files, choose what to keep, test, commit. |
| Port 3000 or 8000 already in use | `kill -9 $(lsof -ti tcp:3000)` (or `8000`). |
| "cloned an empty repository" warning | Expected for a new empty repo. Carry on. |

Sources: Session 1 `Assignment.md`, `BreakoutRoom.md`, `Cheatsheet.md`; Session 3 `README.md`.

## 6. Peer-Supporter Notes (inference, not in the docs)

These are likely trouble spots based on how the two flows fit together. They are not documented failure modes, so treat them as things to ask about.

- **Wrong `origin`:** a clone of the course repo has `origin` = the course repo, where learners have read-only access, so `git push origin main` fails. The fix is to create their own repo and set `upstream` as in section 2.
- **First sync:** `--allow-unrelated-histories` is needed once and is not explained in the setup doc.
- **Two flows, one habit:** `main`-direct (course repo) and branch/PR (app repos) are easy to mix up.
- **Weekly pulls on a repo being edited:** `git pull upstream main` creates a merge commit, and conflicts can appear if a learner edited files the course also changed. The docs give no guidance beyond the general merge-conflict steps.
- **Not committed means not submitted:** nothing checks a learner's push, so a missed `git add` or `git push` stays unnoticed until someone looks.
