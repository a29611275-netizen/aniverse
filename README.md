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
- Demo identity `gojoadmin@gamil.com` opens the Super Admin preview. There is no password; this is a public UI simulation, not authentication.

Demo actions stay in the browser and reset on refresh. The form uses a sample portrait for a submitted character; selected images are previewed locally and are not stored or uploaded. The character review queue, moderation tools, roles, and chat are mock data.

## Production setup still required

This repository is a front-end prototype, not a production community service. Before opening sign-ups or using real user content, connect:

1. **Google sign-in:** Configure Google Identity Services or Firebase Authentication with Google as the only provider. Verify the ID token on the server and enforce the allowed account policy there; never trust a client-side role or email check.
2. **API and database:** Add server endpoints and persistent storage for users, original characters, image metadata, review decisions, reports, bans, and group membership. Validate and authorize every mutation on the server.
3. **Image storage:** Use a private upload flow with file type, size, and dimension checks, malware scanning, access rules, and deletion support. Do not store uploaded images as browser object URLs.
4. **Admin permissions:** Assign Super Admin and Moderator Admin roles in trusted server-side data. Check permissions on every action. Keep an audit log for approvals, rejections, and account actions.
5. **Realtime chat:** Add authenticated message delivery, rate limits, report/block tools, retention rules, and channel-level spoiler guidance.
6. **Privacy and safety:** Add terms, privacy notice, content reporting, age-appropriate protections, account deletion, and a clear takedown process before inviting the public.

The staff desk is labeled as a demo to make the missing server authorization clear. The preview identity is public and anyone can use it. It must not be treated as a real moderation system or used to protect real data.

## Public GitHub Pages deployment

The public source repository is [a29611275-netizen/aniverse](https://github.com/a29611275-netizen/aniverse). GitHub Pages deploys the root of this project on pushes to `main`.

**Live demo:** [https://a29611275-netizen.github.io/aniverse/](https://a29611275-netizen.github.io/aniverse/)

## Files

- `index.html` — page structure and demo routes
- `styles.css`, `admin.css` — responsive interface styling
- `app.js` — local demo interactions and sample content
- `assets/` — hand-authored SVG logo and original character artwork
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow

## License

Released under the MIT License. See `LICENSE`.
