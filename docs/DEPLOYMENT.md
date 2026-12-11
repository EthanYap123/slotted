# Deployment

How Slotted runs in staging and production, how changes get there, and how to undo one. Everything is on free plans with no card ([COSTS.md](COSTS.md)). The design behind it is in [ARCHITECTURE.md](ARCHITECTURE.md) section 8.

## Where it runs

| | Staging | Production |
| --- | --- | --- |
| Web app | Vercel project `slotted-staging`, https://slotted-staging.vercel.app | Vercel project `slotted`, https://slotted-pearl.vercel.app |
| API | Render service `slotted-api-staging`, https://slotted-api-staging.onrender.com | Render service `slotted-api`, https://slotted-api.onrender.com |
| Database | Neon project `slotted`, branch `staging` | Neon project `slotted`, branch `production` |
| API image | `ghcr.io/ethanyap123/slotted-api:main` | `ghcr.io/ethanyap123/slotted-api:production` |
| Updated by | every commit that passes CI on `main` | publishing a GitHub release |

Everything is in Singapore where the host offers a choice. `slotted.vercel.app` belongs to someone else; production is `slotted-pearl`.

The free API servers sleep after 15 minutes without traffic, and the first request after that takes about 1.5 minutes. **Nothing may ping the APIs to keep them awake**, not an uptime monitor, not another of my projects: Render's 750 free hours a month are shared by every free service in the workspace, and running out suspends all of them.

## How a change is deployed

`.github/workflows/deploy.yml`:

1. CI publishes the API image for every commit on `main`, tagged with the commit SHA.
2. **Staging**: when CI passes on `main`, the workflow sends that image's digest to Render's staging deploy hook. A commit that is no longer the newest on `main` is skipped.
3. It waits until `/actuator/info` reports the new commit and `/actuator/health` is `UP` (up to about 13 minutes), then builds the web app for that API, deploys it to Vercel, and runs `.github/scripts/check-web.sh`: a deep link opens, the build calls the right API, and the API allows that web origin and no other.
4. **Production**: publishing a release does the same for production with the release's commit, so production gets the exact image staging had. After a working deploy, the `production` image tag moves to it.

Flyway migrates the database when the new API starts, before it takes traffic. The previous version may still be serving at that moment, so a migration must work with the code already deployed: add columns and tables first, and remove them in a later release.

Vercel never builds from Git (`web/vercel.json`); only this workflow deploys the web app.

### Release

```bash
gh release create v0.2.0 --target main --generate-notes
```

Only a commit that passed CI on `main` can be released: without its image the workflow stops. Add `--prerelease` until v1.0.

## Rolling back

Redeploy an older release by hand. Its image already exists, so nothing is rebuilt:

```bash
gh workflow run deploy.yml --ref v0.1.0 -f environment=production
```

`--ref` takes a tag or a branch, not a commit SHA. The same works for staging (`-f environment=staging`); run it again with `--ref main` to return. Database changes are not undone, which is why migrations must stay compatible with the previous release.

The wait step cannot tell a redeploy of the commit that is already serving from no deploy at all, because the old instance already reports that commit. In that case check the service's **Events** page on Render for a new "Triggered via Deploy Hook" deploy.

Rehearsed on staging on 12 December 2026: v0.1.0 deployed over a newer commit, then `main` deployed back. Both runs passed, and the API reported each commit in turn.

## Settings and secrets

Secrets never go in the repository or in chat. Copy them from the host and pipe the clipboard into `gh`, for example:

```powershell
(Get-Clipboard -Raw).Trim() | gh secret set NAME --env staging -R EthanYap123/slotted
```

### GitHub environments `staging` and `production` (used by `deploy.yml`)

| Name | Kind | Value |
| --- | --- | --- |
| `API_URL` | variable | That environment's Render URL. Without it, staging deploys are skipped with a warning and a release fails. |
| `WEB_URL` | variable | That environment's Vercel URL |
| `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` | variables | From `vercel project ls` or the project's settings |
| `RENDER_DEPLOY_HOOK_URL` | secret | Render service, **Settings > Deploy Hook** |
| `VERCEL_TOKEN` | secret | A Vercel token limited to that one project |

