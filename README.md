# raiyancho.github.io

The home page at https://raiyancho.github.io/: one address that links to every project published on GitHub Pages.

- `index.html` is the whole site (no build step). When it loads it asks GitHub's API for this account's public repositories and lists every one with GitHub Pages turned on, newest first, so a new project appears here as soon as its Pages site is live.
- `projects.json` controls the list: `pin` (these come first, in this order), `hide` (never shown), `names` (display names), `notes` (a description to use instead of the repository's), and `fallback` (shown if GitHub's API is unavailable; anonymous visitors get 60 API requests an hour).
- The name and bio at the top come from the GitHub profile.

GitHub serves this repository at the root address because of its name (`<user>.github.io`), from the `main` branch.
