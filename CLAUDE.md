# brumeats-website

The public website for the Brum Eats YouTube channel, at https://brumeats.com.

## How it runs
- Static HTML served by GitHub Pages from `main` of `Zestra120190/brumeats-website` (custom domain via `CNAME`).
- Domain registered and DNS managed in Cloudflare.
- `index.html` is the homepage (self-contained CSS/JS). Its latest-episode player asks a Cloudflare Worker
  (source in `worker/`) for the newest video ID; that worker only answers brumeats.com.
- Extra pages are folders with an `index.html`, e.g. `giveaways/christmas-2026/` → `brumeats.com/giveaways/christmas-2026/`.
  Use root-absolute paths (`/favicon.ico`) for shared assets in sub-pages.
- Local preview: `python3 -m http.server 8765` in this folder, then open http://localhost:8765/.

## Safety rules
- Pushing to `main` publishes the live site: always ask Jack before any push.
- Work on a branch per change; ask before merging into `main`.
- Giveaway T&Cs are legal text Jack supplies: keep his wording; flag issues rather than silently rewording.
