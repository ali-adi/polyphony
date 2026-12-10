# Polyphony Performance Audit (macOS / APFS)

Date: 2026-11-27
Target: `/Users/ali/root/projects/polyphony` (~2.8k LOC across 11 modules)
Scope: Full-stack performance audit (wall-clock latency, parallel fan-out, runtime overhead, disk footprint), assuming **macOS-only (APFS)** and allowing **security-guard relaxation** where guards dominate latency for single-user local use. All benchmarks were run locally at **$0 cost** with zero `agy` calls.

---

## Executive Summary

Measured against a synthetic medicoder-scale repository (7,283 files, 135.7 MB apparent, 300 commits / 1,950 loose objects, `env/` + `datasets/` provisioned), Polyphony currently misses sub-second targets across delegation, parallel fan-out, apply, and GC — dominated by **four bottlenecks**:

1. **Global `delegate.lock` serialization** — 5 parallel `delegate()` calls serialize completely (**9.1–9.5 s** wall time; 5th caller waits **7.0–7.7 s**), starving running workers' `claim`/`save_running`, `cancel`, and `refresh`.
2. **Workspace creation + `mode: clone` provisioning + snapshot commit** — **1,618 ms** per job (`git clone --no-hardlinks` 508 ms + `_overlay_working_tree` 599 ms + `provision(clone)` 438 ms) and **~47.6 MB** real physical writes/job.
3. **Synchronous `shutil.rmtree()` on critical paths** — **326 ms** per job (**69%** of single-job `apply()`, **51%** of `apply_many(5)`, **83%** of `gc(5)` held *inside* `delegate.lock`).
4. **`apply_many()` redundant git/filesystem work + `copy_git()` symlink walks** — **3,219 ms** for 5 jobs (**62** git spawns + **30** full `os.walk(git_dir)` traversals at **+25.6 ms/call** with 2,244 loose objects, scaling to **+56.8 ms/call** at 5,000 loose objects).

### Current vs. Projected Performance (Medicoder-Scale Repo)

| Operation | Current (Measured Median) | After Phase 1–3 Fixes (Projected) | Speedup |
|---|---:|---:|---:|
| Single `delegate()` (warm usage cache) | **1,707 ms** (`1,618` ws + `89` worker) | **~300–450 ms** (clean repo: **~260 ms**) | **~4–6×** |
| 5× parallel `delegate()` fan-out | **9,062–9,466 ms** (max lock wait **7.7 s**) | **~500–900 ms** (parallel, no convoy) | **~10–18×** |
| `jobs.snapshot()` (10 edits + 2 new) | **519 ms** | **~120–160 ms** | **~3.5×** |
| Single `apply()` (10 files) | **470 ms** | **~60–90 ms** | **~5–7×** |
| `apply_many()` (5 jobs × 10 files) | **3,219 ms** (62 git spawns, 30 walks) | **~250–350 ms** (~10 git spawns, 0 walks) | **~10×** |
| `jobs.gc()` (5 expired jobs) | **1,880 ms** (blocks all locks for 1.56 s) | **<5 ms** foreground (async `.trash` unlink) | **>350×** |
| Active watcher idle wakeups (10-min job) | **~12,000 wakeups** + 21 `ps -A` + 38 MB re-read | **0 idle wakeups**, 0 `ps` while streaming, `O(bytes)` | — |
| `status()`/`wait()` completion wake lag | **+500 ms avg** (up to 1,000 ms) | **<1 ms** (`kqueue` `EVFILT_VNODE`/`EVFILT_PROC`) | **>500×** |
| Real physical disk written (5 jobs) | **~238 MB** (~47.6 MB/job) | **~0–39 MB** (CoW / `--shared` + `link`) | **>6×** |

---

## Benchmark Environment & Synthetic Fixtures

- **Host:** macOS 26.5.2 (`25F84`, APFS), Apple M1 Pro (8 cores, 16 GB RAM), Python `3.14.2` (`.venv`), `git 2.56.1`.
- **Small repo baseline:** 101 tracked files (5 dirs), 20 commits (235 packed / 25 loose objects), 20 untracked files, 2 uncommitted edits, `.env` — **177 files, 0.48 MB apparent / 0.84 MB `du -sk`**.
- **Medicoder-scale fixture** (mirroring `projects/medicoder/project.yaml`):
  - 2,001 tracked files (80 nested dirs), 300 commits (5,958 packed objects in 1.37 MB packfile + 1,950 loose objects = 7.62 MB)
  - 500 untracked/ignored files = **29.14 MB** (`scratch_out/` 250 untracked 14.57 MB + `results_local/` 250 ignored 14.57 MB)
  - Provisioned dirs: `env/` (**2,501 files / 79.12 MB** + `pyvenv.cfg`), `datasets/smoke/` (100 files / 5.83 MB), `datasets/tuning/` (200 files / 13.67 MB)
  - 10 uncommitted edits, `.env`
  - **Total:** **7,283 files, 135.72 MB apparent / 155.04 MB `du -sk`**.
- All timings report **median (p95)** across `n = 3–20` runs; all `/tmp/polyphony-bench-*` directories were deleted after measurement.

---

## Ranked Performance Bottlenecks

### P0-1. Global `delegate.lock` Serialization & Worker Convoy Effect
**Locations:** `polyphony/jobs.py:116, 153-170, 178, 202, 215, 371, 457, 1074`; `polyphony/server.py:278-291, 308-314`

