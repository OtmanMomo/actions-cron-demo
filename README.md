# actions-cron-demo

A free "n8n-style" scheduled automation using GitHub Actions. No server, no card, no sleeping.

**What it does:** every 6 hours (and whenever you press a button) it calls a public API (`api.github.com/zen`), appends the result to `data/log.txt`, and commits it. Open `data/log.txt` to see the history.

The workflow is in `.github/workflows/cron-demo.yml`.

## Run it from your phone
1. Open this repo in the GitHub app or in the browser.
2. Tap **Actions** > **Cron demo** > **Run workflow** > **Run workflow**.
3. Wait about 20 seconds, refresh. A green check means it worked. A new commit appears.

## Edit it from your phone
1. Open `.github/workflows/cron-demo.yml`.
2. Tap the pencil icon, change it, tap **Commit changes**.
3. Change the schedule on the `cron:` line. Format: minute hour day month weekday, in UTC. Example `0 8 * * *` is every day at 08:00 UTC.

## Honest limits
- Scheduled runs are best effort. GitHub can delay them 5 to 30+ minutes at busy times.
- Minimum interval is 5 minutes.
- On public repos, GitHub turns off the schedule after 60 days with no repo activity. The commits from this workflow count, but if it is ever disabled, open Actions and press Enable.
- Free for public repos with no minute limit. Do not put secrets in a public repo.
