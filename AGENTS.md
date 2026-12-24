# The website

**Job:** show published packs to anyone with a link, send them to the app, and hold the privacy, terms and support pages.
**Knows the rest only through** `contracts/catalogue.json`, read with the public key. It stores nothing about visitors.

Plain HTML, CSS and JavaScript, no build step. `site/index.html` is the shop window, `site/page.css` styles the text pages, and
`site/contact.js` holds the one contact address.

## What is behind the contract
A hosted Supabase project, read over HTTPS with the public key, and public file storage for the pictures. The skill `backend`
(`.claude/skills/backend/SKILL.md`) has the little more there is to know. Load it only for a task that touches the network.

## Must keep
- 18+ packs hidden until the visitor turns them on. The Report link on every pack.
- Links that people already shared keep working: `?pack=<id>`.
- An iPhone is not offered the Android file.
- `privacy.html` and `terms.html` say what the app and the platform really do. The owner reads every change before it is public.
- Works from 320 px to wide screens, upright and sideways, in light and dark.

## Check
`python site/smoke.py` (needs `playwright` with Chromium). It uses contract rows, not the live system, and fails on console errors,
on a page that is too wide and on any call the contract does not name.

## Borrowed files
The platform or the factory owns these. They are copies: change them there first, then copy them here.
- `contracts/`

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

## The other services
They live in their own repositories. This one knows them only by their contract. If a task needs a change there, say what has to change and in which contract. Don't rebuild it here, and don't guess how it works inside.
