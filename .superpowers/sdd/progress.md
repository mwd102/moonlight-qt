# Incorporate Upstream PRs — Progress Ledger

Plan: docs/superpowers/plans/2026-06-20-incorporate-upstream-prs.md
Branch: fork-integration (from master @ ca7d61f5)
Verification bar: clean merge + diff review (NO compile). Squash, one commit per PR.

## Tasks
- Task 0: create fork-integration branch — complete (branch @ ca7d61f5)
- Task 1: #1908 SDL_GameControllerDB bump — complete (commit fd07001f, review clean)
- Task 2: #1768 sanitize controller names — complete (commit 1f1b595b, review clean)
- Task 3: #1887 overlay text outline — complete (commit 3e83fb80, review clean; normalized tabs->spaces)
- Task 4: #1846 ABNT2 keyboard fix — complete (commit 48b34da2, review clean)
- Task 5: #1770 HTTP wake support — complete (commit 3f9c92dc, review clean)
- Task 6: #1642 custom window size — complete (commit fed956b0, review clean; fixed trailing ws session.cpp:1348)
- Task 7: #1809 idle timeout — complete (commit 51854ee4, review clean; fixed trailing ws session.cpp)
- Task 8: #1859 bitrate limit — complete (commit c3b32371, review clean; capped 25Gbps->2Gbps; reverted stray PT_BR removal)
- Task 9: #1078 swap Win/Alt keys — complete (commit ee26c683, review clean; ABNT2 survived)
- Task 10: #1853 SDL audio threshold — complete (commit d32b8d31, review clean; default behavior preserved, m_BytesPerMs math verified)
- Task 11: #1780 profile support — complete (commit beb48be5, reviewed; fixed bitrate-slider desync regression; no dropped settings, all 5 fork features per-profile)
- Task 12: #1194 material icons — complete (commit 969ecc64, review clean; resource integrity OK)
- Task 13: final integration review — complete (whole-branch review on opus: SOUND, no must-fix; all 5 fork features wired, no dropped settings)

## Minor findings (for final review)
- Task 4 (#1846): ISO NONUSBACKSLASH key now sets shouldNotConvertToScanCodeOnServer=true (was only set via fallthrough before). Faithful to PR, low risk.
- Task 11 (#1780) Minors for final triage: (a) per-profile SER_AUDIOQUEUETHRESHOLDMS is write-only dead data (legacy migration still works via flat-key fallback); (b) static currentProfileId() writes UUIDs as a side-effect and re-reads disk on every nvhttp call; (c) createProfile() double-saves old profile; (d) HTTP (non-HTTPS) fallback paths omit profile query params (deliberate, undocumented); (e) SER_STREAMSETTINGS defined-but-unused (pre-existing in master).
- Minor (history): commit c3b32371 (#1859) message lacks blank-line separators (subject+body concatenated). Cosmetic; needs interactive rebase to reword (unavailable here).

## Build verification (2026-06-20)
- BUILD_SUCCEEDED on macOS arm64, Qt 6.11.1 (brew). Submodules checked out, libs/mac deployed via setup-deps.py.
- qmake6 moonlight-qt.pro + make -j -> app/Moonlight.app/Contents/MacOS/Moonlight (Mach-O arm64).
- Warnings benign (Info.plist dup target, dup -rpath, Homebrew Qt dylibs target macOS 26 SDK). None from integration files.
