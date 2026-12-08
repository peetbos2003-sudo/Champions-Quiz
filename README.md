# Champions Pubquiz

Live pubquiz for the *Dinner of Champions* Christmas party (Friday 11 December 2026).
The quiz master runs the beamer from a laptop; five teams answer on one phone each.

## Addresses

| Who | Address |
|---|---|
| Teams (in the QR code) | `https://peetbos2003-sudo.github.io/Champions-Quiz/` |
| Quiz master: choose screen | `…/Champions-Quiz/#host` |
| Beamer | `…/Champions-Quiz/#beamer` |
| Remote | `…/Champions-Quiz/#remote` |

The quiz master pages ask for the host PIN once; the device remembers it.

## One-time setup

1. **Database:** in Supabase, open *SQL Editor*, paste the whole of `setup.sql`, click *Run*.
2. **Host PIN:** in the same SQL Editor, run (with your own PIN, at least 8 characters):
   ```sql
   select private.set_host_pin('your-own-pin');
   ```
   Never put the PIN in this repository: it is public.
3. **Website:** on GitHub, *Settings → Pages → Branch: main, folder: / (root) → Save*.

## Questions and photos

Everything happens on the remote (`#remote`), in the lobby:

- **Questions:** in the "Kerstquiz vragen" sheet, select the rows (columns A to P, header row may be included), copy, and paste them under *Vragen uit de sheet*. Click *Vragen laden*. This replaces the current questions. The list then shows each question with any warnings (missing answer, missing photo).
- **Preview:** *Toon op beamer* shows a question on the beamer without timer or answers; *Met antwoord* shows the answer too. *Stop voorbeeld* goes back to the lobby.
- **Photos:** upload them under *Foto's*. The file name must match the *Foto* column (the extension doesn't matter). Photos are shrunk and stored privately; only the beamer shows them.
- Rounds starting with **Extra** or **Reserve** are reserve questions: after the last regular question the quiz goes to the finale, with a button to play a reserve question first. A round starting with **Test** is a warm-up that scores no points.

Scoring: correct answer = *Punten*; fastest correct answer +1 (multiple choice and open). Estimate: everyone within the margin scores, or without margin the closest team. Multiple answers: points per correct answer, up to *Aantal antwoorden*. The quiz master can mark any non-multiple-choice answer right or wrong.

The database setup changed on 8 December (photos): run `setup.sql` once more in Supabase. It keeps your PIN, teams and questions.

## Before the party

Supabase pauses free projects after about a week without use. Do the dry run in the week before
11 December, and open the dashboard once on the day itself to make sure the project is awake.
