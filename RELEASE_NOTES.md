# DIALMARQ release notes

> DialSoft Marquee: texts that scroll across the menus of The Major BBS v10
>
> Marquee 1.0 to 2.3 by Richard Iglar (1996-1997).
> Version 3 by Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALMARQ\DIALMARQ.RLN.

## v3.0.3 (2026-12-26) Entry screens open

> Settings, Add and Edit no longer lock up the caller who opens them

Fixed
- In the setup menu, **S** (settings), **A** (add), **E** (edit) and **T** (text
  file editor) locked up the channel: the screen never came and no key was
  taken any more. The BBS locks the keyboard until such a screen has been sent,
  and Marquee forgot to send it. 3.0.1 and 3.0.2 both have this fault.

Changed
- The Exit box of the entry screens starts out empty, as in the other DIAL
  modules. SPACE picks SAVE or QUIT, ENTER confirms.

Your marquees, texts and settings stay as they are.

## v3.0.2 (2026-12-25) Straight frames

> The screens show as they should, and marquees keep out of the way

Fixed
- The setup menu, the help and the caller's page came out torn on a real BBS:
  the right edge of each frame landed on the next line. The rows were 79
  columns wide plus a hidden screen-pause mark, and the BBS breaks a line that
  counts 80. Every screen now stays within 77 columns, the lists and the entry
  screens too.
- A marquee now waits two seconds at a menu before it starts. Modules that
  look for a free channel once a second, such as DIALHOT (HotKeys), could be
  shut out while a marquee was running.
- No marquee is drawn while another module holds the caller at a menu and asks
  not to be disturbed (the boxes of DIAL2FA, for example).

Your marquees, texts and settings stay as they are.

## v3.0.1 (2026-12-25) Marquee is back

> The 1997 Marquee, rebuilt for The Major BBS v10

New
- Runs on The Major BBS v10. No activation code and no trial period.
- Up to 40 marquees (20 before). Every change works at once, with no restart.
- **V** shows a marquee before you turn it on. **I** brings in the marquees and
  texts of version 2.x.
- `[USER]`, `[TIME]`, `[DATE]` and `[ONLINE]` in a text are filled in for each
  caller.
- `;stop` and `;start` are remembered from call to call.
- Texts changed or copied into the DIALMARQ folder show up by themselves.
- Marquees stop at the first key a caller types, so games and /SNOW can start.
  They rest after 15 minutes without a key.
- Graffiti: a list where you delete single messages, a wait between messages,
  a level for bad language, and the writer's name if you want it.
- A marquee can need a key, and RIP callers get them only if you say so.

Fixed
- A message or text with a % sign in it could stop the BBS.
- Every caller could add graffiti, whatever key was set.
- The audit trail and bad language switches did not do what they said.
- Names and texts that were too long, and more than 20 marquees, wrote over
  memory of the BBS.
- The text editor opened any file on the BBS computer. Now only .MAR files in
  the DIALMARQ folder.
- After a marquee command, other modules could show the wrong texts.

Good to know
- It needs a module page in the Menu Tree, or the BBS does not load it.
- The general settings of 2.x are not carried over.
- Tested on a simulated BBS, not on a real board yet. The import from 2.x was
  not tried with a data file from a real board either.