One global `fcntl.flock` file (`$POLYPHONY_HOME/delegate.lock`) guards **every** repo, job, MCP server process, worker, and CLI invocation. `open(..., "w")` creates a distinct open file description per call (serializing sibling threads as well as processes) and unnecessarily truncates (`O_TRUNC`) before locking.

**All 8 `store.lock()` call sites:**
1. `server.py:278-291` (`delegate`): Holds the global lock across `_check_ready()`, the entire `jobs.create_job()` (`Workspace.create` + `provision` + `copy_git`), AND `jobs.launch()` (`proc.wait(timeout=30)`).
2. `server.py:308-314` (`revise`): Holds the global lock across `project_for()`, `_check_ready()`, `jobs.revise()`, and `jobs.launch()`.
3. `jobs.py:202-212` (`claim`): Every spawned worker must acquire the global lock before it can even start `agy`. Under a 5-job fan-out, worker #1 cannot claim until queued `delegate()` calls release the lock; if queueing exceeds `QUEUE_GRACE_SECONDS = 60` (`jobs.py:31, 199`), `_stuck()` falsely marks queued jobs `"died"`.
4. `jobs.py:215-223` (`save_running`): Acquired **4–6× per worker** (`worker.py:30, 36, 43, 72`; `jobs.py:589, 607`). Any active `delegate()` or `gc()` delays worker state transitions and `status()`/`wait()` visibility across all repos.
5. `jobs.py:456-473` (`cancel`): Cannot kill a runaway job in Repo B while Repo A is cloning or running `gc()`.
6. `jobs.py:178-191` (`JobStore.refresh`): Any dead/stuck job blocks `status()`/`wait()`/`list_jobs()` behind any slow `delegate()`/`gc()`.
7. `jobs.py:371-375` (`launch`): Redundantly re-locks, re-loads `job.json`, and rewrites `queued_at` just written by `create_job()` (`:349`) or `revise()` (`:443`).
8. `jobs.py:1074-1083` (`gc`): Holds the global lock **around synchronous `shutil.rmtree()`** (`:1083`).

**Measured serialization (`store.lock()` + `Workspace.create()` + `provision()`, medicoder-scale, n=3):**

| Concurrency | Processes: Wall Median (p95) | Processes: Lock Wait Median (p95 / max) | Threads: Wall Median (p95) | Threads: Lock Wait Median (p95 / max) |
|---:|---:|---:|---:|---:|
| 1 | 2,112.9 (2,169.6) ms | 0.13 (5.81 / 6.44) ms | 1,608.2 (1,754.3) ms | 0.16 (0.23 / 0.23) ms |
| 3 | **5,363.7** (5,668.1) ms | 1,546.8 (3,293.8 / 3,369.6) ms | **5,231.6** (5,253.4) ms | 1,612.6 (3,587.4 / 3,593.2) ms |
| 5 | **9,465.6** (10,111.2) ms | 3,366.9 (7,008.2 / **7,654.5**) ms | **9,061.6** (9,329.8) ms | 3,526.9 (7,235.8 / **7,695.1**) ms |

**Fix:**
- Split into (a) **per-job lock** (`jobs/<id>/job.lock`, opened `O_CREAT|O_RDONLY`) for `claim`/`save_running`/`refresh`/`cancel`/`revise`, and (b) **microsecond slot lock** held *only* to check `active_count` and write a `"creating"` placeholder `job.json` (releasing before `Workspace.create()`, `provision()`, and `launch()`, removing the placeholder on failure).
- Add a **per-repo lock** around `apply()`/`apply_many()` (currently unlocked — concurrent `apply()` calls race on `.git/index.lock` and `_save()`/`_put_back()`).

---

### P0-2. Workspace Creation, Overlay Copies, `provision(clone)` & Disk Footprint
**Locations:** `polyphony/workspace.py:57-258`; `polyphony/jobs.py:305-366`

A single `create_job()` spawns **11–13+ git/cp subprocesses** and physically duplicates `.git/objects`, all tracked files, and all untracked/ignored overlay files.

**Measured breakdown (n=5):**

| Phase | Small Median (p95) | Medicoder Median (p95) | Share (Medicoder) |
|---|---:|---:|---:|
| `git clone --no-hardlinks --separate-git-dir` | 62.0 (62.5) ms | **507.8** (519.4) ms | 32.4% |
| `rev-parse HEAD` + `remote remove origin` | 17.4 (18.3) ms | 18.7 (19.2) ms | 1.2% |
| `_overlay`: `diff --name-only` + `_is_withheld` | 9.0 (10.3) ms | 13.1 (13.8) ms | 0.8% |
| `_overlay`: `git diff --binary` + `git apply --binary` | 16.0 ms | 24.9 ms | 1.6% |
| `_overlay`: `git ls-files` (×2 calls) | 15.6 (18.1) ms | 25.0 (26.4) ms | 1.6% |
| `_overlay`: Python `_copy_tree` (`shutil.copy2`, 500 files / 29.1 MB) | 7.2 (7.7) ms | **136.8** (152.1) ms | 8.7% |
| `_overlay`: snapshot `git add -A` + `diff --cached` + `commit` | 84.9 (88.3) ms | **385.1** (448.9) ms | 24.6% |
| `ws.provision()` (`cp -Rc`: `env/` 387.5 + `smoke/` 18.5 + `tuning/` 32.0) | — | **438.3** (440.5) ms | 28.0% |
| **Uninstrumented `Workspace.create()` + `ws.provision()`** | **219.8** (221.4) ms | **1,618.0** (1,634.2) ms | **100%** |

