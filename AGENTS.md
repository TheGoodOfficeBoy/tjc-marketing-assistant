# AGENTS.md — AI Agent Guide for `tjc-marketing-assistant`

This repository is a static HTML/CSS/JS web portal deployed directly to **GitHub Pages** (`https://thegoodofficeboy.github.io/tjc-marketing-assistant/`) for the TJC bidding team (**TJC ทีมประมูล**). There is no build step or bundler; files are served as-is.

## Directory Map

| Path | Purpose | Edit Policy |
|---|---|---|
| `index.html`, `app.html`, `profile.html`, `admin.html`, `team-members.html` | Active production entry pages served at root URLs | **Keep in root** so live GitHub Pages URLs never break. |
| `pages/` | Standalone secondary tool pages (`Ot-portal-page.html`, `QT_EKC.html`) | Safe to add new standalone tools here. |
| `assets/css/` | Shared stylesheet (`styles.css`) | Shared across active pages (`./assets/css/styles.css`). |
| `assets/js/` | ES modules (`firebase.js`, `login.js`, `profile.js`, `admin.js`, `app-page.js`, `app.js`) | Keep relative `./firebase.js` imports intact inside `assets/js/`. |
| `assets/images/logos/` | Brand and tool logos (`TJC_320x320.png`, etc.) | Place new logos/icons here. |
| `assets/images/team/` | Team member avatar images used by `team-members.html` | Place new team avatars here. |
| `archive/` | Historical backups and legacy experiments (`backup-*.html`, `app-v.0.0.1.html`, `game.js`) | **Do not edit or wire into production** unless the user explicitly asks. |

## Key Conventions

1. **Preserve Live URLs**: Never move `index.html`, `app.html`, `profile.html`, `admin.html`, or `team-members.html` out of the repository root without adding redirects or explicit user approval.
2. **Dual Theme Support**: `app.html` and `assets/css/styles.css` support two themes toggled via `html.light` (saved in `localStorage.theme`):
   - Default (`html`): **Cyber Dark** (dark navy surface, neon cyan/pink/yellow accents)
   - Light (`html.light`): **Lab Light** (bright frost surface, teal/crimson accents)
   - Any new UI added to `app.html` must maintain high contrast and clean styling in **both** themes.
3. **Relative Paths**: Because the site is served under the `/tjc-marketing-assistant/` subpath on GitHub Pages, always use **relative paths** (e.g., `./assets/css/styles.css`, `assets/images/logos/TJC_320x320.png`, `profile.html`), never leading-slash root paths like `/assets/...`.
4. **No Build Pipeline**: Keep dependencies vanilla HTML/CSS/ES Modules (or CDN imports as already used for Firebase & Google Fonts).
5. **Firebase Config**: `assets/js/firebase.js` contains the client Firebase configuration used by Auth/Firestore/RTDB modules. Do not modify Firebase project settings unless requested.
6. **Before Pushing**:
   - Check that all `href` and `src` paths in modified HTML files resolve to existing files.
   - Verify `app.html` renders cleanly in both **Lab Light** and **Cyber Dark** modes.
