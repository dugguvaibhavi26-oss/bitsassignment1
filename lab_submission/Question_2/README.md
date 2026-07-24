# Question 2 — Zombie-Safe Server Process Monitor

## Commands Executed
```
gcc server_monitor.c -o server_monitor
./server_monitor
```

## Output (verified)
```
Parent monitoring Child (PID: 793). Waiting 3 seconds...
Child (PID: 793) is unresponsive. Terminating...
Child successfully terminated and reaped.
```
(PID will differ on each run — this is expected since it is assigned by the OS.)

## Explanations

**`gcc server_monitor.c -o server_monitor`** — I built the C source into an executable binary. No warnings appeared, which confirmed that the syscalls were used with the correct signatures.

**`./server_monitor`** — Running the program created a child process that slept for 10 seconds to simulate a stalled request handler. The parent waited only 3 seconds before checking on it, found it still active through `WNOHANG`, ended it forcefully, and reaped it — matching the expected unresponsive-child scenario.

## Technique Justification

* **Process creation (`fork()`)** — This was used to create a separate child process for the simulated request, so the parent (acting as the server) can continue monitoring instead of blocking on the request itself.
* **Non-blocking check (`waitpid(pid, &status, WNOHANG)`)** — `WNOHANG` allows the parent to check whether the child has exited without freezing if it has not. A return value of `0` specifically means "still running," which is how the program decides that the child has exceeded its time limit.
* **Zombie prevention** — After `kill()`, I call `waitpid(pid, &status, 0)` a second time — this blocking call reaps the now-dead child and removes its entry from the process table. Without that second call, the terminated child would remain a zombie until the parent exits.
* **Signal handling (`kill(pid, SIGKILL)`)** — `SIGKILL` is used here because it cannot be caught, blocked, or ignored — which makes it suitable for a process that is assumed to be unresponsive (a catchable signal such as `SIGTERM` might never be handled if the process is genuinely stuck).

## How it fits together
`fork()` creates the concurrency, `waitpid(..., WNOHANG)` gives the parent a way to monitor without blocking, and `kill()` combined with a final blocking `waitpid()` provides a clean way to terminate and reap a misbehaving child — directly addressing the "excessive child processes / unresponsive server" problem described in the prompt.

## Files in this folder
- `server_monitor.c` — the program
- `README.md` — this file
- `Q2_screenshot.png` — terminal screenshot (add your own)
