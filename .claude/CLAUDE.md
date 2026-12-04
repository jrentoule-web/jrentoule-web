# Rentoule Projects website: notes for Claude Code

The live public website. Static HTML, CSS and JS on Netlify (see `README.md`).

## Production rules

- **Pushing to `main` publishes the live site within about 80 seconds.** Never push to, merge into or force-push
  `main`, and never deploy to production, without the owner's explicit approval for that specific change.
- Work on a branch (`site/<topic>`), push the branch, open a pull request and check its Netlify deploy preview.
  Previews are marked noindex by `netlify.toml`. The owner approves and merges.
- After an approved release, confirm the change is live with `curl` before reporting success.

## Privacy

- This repository is **public**, and the site publishes files from the repository root. Never add internal business
  information, pricing methods, credentials, client documents or client personal details anywhere in it.
- Keep Claude Code files inside `.claude/`, which is not published.

## Content

- This site is the source of truth for public branding, messaging, terminology, values and the client journey.
  Changing any of those is a business decision for the owner, not an editing choice.
- The shared header, footer and head live in `tools/partials/`. Run `python3 tools/rp_build.py` after editing a partial.
