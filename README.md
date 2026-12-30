# Games site

Home page for the games of Kyr Xtz, served at https://kyrxtz-games.ddns.net/. The old address,
https://upracer.ddns.net/, must keep working: apps already installed open their privacy and challenge links there.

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
`app-ads.txt`, and keep the old addresses working for the apps already installed.

Static HTML and one `styles.css`. No build step. The heading font is Barlow Condensed (SIL Open Font License, see `fonts/`).
