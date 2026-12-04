# LOFI data actions

Scheduled GitHub Actions that keep the LOFI app's Supabase data fresh
(Chartmetric, Last.fm, RA, YouTube, Beatport, Traxsource, BBC Essential Mix, scoring, ML retrain).

This repo is public so the workflows run on GitHub's free runners. It holds **only
workflow files**. Each run checks out the code from the private `LarsGroep/LOFI` repo
(branch `backup-23-11`, or `main` for the XGBoost retrain) using the `LOFI_REPO_TOKEN` secret.

## Repository secrets

| Secret | Used by |
| --- | --- |
| `LOFI_REPO_TOKEN` | all: fine-grained token with read-only **Contents** on `LarsGroep/LOFI` |
| `SUPABASE_URL` | all |
| `SUPABASE_SERVICE_ROLE_KEY` | all (the tinder tables have row level security, so the anon key reads nothing) |
| `CHARTMETRIC_REFRESH_TOKEN` | queue_similar, scrape_flagged, scrape_cm_extended, backfill_booked |
| `YOUTUBE_API_KEY` | ld_youtube_monitor |
| `NEXT_APP_URL` | bulk_memos (optional) |

Run logs on a public repo are visible to anyone. Never print secrets in a script.