### GitHub repository secrets (used by `sweep.yml`)

| Name | Value |
| --- | --- |
| `MAINTENANCE_KEY_PRODUCTION` | The same value as `MAINTENANCE_KEY` on the production Render service |
| `MAINTENANCE_KEY_STAGING` | The same value as `MAINTENANCE_KEY` on the staging Render service |

To make a new key, set it on GitHub and leave it on the clipboard for Render, without it being shown:

```powershell
$k = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32)); $k | gh secret set MAINTENANCE_KEY_STAGING -R EthanYap123/slotted; Set-Clipboard $k; Remove-Variable k
```

### Render services (environment variables)

| Name | Value |
| --- | --- |
| `DB_URL` | `jdbc:postgresql://<branch host>/slotted?sslmode=require`, using Neon's **direct** host (without `-pooler`), because Flyway migrates at startup |
| `DB_USERNAME` | `slotted_owner` |
| `DB_PASSWORD` | Neon, **Connect**, the password for that branch |
| `JWT_SECRET` | Render's **Generate** button (at least 32 characters). Changing it signs everyone out. |
| `CORS_ALLOWED_ORIGINS`, `WEB_URL` | That environment's Vercel URL |
| `MAINTENANCE_KEY` | See above. Without it the sweep endpoint refuses every call. |
| `BREVO_API_KEY` | Production only. Brevo, **SMTP & API > API keys**. Without it, email is only written to the log. |
| `EMAIL_FROM_ADDRESS`, `EMAIL_FROM_NAME` | A sender address verified in Brevo, and `Slotted` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Optional. Creates the first admin at startup if there is none. |

Changing a variable restarts the service. The production service's image is the `production` tag, so a restart there runs the released build and never `main`: a deploy hook does not change the image saved in the service's settings.

### Setting up a service again

- Render defaults new services to a paid instance type: choose **Free** by hand.
- Health check path: `/actuator/health/readiness`.
- Neon offers to delete new branches after a day: choose **Never**.
- New Vercel projects take the first free `*.vercel.app` name; check it belongs to the project before using it anywhere.

## Scheduled sweep

`.github/workflows/sweep.yml` calls `POST /api/v1/internal/maintenance/sweep` with the `X-Maintenance-Key` header: production at 17 minutes past each hour, staging at 04:47 and 16:47 UTC. It settles overdue no-shows, expires waitlist entries, sends queued email and deletes old rows ([ADR-0004](adr/0004-lazy-evaluation-of-time-based-rules.md)).

GitHub runs scheduled workflows late or not at all when it is busy: from 15 November to 11 December only 1 to 4 of each day's runs happened (2.6 on average). Nothing depends on them; the API derives time-based states on every request. GitHub also turns schedules off after 60 days without a commit, so re-enable the workflow under **Actions** after a quiet spell. Run it by hand with:

```bash
gh workflow run sweep.yml -f environment=staging
```

## Email

Email goes through Brevo's free plan (300 a day; the API stops at 250). Without `BREVO_API_KEY` the API writes each email to its log with the address partly hidden, which is how staging runs. Addresses at reserved domains such as `example.com` are never sent to. A booking never fails because of email: messages wait in the outbox and the sweep retries them.

Before production sends to real people, send one email to your own address and check the footer: Brevo's free plan adds its badge, and it may add the account's postal address.

## Database

Neon's free plan keeps 6 hours of history for point-in-time restore. Before a risky migration, take a copy of production with the **direct** connection string from Neon (with the password), and keep the file out of the repository:

```bash
docker run --rm postgres:17 pg_dump "<direct connection string>" -Fc > slotted-$(date +%Y%m%d).dump
```

Restore with `pg_restore --clean --no-owner -d "<connection string>" file.dump` into an empty branch first, to check it.
