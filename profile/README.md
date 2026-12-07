<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="MOODY MUSIC - Fits in Every Mood | Hi-Fi Streaming & 10-Band Hardware DSP" src="./assets/hero-dark.svg" width="100%" />
  </picture>

  <br /><br />

  <img src="./assets/logo-512.png" alt="MOODY MUSIC Logo" width="76" height="76" />

  <h1>MOODY MUSIC · <code>moodymusic-labs</code></h1>
  <p><strong>Fits in Every Mood</strong> — Hi-Fi Audio Streaming &amp; Hardware-Aware 10-Band Live DSP Ecosystem</p>

  <p>
    <a href="https://moodymusic.xyz"><img src="https://img.shields.io/badge/Platform-moodymusic.xyz-7c3aed?style=flat-square" alt="moodymusic.xyz" /></a>
    <a href="https://player.moodymusic.xyz"><img src="https://img.shields.io/badge/Player-player.moodymusic.xyz-06b6d4?style=flat-square" alt="player.moodymusic.xyz" /></a>
    <a href="https://labs.moodymusic.xyz"><img src="https://img.shields.io/badge/Developers-labs.moodymusic.xyz-6366f1?style=flat-square" alt="labs.moodymusic.xyz" /></a>
    <a href="https://github.com/moodymusic-labs/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security-Policy-10b981?style=flat-square" alt="Security Policy" /></a>
  </p>
</div>

---

**MOODY MUSIC** is an audio streaming platform built around an in-pipeline, zero-latency **10-Band Live DSP Equalizer** (`MoodyLiveDSP`). Rather than relying on OS-level equalizers that are frequently bypassed over Bluetooth A2DP/BLE or external USB-C DACs, Moody Music shapes decoded stereo PCM audio directly inside the playback graph—carrying every gain, sub-bass shelf, and hardware-bound profile cleanly to your output device.

`moodymusic-labs` hosts the official developer SDKs, audio node plugins, release distributions, and public community standards for integrating with the **MOODY MUSIC** ecosystem.

---

## Ecosystem & Official Distributions

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/moodymusic-labs/Moody-SDK">Moody-SDK (<code>@moodymusic/sdk</code>)</a></h3>
      <p>Zero-dependency ESM JavaScript SDK for Node.js 18+ and browsers. Covers Catalog Search, Synced Lyrics, Hardware-Aware 10-Band DSP Presets, OAuth 2.0 + PKCE, and Discord Voice streaming.</p>
      <p>
        <a href="https://github.com/moodymusic-labs/Moody-SDK"><img src="https://img.shields.io/badge/Repo-Moody--SDK-7c3aed?style=flat-square" alt="Moody-SDK Repo" /></a>
        <a href="https://github.com/moodymusic-labs/Moody-SDK/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Release-v1.0.0-10b981?style=flat-square" alt="Moody-SDK v1.0.0" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/moodymusic-labs/MOODY-NODELINK">MOODY-NODELINK (<code>@moodymusic/nodelink-source</code>)</a></h3>
      <p>Official NodeLink v4 custom music source plugin powered by <code>api.moodymusic.xyz</code>. Enables NodeLink audio servers to resolve <code>mdsearch:</code>, <code>mdrec:</code>, and canonical player URLs.</p>
      <p>
        <a href="https://github.com/moodymusic-labs/MOODY-NODELINK"><img src="https://img.shields.io/badge/Repo-MOODY--NODELINK-7c3aed?style=flat-square" alt="MOODY-NODELINK Repo" /></a>
        <a href="https://github.com/moodymusic-labs/MOODY-NODELINK/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Release-v1.0.0-10b981?style=flat-square" alt="MOODY-NODELINK v1.0.0" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN">MOODY-LAVALINK-PLUGIN</a></h3>
      <p>Official Lavalink v4 Spring Boot <code>AudioSourceManager</code> plugin (<code>sourceName = "moodymusic"</code>) with <code>X-Moody-Api-Key</code> auth, redirect-hardened streaming, and precompiled JAR releases.</p>
      <p>
        <a href="https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN"><img src="https://img.shields.io/badge/Repo-MOODY--LAVALINK--PLUGIN-7c3aed?style=flat-square" alt="MOODY-LAVALINK-PLUGIN Repo" /></a>
        <a href="https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/Release-v1.0.0-10b981?style=flat-square" alt="MOODY-LAVALINK-PLUGIN v1.0.0" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://labs.moodymusic.xyz">Moody Labs Developer Portal</a></h3>
      <p>Provision developer credentials (<code>mmd_live_*</code> / <code>mmd_test_*</code>), configure OAuth 2.0 + PKCE redirect URIs, explore Open API references, and manage partner entitlements.</p>
      <p>
        <a href="https://labs.moodymusic.xyz"><img src="https://img.shields.io/badge/Portal-labs.moodymusic.xyz-06b6d4?style=flat-square" alt="Moody Labs Portal" /></a>
        <a href="https://moodymusic.xyz/support"><img src="https://img.shields.io/badge/Support-Help%20Center-6366f1?style=flat-square" alt="Moody Support" /></a>
      </p>
    </td>
  </tr>
