# Games site

Home page for the games of Kyr Xtz, served at https://kyrxtz-games.ddns.net/. The old address,
`upracer.ddns.net`, was retired on 2026-12-31. App versions built before the move still link to it.

| Path | What |
|---|---|
| `/` | All games |
| `/upracer/` | UpRacer |
| `/orerivals/` | Ore Rivals, with its privacy policy and terms |
| `/queenstrike/` | Queenstrike, with its privacy policy and terms |
| `/terrabite/` | Terrabite, with its privacy policy and terms |

**Never move or rename these:** `/privacy.html`, `/terms.html` and `/c.html` are used by the UpRacer app and its store
pages, `/app-ads.txt` has to be at the root, and `/orerivals/privacy.html`, `/queenstrike/privacy.html` and `/terrabite/privacy.html` are used by those
apps and their store pages.

Moving to another address: links inside the site are relative. Change `kyrxtz-games.ddns.net` in the `og:image` lines and in
`app-ads.txt`, then the links in the apps and on their store pages. Installed apps keep the old links until they are updated.

Static HTML and one `styles.css`. No build step. The heading font is Barlow Condensed (SIL Open Font License, see `fonts/`).