**Measured macOS/APFS alternatives on exact same medicoder-scale repo (n=5):**

| Strategy | Median (ms) | p95 (ms) | Notes |
|---|---:|---:|---|
| `git clone --no-hardlinks` (current, head-to-head) | 528.0 | 535.8 | Copies loose objects + pack + zlib checkout |
| `git clone --local` (hardlinks) | **891.3** | 916.8 | **1.69× SLOWER** on APFS (1,950 `link(2)` sibling-link updates — avoid!) |
| **`git clone --shared` (alternates)** | **253.4** | 271.3 | **2.08× faster**; 0 object copies/links; pure checkout |
| `git clone --depth 1` (`file://`) | 358.0 | 363.0 | Shallow pack + checkout |
| `git worktree add --detach` | 230.9 | 234.7 | Fast, but mutates source `.git` & writes job objects into source (`worktree remove`: 105.6 ms) |
| APFS `cp -Rc` whole repo (all 7,283 files incl. `.git`, `env/`, `datasets/`, overlay) | 1,285.6 | 1,309.4 | Beats current end-to-end (`1,618 ms`) with ~0 physical bytes; `.git` only: `409.5 ms` |
| Overlay 500 files (29.1 MB): `shutil.copy2` vs **`ctypes` `libc.clonefile(2)`** | 117.3 vs **61.0** | 123.7 vs 63.1 | **1.92× faster**, 0 physical bytes (`cp -Rc` 2 dirs: `83.3 ms`; per-file `cp -c`: `1,803 ms`) |
| Provision `env/` + `datasets/`: `clone` seq / `clone` 3-thread / **`mode: link`** | 442.9 / 428.4 / **0.57** | 470.1 / 444.1 / 0.72 | **`mode: link` is 777× faster** and creates 0 extra inodes to delete later |

**Disk footprint (medicoder-scale: 1 job vs. 5 jobs):**

| Strategy | 1 Job Apparent | 1 Job `du -sk` | 5 Jobs Apparent | 5 Jobs `du -sk` | Est. True Physical APFS Bytes Written |
|---|---:|---:|---:|---:|---|
| **Current** (`Workspace.create` + `provision(clone)`) | 136.16 MB | 156.21 MB | 680.80 MB | 781.05 MB | **~47.6 MB/job (~238 MB / 5 jobs)** (`git/` 10.5 + `src/` 7.8 + overlays 29.4 MB physically copied; `env/` + `datasets/` CoW ≈ 0) |
| **APFS `cp -Rc` whole repo** | 135.98 MB | 155.04 MB | 679.90 MB | 775.21 MB | **~0 MB data blocks** (CoW extents shared; metadata for ~7,283 files/job) |
| **`git worktree` / `--shared` + `provision(link)`** | **5.62 MB** | **7.82 MB** | **28.10 MB** | **39.10 MB** | **7.82 MB/job (39.1 MB / 5 jobs)** (or **~0 MB** with `clonefile` worktree) |

*(Note: on APFS, `du -sk` sums per-inode `st_blocks` and double-counts shared CoW extents.)*

**Key secondary findings in `_overlay_working_tree()`:**
- **Even on a 100% clean repo**, it runs 6 git subprocesses (`diff --name-only`, `diff --binary`, 2× `ls-files`, `add -A`, `diff --cached --quiet`).
- The **385.1 ms** snapshot commit is driven by `git add -A` hashing all 250 untracked `scratch_out/` files (14.6 MB) into 250+ new loose git objects — which then also inflates `_first_symlink(git_dir)` on every subsequent git call.
- `_copy_tree` runs 6–8 `stat`/`lstat` syscalls per file + per-file `d.parent.mkdir(parents=True, exist_ok=True)`.

**Fix (macOS-only, single-user):**
1. **Default `provision` for read-only dirs (`env/`, `datasets/*`) to `mode: link`** (`-442 ms` at `delegate`, `-150+ ms` at `rmtree`, `-2,800 inodes/job`). Seatbelt `(deny file-write*)` already prevents `check` from writing outside `WORKDIR`.
2. **Use `git clone --shared` (alternates)** instead of `--no-hardlinks` (`-275 ms`, `0` object copies; relax `workspace.py:297` `alternates` unlink — git treats alternates strictly read-only, and unsandboxed `agy` can already read the source repo). *If keeping strict isolation:* clone `.git` via APFS `cp -Rc` / `copyfile(COPYFILE_CLONE)`. Do **not** use `--local` hardlinks on APFS (`891 ms`) or `git worktree` (pollutes source `.git/objects`).
3. **Replace `shutil.copy2` in `_copy_tree` with `ctypes` `libc.clonefile(src, dst, CLONE_NOFOLLOW)`** (`-76 ms`, `0` physical bytes) + single `os.lstat` + `created_dirs` set.
4. **Short-circuit clean repos** with a single `git status --porcelain=v1 -z --ignored=matching` (skips `diff --binary`, `apply --binary`, `add -A`, `diff --cached`, `commit`), and replace `diff --binary` + `apply --binary` with direct `clonefile(2)` for modified tracked files + `unlink` for deleted ones.
5. **Check `rev-parse --verify -q HEAD` on `source` *before* cloning** (`workspace.py:80` fails late after a full clone).

