# VexoraWorkflow

GitHub Actions runner for [VexoraBypassBot](https://github.com/MeherMankar/VexoraBypassBot).

- **Auto-redeploys** whenever a push is made to the bot repo
- **Config via secret Gist** — stored as a single secret in this repo
- **Self-looping** — restarts itself every ~340 minutes to stay alive
- **No bot code here** — this repo only contains the workflow
- **Runs on a separate GitHub account** — keeps your main account safe

## How it works

```
push to VexoraBypassBot (main)
        │
        ▼
notify-workflow.yml fires repository_dispatch → VexoraWorkflow
        │
        ▼  (cancels any in-progress run via concurrency group)
clone bot repo (public) + fetch config.env from secret Gist
        │
        ▼
docker build → docker run (up to 340 min)
        │
        ▼
bump looper.txt → git push → triggers next cycle automatically
```

## Accounts

| Account | Role |
|---|---|
| `MeherMankar` | Owns the bot repo. Sends the redeploy signal on push. |
| Runner account | Owns this repo. Builds and runs the bot. Never touches the bot repo. |

The bot repo is **public** so the runner account can clone it without any
special access — only the runner account's own `GH_TOKEN` is needed.

## Setup

### 1. Create a secret Gist for config.env

Use the **runner account**:

1. Go to <https://gist.github.com>, create a **secret** Gist
2. Name the file `config.env`, fill in all values (see `sample_config.env`
   in the bot repo for all keys)
3. Click **Raw** and copy the URL:
   ```
   https://gist.githubusercontent.com/<runner-user>/<gist-id>/raw/config.env
   ```
   > The Gist is secret (not indexed) but the raw URL is unauthenticated.
   > Treat it like a password — rotate it if you ever share it accidentally.

### 2. Create a PAT on the runner account

<https://github.com/settings/tokens> → Generate new token (classic):
- Scopes: `repo`, `workflow`
- Set a long expiry or no expiry

### 3. Push this repo to the runner account

```bash
cd D:\Projects\VexoraWorkflow
git remote add origin https://github.com/<runner-account>/VexoraWorkflow.git
git push -u origin main
```

### 4. Add secrets to VexoraWorkflow (runner account)

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `GH_TOKEN` | PAT from step 2 |
| `GH_NAME` | Runner account username |
| `GH_EMAIL` | Runner account email |
| `BOT_REPO` | `MeherMankar/VexoraBypassBot` |
| `GIST_URL` | Raw Gist URL from step 1 |

### 5. Add secrets to VexoraBypassBot (main account)

The bot repo needs to send a redeploy signal to this repo on every push:

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `WORKFLOW_REPO_TOKEN` | Same PAT from step 2 (runner account) |
| `WORKFLOW_REPO_SLUG` | `<runner-account>/VexoraWorkflow` |

### 6. First run

Go to **VexoraWorkflow → Actions → VexoraBypassBot → Run workflow**.

After that, every `git push` to `VexoraBypassBot/main` will automatically
cancel the running instance and redeploy with the latest code.

## Updating config

Edit the Gist on the runner account. Changes take effect on the next loop
(~340 min max), or trigger a manual run to apply immediately.

## Updating the bot

Just push to `VexoraBypassBot/main` as usual. The redeploy is automatic.
