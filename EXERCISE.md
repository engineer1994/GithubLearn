# Claude Code + GitHub Training Exercise

> **Goal:** Learn the full development workflow — scaffold a Next.js app, connect it to GitHub, work with feature branches, open PRs, merge them, and cleanly abandon a branch. The app is intentionally simple so focus stays on the process.

---

## Prerequisites

Verify these tools are installed and ready:
```bash
node --version        # Should be 18+
git --version
gh --version          # GitHub CLI
gh auth status        # Should show "Logged in to github.com"
```
If `gh` is not authenticated: `gh auth login`

---

## Step 1 — Scaffold the Next.js App ✅

```bash
npx create-next-app@latest . --typescript --eslint --tailwind --no-src-dir --app --no-import-alias --yes
npm run dev           # Confirm app runs at localhost:3000
```

### File Structure
```
GithubLearn/
├── app/
│   ├── layout.tsx    ← Root HTML shell (fonts, <body>, metadata)
│   ├── page.tsx      ← The "/" route — the home page
│   ├── globals.css   ← Global CSS applied to every page
│   └── favicon.ico
├── public/           ← Static files served at the root URL
├── next.config.ts    ← Next.js config (rarely touched)
├── tailwind.config.ts← Tailwind CSS — add custom colors/fonts here
├── tsconfig.json     ← TypeScript settings
├── package.json      ← Dependencies + scripts (dev, build, start)
├── .gitignore        ← node_modules and .next are ignored here
└── CLAUDE.md         ← Instructions for Claude Code
```

**Mental model:** You will touch `app/page.tsx` 90% of the time. Everything outside `app/` is config — set once, leave alone.

---

## Step 2 — Initialize Git + Create GitHub Repo

```bash
git init
git add .
git commit -m "initial commit: scaffold Next.js app"

# Create GitHub repo from the terminal — no browser needed
gh repo create GithubLearn --public --source=. --remote=origin --push

# Open the repo in browser to confirm
gh repo view --web
```

**What each command does:**
- `git init` — creates a local git repo in this folder
- `git add .` — stages all files for the next commit
- `git commit -m "..."` — saves a snapshot with a message
- `gh repo create` — creates the repo on GitHub AND pushes your code
- `origin` is the nickname for your GitHub remote URL

---

## Step 3 — Feature Branch 1: Hello World

**Goal:** Clean up scaffold boilerplate, add a "Hello World" heading.

```bash
git checkout -b feature/hello-world
```

Edit `app/page.tsx` — remove default Next.js content, add Hello World heading.

```bash
git add app/page.tsx
git commit -m "feat: add Hello World heading"
git push origin feature/hello-world

# Open a Pull Request
gh pr create --title "Add Hello World heading" --body "Removes scaffold boilerplate, adds Hello World heading to the home page."
```

Use `/review` in Claude Code to review the PR, then merge:

```bash
gh pr merge --squash
git checkout main
git pull origin main
git branch -d feature/hello-world    # delete local branch
```

**What you learned:**
- Never commit directly to `main`
- Branch → commit → push → PR → merge → back to main is the full cycle
- `git pull` after merging keeps your local `main` in sync

---

## Step 4 — Feature Branch 2: Input + Colored Display

**Goal:** Add an input box — whatever is typed gets printed below in a different color.

```bash
git checkout -b feature/input-display
```

Create `components/ColoredInput.tsx` — input box + colored output display.
Edit `app/page.tsx` to include the new component.

```bash
git add .
git commit -m "feat: add input box with colored text display"
git push origin feature/input-display

gh pr create --title "Add input box with colored output" --body "Adds a text input that displays typed content below in a contrasting color."
```

Use `/review` again. Merge, pull main, delete local branch.

**What you learned:**
- Always branch off an updated `main` (not an old feature branch)
- Components live in `components/` — not inside `app/`

---

## Step 5 — Feature Branch 3: Styling (ABANDON SCENARIO)

**Goal:** Experience cleanly closing a PR and deleting a branch without merging.

```bash
git checkout -b feature/styling
```

Add some layout/color changes to the app.

```bash
git add .
git commit -m "feat: add layout styling and color polish"
git push origin feature/styling

gh pr create --title "Add layout polish" --body "Centers layout, adjusts colors, tweaks font sizing."
```

**Now decide not to move forward.** Close the PR without merging:

```bash
gh pr close <PR-number> --comment "Decided not to move forward with this approach. Closing without merging."

# Delete the remote branch
git push origin --delete feature/styling

# Delete the local branch
git checkout main
git branch -d feature/styling
```

**What you learned:**
- A closed PR is NOT deleted — it stays in GitHub history forever
- Deleted branches are recoverable locally for ~30 days via `git reflog`
- `--delete` on remote and `-d` locally are two separate operations
- Abandoning a branch cleanly is normal and healthy

---

## Step 6 — Final Check

```bash
git log --oneline          # Clean commit history on main
gh pr list --state all     # All PRs: merged + closed
git branch -a              # Confirm no leftover branches
```

---

## Quick Reference

| What | Command |
|---|---|
| Create branch | `git checkout -b branch-name` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push branch | `git push origin branch-name` |
| Create PR | `gh pr create` |
| Merge PR | `gh pr merge --squash` |
| Close PR (no merge) | `gh pr close <number>` |
| Delete remote branch | `git push origin --delete branch-name` |
| Delete local branch | `git branch -d branch-name` |
| Switch to main | `git checkout main` |
| Pull latest main | `git pull origin main` |
| View all PRs | `gh pr list --state all` |
