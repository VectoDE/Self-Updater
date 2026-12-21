# GitHub workflows and published sites

What runs in `.github/workflows/`, which automation still waits for activation, and where the documentation and the
configuration builder are published.

## Active workflows

`.github/workflows/branch-cleanup.yml` keeps only branches that are still needed. It deletes a branch only with proof
that it was merged: a merged pull request in this repository whose head is that branch and whose head SHA still equals
the branch tip. It never deletes `main`, the default branch, protected branches, branches with an open pull request, or
unmerged branches. A manual run defaults to a dry run; scheduled runs and runs after a pull request is closed delete.
Also enable "Automatically delete head branches" under Settings > General > Pull Requests.

## Staged for activation

The connected GitHub App installation has no `workflows` permission (creating `.github/workflows/*.yml` via the
connector returns `403 Resource not accessible by integration`), so this workflow waits here:

- `issue-checklist-guard.yml` - reopens closed issues that still contain unchecked task-list items or open sub-issues
  (on close and in a daily sweep).

Owner: either grant the app the Workflows permission, or move the `*.yml` in this folder to `.github/workflows/` (same
filename) in the GitHub web UI. Until then this automation is **not active**.

## Where things are published

| Address                                 | What it serves                                                                                                                                                                                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| https://self-updater.pages.dev/         | The configuration builder on Cloudflare Pages. `npm run build:site` builds `site/` into `site/dist`; `site/_headers` sets the security headers. The deployment is configured in Cloudflare Pages, not in this repository. |
| https://vectode.github.io/Self-Updater/ | Only a redirect to the builder: `.github/workflows/pages.yml` publishes `site/moved.html` as `index.html` and `404.html` on GitHub Pages.                                                                                 |
| The documentation                       | Not published separately. README and `docs/` live in the repository; the [README](../../README.md) links every document.                                                                                                  |
