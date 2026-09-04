# provctl

**provctl** is an eBPF-based process/file/network **provenance tracker and
flight recorder** for Linux. One capture engine, two questions:

- **"Where did this file come from?"** → [`provctl trace <path>`](Usage#provctl-trace-path)
- **"What did this process do?"** → [`provctl timeline <pid>`](Usage#provctl-timeline-pid)

```
$ provctl trace ~/Downloads/payload.sh
cp (pid 132382)
  ↓ opened /home/user/Downloads/payload.sh                (08:49:49)
  ↓ opened by bash (pid 132380)                            (08:49:49)
  ↓ executed as payload.sh (pid 132384)                    (08:49:49)
        -> spawned curl (pid 132385)                       (08:49:49)
```

That output is from a real recorded run on the developer's machine, not a
mockup — see [Architecture](Architecture) for how it's built and
[Known Limitations & Roadmap](Known-Limitations-and-Roadmap) for what it
can't yet do.

## Wiki contents

- **[Installation](Installation)** — building from source, requirements,
  and (once available) distro packages.
- **[Usage](Usage)** — every subcommand, its flags, and what it needs
  (root vs. read-only).
- **[Architecture](Architecture)** — the five eBPF hooks, the event flow
  from kernel ring buffer to SQLite, and why each hook was chosen.
- **[BPF Hooks Reference](BPF-Hooks-Reference)** — per-hook attach point,
  event fields, and why fentry vs. tracepoint was chosen for each.
- **[Known Limitations & Roadmap](Known-Limitations-and-Roadmap)** — what
  v1 deliberately doesn't do yet, and why.

## Quick links

- Source: https://github.com/thefoulowl/provctl
- License: MIT
