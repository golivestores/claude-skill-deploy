---
name: deploy
description: One-command deployment to GitHub Pages, Vercel, or custom domain. Runs pre-flight checks, deploys, and verifies.
user_invocable: true
---

# Deploy Skill

Deploy the current project with full pre-flight validation. Follows CLAUDE.md ## Deployment rules automatically.

## Usage

User says `/deploy` optionally followed by target:
- `/deploy` — auto-detect platform (look for vercel.json, CNAME, or default to GitHub Pages)
- `/deploy github-pages` — force GitHub Pages
- `/deploy vercel` — force Vercel
- `/deploy github-pages --domain demo.golivestores.com/xxx` — with custom subdomain

## Execution Steps

### Phase 1: Pre-Flight Checks (MUST complete before any push)

1. **Detect target platform**: Check for `vercel.json`, `CNAME`, existing GitHub Pages config, or user argument
2. **Identify deployable files**: List only web-needed files (HTML, CSS, JS, images, fonts). Flag and exclude: `node_modules/`, `.env*`, `.git/`, `package-lock.json`, dev configs, test files
3. **Check `.nojekyll`**: If deploying to GitHub Pages, verify `.nojekyll` exists in root. If missing, create it and inform user
4. **Platform-specific checks**:
   - **GitHub Pages**: Run `gh api repos/{owner}/{repo}/actions/permissions` to verify Actions is enabled. If disabled, STOP and tell user — do not attempt workarounds
   - **Vercel**: Verify `vercel` CLI is available (`which vercel`). If not, ask user to install. Do NOT fall back to GitHub Actions
   - **Custom domain**: Check CNAME record and HTTPS config for conflicts
5. **File safety diff**: Run `git diff --stat` and `git diff HEAD -- .` to verify no unintended overwrites. If remote has changes not in local, STOP and report the diff to user

**Report all findings to user before proceeding. If any check fails, STOP here.**

### Phase 2: Deploy

6. **Stage files**: `git add` only the identified web-needed files by name (never `git add .` or `git add -A` blindly)
7. **Commit**: Create a clear commit message describing what's being deployed
8. **Push**: Push to the correct branch (main for GitHub Pages, or Vercel's configured branch)
9. **For Vercel**: Run `vercel --prod` instead of git push if using Vercel CLI

### Phase 3: Verify (max 3 attempts)

10. **Check deployment status**: Query build status ONCE
    - GitHub Pages: `gh api repos/{owner}/{repo}/pages/builds/latest`
    - Vercel: Check deployment URL from CLI output
11. If not ready, wait 15 seconds and check ONE more time (max 2 retries, 3 total checks)
12. If still not deployed after 3 checks, **report current status to user and stop** — do NOT loop

### Phase 4: Report

13. Report to user:
    - Deployed URL (live link)
    - Files pushed (count and list)
    - Any warnings encountered
    - Build status (success / in-progress / failed with reason)

## Rules

- Never loop on build status checks beyond 3 attempts
- Never push files that aren't needed for the website
- Never overwrite remote content without diffing first
- Always report each phase completion to user (per CLAUDE.md ## Communication)
- If anything fails, explain WHY and suggest next steps — don't silently retry
