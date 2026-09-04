# Usage

Database path defaults to `/var/lib/provctl/events.db`. Override with
`--db <path>` on any subcommand, or `$PROVCTL_DB`.

## `provctl watch`

```sh
sudo provctl watch [--db path] [--quiet]
```

Attaches all five eBPF probes, streams decoded events to stdout, and
persists them to SQLite in batches (every 150ms or 256 events, whichever
comes first). **Requires root** (or `CAP_BPF`+`CAP_PERFMON`) and kernel BTF.

- `--quiet` — persist events without printing them (useful for running as a
  long-lived background daemon).

Stop with Ctrl+C (SIGINT) or SIGTERM — provctl flushes any buffered events
before exiting.

Sample output:

```
15:04:05.123 FORK    ppid=1234 -> pid=5678 (bash)
15:04:05.124 EXEC    pid=5678 ppid=1234 /usr/bin/curl (curl)
15:04:05.140 CONNECT pid=5678 -> 185.199.109.133:443 (curl)
15:04:05.141 OPEN    pid=5678 /home/user/Downloads/file.zip (curl)
15:04:05.200 EXIT    pid=5678 code=0 (curl)
```

## `provctl trace <path>`

```sh
provctl trace [--db path] <path>
```

Reconstructs a file's provenance from recorded history:

1. Who first opened/wrote the path, and what that process connected to
   just before (the likely download source).
2. Every later open of the same exact path by a different process
   (copy, extraction, antivirus scan, a shell about to exec it).
3. Every time the path was executed, and — one level deep — what that run
   connected to or spawned.

No root needed; only reads the database `watch` already wrote.

**Limitation:** matches by exact path string. A file renamed or extracted
under a new name breaks the chain unless `watch` was running and recorded
both the old and new path being opened by the same process. See
[Known Limitations & Roadmap](Known-Limitations-and-Roadmap).

## `provctl timeline <pid>`

```sh
provctl timeline [--db path] <pid>
```

Every recorded event for one process — its own start/exit, every file it
opened, every connection it made, every child it spawned — merged and
sorted by time. This is the "flight recorder" view.

## `provctl ps`

```sh
provctl ps [--db path] [--all]
```

Prints the recorded process tree (parent → children), built from the
`processes` table. By default shows only processes that haven't recorded an
exit; `--all` includes exited ones too.
