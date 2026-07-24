# Question 4 — Real-Time Log Monitoring Pipeline

## Commands Executed
Terminal pane 1 (monitor):
```
touch system.log error_report.log
tail -f system.log 2>/dev/null | grep --line-buffered "ERROR" | tee -a error_report.log
```

Terminal pane 2 (log writer, run while pane 1 is still watching):
```
echo "INFO: Server started" >> system.log
echo "ERROR: DB connection failed" >> system.log
echo "ERROR: Timeout on request" >> system.log
```

## Output (verified)
Pane 1 / `error_report.log` only shows the ERROR lines — the INFO line never appears:
```
ERROR: DB connection failed
ERROR: Timeout on request
```

## Explanations

**`touch system.log error_report.log`** — I created the log file to be monitored and the report file where the error entries will be stored.

**`tail -f system.log 2>/dev/null`** — I launched `tail -f` in follow mode so it continually streams any new line added to `system.log` in real time, and redirected stderr to `/dev/null` so short-lived "file not found" style errors do not clutter the terminal.

**`| grep --line-buffered "ERROR"`** — I piped the live stream into `grep` to keep only the lines containing `ERROR`. `--line-buffered` is especially useful here — without it, `grep` would be block-buffered and would not appear immediately when reading from a pipe instead of a terminal.

**`| tee -a error_report.log`** — I sent the filtered ERROR lines into `tee -a`, which performs two tasks at once: it displays the line in the terminal and appends it to `error_report.log`, so there is no need to run separate commands to view the output and keep a persistent record.

**`echo "..." >> system.log`** — I simulated new log activity being written by the "server" in a second terminal to confirm that the pipeline in pane 1 picks it up live.

## Technique Justification

* **`tail -f`** — This is efficient for real-time monitoring because it does not re-read the whole file each time; it watches for file growth and only outputs the new bytes.
* **Pipes (`|`)** — These allow `tail`, `grep`, and `tee` to run as connected processes, so filtering happens as data arrives rather than after the fact.
* **`/dev/null`** — This acts as a destination for unwanted stderr output, keeping the monitoring view clean without losing stdout.
* **`grep --line-buffered`** — This is necessary because the input arrives through a pipe rather than a terminal; it disables `grep`'s default block buffering so matches appear immediately instead of waiting until a larger chunk has built up.
* **`tee -a`** — This avoids the need for two separate commands (one to display output and one to save it); `-a` appends so previous error history in the report is not lost each time the pipeline is restarted.

## Files in this folder
- `README.md` — this file (the script is a command pipeline rather than a standalone file)
- `Q4_screenshot.png` — screenshot of a split terminal (add your own)
