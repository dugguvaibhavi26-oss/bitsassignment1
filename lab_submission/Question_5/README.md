# Question 5 — Evaluating vi Recovery Mechanisms After a Crash

## Evaluation of vi Recovery Mechanisms

1. **Swap files (`.swp`)** — `vi`/`vim` automatically creates a hidden swap file (for example, `.filename.swp`) as soon as editing begins. It is updated continuously in the background while changes are being made, even if the file has not been saved yet. After a crash, running `vi -r filename` reads this swap file and restores the buffer to its most recently tracked state.

2. **Undo history / persistent undo (`undodir`)** — Standard undo history exists only in memory and is lost immediately if the process ends unexpectedly. If `undofile`/`undodir` is configured explicitly, undo history is written to disk and can survive a reboot, but that option is not the default behavior of vi.

3. **Registers** — Any text that has been yanked or deleted and stored in registers exists only in RAM. None of it remains available after a crash.

4. **Backup files (`~` files)** — When `backup` is enabled, vi keeps a copy of the file as it existed before the current edit started. This helps protect against a bad overwrite, but it does not help recover unsaved changes made during the crashed session.

5. **Auto-recovery** — Some `vim` builds include autosave-style plugins or macros, but plain `vi` does not provide built-in autosave beyond the swap file mechanism.

## Most Reliable Strategy

**The swap file recovery mechanism (`vi -r filename`) is the most dependable option.**

**Justification:** The swap file is the only one of these mechanisms that is both automatic — requiring no extra setup — and continuously updated at the block level as the user types, not only when a save occurs. Undo history is lost unless `undodir` was configured beforehand, registers never persist, and backup files only capture the state before the edit began, not the in-progress work. The swap file specifically preserves the changes made since the last save, right up to the moment of the crash, which is exactly what is needed to recover a session that ended before a save.

## Files in this folder
- `README.md` — this file
- `Q5_screenshot.png` — optional, only if required by your instructor