</table>

> **Distribution Model:** Public child repositories under `moodymusic-labs` publish **documentation and versioned release artifacts** (`.tgz` packages and `.jar` binaries). Download verified builds from each repository's **Releases** tab.

---

## 10-Band DSP Signal Chain (`MoodyLiveDSP`)

Every audio frame passes through a calibrated, anti-clipping signal graph with **15 ms exponential parameter ramping** (`setTargetAtTime`) for zero-pop tuning across Bluetooth headsets and USB-C DACs:

```mermaid
flowchart LR
  SRC["Audio Stream Source (CORS Proxy)"] --> NODE["MediaElementAudioSourceNode"]
  NODE --> PRE["Preamp GainNode (-12 to +12 dB)"]
  PRE --> SUB["Sub-Bass LowShelf (60 Hz | 0 to +15 dB)"]
  SUB --> EQ["10-Band BiquadFilter Cascade (32 Hz - 16 kHz)"]
  EQ --> LIM["Hardware Protection Limiter (-1.5 dB | 20:1)"]
  LIM --> ANA["AnalyserNode (FFT 256 Spectrum)"]
  ANA --> OUT["Audio Output (Bluetooth / USB-C DAC / Wired)"]
```

<details>
<summary><strong>10-Band ISO Parametric Equalizer Specifications (32 Hz – 16 kHz)</strong></summary>

<br />

| Band | Center Frequency | Filter Type | Default Q | Gain Range | Acoustic Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | `32 Hz` | `lowshelf` | `1.414` | `-12 dB` to `+12 dB` | Deep Sub-Bass Rumble |
| `1` | `64 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Kick Drum &amp; Bassline Punch |
| `2` | `125 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Upper Bass &amp; Warmth |
| `3` | `250 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Low-Mid Body |
| `4` | `500 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Midrange Foundation |
| `5` | `1000 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Core Vocal &amp; Instrument Tone |
| `6` | `2000 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Vocal Clarity &amp; Edge |
| `7` | `4000 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Presence &amp; Percussion Attack |
| `8` | `8000 Hz` | `peaking` | `1.414` | `-12 dB` to `+12 dB` | Brilliance &amp; Acoustic Detail |
| `9` | `16000 Hz` | `highshelf` | `1.414` | `-12 dB` to `+12 dB` | Studio Air &amp; Sparkle |

</details>

<details>
<summary><strong>Progressive Custom EQ Preset Quota Ladder (3 → 10 → 15 → 20 Slots)</strong></summary>

<br />

All tiers receive the full **10-Band Live DSP Engine** and official curated Moody Music presets (`is_official_preset = true`, excluded from custom slot quotas). Custom hardware-bound preset banks scale across four tiers:

| Tier | Custom EQ Preset Slots | Audio Bitrate | Ad Policy | Device Sync |
| :--- | :--- | :--- | :--- | :--- |
| `FREE` | **3 Slots** | Up to `160 kbps` | 15s spot every 4 tracks | Single Active Stream |
| `STAGE_1_PREMIUM` | **10 Slots** | `320 kbps` Master | Ad-Free | Cross-Device Playback Sync |
| `STAGE_1_PLUS` | **15 Slots** (`+5`) | `320 kbps` Master | Ad-Free | Cross-Device Playback Sync |
| `STAGE_2_PRO` | **20 Slots** (`+5`) | `320 kbps` / Lossless | Ad-Free | Cross-Device + Live EQ Sync |

</details>

---

## Community Health & Governance

| Resource | Purpose |
| :--- | :--- |
| [CONTRIBUTING.md](https://github.com/moodymusic-labs/.github/blob/main/CONTRIBUTING.md) | Guidelines for docs updates, issue reproduction, and secret-free PRs |
| [SECURITY.md](https://github.com/moodymusic-labs/.github/blob/main/SECURITY.md) | Private vulnerability disclosure process and SLA |
| [SUPPORT.md](https://github.com/moodymusic-labs/.github/blob/main/SUPPORT.md) | Developer, SDK, and account support channels |
| [CODE_OF_CONDUCT.md](https://github.com/moodymusic-labs/.github/blob/main/CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 community standards |
