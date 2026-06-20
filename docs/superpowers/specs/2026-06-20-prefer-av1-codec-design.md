# Prefer AV1 in Automatic Codec Mode — Design

**Date:** 2026-06-20
**Status:** Approved (design)
**Area:** `app/streaming/session.cpp` (video codec negotiation)

## Problem

On Apple Silicon Macs (and most modern GPUs), Moonlight in **Automatic** codec mode never selects AV1, even when both the client can hardware-decode AV1 and the host can encode it. AV1 only gets used if the user manually forces it via the codec dropdown.

Root cause: in `Session::initialize()`, the `VCC_AUTO` branch deprioritizes AV1 whenever a hardware **HEVC** decoder is available (`hevcDA == DecoderAvailability::Hardware`, plus a platform `#if` and a `!enableHdr` clause). Because every Apple Silicon Mac (M1+) — and most modern discrete/integrated GPUs — can hardware-decode HEVC, AV1 is effectively always pushed below HEVC in the codec preference list, so the host negotiates HEVC.

A secondary, related symptom that prompted this work: on older Moonlight releases, **forcing AV1** produced a recurring warning, *"Using software decoding due to your selection to force AV1 without GPU support."* That release shipped no AV1 VideoToolbox decoder at all, so forcing AV1 always fell back to software. Current `master` includes a hardware AV1 VideoToolbox decoder (`app/streaming/video/ffmpeg-renderers/vt_base.mm`, gated on the macOS 13 SDK, which our Qt 6.11.1 build satisfies), so this warning should no longer fire on capable hardware. This is verified, not changed (see Verification).

## Goal

In **Automatic** codec mode, prefer AV1 over HEVC/H.264 on **any platform** that has a hardware AV1 decoder, when the host can encode AV1. Manual codec selection remains fully intact. No new user-facing setting.

## Non-goals

- No new "prefer AV1" preference/toggle (the existing Video codec dropdown already provides manual control).
- No change to the forced-codec paths (`VCC_FORCE_H264`, `VCC_FORCE_HEVC`, `VCC_FORCE_AV1`).
- No change to the software-fallback warning logic at `session.cpp:1020` (it is truthful; addressed by verification).
- Not re-enabling the disabled `#if 0` AV1 probe in `Session::getDecoderInfo()` (the settings-page hardware-acceleration capability check). That affects only systems with a hardware AV1 decoder but **no** hardware HEVC decoder, which is rare and not the reported problem. Possible future follow-up.

## Design

### Single change: AV1 deprioritization in the `VCC_AUTO` branch

**Location:** `app/streaming/session.cpp`, `bool Session::initialize(QQuickWindow*)`, inside `switch (m_Preferences->videoCodecConfig)` → `case StreamingPreferences::VCC_AUTO:`. The current AV1 deprioritization block is at approximately lines 811–846 (line numbers are approximate and must be located by content, not number).

**Context that already exists in this branch (do not re-add):**
- `hevcDA` — a `DecoderAvailability` computed earlier in the `VCC_AUTO` case via `getDecoderAvailability(testWindow, m_Preferences->videoDecoderSelection, <HEVC format>, m_StreamConfig.width, m_StreamConfig.height, m_StreamConfig.fps)`.
- `testWindow` — the probe window already in scope.
- `DecoderAvailability` enum values: `None`, `Software`, `Hardware`.
- `m_SupportedVideoFormats.deprioritizeByMask(...)` — moves matching formats to the bottom of the preference list (reverse order).
- `VIDEO_FORMAT_MASK_AV1`, `VIDEO_FORMAT_AV1_MAIN8`, `VIDEO_FORMAT_AV1_HIGH8_444`.
- `m_Preferences->enableYUV444`, `m_Preferences->enableHdr`, `m_Preferences->videoDecoderSelection`, `m_StreamConfig.{width,height,fps}`.

**Current logic (to be replaced):**
```cpp
// Deprioritize AV1 unless we can't hardware decode HEVC, and have HDR enabled
// or we're on Windows or a non-x86 Linux/BSD.
// ... (long comment) ...
if (hevcDA == DecoderAvailability::Hardware
#if !defined(Q_OS_WIN32) && (!(defined(Q_OS_UNIX) && !defined(Q_OS_DARWIN)) || defined(Q_PROCESSOR_X86))
    || !m_Preferences->enableHdr
#endif
    ) {
    m_SupportedVideoFormats.deprioritizeByMask(VIDEO_FORMAT_MASK_AV1);
}
else if (!m_Preferences->enableHdr &&
           getDecoderAvailability(testWindow,
                                  m_Preferences->videoDecoderSelection,
                                  m_Preferences->enableYUV444 ? VIDEO_FORMAT_AV1_HIGH8_444 : VIDEO_FORMAT_AV1_MAIN8,
                                  m_StreamConfig.width, m_StreamConfig.height, m_StreamConfig.fps) != DecoderAvailability::Hardware) {
    m_SupportedVideoFormats.deprioritizeByMask(VIDEO_FORMAT_MASK_AV1);
}
```