---

### P0-3. Synchronous `shutil.rmtree()` on Every Completion / Cleanup Path
**Locations:** `polyphony/jobs.py:472` (`cancel`), `782` (`apply`), `1047` (`discard`), `1083` (`gc` — inside `store.lock()`)

**Measured cost:**
- `shutil.rmtree()` on 1 medicoder-scale job dir: **326.1 ms** (p95 `352.3 ms`).
- Accounts for **69%** of single-job `apply()` (`469.8 ms`), **~51%** (`~1,630 ms`) of `apply_many(5)` (`3,218.6 ms`), and **83%** (`1,556.5 ms`) of `jobs.gc(5)` held under global `delegate.lock`.

**Fix:**
- Atomic O(1) `os.rename(job_dir, store.root / ".trash" / f"{job.id}-{secrets.token_hex(2)}")` (**<0.1 ms** on APFS) under the per-job lock, then unlink `.trash/` asynchronously in a background daemon thread (or detached cleanup worker) outside all locks. Combined with `provision(mode: link)`, the background unlink also shrinks by ~2,800 files/job.

---

### P0-4. `apply_many()` Subprocess Amplification & `copy_git()` `_first_symlink` Walks
**Locations:** `polyphony/workspace.py:278-326`; `polyphony/jobs.py:495-510, 738-1039`

Every `_jgit()` call runs `copy_git()`, which executes `_first_symlink(git_dir)` (full `os.walk` + `Path` allocation + `lstat` on every object/dir in `git_dir`), unlinks and recopies `trusted_config`, unlinks `commondir`/`alternates`, rewrites `info/attributes`, and verifies `.git`.

**Exact subprocess & `copy_git()` walk counts:**

| Operation | `copy_git()` (= full `os.walk(git_dir)`) | Repo `run_git()` | Total `git` spawns |
|---|---:|---:|---:|
| `create_job()` | `1–2` (pre-agent!) | `6` | `7–8` |
| `pending_changes()` (`status`/`wait` per active job) | `1` / poll | `0` | `1` / poll |
| `snapshot()` (`L` link_paths) | `6 + L` | `0` | `6 + L` |
| `run_check()` + `_restore()` | `3` | `0` | `3` |
| `apply()` (staged / unstaged) | `3` / `3` | `2` / `5` | `5` / `8` |
| `apply_many(N)` `dry_run=True` | `3N` (`15` for `N=5`) | `2 + 4N` (`22`) | `2 + 7N` (**37**) |
| **`apply_many(N)` full staged** | **`6N` (`30` for `N=5`)** | **`2 + 6N` (`32`)** | **`2 + 12N` (62)** |
| `apply_many(N)` full unstaged | `6N` (`30`) | `2 + 8N` (`42`) | `2 + 14N` (**72**) |

**Measured `copy_git()` & `apply`/`apply_many` latency:**
- `_first_symlink(git_dir)` scales linearly at **~17 µs/loose object**: `0.88 ms` (0 loose) → **`17.26 ms`** (1,000 loose) → **`25.73 ms`** (2,244 loose, medicoder ws) → **`55.29 ms`** (5,000 loose).
- `copy_git(["rev-parse", "HEAD"])` vs plain `run_git`:
  - 1,000 loose: **+17.63 ms/call** → `+105.8 ms` in `snapshot` (×6), **`+528.9 ms`** in `apply_many(5)` (×30).
  - 2,244 loose: **+25.64 ms/call** → `+153.8 ms` in `snapshot` (×6), **`+769.2 ms`** in `apply_many(5)` (×30).
  - 5,000 loose: **+56.77 ms/call** → `+340.6 ms` in `snapshot` (×6), **`+1,703.1 ms`** in `apply_many(5)` (×30).
- `jobs.apply()` (1 job, 10 files): **469.8 ms** (p95 `541.7 ms`) — `shutil.rmtree` is `326 ms` (69%).
- `jobs.apply_many()` (5 jobs × 10 files): `dry_run=True` = **852.3 ms**; full apply = **3,218.6 ms** (p95 `3,287.4 ms`):
  - Prep (`_select` + `_covered` + `_export`, 15× `copy_git`): **550.6 ms**
  - `_precheck` (2× `index` copy + `update-index` + 20 git calls): **229.4 ms**
  - Phase-3 `apply()` loop (**re-runs** `_select`/`_renames`/`_covered`/`_touched`/`_export` = 15× redundant `copy_git` + 5× `update-index --refresh` + 5× `_save` + 10× `job.json` writes + 5× sync `rmtree`): **2,351.9 ms**!
  - Worse, `jobs.py:922` discards `_precheck`'s `result["unstaged"]`, forcing every unstaged job in `apply()` to fail `apply --index`, run full `_put_back` (`filecmp.cmp(shallow=False)`), `_unstaged_edits`, `apply --check`, and `apply`.

