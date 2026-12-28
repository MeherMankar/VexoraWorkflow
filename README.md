# VexoraBypassBot — GitHub Actions Runner

Keeps [VexoraBypassBot](https://github.com/MeherMankar/VexoraBypassBot) running
via GitHub Actions. The workflow builds the bot's Docker image from a private
repo, injects `config.env` from a secret Gist, and loops itself every ~340 minutes.

## Setup

### 1. Create a secret Gist for your config

1. Go to <https://gist.github.com> and create a **secret** (not public) Gist.
2. Name the file `config.env` and paste your filled-in config (see
   `sample_config.env` in the bot repo for all keys).
3. Click the **Raw** button and copy the URL — it looks like:
   ```
   https://gist.githubusercontent.com/<user>/<gist-id>/raw/config.env
   ```
   > **Tip:** Secret Gists are not indexed by search engines but the raw URL
   > is accessible without authentication, so treat it like a password.
   > Rotate it if you ever accidentally share the URL.

### 2. Create a GitHub Personal Access Token

Go to <https://github.com/settings/tokens> → **Generate new token (classic)**:

- Scopes: `repo` (full), `workflow`
- Expiration: set a long expiry or no expiry

Copy the token value.

### 3. Fork or create this repo (public is fine — no secrets live here)

### 4. Add repository secrets

Go to **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Value |
|---|---|
| `GH_TOKEN` | Your Personal Access Token from step 2 |
| `GH_NAME` | Your GitHub username (e.g. `MeherMankar`) |
| `GH_EMAIL` | Your GitHub email |
| `BOT_REPO` | `MeherMankar/VexoraBypassBot` (your private bot repo slug) |
| `GIST_URL` | The raw Gist URL from step 1 |

### 5. Trigger the first run

Go to **Actions → VexoraBypassBot → Run workflow**, or push any commit to `main`.

## How it works

```
workflow triggers
      │
      ▼
slim runner (free ~15 GB disk)
      │
      ▼
clone private bot repo
      │
      ▼
fetch config.env from secret Gist → write into bot repo
      │
      ▼
docker build (from bot repo's Dockerfile)
      │
      ▼
docker run (up to 340 min)
      │
      ▼
bump looper.txt → git push → triggers new run
```

## Updating your config

Edit the Gist. The next time the workflow loops (~340 min max) it will
pick up the new config automatically. To force an immediate restart:
go to Actions → Run workflow manually.

## Updating the bot

Push to your private bot repo's `main` branch. The next loop will
rebuild the Docker image from scratch with your latest code.
To force an immediate restart, trigger the workflow manually.
