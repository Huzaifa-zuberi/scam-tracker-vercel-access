# Vercel Access & Deployment Info

Saved: 2026-09-04

## Account
- Vercel username: `huzaifa-zuberi`
- Team/scope: `huzaifa-zuberi-s-projects`
- GitHub repo: https://github.com/Huzaifa-zuberi/scam-tracker

## Production URL
- https://scam-tracker-nine.vercel.app

## Current deployment
- URL: https://scam-tracker-afxbrhlov-huzaifa-zuberi-s-projects.vercel.app
- Inspector: https://vercel.com/huzaifa-zuberi-s-projects/scam-tracker/5R9Bya7XnzpUMbfRGnU6Dh6Tj9oU

## Current deployment (2026-09-04, AI guide: built-in instant answers + caching)
- URL: https://scam-tracker-lx573y273-huzaifa-zuberi-s-projects.vercel.app
- Inspector: https://vercel.com/huzaifa-zuberi-s-projects/scam-tracker/fL9trTTJjM9dXMCbnJPUN53ACsQx

## Environment variables (set in Vercel Project Settings)
- `GEMINI_API_KEY` — set as a Production Secret (hidden). Stored locally in `.env` (git-ignored).
- `GEMINI_MODEL` — default `gemini-flash-latest`
- `HIBP_API_KEY` — optional, for breach-check
- Deployment excludes `.env` via `.vercelignore`; the key is injected via env vars only.

## Project IDs (from .vercel/project.json)
- projectId: `prj_RNjAvApB0NUSPY1D3bTNd8jCbeaY`
- orgId: `team_HnvlF9PfYVFtnFItT8MXRq7g`

## How to deploy again
```powershell
cd "C:\Users\DELL\OneDrive\Documents\antigravity&claude\scam-tracker"
vercel.cmd            # preview
vercel.cmd --prod     # production
```

## Notes
- Python 3.12 (set via .python-version)
- Sqlite DB lives in /tmp on Vercel (ephemeral) - reports do NOT persist across cold starts.
- To make reports persist, wire up a hosted database (Turso/Supabase) and set DB path via env var.