**Fix:**
1. **Drop per-call `_first_symlink`, `trusted_config` copy, `commondir`/`alternates` unlink, and `info/attributes` rewrite** in `copy_git()` for local single-user mode (write `info/attributes` once at creation; keep zero-cost CLI flags `-c core.hooksPath=/dev/null -c core.fsmonitor=false`). *Preserving-security option:* run once post-agent at the start of `snapshot()` using `os.scandir` `d_type` (0 `lstat`s).
2. **Eliminate Phase-3 duplication in `apply_many()`:** Pass pre-computed `(files, covered, patch_path, prechecked_unstaged)` directly into `_apply_prepared()`, run `update-index --refresh` at most once, skip failing `apply --index` for jobs `_precheck` already flagged unstaged, and skip redundant `store.save(job)` before `.trash` rename.
3. **Optimize `_precheck()`:** Copy `index` via `libc.clonefile(2)`; run `ls-files -s -z -- *every` **once** on `staged` and **once** on `tree` (2 calls instead of `2N`); when `staged == tree` on `every` (clean worktree), skip the second index copy and second `apply --cached` (`2 + 4N` → `2 + N`).
4. **Record `renames` + `touched` once in `snapshot()`** via a single `git diff --name-status --find-renames -z`, removing `_renames()` and `_touched()` from `apply()` and `apply_many()` (at minimum, move `_renames(job)` at `jobs.py:997` below the fast return at `:1003`).

---

### P1-5. `UsageCache` Cold-Start Stall, Stampede & Failure Caching
**Locations:** `polyphony/usage.py:17, 40-58, 81-114`; `polyphony/server.py:277, 307`

- Every 300 s (`USAGE_TTL_SECONDS`) or on cold cache, `delegate()` and `revise()` block synchronously on `agy -p=/usage --mode plan` (several seconds typical, up to `timeout=60s`).
- **Zero stampede protection:** 5 concurrent `delegate()` calls (or multiple `polyphony mcp` instances) on a cold/expired cache spawn **5 simultaneous `agy -p=/usage` subprocesses**.
- **Failures cached for full 300 s:** `refresh()` writes `{"ok": False, ...}` unconditionally and `report()` serves it for the entire TTL.

**Fix:**
- Add **stale-while-revalidate (SWR)** + cross-process `usage.lock` (`flock`) + in-memory `(mtime_ns, data)` cache. Pre-warm asynchronously on MCP server startup; when cache is stale (`>300 s`, `<1 h`), return immediately (<1 ms) and refresh in one non-blocking background thread (`LOCK_NB`). Cap `agy_usage` timeout to 10–15 s; retry `ok: False` after 30 s in the background.

---

### P1-6. `snapshot()` Subprocess & Walk Amplification
**Locations:** `polyphony/jobs.py:495-510`

- **Measured:** **519.3 ms** (10 edits + 2 new) / **189.2 ms** (0 changes) on medicoder-scale workspace.
- Executes `6 + L` `copy_git()` calls (`~154 ms` is `_first_symlink` alone), loops `git rm --cached` once per `link_path` (`:497-498`), and runs `diff --stat` even when `files_changed` is empty.

**Fix:**
- Drop per-call `copy_git` walks; combine `add -A` with pathspec excludes (`git add -A -- . ':(exclude)link1' ...`); derive `files_changed`, `renames`, and `touched` from 1 `git diff --name-status --find-renames -z`; skip `diff --stat` when empty → **2–3 git spawns (~120–160 ms)**.

---

### P1-7. `worker.py` Cold-Start Under `delegate.lock` & Synchronous `osascript`
**Locations:** `polyphony/jobs.py:369-390, 476-486`; `polyphony/worker.py:1-14, 73, 78-83`; `polyphony/__init__.py:1-6`

- `launch()` spawns `[sys.executable, "-m", "polyphony.worker", ...]` and blocks on `proc.wait(timeout=30)` **while holding `delegate.lock`**.
- `worker.py` executes all top-level imports **before `os.fork()` (`:80`)**.
- **Measured cold-start:** **88.5 ms** (p95 `94.5 ms`) wall time, of which **`55.1 ms`** (`-X importtime`) is unused imports:
  - `polyphony/__init__.py` (`importlib.metadata.version`): **24.8 ms** (pulls `zipfile`, `email.message`, `inspect` — never used by `worker.py`).
  - `polyphony/config.py` (`import yaml`): **10.6 ms** (never used by `worker.py`).
  - `polyphony/ledger.py` (`statistics`) & `secrets`: **~7.6 ms** (never used by `worker.py`).
- `notify()` (`jobs.py:476-486`) runs `subprocess.run(["osascript", ...], timeout=10)` synchronously in `worker.py`'s `finally`, holding the worker open for 100–400 ms (up to 10 s on headless/locked sessions).

**Fix:**
- Move `os.fork()` + `os._exit(0)` *before* importing `polyphony.*` (or reap workers asynchronously from the MCP server without double-fork), and move `launch()` outside all locks.
- Lazy-load `__version__` via PEP 562 `__getattr__` in `polyphony/__init__.py` and lazy-import `yaml`/`ledger`/`secrets` → cuts worker import time by **>60%**.
- Make `notify()` fire-and-forget `subprocess.Popen(..., start_new_session=True, stdin=DEVNULL, stdout=DEVNULL, stderr=DEVNULL)`.

---

### P2-8. Runtime Polling (`_watch`, `status`, `wait`) & MCP Cancellation
**Locations:** `polyphony/agy.py:14-20, 84-156`; `polyphony/server.py:119-134, 318-330, 416-448`

