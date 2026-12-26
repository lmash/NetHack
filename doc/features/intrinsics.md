# F3 intrinsics notes (`#intrinsics`)

Status: **done** (storage, prayer turn, page, test).

## How to use it

`#intrinsics` opens a page of notes about your hero:

    Your notes (pick a line to change it; Esc when done):

     Lawful Human Valkyrie

     Intrinsics / Extrinsics
     a - [X] Cold resistance
     b - [ ] Fire resistance
     ...
     g - Protection: 2
     h - [X] Can pray
     i - Turn last prayed: 6171 (412 turns ago)

- **Pick a line** (its letter) to tick or untick it. It changes at once and
  the page is shown again, so you see the `[X]` appear. In tty the list is
  two pages (`>` and `<`); curses usually fits it on one.
- **Protection** and **Turn last prayed**: pick the line and type the
  number. Return alone keeps the old value. To clear the turn, type 0.
- **Esc** (or Return without picking) closes the page. Changes are kept as
  you make them.
- **The turn last prayed fills itself in** whenever you pray, from the
  moment you begin praying. Answering "no" to "Are you sure you want to
  pray?" doesn't count. For a game started before this feature, type the
  turn in once.
- **You tick everything else yourself**, including "Can pray". The game
  often gives you an intrinsic without telling you, and whether you can
  pray depends on a hidden timeout, so filling these in would reveal what
  the hero doesn't know.
- It takes no game time.

The intrinsics listed: cold, fire, magic, poison, shock, sleep, acid,
disintegration and stone resistance; searching, reflection, see invisible,
invisible, stealth, warning, telepathy, fast, very fast, teleportitis,
teleport control, free action, slow digestion, regeneration, levitation.

## How it works

- **Storage:** `struct intrinsic_notes` (`include/decl.h`) in
  `svi.inotes`: a bit mask of ticked intrinsics, `can_pray`, `protection`,
  `last_prayed` (0: not known). One struct per hero, so a co-op hero would
  get their own.
- **Bits:** `enum inote_bits` in `src/insight.c`. The bit numbers are
  saved, so never renumber them: add new intrinsics at the end of the enum.
  The display order is `inote_lines[]`, separately.
- **Prayer:** `dopray()` (`src/pray.c`) sets `last_prayed = svm.moves`
  after `can_pray(TRUE)` succeeds ("You begin praying to ..."). No random
  numbers.
- **Page:** `dointrinsics()` (`src/insight.c`) shows `inote_menu()`, a
  `PICK_ONE` menu, in a loop: each pick toggles a tick or asks for a number
  (`inote_getnum()`), then the page is shown again; no pick ends it. The
  ticks are in the line text (`[ ]`/`[X]`), not menu preselection: curses
  doesn't mark selected lines, so a first version with a `PICK_ANY` menu
  looked as if picking did nothing. A turn later than now is refused.
  Returns `ECMD_OK`.
- **Header:** alignment, race adjective and role (female name if there is
  one), capitalised: what the hero knows about themself.

## Save file: EDITLEVEL 4, old saves still load

The notes are saved at the end of the game state (`savegamestate()`, after
the Lua data). **`EDITLEVEL` 3 → 4.**

Saves from EDITLEVEL 3 still load:

- `check_version()` accepts any file from `VERSION_COMPATIBILITY` up to
  this version. It was 5.0.0, which let saves from EDITLEVEL 0–2 through
  too, although they can't be read (EDITLEVEL 1–3 changed `mapseen`). It
  is now `0x05000103L`: 5.0.1 EDITLEVEL 3.
- `uptodate()` remembers the accepted file's version;
  `savefile_incarnation()` returns it.
- `restgamestate()` reads the notes only if that version is at least
  `INOTES_INCARNATION` (`0x05000104UL`, in `patchlevel.h`). Older saves
  start with no notes.
- `sys/unix/install-play.sh` only stops for saves older than the
  EDITLEVEL in `VERSION_COMPATIBILITY`.

**For the next save-format change:** do the same. Append new data, gate
reading it on `savefile_incarnation()`, and keep `VERSION_COMPATIBILITY`
unless the old data can no longer be read.

## Checked

- Golden scenario `intrinsics` (wizard mode): ticking, unticking,
  Protection, a declined prayer (turn stays "not known"), a real prayer
  ("Turn last prayed: 1 (3 turns ago)"), editing the turn, a future turn
  refused, non-numbers refused, save/restore. `selftest` passes. With the
  `dopray()` line removed, it fails at the prayer check.
- The other five scenarios are unchanged.
- A copy of a real EDITLEVEL 3 save (a Valkyrie on Dlvl 11, T:31476) loads
  in the new build, saves in the new format and loads again.
- `restore.c` and `version.c` compile with `-DSFCTOOL`.
- Curses, by hand in a scratch folder: picking `a` turns the line into
  `[X] Cold resistance` at once.
- Not checked: curses in a scenario (the harness drives tty only). Loading a
  save from before EDITLEVEL 3 (none was at hand); it should now be refused
  with "Version mismatch".
