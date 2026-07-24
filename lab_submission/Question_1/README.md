# Question 1 — Duplicate Submission Detection & Backup Script

## Commands Executed
```
mkdir submissions && touch submissions/file1.txt submissions/file2.txt submissions/file3.txt
echo "hello" > submissions/file1.txt; echo "hello" > submissions/file2.txt; echo "world" > submissions/file3.txt
chmod +x process_submissions.sh
./process_submissions.sh
cat report.txt
```

## Output (verified)
```
Files Processed: 3
Duplicates Found: 1
Files Backed Up (Unique): 2
```
`backup/` ends up containing `file1.txt` and `file3.txt` — `file2.txt` was skipped because its content hash matched `file1.txt`.

## Explanations

**`mkdir submissions && touch ...`** — I set up the working directory and three sample submission files to reflect a small batch of student uploads.

**`echo "hello" > file1.txt / file2.txt`, `echo "world" > file3.txt`** — I assigned the same content to two files on purpose so I could verify that the duplicate-checking logic identifies a match instead of simply finishing without noticing it.

**`chmod +x process_submissions.sh`** — I made the script executable so it can be run directly with `./process_submissions.sh` rather than using `bash process_submissions.sh`.

**`./process_submissions.sh`** — Running the script processed all files in `submissions/`, detected the duplicate entry, and copied only the two unique files into `backup/`.

**`cat report.txt`** — I reviewed the report to confirm that the counts (3 processed, 1 duplicate, 2 backed up) matched the result I expected from the test data.

## Technique Justification

* **Hash generation (`md5sum "$file" | awk '{print $1}'`)** — I relied on `md5sum` to create a fingerprint of the file *content* rather than the filename, so two submissions with different names but identical content are still treated as duplicates. `awk` removes the filename that `md5sum` prints alongside the hash, leaving only the hash value for comparison.
* **Associative array (`declare -A seen_hashes`)** — This was used as a quick lookup table (hash → seen/not seen), allowing duplicate checks to run in O(1) time instead of scanning the backup folder again for each file.
* **Error redirection (`2>> "$ERRORS"`)** — I appended standard error (file descriptor 2) to a separate `errors.log` so permission issues or missing-file problems do not clutter the terminal or get mixed into the report.
* **Output redirection (`>` vs `>>`)** — I used `>` once at the start to create or clear `report.txt` and `errors.log` for a fresh run, then `>>` for each later write so the lines build up instead of overwriting one another.
* **`mkdir -p`** — This was used so the script does not fail if `backup/` already exists from a previous execution.

## Files in this folder
- `process_submissions.sh` — the script
- `README.md` — this file
- `Q1_screenshot.png` — terminal screenshot (add your own)
