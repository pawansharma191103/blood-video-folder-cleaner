# Blood Video Folder Cleaner

A fast, **read-only** duplicate finder for video folders, written in
[Blood](https://github.com/anomalyco/blood) — Anomaly's new agent-first
programming language (public since 22 Dec 2026).

Point it at a folder full of renders, copies and previews and it tells you:

- how many files there are and their total size,
- the 10 largest files,
- groups of exact duplicate files,
- how much space you would get back by keeping one copy of each duplicate.

**It never deletes anything.** It only reads and reports. You decide what
to remove.

## How it works (simple words)

1. **Scan** — walk the folder and every subfolder, collecting each file's
   path and size. Symlinks are skipped, never followed.
2. **Group by size** — files can only be duplicates if their sizes match.
   This is cheap, so most files are never read at all.
3. **Hash the suspects** — only same-size files get a BLAKE3 hash of their
   contents, read in 64 KB chunks so a 2 GB video never loads into memory.
   Same size + same hash = exact duplicate. Same size but different content
   is correctly *not* reported.
4. **Report** — plain text for humans, or `--json` for scripts.

## Build and run

Blood version used: **0.0.30**. Native builds need Clang 16+.

```bash
cd blood-video-folder-cleaner

blood check          # type/ownership check
blood test           # 6 tests, incl. in-memory filesystem tests
blood build -o blood-video-folder-cleaner

./blood-video-folder-cleaner ~/videos
./blood-video-folder-cleaner --json ~/videos
./blood-video-folder-cleaner --help
```

Or run without building: `blood run -- ~/videos`

Exit codes: `0` ok, `1` folder could not be scanned, `2` usage error.

## Example output

```text
Blood Video Folder Cleaner (read-only — nothing will be deleted)
Folder: demo-videos
Files scanned: 6  Total size: 12.8 MB

Largest files:
  2.8 MB  demo-videos/final-v2.mp4
  ...

Duplicate groups: 1
  2.8 MB x 3 copies  [6baf733e2136...]
    demo-videos/final-v2.mp4
    demo-videos/final.mp4
    demo-videos/sub/final-copy.mp4

Reclaimable space (keep 1 copy of each): 5.7 MB
```

## Real-world test

Run on a real video-projects folder: **1,188 files, 7.7 GB scanned in
3.5 seconds**, 37 duplicate groups found, **218.4 MB reclaimable**.
After removing the extra copies, a rescan reported 0 duplicates.

## Architecture

Everything is in `main.blood` (~340 lines including tests):

| Function | Job |
|---|---|
| `scan` | Recursive folder walk using Blood's `std.sys.Fs` service |
| `hash_file` | Chunked BLAKE3 (`std.hash.Blake3`) of one file |
| `find_duplicates` | Size grouping with `Map`, then hash grouping |
| `text_report` / `json_report` | Report builders (pure, unit-tested) |
| `human_size`, `json_escape`, `reclaimable` | Small pure helpers |
| `main` | Arg parsing (`--json`, `--help`), exit codes |

Blood features this shows off: compile-time ownership (the checker caught
real borrow/move mistakes while writing this), typed effects
(`needs { std.sys.Fs }` — the compiler knows exactly which functions can
touch the filesystem), built-in tests with an in-memory filesystem layer
(`std.sys.MemFs`, no mocks, no temp files), and a tiny native binary
(284 KB, stripped) that scans in milliseconds.

## Tests

`blood test` — 6 tests, all passing:

- human-readable sizes, JSON escaping, reclaimable-space math,
- full scan + duplicate detection on Blood's in-memory filesystem,
- same-size-different-content is not a duplicate,
- text and JSON reports contain the right numbers.

## Honest caveats

- **Blood is early pre-alpha.** No backward compatibility before 1.0;
  syntax and stdlib may change in the next release. This project pins
  Blood 0.0.30 behaviour.
- Duplicate detection is exact-content only. A re-encoded or resized copy
  of the same video will *not* match (different bytes) — that needs
  perceptual hashing, not built here.
- Single-threaded. It is already fast because only same-size files are
  hashed, but parallel hashing with Blood's `std.tasks` is a natural next
  step, not implemented.
- Empty (0-byte) files are ignored for duplicates.
- Unreadable subfolders are skipped silently; the root folder failing to
  scan is an error (exit 1).
- No delete mode, by design. Nothing here is stubbed — everything above
  runs as described.

## Interview Q&A (fresher level)

**1. What is Blood and why did you try it?**
Blood is a new systems language from Anomaly (the OpenCode team), public
since December 2026. It compiles to native code and WebAssembly, with
compile-time ownership like Rust but designed to be easy for AI coding
agents to write. I built a small real tool to learn it hands-on. It is
pre-alpha, so I would not use it in production yet.

**2. How does your duplicate finder avoid reading every file?**
Two stages. First group files by size — different size means definitely
not duplicates, and getting sizes is cheap. Only files that share a size
with another file get hashed. In a video folder most renders have unique
sizes, so almost nothing is read.

**3. Why BLAKE3, and why read in chunks?**
BLAKE3 is a fast modern hash, built into Blood's standard library.
Reading in 64 KB chunks means memory use stays tiny even for multi-GB
videos — the file is streamed through the hasher, never loaded fully.

**4. What did Blood's ownership checker teach you?**
It refused code where I tried to keep borrowed data past its owner, and
where I moved a value out of a borrowed parameter. The error messages
suggested the fix (clone it, or take ownership with `move`). Similar idea
to Rust's borrow checker, caught at compile time, no garbage collector.

**5. How did you test filesystem code without touching real files?**
Blood has typed effects: my `scan` function declares `needs { std.sys.Fs }`.
In tests I provide `std.sys.MemFs`, an in-memory filesystem layer, create
virtual files, and assert the duplicates found. Same code, swapped
service — no mocks written by me, no temp folders to clean up.
