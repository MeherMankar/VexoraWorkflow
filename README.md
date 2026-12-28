# VexoraWorkflow

GitHub Actions runner for [VexoraBypassBot](https://github.com/MeherMankar/VexoraBypassBot).

- **Auto-redeploys** whenever you push to the bot repo
- **Config via secret Gist** — no env vars scattered across repo secrets
- **Self-looping** — restarts itself every ~340 minutes to stay alive
- **No bot code here** — this repo only contains the workflow

## How it works

```
push to VexoraBypassBot (main)
        │
        ▼
notify-workflow.yml fires repository_dispatch → VexoraWorkflow
        │
        ▼ (cancels any in-progress run via concurrency group)
clone bot repo + fetch config.env from Gist
        │
        ▼
docker build → docker run (up to 340 min)
        │
        ▼
bump looper.txt → git push → triggers next cycle automatically
```

## Setup

### 1. Create a secret Gist for config.env

1. Go to <https://gist.github.com>, create a **secret** Gist
2. Name the file `config.env`, fill in all values from `sample_config.env` in the bot repo
3. Click **Raw** and copy the URL:
   ```
   https://gist.githubusercontent.com/<user>/<gist-id>/raw/config.env
   ```

### 2. Create a GitHub Personal Access Token

<https://github.com/settings/tokens> → Generate new token (classic):
- Scopes: `repo`, `workflow`
- Set a long expiry

### 3. Create this repo on GitHub (public is fine — no secrets live here)

Push this directory:
```bash
cd D:\Projects\VexoraWorkflow
git remote add origin https://github.com/MeherMankar/VexoraWorkflow.git
git push -u origin master:main
```

### 4. Add secrets to VexoraWorkflow

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `GH_TOKEN` | Your PAT from step 2 |
| `GH_NAME` | Your GitHub username |
| `GH_EMAIL` | Your GitHub email |
| `BOT_REPO` | `MeherMankar/VexoraBypassBot` |
| `GIST_URL` | Raw Gist URL from step 1 |

### 5. Add secrets to VexoraBypassBot

The bot repo needs to know where to send the redeploy signal:

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `WORKFLOW_REPO_TOKEN` | Same PAT from step 2 |
| `WORKFLOW_REPO_SLUG` | `MeherMankar/VexoraWorkflow` |

### 6. First run

Go to **VexoraWorkflow → Actions → VexoraBypassBot → Run workflow**.

After that, every `git push` to `VexoraBypassBot/main` will automatically
cancel the running bot and redeploy with the latest code.

## Updating config

Edit the Gist. Changes take effect on the next loop (~340 min max),
or trigger a manual run to apply immediately.