1. **`agy.py:_watch()` busy-polling:** CPython's `Popen.wait(timeout=1)` loops `waitpid(WNOHANG)` every 50 ms (**20 wakeups/s** = **12,000 wakeups** per 10-min job) + 1 `stat()`/s.
2. **Quadratic NDJSON tail re-parse:** Every second `output.txt` grows, `_watch()` calls `result_event()` → `events()` which opens, seeks `end - 64 KiB`, calls redundant `os.path.getsize()` (`:139`), decodes UTF-8, and JSON-parses all lines in the tail.
   - **Measured (200 KB NDJSON):** `0.39 ms`/call → **236.1 ms** over 600 polls (`38.4 MB` re-read/parsed); `server.py:_activity()` calls **both** `agy.events()` (`:120`) and `agy.result_event()` (`:129`) back-to-back (`0.77 ms` = **2× duplicate work**).
3. **`agy._cpu_seconds()` runs `ps -A` every 30 s (`agy.py:86, 105-121`):**
   - Spawns `ps -A -o pgid=,time=` at `t=0` and every 30 s **even while output is actively streaming**, enumerating every process on macOS.
   - **Measured:** `ps -A` = **14.73 ms** (p95 `15.98 ms`) vs `ps -o time= -g <pgid>` = **4.81 ms** (**3.06× faster**, identical CPU total). Even better, macOS `libSystem.B.dylib` exposes `proc_listpgrppids` + `proc_pidinfo(PROC_PIDTASKINFO)` (**0 subprocesses**, nanosecond accuracy).
4. **`status()`/`wait()` polling & cancellation (`server.py:325-330, 433-448`):**
   - `time.sleep(1)` adds **+500 ms avg (up to 1,000 ms)** completion wake latency.
   - `wait()` loads and refreshes every job **twice** on entry (`:434` then `:436`).
   - Because `mcp` 2.3.0 runs sync tools via `anyio.to_thread.run_sync(..., abandon_on_cancel=False)`, client cancellation (`notifications/cancelled`) leaves sleeping threads stuck for up to 100 s.
   - `_brief()` in `wait()` calls `_activity()` + `pending_changes()` (`copy_git` + `git status`) sequentially for every active job.

**Fix (macOS-native):**
- Replace `_watch()` polling with `select.kqueue()` (`EVFILT_PROC` `NOTE_EXIT` on `proc.pid` + `EVFILT_VNODE` `NOTE_WRITE|NOTE_EXTEND` on `output` fd) + persistent read cursor (`offset` + partial-line buffer) so each byte is scanned once. Only sample CPU via `proc_listpgrppids` + `proc_pidinfo` when output has been silent `>= 30 s`.
- Make `status()` and `wait()` **`async def`** using `select.kqueue()` (`EVFILT_VNODE` on `jobs/<id>` dir + `EVFILT_PROC` on worker PID) registered via `loop.add_reader` → **<1 ms wake latency**, **0 polling**, **instant cancellation**.
- Extract `result` from the already-parsed `stream` in `_activity()` (1 pass, not 2), and skip `pending_changes()` in `delegate()`/`revise()` return summaries.

---

### P2-9. GC `disk_usage()`, `cli.py`, `run_check`/`_restore`, `config.py`, `diff()`, `report()`
- **Wasted `disk_usage()` in auto-GC (`server.py:276`, `jobs.py:1072`):** `delegate()` calls `jobs.gc()` and discards the result, yet `gc()` runs `disk_usage()` on every expired job. **Measured (5 jobs):** `1,879.9 ms` with `disk_usage()` vs `1,556.5 ms` without (**+323 ms wasted**). Single-job `disk_usage`: `os.walk`+`lstat` **42.3 ms** vs `os.scandir` **36.2 ms** vs `du -sk` **22.7 ms**. Also, `st_size` ignores APFS CoW sharing. **Fix:** Add `measure=False` for auto-GC, run auto-GC throttled/async, and skip `disk_usage(store.dir)` by default in `cli.py:90` (`polyphony jobs` walks the entire store and parses every `job.json` just to print 20 lines; sort timestamped job IDs descending before loading).
- **`run_check()` redundant git work (`jobs.py:581, 608, 620-623`):** Line 581 re-runs `copy_git(["rev-parse", "HEAD"])` even though `snapshot()` just set `job.head_commit`; line 608 unconditionally runs `_restore()` (2× `copy_git`: `reset --hard` + `clean -fd`) even though `diff()`/`apply()` read git objects and never read the worktree. **Fix:** Use `job.head_commit` and defer `_restore()` lazily to `revise()`. Clean up `tmp/` (`jobs.py:565`) after `run_check()`.
- **`config.py:125-145`:** `find_project()` globs and re-parses every `project.yaml` via pure-Python `yaml.safe_load` on every `delegate()` and inside `store.lock()` in `revise()`. **Fix:** Cache `(file, mtime_ns)` and hoist `project_for()` outside the lock.
- **`diff()` (`jobs.py:723-735`):** Buffers the entire diff in RAM before slicing `[:60_000]`. **Fix:** Stream via `Popen` and cap buffered text at `limit`.
- **`report()` (`jobs.py:693-720`):** Re-reads and decodes the full file (up to 5 MB) on every 20 KB page (**Measured:** `33.7 ms` / `190.7 MB` read across 100 pages of a 2 MB report). **Fix:** Small LRU cache keyed by `(job_id, mtime_ns, size)`.
- **`ledger.read()` (`ledger.py:45-57`):** Re-parses full `ledger.jsonl` on every `stats()`. **Fix:** Incremental EOF byte-offset cache.
- **Dead Linux code to remove (macOS-only):** `jobs.py:660-675` (`bwrap` sandbox builder), `jobs.py:575` (`bwrap` message), `jobs.py:477` (`sys.platform != "darwin"`), `workspace.py:241-251` (non-APFS `cp -R` fallback on same volume).

