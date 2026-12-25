# Aniverse

Aniverse is a dark, anime-inspired community concept for original characters, character galleries, fandom group chats, and staff moderation. This folder contains a responsive front-end demo built with plain HTML, CSS, and JavaScript. It has no build step.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server. For example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` from this folder.

## Demo features

- Responsive dark theme, Aniverse eye mark, original character illustrations, and profile cards.
- Character index, category filters, search, save button states, character profiles, and an example profile with a red `⚠️ SPOILERS` banner.
- Character form with name, bio, universe, personality, powers, spoiler flag, and up to eight local image previews.
- Group directory and chat preview with a local message composer.
- Super Admin / Moderator Admin desk preview with approve, reject, report-review, ban, and official-character upload entry points.
- Gmail-only sign-in entry point.

Demo actions stay in the browser and reset on refresh. The form uses a sample portrait for a submitted character; selected images are previewed locally and are not stored or uploaded. The character review queue, moderation tools, roles, and chat are mock data.

## Production setup still required

This repository is a front-end prototype, not a production community service. Before opening sign-ups or using real user content, connect:

1. **Google sign-in:** Configure Google Identity Services or Firebase Authentication with Google as the only provider. Verify the ID token on the server and enforce the allowed account policy there; never trust a client-side role or email check.
2. **API and database:** Add server endpoints and persistent storage for users, original characters, image metadata, review decisions, reports, bans, and group membership. Validate and authorize every mutation on the server.
3. **Image storage:** Use a private upload flow with file type, size, and dimension checks, malware scanning, access rules, and deletion support. Do not store uploaded images as browser object URLs.
4. **Admin permissions:** Assign Super Admin and Moderator Admin roles in trusted server-side data. Check permissions on every action. Keep an audit log for approvals, rejections, and account actions.
5. **Realtime chat:** Add authenticated message delivery, rate limits, report/block tools, retention rules, and channel-level spoiler guidance.
6. **Privacy and safety:** Add terms, privacy notice, content reporting, age-appropriate protections, account deletion, and a clear takedown process before inviting the public.

The staff desk is labeled as a demo to make the missing server authorization clear. The preview must not be treated as a real moderation system.

## Public GitHub Pages deployment

The included workflow builds no dependencies and publishes this folder to GitHub Pages when pushed to the `main` branch of a repository. Put the contents of this folder at the repository root (or adjust the workflow if keeping the `aniverse/` subfolder), then enable **Settings → Pages → GitHub Actions**.

After the first successful run, the live demo link is shown in the repository’s **Settings → Pages** section. A public repository can be created from the GitHub account that will own the project, then this folder can be committed and pushed there. The current workspace is the separate ECC repository, so it should not be used as Aniverse’s public home.

## Files

- `index.html` — page structure and demo routes
- `styles.css`, `admin.css` — responsive interface styling
- `app.js` — local demo interactions and sample content
- `assets/` — hand-authored SVG logo and original character artwork
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow

## License

Released under the MIT License. See `LICENSE`.
