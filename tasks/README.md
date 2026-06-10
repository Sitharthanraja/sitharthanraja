# Tasks — tasks.sitharthanraja.com

A lightweight personal task manager: add day-to-day tasks and reminders, set
due dates and priorities, and mark them completed. Everything is a single
static page (`index.html`) with no backend — tasks are saved in the browser's
localStorage, so they stay private to you.

## Features

- Add tasks with optional due date/time, priority (high/medium/low) and notes
- Mark tasks completed / re-open them, edit or delete tasks
- Filters: All / Today (due today + overdue) / Active / Completed
- Overdue and due-today highlighting, sorted by due date and priority
- Browser notification reminders when a task is due (while the page is open)
- Export / Import JSON backup, to move tasks between browsers or devices
- "Clear completed" to tidy up

## Where it lives

Right away it works as part of the main site at:

    https://sitharthanraja.com/tasks/

## Setting up the subdomain tasks.sitharthanraja.com

GitHub Pages allows only **one** custom domain per repository, so the
subdomain needs one of the following:

### Option A — separate GitHub Pages repo (simplest)

1. Create a new repository, e.g. `sitharthanraja/tasks`.
2. Copy `tasks/index.html` from this repo into its root as `index.html`.
3. In the new repo: Settings → Pages → enable Pages from the `main` branch.
4. Still in Settings → Pages, set **Custom domain** to
   `tasks.sitharthanraja.com` (this creates a `CNAME` file).
5. At your DNS provider, add a CNAME record:

       Type:  CNAME
       Name:  tasks
       Value: sitharthanraja.github.io

6. Wait for DNS to propagate, then tick **Enforce HTTPS** in the Pages
   settings.

### Option B — Cloudflare Pages (if DNS is on Cloudflare)

1. In the Cloudflare dashboard: Workers & Pages → Create → Pages →
   connect this GitHub repository.
2. Set the build output directory to `/` (no build command needed).
3. Add `tasks.sitharthanraja.com` as a custom domain for the project —
   Cloudflare creates the DNS record automatically.
4. Optionally also attach `sitharthanraja.com` so one deployment serves both.

After the subdomain works, you can change the "Tasks" link in the main
site navigation from `tasks/` to `https://tasks.sitharthanraja.com`.

## Note on data

Tasks are stored in localStorage of the browser you use. They are not
synced across devices — use Export/Import for backups or to move data.
If cross-device sync is needed later, the page can be upgraded to use a
small API (e.g. Cloudflare Workers + D1) without changing the UI.
