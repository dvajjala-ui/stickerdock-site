# The website: what works, what is open

The newest fact wins: correct a line instead of adding one below it.

## Works
- 27 Dec: "Get the app" links to the newest file in `stickerdock-app` (`site/smoke.py`). This repository is public: Vercel's free plan blocks a private repository's commit unless the Vercel account's owner wrote it.
- 26 Dec, the Vercel production build from `stickerdock-site` loaded the live catalogue. The existing GitHub Pages links still return HTTP 200.
- 25 Dec, `site/smoke.py`: search through the server, best match first; the age question before anything 18+, also for a shared link; a Report button on
  every sticker and pack; source credit; contrast; five screen sizes; an iPhone gets no Android file.
- 25 Dec, on the live page: every link and all 444 sticker files answered.

## Open
- **Report numbers: built on branch `reports-24h` (on top of `sounds`), not public** (task 48, 30 Dec). **Merge only after the database's `20261230000001` is live.** The owner
  reads the two new points in `site/privacy.html` first. "By mail" is only true once report mails are switched on in the database.
- **Sound marks: built on branch `sounds`, not public** (task 38, 30 Dec). "With sound" on stickers and packs, a button that plays it, never by itself. Checked by
  `site/smoke.py` with a stand-in player. Hearing one on a phone is still to do. It needs nothing else and can be merged on the owner's yes.
- **No address for takedown requests** (owner). `TAKEDOWN_EMAIL` in `site/contact.js` is empty, so every page only points to the Report button.
- **Read `privacy.html`, `terms.html`, `support.html` and `about.html` on branch `honest-pages`** (owner, 30 Dec; it goes on top of `reports-24h`). The terms now agree with
  the privacy page about accounts, sync and backup, and have a part about stickers people send in. Gone: "new ones every day", adding to a cloned
  WhatsApp, "checked for quality" and long dashes. New: the website's own Report button, and that Google sees a visitor's address through the fonts.
  Not legal advice; a lawyer has not read them.
- Every page loads its fonts from Google. Serving them from here would keep visitors' addresses from Google.
- A page to ask for an account and its data to be deleted. Google Play wants one once the app has accounts.
- Nobody has yet tapped "Open in the app" on a phone and seen the app open.
- Not built: a page per pack that search engines can find, a sitemap, a sign-up for testers.
- Keep the old GitHub Pages address available for shared links. Test a shared pack and its app handoff on a phone.
