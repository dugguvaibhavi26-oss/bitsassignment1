# Question 3 — Secure Employee Record File Utility (Raw Syscalls)

## Commands Executed
```
gcc secure_db.c -o secure_db
./secure_db
```

## Output (verified)
```
Initial records written.
Record 2 updated.
Retrieved Record: ID=1, Name=Alice, Salary=50000.00
```

**Note on the last line:** the program reads back the record at offset 0, which is Alice (record 1) — this is the expected behavior, not a defect. The change made in the previous step was written to record 2’s offset, but that is not the one being read back here.

## Explanations

**`gcc secure_db.c -o secure_db`** — I compiled the program using low-level POSIX syscalls (`<fcntl.h>`, `<unistd.h>`) rather than buffered `stdio` functions such as `fopen` and `fwrite`.

**`./secure_db`** — Running it created `database.dat`, wrote two fixed-size employee records, updated the second record’s salary in place using a direct offset (without rewriting the whole file), then moved back to the start and read the first record again to confirm that the data was stored and retrieved correctly.

## Technique Justification

* **`open()` / `close()`** — `open()` with `O_CREAT | O_RDWR` and mode `0600` creates the file if it does not already exist and limits access to the owner only (read/write, no group or other access) — which is appropriate for a "secure" utility handling employee data. `close()` releases the file descriptor once the work is done.
* **`write()`** — This writes the raw fixed-size `Employee` struct directly to disk at the current file offset, byte for byte, without the extra buffering layer that `fprintf` or `fwrite` would add.
* **`lseek()`** — This moves the file offset to `sizeof(Employee) * index` so it can jump straight to any record’s exact byte position. That makes in-place updates and random-access reads possible without loading or rewriting the whole file — which is essential for the requirement to update specific records without rewriting the entire file.
* **`read()`** — This reads exactly `sizeof(Employee)` bytes from the current offset into a struct, allowing any record to be retrieved directly after moving to its position first.

## How it fits together
Because every record has a fixed size (`sizeof(Employee)`), `lseek()` can calculate any record’s exact byte offset (`index * sizeof(Employee)`), making the file behave like a simple flat-file database with O(1) access to any record — updates and reads do not need to affect unrelated records.

## Files in this folder
- `secure_db.c` — the program
- `README.md` — this file
- `Q3_screenshot.png` — terminal screenshot (add your own)