**New logic:**
```cpp
// Prefer AV1 whenever we can hardware decode it. Probe for a hardware AV1 decoder
// at the actual stream parameters; only deprioritize AV1 when no hardware AV1 decoder
// is available.
//
// The one exception we preserve: HDR with software decoding where HEVC also has no
// hardware decoder. In that case AV1 (dav1d) is faster than FFmpeg's HEVC software
// decoder, so we keep AV1 prioritized.
//
// This also preserves the previously special-cased systems that can hardware-decode
// AV1 but not HEVC (e.g. Windows PCs with HEVC disabled in firmware, or SoCs like
// RK3588 with incomplete V4L2 HEVC support): those report a hardware AV1 decoder,
// so AV1 stays prioritized for them too.
auto av1DA = getDecoderAvailability(testWindow,
                                    m_Preferences->videoDecoderSelection,
                                    m_Preferences->enableYUV444 ? VIDEO_FORMAT_AV1_HIGH8_444 : VIDEO_FORMAT_AV1_MAIN8,
                                    m_StreamConfig.width, m_StreamConfig.height, m_StreamConfig.fps);
if (av1DA != DecoderAvailability::Hardware) {
    if (!(m_Preferences->enableHdr && hevcDA != DecoderAvailability::Hardware)) {
        m_SupportedVideoFormats.deprioritizeByMask(VIDEO_FORMAT_MASK_AV1);
    }
}
```

Notes:
- The platform-specific `#if` is removed; the behavior is now driven purely by actual decoder availability, which is what the `#if` was approximating.
- `av1DA` uses the user's `videoDecoderSelection`, so forcing software decoding yields `Software`/`None` here (AV1 not treated as hardware), consistent with prior behavior.
- The initial format list (built earlier) already orders AV1 profiles ahead of the equivalent HEVC profiles, so *not* deprioritizing AV1 leaves it ahead of HEVC; the host then negotiates AV1 when it can encode it.

### Behavior matrix (Automatic codec mode)

| HW AV1 decode | HW HEVC decode | HDR | Result | Change? |
|---|---|---|---|---|
| Yes | Yes | any | **AV1 preferred** | **NEW** |
| Yes | No | any | AV1 preferred | same |
| No | Yes | any | HEVC preferred | same |
| No | No | on | AV1 kept on top (dav1d for HDR SW) | same |
| No | No | off | AV1 deprioritized | same |

Only the first row changes.

### Manual override — unchanged

The Video codec dropdown (`Automatic` / `H.264` / `HEVC` / `AV1`) maps to `VCC_AUTO` / `VCC_FORCE_H264` / `VCC_FORCE_HEVC` / `VCC_FORCE_AV1`. The `VCC_FORCE_*` cases (separate from `VCC_AUTO`) are untouched:
- Force AV1 → `removeByMask(~(MASK_AV1 | MASK_H265))` (AV1, HEVC fallback) — unchanged.
- Force HEVC → HEVC only — unchanged.
- Force H.264 → H.264 only — unchanged.

### Host AV1-encode fallback — unchanged

If the host cannot encode AV1 (`serverCodecModeSupport & SCM_MASK_AV1` is empty), existing code at `session.cpp` ~1000–1008 removes AV1 from the supported set, so Automatic cleanly falls back to HEVC. No warning is shown in Automatic mode (the forced-codec warnings are gated on `videoCodecConfig != VCC_AUTO`).

## Verification plan

No automated tests exist for this negotiation path; verification is a manual runtime smoke test against a host that supports AV1 encoding (e.g. Sunshine on an NVENC AV1-capable GPU). On the built branch:

1. **Build** the branch (qmake6 + make) successfully.
2. **Automatic codec + Force-hardware-decoding OFF**, host supports AV1 encode → stream negotiates **AV1**; the in-stream performance overlay shows AV1 and hardware (VideoToolbox) decoding; no software-fallback warning.
3. **Force AV1** → no "Using software decoding due to your selection to force AV1" warning; hardware decode confirmed in the overlay/logs.
4. **Force HEVC** → HEVC is used (manual override intact).
5. **Automatic, host without AV1 encode** → cleanly falls back to HEVC; no warning.
6. Regression sanity: HDR-enabled stream still negotiates a 10-bit profile (AV1 Main10 when AV1 preferred, else HEVC Main10).

A reviewer must confirm the new logic preserves every row of the behavior matrix above, especially the HDR-software-decode exception and the no-hardware-AV1 deprioritization.

## Risks

- **Behavioral change for all platforms (not just macOS):** users on Windows/Linux with hardware AV1 decoders will now get AV1 by default in Automatic mode when their host supports it. This is intended (per decision "A, all platforms"). The host-encode fallback and manual override mitigate any host-side AV1 immaturity.
- **AV1 hardware decoder resolution/fps limits:** `getDecoderAvailability` probes at the actual stream parameters, so if a device's AV1 decoder can't handle the chosen resolution/fps but its HEVC decoder can, `av1DA` will be non-`Hardware` and HEVC is correctly preferred. No special handling needed.