---

## Security Guard Cost-Benefit Matrix (Local Single-User macOS)

| Guard (`file:line`) | Threat Model | Measured Cost | Recommendation (Single-User macOS) | Preserving-Security Alternative |
|---|---|---:|---|---|
| `provision` `mode: clone` (`workspace.py:236-251`) | Prevent job mutating provisioned dirs | **+442 ms** (`delegate`) + **~150–200 ms** (`rmtree`) + 2,800 inodes | **Relax → `mode: link`** for read-only dirs (`env/`, `datasets/*`); Seatbelt already blocks `check` writes outside `WORKDIR` | Parallel `cp -Rc` for writable dirs only |
| `copy_git()` `_first_symlink` + config/attr rewrite (`workspace.py:278-326`) | Prevent planted symlinks/tampered config in `git_dir` | **+25.6 ms/call** (2,244 loose) / **+56.8 ms/call** (5k loose); **+154 ms** `snapshot`, **+769–1,703 ms** `apply_many(5)` | **Drop** per-call walk, `trusted_config` copy, and per-call rewrites; keep free `-c core.hooksPath=/dev/null -c core.fsmonitor=false` | Run **once** post-agent (start of `snapshot`) with `os.scandir` `d_type` (0 `lstat`s) |
| `git clone --no-hardlinks` + `alternates` unlink (`workspace.py:68-70, 297`) | Prevent write-back into source `.git/objects` | **+274.6 ms/job** (vs `--shared`) + **10.5 MB+** physical copy | **Relax → `git clone --shared`** (alternates); git treats alternates read-only and unsandboxed `agy` can already read source | APFS `cp -Rc` / `clonefile(2)` of `.git` + worktree (0 physical bytes, separate inodes) |
| `_save()` / `_put_back()` in `apply()` (`jobs.py:812-865`) | Roll back working tree on partial `git apply` failure | **1.0 ms** (5 files) / **10.1 ms** (50 files) | **Keep**, swap `shutil.copyfile` → `libc.clonefile(2)` (0-copy CoW) + stat fast-path before `filecmp` | Same |
| `sandbox-exec` Seatbelt (`jobs.py:627-659`) | Sandbox untrusted `check` command | **+7.56 ms**/check | **Keep** (hardcode `/usr/bin/sandbox-exec`, drop `bwrap`); negligible vs test suites | Same |
| `_is_withheld()` secret scan (`workspace.py:192-201`) | Keep `.env`/keys out of LLM workspace | **12.4 ms** / 2,000 paths | **Keep**; compile 1 regex + literal `frozenset` (<1 ms) | Same |
| `scrub_env()` (`jobs.py:614-617`) | Keep API keys out of `agy`/`check` env | **<0.2 ms** | **Keep** | Same |
| `guard.py` `git push` block (`guard.py:19-40`) | Prevent accidental `git push` | **~2 µs** | **Keep**; resolve real `git` path once to avoid `/usr/bin/git` `xcrun` shim | Same |
| `collect_report` `O_NOFOLLOW`/`fstat` (`jobs.py:542-551`) | Prevent symlink/FIFO exfil on `REPORT.md` | **~0.05 ms** | **Keep** (fix `:552-555` short-circuit bug) | Same |

---

## Verified Non-Bottlenecks (Do Not Spend Time Here)

- **`MCPServer` sync-tool event-loop blocking:** Verified in `.venv` (`mcp 2.3.0`, `func_metadata.py:149-165`) and benchmarked: `MCPServer` dispatches every JSON-RPC request in its own `anyio` task and executes sync tools in worker threads (`anyio.to_thread.run_sync`, default 40 threads). Two concurrent `status(wait_seconds=2)` calls finished in **2,046 ms** (parallel), not 4,000 ms. *(Still worth converting `status`/`wait` to `async def` + `kqueue` for <1 ms wake lag and instant cancellation, not for event-loop unblocking.)*
- **`store.all()` + `refresh()` at typical counts:** **1.10 ms** at 20 jobs, **6.03 ms** at 100 jobs (~60 µs/job). Only degrades if many jobs embed 120 KB briefs in `job.json` (splitting `prompt.txt` out is low priority).
- **`sandbox-exec` (+7.56 ms), `_save()` (1–10 ms), `_is_withheld()` (12 ms/2k paths), `report()` (0.31 ms/page), `guard.py` (~2 µs):** All minor compared to P0/P1 bottlenecks.

---

## Correctness Bugs & Quadratic Patterns Found During Audit

