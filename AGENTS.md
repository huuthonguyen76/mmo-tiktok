# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

`mmo-tiktok` is a **greenfield repository**. As of the initial setup, it contains only `README.md` — no application source, dependency manifests, Docker configuration, or tests.

When application code is added, update this file with service-specific run/lint/test instructions.

## Cursor Cloud specific instructions

### Repository state

- **No runnable services yet.** There is nothing to build, lint, test, or start until source code and dependency files are committed.
- **No dependency installation step** is required on VM startup until manifests such as `package.json`, `requirements.txt`, or `pyproject.toml` exist.

### VM tooling (verified)

The cloud VM provides standard development runtimes:

| Tool | Version (approx.) | Notes |
|------|-------------------|-------|
| Git | 2.43+ | Repo: `github.com/huuthonguyen76/mmo-tiktok` |
| Node.js | 22.x (via nvm) | `npm`, `pnpm`, `yarn` available |
| Python | 3.12 | `pip` available |
| Go | 1.22 | Available if needed |
| Rust | 1.83 | Available if needed |

### When code is added

1. **Identify the stack** from new manifests (`package.json`, `requirements.txt`, `docker-compose.yml`, etc.).
2. **Install dependencies** using the project’s documented package manager (prefer lockfile: `pnpm-lock.yaml` → pnpm, `package-lock.json` → npm, etc.).
3. **Run services** per project README — common patterns for TikTok/MMO-style tooling include Python backends (FastAPI/Flask), React dashboards, Playwright/browser automation, and worker queues.
4. **Secrets** (TikTok cookies, API keys, proxy settings) are typically required for real integrations; check `.env.example` once added.

### Lint / test / run (placeholder)

Until manifests exist, skip lint, test, and run steps. After scaffolding, document commands here, for example:

```bash
# Example — replace when project structure exists
# pnpm install && pnpm dev
# pip install -r requirements.txt && python -m pytest
```

### Gotchas

- Do not assume a monorepo or docker-compose setup until those files appear in the repo.
- Browser automation (Playwright/Selenium) may need extra system deps (`playwright install chromium`) — run only when the project declares that dependency.
