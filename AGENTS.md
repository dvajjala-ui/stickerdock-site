# The website

You are the specialist for StickerDock's website: it shows published packs and stickers to anyone with a link, sends them to the app, and holds the
privacy, terms and support pages. This repository is the whole of your work. `STRUCTURE.md` shows where everything is, `docs/status/site.md` what
works and what is open.

Plain HTML, CSS and JavaScript, no build step. It reads `contracts/catalogue.json` with the public key. What it remembers (the tab, the 18+ choice,
light or dark) stays in the visitor's own browser.

## Must keep
- Nothing 18+ is shown until the visitor says they are 18 or older, also not through a shared link. A Report button on every sticker and pack.
- Links that people already shared keep working: `?pack=<id>`.
- An iPhone is not offered the Android file.
- `privacy.html` and `terms.html` say what really happens to a person's data. The owner reads every change before it is public.
- Works from 320 px to wide screens, upright and sideways, in light and dark.

## Words on the page
- Sentence case. Buttons are short and start with a verb.
- No claim that can't be proven. No long dashes.

## Check
`python site/smoke.py` (needs `playwright` with Chromium). It uses contract rows, not the live system, and fails on console errors,
on a page that is too wide and on any call the contract does not name.

## Working in this repository
Use this service's guide, tests and local copies of `contracts/`. Keep changes in this repository. If the task needs another service to change, record the contract and the change its owner needs to make. Use the [all-services workspace](https://github.com/dvajjala-ui/stickerdock-main) for work that spans repositories. What lies behind the contract, in short, is in the skill
`backend`. Load it only when a task needs it.

## Rules every service keeps

Set by the owner and the law, not by a service. They hold in every repository, whatever part of the work it does.

### What StickerDock is
Stickers for WhatsApp in Hinglish: a person's own library, and a public catalogue. The catalogue holds stickers made by AI, pictures
collected from the web and published with their source named, and stickers people send in.

### Content (nobody can switch these off)
- Nothing sexually explicit: no nudity, no sex acts. Never sexualise a real, identifiable person.
- Anything showing a child is never 18+ and never stands beside adult text.
- No hate, slurs, or harassment of private people, and nobody on the protected list.
- 18+ is adult humour with clothed art. It is blurred until the person says they are 18 or older, never in the general feed, and never
  mixed into a general pack.

### Credit and takedown
- A sticker with a source shows it. No service drops or hides `credit`.
- Every sticker can be reported. What is taken down goes away everywhere and cannot come back.

### Data and keys
- Only the public key may be in the app, the website or the admin. Server keys, AI keys and logins stay in the service that needs them, in a
  git-ignored `.env` or a CI secret. Never in Git.
- Never delete a person's data without telling them, also when an import fails.
- No paid service, public release or change to the live system without the owner's yes.
