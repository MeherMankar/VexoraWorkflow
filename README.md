# VexoraWorkflow

GitHub Actions runner for [VexoraBypassBot](https://github.com/MeherMankar/VexoraBypassBot).

- **Self-looping** — restarts every ~340 minutes, pulls latest bot code each time
- **Config via secret Gist** — one secret in this repo, nothing on the bot repo
- **No secrets on the bot repo** — main account is never touched
- **No bot code here** — this repo only contains the workflow

## How it works

```
manual trigger / looper.txt push
        │
        ▼
clone bot repo (public) + fetch config.env from secret Gist
        │
        ▼
docker build → docker run (up to 340 min)
        │
        ▼
bump looper.txt → git push → next cycle starts automatically
```

Every cycle pulls the latest code from the bot repo, so updates go live
within ~340 minutes of pushing to `VexoraBypassBot`. Trigger a manual run
to deploy immediately.

## Accounts

| Account | Role |
|---|---|
| `MeherMankar` | Owns the bot repo. No secrets, no workflow changes needed. |
| Runner account | Owns this repo. Builds and runs the bot. |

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
   > Treat the raw URL like a password — it's unauthenticated.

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

### 4. Add secrets to VexoraWorkflow (runner account only)

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `GH_TOKEN` | PAT from step 2 |
| `GH_NAME` | Runner account username |
| `GH_EMAIL` | Runner account email |
| `BOT_REPO` | `MeherMankar/VexoraBypassBot` |
| `GIST_URL` | Raw Gist URL from step 1 |

**No secrets needed on the bot repo.**

### 5. First run

Go to **VexoraWorkflow → Actions → VexoraBypassBot → Run workflow**.

The bot starts, runs for ~340 min, then loops itself automatically forever.

## Deploying a bot update

Push to `VexoraBypassBot/main` as usual. The next loop picks up the new
code automatically (~340 min max). To deploy immediately, go to
**VexoraWorkflow → Actions → VexoraBypassBot → Run workflow** — this cancels
the current run and starts fresh with the latest code.

## Updating config

Edit the Gist. Takes effect on the next loop, or trigger a manual run.