1. **Live race in `pending_changes()` (`jobs.py:514` → `workspace.py:293, 303`):** `status()`/`wait()` unlinks and rewrites `git_dir/config` and `info/attributes` *while `agy` is actively running in that workspace*, risking `ENOENT`/corruption for `agy`'s git commands.
2. **`>64 KiB` `result` event silent drop (`agy.py:135-140`):** If `agy`'s final `"result"` JSON line exceeds `TAIL_BYTES` (64 KiB — common for long reports), `seek(end - 64 KiB)` slices it mid-JSON and `result_event()` returns `None` — skipping `DONE_GRACE_SECONDS`, missing `status != "SUCCESS"`, and dropping `"response"`.
3. **Missing top-level `excluded(rel)` check before `os.walk(root)` (`workspace.py:165-176`):** `_copy_tree` walks 1 level into every ignored/skipped top-level directory (`env/`, `node_modules/`, `.venv/`, `datasets/*`) before discarding its children.
4. **`collect_report()` short-circuit bug (`jobs.py:552-555`):** Runs `copy_git(["cat-file", ...])` *before* checking `REPORT_FILE not in job.files_changed`, wasting a full `git_dir` walk + git spawn on ~100% of report jobs.
5. **`_drop_untracked_report()` ineffective for untracked `REPORT.md` (`jobs.py:330-331, 360-366`):** `_overlay_working_tree()` already ran `git add -A` + snapshot commit, so an untracked (non-ignored) `REPORT.md` is committed into `base_commit` and never unlinked. Fix: exclude `REPORT_FILE` from overlay in report mode.
6. **Global `active_count()` vs per-project `max_parallel` (`jobs.py:194-195`, `server.py:104`):** Counts active jobs across *all* projects instead of filtering by project.
7. **Unprotected `mode: clone` dirs in `snapshot()`/`_restore()` (`jobs.py:343-345, 620-624`):** `job.link_paths` omits `mode: clone` entries; a non-gitignored cloned dir gets committed into `git_dir/objects` and wiped by `git clean -fd`.
8. **Unlocked concurrent `apply()`/`discard()` (`jobs.py:738, 1041`):** Concurrent `apply()` calls on the same repo race on `.git/index.lock` and `_save()`/`_put_back()`.
9. **`O(M^2)` list scans (`jobs.py:781, 874, 890, 1008, 1017`; `server.py:430`):** Linear membership / `.count()` checks on lists instead of `set`s.
10. **macOS `/usr/bin/git` `xcrun` shim (`guard.py:42`):** Under minimal MCP `PATH=/usr/bin:/bin`, `"git"` hits Apple's `xcrun` shim (+5–15 ms/spawn). Cache the resolved real git binary path once at import.

---

## Prioritized Implementation Roadmap

### Phase 1 — Biggest Wins, Lowest Risk (~80% of total speedup)
1. **Narrow locking:** Split `delegate.lock` into per-job locks + microsecond slot reservation; release slot lock before `Workspace.create()`/`provision()`/`launch()`; add per-repo lock for `apply()`/`apply_many()`. *(5-job fan-out: **9.5 s → ~2 s** even before workspace changes.)*
2. **Async `.trash` cleanup:** Replace synchronous `shutil.rmtree()` in `apply()`, `discard()`, `cancel()`, and `gc()` with `os.rename()` into `.trash/` + background unlink; add `measure=False` to auto-GC. *(Single `apply()`: **470 ms → ~144 ms**; `gc(5)`: **1,880 ms → <5 ms** foreground.)*
3. **Drop per-call `copy_git()` walks & fix `apply_many()` duplication:** Drop `_first_symlink` / `trusted_config` / `attributes` rewrites per call (keep CLI `-c` flags), pass pre-exported patches/state from `apply_many()` into `_apply_prepared()`, record `renames`/`touched` in `snapshot()`, and optimize `_precheck()` to single `ls-files` + `clonefile` index copy. *(`apply_many(5)`: **3,219 ms → ~250–350 ms**; `snapshot()`: **519 ms → ~150 ms**.)*
4. **Switch `medicoder` read-only provisions to `mode: link`:** (`env/`, `datasets/*`). *(`provision()`: **438 ms → 0.6 ms**, **777× faster**.)*

### Phase 2 — Sub-Second `delegate()` & Near-Zero Disk Footprint
5. **`git clone --shared` + APFS `libc.clonefile(2)` overlay + clean-repo short-circuit:** Replace `--no-hardlinks` with `--shared` (or APFS CoW `.git`), replace `shutil.copy2` and `diff/apply --binary` with `clonefile(2)`, fix `_copy_tree` top-level `excluded(rel)` bug, and check `HEAD` before cloning. *(Single `delegate()` workspace: **1,618 ms → ~260–420 ms**; physical disk: **~48 MB → ~0–8 MB/job**.)*
6. **`UsageCache` SWR + `usage.lock` singleflight + startup pre-warm:** Eliminates multi-second cold/TTL stalls and concurrent `/usage` stampedes.
7. **`worker.py` pre-import fork + lazy imports + fire-and-forget `notify()`:** Cuts worker startup from `88.5 ms` to ~30 ms and removes `launch()` wait from `delegate()`.

### Phase 3 — Zero Idle Overhead & macOS-Only Polish
8. **`kqueue` event-driven `_watch()`, `status()`, `wait()` + streaming cursor:** Eliminates 12,000 idle wakeups/10m, 38 MB NDJSON re-parsing, the `>64 KiB` truncation bug, double-parsing in `_activity()`, and +500 ms wake latency; replace `ps -A` with `proc_listpgrppids` + `proc_pidinfo` (only when output is silent `>= 30 s`).
9. **Cleanup & minor fixes:** Lazy `_restore()` in `revise()`, streaming `diff()`, LRU-cached `report()`, cached `find_project()`, cached real `git` path in `guard.py`, `set` membership fixes, and delete dead Linux/`bwrap` code.
