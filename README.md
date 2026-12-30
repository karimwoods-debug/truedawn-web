# truedawn.web.id

The website of True Dawn Interactive. Plain HTML and CSS, no build step. `public/` is the whole site.

## Changing it
Everything is in `public/index.html`; look for the comments.
- **Social media and contact:** add `href="..."` to a link and "Coming soon" disappears.
- **A game's Play button:** add `href="..."` and "In development" becomes a button.
- **Draft tagline:** Setan Pun Takut's tagline is labelled "Draft" until an ustadz approves it. Then delete its `<small>Draft</small>`; if it is not approved, delete the whole line.
- **Founder photo:** put it in `public/img/` and swap the `KJ` circle as the comment shows.

To see it locally: `python3 -m http.server -d public`, then open http://localhost:8000.

## Publishing with Plesk
Plesk pulls the `main` branch, so a push to `main` goes live.
1. Plesk > truedawn.web.id > Git > Add Repository, with this repository's address and branch `main`.
2. Deploy to a folder of its own, `/truedawn-web`, not the folder the game uses.
3. Hosting Settings > Document root: `truedawn-web/public`. Note the old value first: setting it back brings the old site back.
4. For automatic updates, copy the webhook URL from the repository's settings in Plesk into GitHub > Settings > Webhooks.
