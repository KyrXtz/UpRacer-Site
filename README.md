# Games site

Home page for the games of Kyr Xtz, served at https://upracer.ddns.net/ (a neutral address is planned).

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

Moving to another address: links inside the site are relative. Change `upracer.ddns.net` in the `og:image` lines and in
`app-ads.txt`, and keep the old address working for the apps already installed.

Static HTML and one `styles.css`. No build step. The heading font is Barlow Condensed (SIL Open Font License, see `fonts/`).
