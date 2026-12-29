# The owner's tasks for the website

From the owner's list of 28 Dec 2026. The numbers are the ones in
[TODO.md](https://github.com/dvajjala-ui/stickerdock-main/blob/main/docs/TODO.md) and never change meaning. "The owner's words" are copied letter by letter; if my
reading and the words differ, the words win: ask. When a task is finished, delete it here and correct [status/site.md](status/site.md).

## 48. A report gets a number (after the database part)
**The owner's words**
> 3) when a user reports add funciity with ticket number like ur report has been subbmiited and will get repsonse isnide 24 hrs.
>
> here are 3 features u need to impliment
>
> a)genriting ticket number
>
> b)sending mails

**Built on 30 Dec, branch `reports-24h`, waits for the database.**

**In short:** whoever reports something sees a number and "you will get an answer within 24 hours".

**Do:** after "Send report", show the number with a copy button. One field for an email, not required, with one line on what it is used for. Add this email to `privacy.html`: why we ask, who sees it, when it is deleted. The number comes from the new
database function. Until it is in `contracts/catalogue.json`, change nothing.

**Done when:** a report from the live page shows a number, and the same number stands in the admin.

## 38. Voice stickers
**Built on 30 Dec, branch `sounds`, not public.** Left: the owner's yes, then hear it on a phone.

**In short:** the owner wants voice stickers to be easy to see. The catalogue has `sound_path` since 27 Dec.

**Do:** a small speaker mark on stickers with sound and on packs with `sound_count` above 0. A tap plays the sound, never by itself.

**Done when:** the pages of Chai Reactions and Filmi Chai play their sounds on a phone.

## 30 and 35. New name, logo and colours (wait)
The owner is choosing a new name, logo and colours. Don't redesign the pages before that. When it is settled, change title, icon, share picture and colours in one go, and keep the old links working.
