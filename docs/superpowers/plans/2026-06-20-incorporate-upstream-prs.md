# Incorporate Upstream PRs Into Fork — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Cherry-pick 12 selected open upstream PRs into the `mwd102/moonlight-qt` fork as a clean, auditable stack of one-squash-commit-per-PR ahead of `upstream/master`.

**Architecture:** Work on a single integration branch `fork-integration` branched from current `master` (== `upstream/master`). Each PR is fetched via its GitHub pull ref, merged with `git merge --squash`, conflicts resolved, then committed as exactly one commit titled `Incorporate #NNNN: <summary>`. PRs are ordered so isolated changes land first and the six PRs that all fight over `SettingsView.qml` + `streamingpreferences.{cpp,h}` land in a controlled sequence, with the two already-conflicting PRs (#1853, #1780) last in that cluster.

**Tech Stack:** Qt 6 / qmake C++ + QML (Moonlight game-streaming client). Git with GitHub PR refs. **No build toolchain is available in this environment** — verification is *clean merge + diff review only*, not compilation.

## Global Constraints

- **Repo:** `/Users/mike/Repos/moonlight-qt`. Remotes: `origin` = `mwd102/moonlight-qt`, `upstream` = `moonlight-stream/moonlight-qt`.
- **Base:** branch from `master`, which is currently identical to `upstream/master` at `ca7d61f5`.
- **Verification bar (user-chosen):** each PR must (a) merge with **zero remaining conflict markers**, (b) leave a **clean working tree** after commit, (c) produce a staged diff whose file list and intent match the source PR, with **no unrelated changes**. **Do NOT compile** — the toolchain is absent.
- **Commit style (user-chosen):** **squash, one commit per PR.** Commit message format: `Incorporate #NNNN: <short summary>` followed by a body line `Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/NNNN` and original author attribution `Original-author: @<login>`.
- **Do NOT push** to any remote and do NOT open any PR. Local branch only, unless the user later asks.
- **PR fetch pattern:** `git fetch upstream pull/NNNN/head:pr-NNNN` then `git merge --squash pr-NNNN`.
- **Conflict hotspots:** `app/gui/SettingsView.qml` and `app/settings/streamingpreferences.{cpp,h}` are touched by Tasks 6–11. When resolving, **keep ALL features from already-merged tasks AND add the new one** — never discard a previously-merged setting. `app/streaming/input/keyboard.cpp` is touched by Tasks 4 and 9; `app/gui/main.qml` by Tasks 11 and 12; `app/gui/PcView.qml` by Tasks 5 and 12.
- **Submodules are NOT checked out** and need not be; merges only move gitlink pointers / edit tracked source. Do not run `submodule update`.

---

### Task 0: Create the integration branch

**Files:**
- None modified (branch creation only).

- [ ] **Step 1: Confirm clean starting state**

Run:
```bash
cd /Users/mike/Repos/moonlight-qt
git fetch upstream -q
git status -s -b
git rev-parse master upstream/master
```
Expected: working tree clean (no output from `-s`); `master` and `upstream/master` resolve to the **same** SHA (`ca7d61f5...`). If they differ, STOP and report — the base assumption is wrong.

- [ ] **Step 2: Create and switch to the integration branch**

Run:
```bash
git switch -c fork-integration master
git status -s -b
```
Expected: `On branch fork-integration ... ## fork-integration`.

- [ ] **Step 3: No commit** (branch creation has nothing to commit). Proceed to Task 1.

---

## Phase A — Isolated PRs (no shared files; safe, do first)

### Task 1: #1908 — Bump SDL_GameControllerDB submodule

**Files:**
- Modify: `app/SDL_GameControllerDB` (gitlink pointer only)

**Interfaces:**
- Produces: updated controller-mapping submodule pointer. Nothing downstream depends on it.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1908/head:pr-1908
git merge --squash pr-1908
```
Expected: `Automatic merge went well; stopped before committing as requested`.

- [ ] **Step 2: Review the staged diff**

```bash
git diff --cached --stat
git diff --cached
```
Expected: exactly one line changed — the `app/SDL_GameControllerDB` subproject commit moves from `1fc89ca` to `998d5b0`. No other files. If anything else appears, STOP.

- [ ] **Step 3: Commit**

```bash
git commit -m "Incorporate #1908: Bump SDL_GameControllerDB submodule" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1908" \
  -m "Original-author: @dependabot"
git branch -D pr-1908
```

- [ ] **Step 4: Verify clean tree**

```bash
git status -s
```
Expected: empty.

---

### Task 2: #1768 — Sanitize controller names (anti-crash)

**Files:**
- Modify: `app/streaming/input/gamepad.cpp`

**Interfaces:**
- Produces: defensive sanitization of controller name strings before display. Isolated.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1768/head:pr-1768
git merge --squash pr-1768
```
Expected: clean automatic merge (only file is `gamepad.cpp`, untouched by master since base).

- [ ] **Step 2: Review the staged diff**

```bash
git diff --cached
git diff --check
```
Expected: ~+16/-1 in `app/streaming/input/gamepad.cpp` only — strips null/control chars, validates UTF-8 via `QString::fromUtf8`, caps length (128). `git diff --check` prints nothing (no conflict markers/whitespace errors). Confirm it only sanitizes the *display* path and does not alter normal controller-name handling.

- [ ] **Step 3: Commit**

```bash
git commit -m "Incorporate #1768: Sanitize controller names to prevent Qt rendering crashes" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1768" \
  -m "Original-author: @redaphid"
git branch -D pr-1768
```

- [ ] **Step 4: Verify clean tree** — `git status -s` → empty.

---

### Task 3: #1887 — Outline on stream-overlay text

**Files:**
- Modify: `app/streaming/video/overlaymanager.cpp`, `app/streaming/video/overlaymanager.h`

**Interfaces:**
- Produces: `RenderTextOutlinedWrapped` helper used internally by overlay rendering. Isolated.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1887/head:pr-1887
git merge --squash pr-1887
```
Expected: clean automatic merge.

- [ ] **Step 2: Review + tidy**

```bash
git diff --cached
git diff --check
```
Expected: ~+38/-4 across the two `overlaymanager` files. **Known issue from review:** this PR leaves commented-out debris (e.g. `//newSurface;`) and stray blank lines. Remove those before committing so the fork stays clean — edit the staged file, then `git add app/streaming/video/overlaymanager.cpp`. `git diff --check` must print nothing.

- [ ] **Step 3: Commit**

```bash
git commit -m "Incorporate #1887: Add outline to stream overlay text" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1887" \
  -m "Original-author: @mira-x"
git branch -D pr-1887
```

- [ ] **Step 4: Verify clean tree** — `git status -s` → empty.

---

### Task 4: #1846 — Fix ABNT2 Brazilian `/?` key mapping

**Files:**
- Modify: `app/streaming/input/keyboard.cpp`

**Interfaces:**
- Produces: `SDL_SCANCODE_INTERNATIONAL1` → `VK_ABNT_C1` mapping. **Note for Task 9:** Task 9 (#1078) also edits `keyboard.cpp`; this task establishes part of that file's new state.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1846/head:pr-1846
git merge --squash pr-1846
```
Expected: `Auto-merging app/streaming/input/keyboard.cpp` then clean (verified working in dry-run).

- [ ] **Step 2: Review the staged diff**

```bash
git diff --cached
git diff --check
```
Expected: ~+11/-2 in `keyboard.cpp` only — adds an `INTERNATIONAL1` case mapping to `VK_ABNT_C1` while preserving the existing `VK_OEM_102` fallthrough for the ISO key.

- [ ] **Step 3: Commit**

```bash
git commit -m "Incorporate #1846: Fix ABNT2 Brazilian keyboard /? key mapping" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1846" \
  -m "Original-author: @aliefe04"
git branch -D pr-1846
```

- [ ] **Step 4: Verify clean tree** — `git status -s` → empty.

---

### Task 5: #1770 — HTTP wake support (alternative to Wake-on-LAN)

**Files:**
- Modify: `app/backend/computerseeker.cpp`, `app/backend/nvcomputer.cpp`, `app/backend/nvcomputer.h`, `app/gui/PcView.qml`, `app/gui/computermodel.cpp`, `app/gui/computermodel.h`

**Interfaces:**
- Produces: per-host wake-method + wake-URL persisted settings, a "Configure Wake" context-menu entry in `PcView.qml`, and HTTP-GET wake execution. **Note for Task 12:** Task 12 (#1194) also edits `PcView.qml`.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1770/head:pr-1770
git merge --squash pr-1770
```
Expected: clean automatic merge (none of these 6 files are touched by earlier tasks).

- [ ] **Step 2: Review the staged diff**

```bash
git diff --cached --stat
git diff --check
```
Expected: ~+265/-2 across the 6 listed files. Confirm: HTTP wake runs off the Qt thread pool with a timeout, URL is redacted in logs, and WoL remains the default. No unrelated files.

- [ ] **Step 3: Commit**

```bash
git commit -m "Incorporate #1770: Add HTTP wake support as alternative to Wake-on-LAN" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1770" \
  -m "Original-author: @stuckj"
git branch -D pr-1770
```

- [ ] **Step 4: Verify clean tree** — `git status -s` → empty.

---

## Phase B — Settings cluster (sequential; conflicts accumulate in `SettingsView.qml` + `streamingpreferences.{cpp,h}`)

**Resolution rule for every task in this phase:** When git reports a conflict in `SettingsView.qml` or `streamingpreferences.cpp/.h`, the conflict is between *previously-merged fork features* and *this PR's additions*. **Keep both.** In `streamingpreferences.h` append the new member(s); in `streamingpreferences.cpp` keep all existing load/save/default lines and add the new ones; in `SettingsView.qml` keep all existing controls and add the new control block. After resolving, run `git diff --check` to ensure no `<<<<<<<`/`=======`/`>>>>>>>` remain.

### Task 6: #1642 — Custom window size (windowed mode)

**Files:**
- Modify: `app/gui/SettingsView.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`, `app/streaming/session.cpp`

**Interfaces:**
- Produces: `windowWidth` / `windowHeight` prefs + `getWindowDimensions()` logic in `session.cpp`; QML width/height fields shown only in Windowed display mode. **Note for Task 7:** `session.cpp` is also edited by Task 7 (#1809).

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1642/head:pr-1642
git merge --squash pr-1642
```
Expected: clean against current branch state (it was clean vs master and no Phase-A task touched these files).

- [ ] **Step 2: Resolve any conflicts** per the resolution rule above, then:

```bash
git diff --check
```
Expected: no output.

- [ ] **Step 3: Review the staged diff**

```bash
git diff --cached --stat
```
Expected: ~+127/-29 across the 4 files; new fields confined to Windowed mode; defaults preserve current behavior.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1642: Add custom window size option" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1642" \
  -m "Original-author: @hdkiller"
git branch -D pr-1642
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 7: #1809 — Opt-in idle timeout (auto-disconnect)

**Files:**
- Modify: `app/gui/SettingsView.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`, `app/streaming/session.cpp`, `app/streaming/session.h`

**Interfaces:**
- Produces: `timeoutEnabled` + `timeoutMinutes` (default 30) prefs and an idle-input timer in `session.{cpp,h}`. Both `SettingsView.qml`/`streamingpreferences` and `session.cpp` now also carry Task 6's additions — expect conflicts there.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1809/head:pr-1809
git merge --squash pr-1809
```
Expected: likely conflicts in `SettingsView.qml`, `streamingpreferences.*`, and possibly `session.cpp` (Task 6 touched them).

- [ ] **Step 2: Resolve conflicts** — keep Task 6's window-size settings AND add the timeout settings. In `session.cpp` keep `getWindowDimensions()` and add the idle-timer logic. Then:

```bash
git diff --check
```
Expected: no output.

- [ ] **Step 3: Review** — `git diff --cached --stat` → ~+137/-1 worth of net additions confined to the 5 files; both window-size and timeout settings present in `SettingsView.qml`.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1809: Add opt-in idle timeout" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1809" \
  -m "Original-author: @qusaismael"
git branch -D pr-1809
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 8: #1859 — Configurable bitrate ceiling

**Files:**
- Modify: `app/gui/SettingsView.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`

**Interfaces:**
- Produces: a higher selectable max-bitrate range + slider step scaling.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1859/head:pr-1859
git merge --squash pr-1859
```
Expected: conflicts in `SettingsView.qml` / `streamingpreferences.*` (Tasks 6–7 touched them).

- [ ] **Step 2: Resolve conflicts** — keep all prior settings, add the bitrate-range change. **Fork decision (from review):** the PR allows up to 25 Gbps, which is unrealistic. Cap the maximum at a saner value (e.g. **2000 Mbps**) when resolving — adjust the max/step constants in the QML slider and any clamp in `streamingpreferences.cpp` accordingly. Then `git diff --check` → no output.

- [ ] **Step 3: Review** — `git diff --cached` confirms the ceiling is the chosen sane cap, not 25 Gbps, and earlier settings remain.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1859: Add configurable bitrate limit (capped to a sane maximum)" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1859" \
  -m "Original-author: @Hans155922"
git branch -D pr-1859
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 9: #1078 — Swap Win/Alt (Cmd) keys

**Files:**
- Modify: `app/cli/commandlineparser.cpp`, `app/gui/SettingsView.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`, `app/streaming/input/input.cpp`, `app/streaming/input/input.h`, `app/streaming/input/keyboard.cpp`

**Interfaces:**
- Produces: a `swapMod`/swap-Win-Alt pref, CLI flag, and modifier remap in the input path. **Conflicts expected in two places:** `SettingsView.qml`/`streamingpreferences.*` (Tasks 6–8) AND `keyboard.cpp` (Task 4's ABNT2 change).

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1078/head:pr-1078
git merge --squash pr-1078
```
Expected: conflicts in `SettingsView.qml`, `streamingpreferences.*`, and `keyboard.cpp`.

- [ ] **Step 2: Resolve conflicts** — settings files: keep all prior features + add the swap setting. `keyboard.cpp`: keep Task 4's ABNT2 `INTERNATIONAL1`→`VK_ABNT_C1` mapping AND apply this PR's modifier-swap logic; they touch different regions, so integrate both. Then `git diff --check` → no output.

- [ ] **Step 3: Review** — `git diff --cached --stat` → 7 files; verify ABNT2 mapping still present in `keyboard.cpp`.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1078: Add setting for swapping Win and Alt keys" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1078" \
  -m "Original-author: @briankendall"
git branch -D pr-1078
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 10: #1853 — Configurable SDL audio queue threshold

**Files:**
- Modify: `app/gui/SettingsView.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`, `app/streaming/audio/audio.cpp`, `app/streaming/audio/renderers/sdl.h`, `app/streaming/audio/renderers/sdlaud.cpp`

**Interfaces:**
- Produces: a user-configurable SDL audio queue threshold (default unchanged at 30ms), fixing Mac/Wi-Fi audio crackling. **This PR already conflicts vs master** — expect non-trivial resolution.

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1853/head:pr-1853
git merge --squash pr-1853
```
Expected: conflicts (settings cluster + the audio renderer files may have drifted vs master).

- [ ] **Step 2: Resolve conflicts** — settings files: keep all prior features + add the threshold setting. Audio files (`audio.cpp`, `sdl.h`, `sdlaud.cpp`): integrate the configurable threshold while preserving the current default of **30ms** so behavior is unchanged unless the user opts in. **Note:** upstream maintainer declined the *UI* form of this; for the fork we keep the UI knob intentionally. Then `git diff --check` → no output.

- [ ] **Step 3: Review** — `git diff --cached --stat` → ~6 files; default threshold preserved; new control wired through to `sdlaud.cpp`.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1853: Make SDL audio queue threshold configurable" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1853" \
  -m "Original-author: @popbones"
git branch -D pr-1853
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 11: #1780 — Profile support

**Files:**
- Modify: `app/backend/nvhttp.cpp`, `app/gui/SettingsView.qml`, `app/gui/main.qml`, `app/settings/streamingpreferences.cpp`, `app/settings/streamingpreferences.h`

**Interfaces:**
- Produces: a multi-profile selector in Settings + quick-switch button on the PC view (`main.qml`), persisting all streaming settings per profile and passing profile id/name to host endpoints via `nvhttp.cpp`. **This PR already conflicts vs master** and is the largest settings change — do it last in the cluster. **Note for Task 12:** `main.qml` is also edited by Task 12 (#1194).

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1780/head:pr-1780
git merge --squash pr-1780
```
Expected: conflicts in `SettingsView.qml`, `streamingpreferences.*`, and possibly `main.qml`/`nvhttp.cpp`.

- [ ] **Step 2: Resolve conflicts** — this is the trickiest task because profiles save/load *all* settings. Ensure every setting added in Tasks 6–10 (window size, timeout, bitrate, key-swap, audio threshold) is included in the per-profile save/load logic in `streamingpreferences.cpp`, not just the upstream-era settings. Keep all controls in `SettingsView.qml`. Then `git diff --check` → no output.

- [ ] **Step 3: Review** — `git diff --cached --stat` → 5 files; spot-check that the profile save/restore path covers the fork's newly-added preference keys.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1780: Add profile support" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1780" \
  -m "Original-author: @distrohelena"
git branch -D pr-1780
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

## Phase C — Asset/cosmetic PR (do last)

### Task 12: #1194 — Replace Material Symbols with Material Icons

**Files:**
- Modify: `app/gui/NavigableMessageDialog.qml`, `app/gui/PcView.qml`, `app/gui/main.qml`, `app/resources.qrc`, and ~27 SVG asset adds/removes under `app/res/` (see PR file list).

**Interfaces:**
- Produces: consistent icon set. **Conflicts expected** in `PcView.qml` (Task 5) and `main.qml` (Task 11).

- [ ] **Step 1: Fetch and squash-merge**

```bash
git fetch upstream pull/1194/head:pr-1194
git merge --squash pr-1194
```
Expected: conflicts in `PcView.qml` and `main.qml` (both edited by earlier tasks); SVG adds/removes apply cleanly.

- [ ] **Step 2: Resolve conflicts** — in `PcView.qml` keep Task 5's "Configure Wake" menu entry AND this PR's icon-source swaps; in `main.qml` keep Task 11's profile quick-switch button AND the icon swaps. The icon changes are `source:`/asset-path edits, generally orthogonal to the feature logic. Then `git diff --check` → no output.

- [ ] **Step 3: Review** — `git diff --cached --stat` → ~31 files (mostly `app/res/*.svg`); confirm `resources.qrc` references match the added/removed SVGs (no dangling `qrc` entry pointing at a deleted file, no added SVG missing from `qrc`).

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Incorporate #1194: Replace material symbols with icons" \
  -m "Upstream PR: https://github.com/moonlight-stream/moonlight-qt/pull/1194" \
  -m "Original-author: @jorys-paulin"
git branch -D pr-1194
```

- [ ] **Step 5: Verify clean tree** — `git status -s` → empty.

---

### Task 13: Final integration review

**Files:** none modified.

- [ ] **Step 1: Confirm the commit stack**

```bash
git log --oneline master..fork-integration
```
Expected: exactly 12 commits, each `Incorporate #NNNN: ...`, in task order (1908, 1768, 1887, 1846, 1770, 1642, 1809, 1859, 1078, 1853, 1780, 1194).

- [ ] **Step 2: Confirm no leftover PR branches or conflict markers**

```bash
git branch | grep '^  pr-' || echo "no leftover pr- branches"
git grep -nE '^(<<<<<<<|=======|>>>>>>>)' -- '*.cpp' '*.h' '*.qml' || echo "no conflict markers"
```
Expected: "no leftover pr- branches" and "no conflict markers".

- [ ] **Step 3: Confirm the full delta vs master is sane**

```bash
git diff --stat master..fork-integration
git diff --check master..fork-integration
```
Expected: file list is the union of all 12 PRs' files; `--check` prints nothing.

- [ ] **Step 4: Report** the final stack to the user. **Do NOT push.** Note that compilation was intentionally not performed (no toolchain) and that a real build is required before release. Offer to (a) set up the macOS Qt build chain and attempt a build, or (b) push `fork-integration` / open a PR against `origin`.

---

## Self-Review notes (author)

- **Coverage:** All 12 requested PRs (Tier 1: #1770, #1642, #1809, #1078, #1846, #1887, #1768, #1859, #1908; plus #1853, #1780, #1194) each have a task. ✔
- **Ordering rationale:** isolated PRs (Tasks 1–5) cannot conflict; settings cluster (Tasks 6–11) ordered cleanest-first with the two already-conflicting PRs (#1853, #1780) last; #1194 last because it overlaps `PcView.qml` (#1770) and `main.qml` (#1780). ✔
- **Cross-file hazards flagged:** `keyboard.cpp` (Tasks 4+9), `session.cpp` (Tasks 6+7), `SettingsView.qml`+`streamingpreferences` (Tasks 6–11), `PcView.qml` (Tasks 5+12), `main.qml` (Tasks 11+12). ✔
- **Verification matches user choice:** merge-clean + diff-review only, no compile. ✔
- **Fork-specific decisions captured:** #1859 cap at sane max; #1853 keep UI despite upstream's "not yet"; #1780 must include fork's new settings in per-profile save/load. ✔
