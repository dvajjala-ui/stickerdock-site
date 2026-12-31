# The website: what works, what is open

The newest fact wins: correct a line instead of adding one below it.

## Works
- 27 Dec: "Get the app" links to the newest file in `stickerdock-app` (`site/smoke.py`). This repository is public: Vercel's free plan blocks a private repository's commit unless the Vercel account's owner wrote it.
- 26 Dec, the Vercel production build from `stickerdock-site` loaded the live catalogue. The existing GitHub Pages links still return HTTP 200.
- 25 Dec, `site/smoke.py`: search through the server, best match first; the age question before anything 18+, also for a shared link; a Report button on
  every sticker and pack; source credit; contrast; five screen sizes; an iPhone gets no Android file.
- 25 Dec, on the live page: every link and all 444 sticker files answered.

## Open
- **Sound marks** (task 38). Stickers and packs with sound are marked, and the button plays it on a tap, never by itself. The browser smoke test passed with a stand-in player. Hearing it on a phone is still open.
- **Report numbers** (task 48). The website's own Report gives a number. The database's report clock (`20261230000001`) is live; "by mail" becomes true only once report mails are switched on in the database.
- **No address for takedown requests** (owner). `TAKEDOWN_EMAIL` in `site/contact.js` is empty, so every page only points to the Report button.
- **Honest pages** (owner, 30 Dec). `privacy.html`, `terms.html`, `support.html` and `about.html` now agree about accounts, sync and backup, and have a part about stickers
  people send in. Gone: "new ones every day", adding to a cloned WhatsApp, "checked for quality" and long dashes. New: the website's own Report button, and that Google sees a
  visitor's address through the fonts. Not legal advice; a lawyer has not read them.
- Every page loads its fonts from Google. Serving them from here would keep visitors' addresses from Google.
- A page to ask for an account and its data to be deleted. Google Play wants one once the app has accounts.
- Nobody has yet tapped "Open in the app" on a phone and seen the app open.
- Not built: a page per pack that search engines can find, a sitemap, a sign-up for testers.
- Keep the old GitHub Pages address available for shared links. Test a shared pack and its app handoff on a phone.
