
# WebRadio — Futuristic International Public Web Radio Stream

Standalone Android application (`WebRadio.apk` & Google Play `.aab`) featuring a Year-3000 obsidian/cyan/emerald HUD interface inspired by CyberGodsEye

| Property | Value |
| :--- | :--- |
| **App Name** | WebRadio |
| **Package Name** | `com.WebRadio.FuturisticSoftwares` |
| **Version** | `1.0.5` (`versionCode 6`) |
| **Streaming Engine** | **AndroidX Media3 `ExoPlayer` `1.5.1` + `HLS` (Volatile RAM-Only Live Buffer)** |
| **Edition / Store Price** | **Ad-Free Paid App Target (`$1.00 USD` on Google Play Console)** |
| **SDK Targets** | `minSdk 26` (Android 8.0) · `targetSdk 36` (Android 16) · `compileSdk 36` |
| **Developer** | **Developed by: FuturisticSoftwares \| Owner: Cabin Castle** |
| **Google Play Account ID** | `7374638355121114347` |
| **Support / Tip (PayPal · PHP)** | https://www.paypal.me/facebookgamer/100 *(100% voluntary · PHP currency)* |
| **GitHub Repository** | https://github.com/PinoyUnknown/WebRadio |

## What is WebRadio? (Purpose & Usage)

**WebRadio** is a standalone, ad-free, privacy-first Android international web radio receiver and offline audio player designed for **uninterrupted real-time listening** worldwide — at home, while commuting, or running silently in the background behind other apps. It streams **only open, publicly accessible internet radio and podcast broadcasts**, locks strictly onto your chosen channel with automatic same-channel reconnect (`WifiLock` + post-call focus resume + network-return auto-resume), includes a dedicated Offline Audio Vault + 4 zero-internet ambient synth channels for Airplane Mode, and mirrors 6 futuristic visualizers directly onto your Android home-screen widgets (`2×2`, `4×4`, and `6×1`).

## Key Features

- **🔒 Channel Lock & Continuous Uninterrupted Playback (Real-Time)**:
  - **Stays Strictly on Your Chosen Channel**: Never switches away to another station unless you tap another card, Next/Prev, a widget preset, or manual `⚡` Find Live.
  - **Same-Channel Auto-Reconnect**: Generous **`25s`** buffer patience for slow mobile/international routes, chunk/EOF same-station renewal, exponential-backoff reconnect (`1.2s → 14s`), `WifiManager.WifiLock` + `PARTIAL_WAKE_LOCK`, `ConnectivityManager.NetworkCallback` instant resume when Wi-Fi/5G returns, automatic post-call / transient audio-focus resume, and a real-time ticking session clock (`● LIVE 00:05:12`).
- **Live Global Sync & 63 / 63 Sustained-Audio Verified Streams (33 Countries)**:
  - Multi-mirror HTTPS sync across `de1`, `fi1`, and `at1.api.radio-browser.info` (`lastcheckok=1&hidebroken=true`) covering all **250 ISO countries**, plus **63 built-in curated streams** (`55` live radio + `8` public podcasts across `33` countries — **100% sustained 12 KB continuous audio-verified** including all 20 quick country chips).
  - **Bandwidth-Respecting Native Android Stream Prober**: Checks live HTTP/ICY audio bytes directly in Kotlin (3 throttled threads; yields automatically while your selected station buffers!), auto-repairs Shoutcast root URLs (`*.radioca.st/` → `/stream`), badges live stations with `● LIVE` + latency (`ms`), ranks verified stations first, and hides dead/HTML endpoints (toggleable).
- **Futuristic Year-3000 HUD & 6 Selectable Visualizers (Maximize / Minimize)**:
  - 6 live Canvas visualizer styles: **Neon Bars** (`neon_bars`), **Laser Wave** (`laser_wave`), **Orbital Ring** (`orbital_ring`), **Mirror Pulse** (`mirror_pulse`), **Matrix LED** (`matrix_led`), and **Starfield** (`starfield`).
  - Inline **🎨 Style Cycle**, **⊟ / ⊞ Minimize / Restore**, and **⛶ Fullscreen Visualizer Stage** controls with synchronized hardware-accelerated animation (auto-pauses when hidden).
  - Full `WindowInsetsCompat` safe-area padding so the HUD never overlaps Android navigation bars, gesture handles, camera cutouts, or keyboards.
- **Country Dropdown + Quick Chips + Categories**: Searchable 250-ISO country selector, instant text search, 20 quick country chips, custom `+URL` public stream saver, and tabs (`All Live`, `Public / News`, `Commercial FM`, `Music / Jazz`, `Cyber / Sci-Fi`, `Podcasts`, `Favorites`, `Offline`).
- **True Background Playback & Hide Mode**: Native Android `ForegroundService` (`mediaPlayback`) with `MediaPlayer`, `AudioFocusRequest`, `PARTIAL_WAKE_LOCK`, `WifiLock`, `MediaSession`, lock-screen & notification controls (`Prev` / `Play-Pause` / `Next` / `Stop`), sleep timer (`15m` / `30m` / `60m`), and `HIDE` / Back-button minimize while continuing playback.
- **Three Android Home-Screen Widgets with Live Synced Visualizers**:
  - **2×2**: Compact Orbital Tuner + synced native Canvas visualizer (`Prev` / `Play-Pause` / `Next` + tap visualizer to cycle style)
  - **4×4**: Full Command Console + synced native Canvas visualizer + 1-tap `PH`, `JP`, `US`, `UK` country presets
  - **6×1**: Ultra-slim Lower-Third HUD Banner Bar + synced native Canvas visualizer
- **Honest Zero-Internet / Offline Audio Mode**:
  - Cached station directory snapshot & favorites (`localStorage`)
  - Native **Offline Audio Vault** (`files/offline_audio/`): import local device audio (`ACTION_OPEN_DOCUMENT`) or download open public MP3/M4A/OGG/WAV/AAC podcast URLs (up to 25 MB/file)
  - **4 Web Audio API Offline Ambient Synth Channels** (`Deep Space Drone 432Hz`, `Cyber Rain Focus`, `Starship Cabin Hum`, `Shortwave Carrier Test`) playable in Airplane Mode with zero network
- **Voluntary Developer Support (PayPal) in Settings Drawer**: Simplified **💛 Support / Tip the Developer (PayPal)** panel with **`$1`**, **`$5`**, **`$10`** direct USD buttons (auto-converted to PHP by PayPal) plus a primary direct button to **`https://www.paypal.me/facebookgamer/100`** (**₱100 PHP** — developer's Philippine Peso PayPal account) + 1-flag Play Store strict toggle (`-PwrHideExternalTip=true`).
- **Complete Google Play Store `$1.00 USD` Paid App Guide**: Configured as an Ad-Free Paid Edition (`ADMOB_ENABLED = false`) with 1-command release signing properties (`-PwrKeystore=...`). Open **[PLAY_STORE_GUIDE.md](./PLAY_STORE_GUIDE.md)** for the **complete copy-paste fill-up sheet** covering every Play Console form, IARC content rating, Data Safety, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `$1.00 USD` Merchant pricing, Automatic Integrity Protection, free tester promo codes, and troubleshooting table.
- **Strict Local Profile Email Validation & One-Way Guest Lockout**:
  - Validates syntax, catches common domain typos (e.g. `gmial.com`), blocks disposable/placeholder domains, enforces Google Gmail username rules (`6–30` chars, valid dot placement, rejects obvious dummies), and verifies custom domain MX records via domain-only DNS lookup (`dns.google/resolve?name=<domain>&type=MX` — your username/full email is never transmitted).
  - Once a user signs in with a valid email, **Continue as Guest** is permanently locked out for that installation (stored in native `webradio_install_lock_v1` `SharedPreferences`, surviving `Clear Local Data`) until the app is reinstalled.
- **Privacy-First Architecture**: Zero undisclosed tracking, zero location/IMEI/SIM/device reporting, zero automatic email notifications, and strictly open public streams (no private/encrypted radio frequency access).

## Version History & Local Backup Archive

Every release archives the previous APK and Google Play `.aab` cleanly inside both `WebRadio/backups/v<version>/` and `apk-backups/webradio-v<version>/` (kept locally on disk; excluded from Git via `.gitignore` so binaries never bloat the repository).

### `v1.0.5` (`versionCode 6`) — `2026-12-07 04:57 +08:00` *(Current · API 36 + R8)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.5.apk` — **`2,098,204` bytes** *(**71.7% smaller** via R8!)* · SHA-256: `e76d4b67c4f392d08da93eae9d983fbbe025e22bb5469a818cd880b2020b68ec`
  - `WebRadio-v1.0.5-playstore-signed.aab` — **`3,302,559` bytes** *(**51.6% smaller**, release-signed with `webradio_upload`, includes embedded `proguard.map`!)* · SHA-256: `3de1db579ba9f5801df258c8253c95899ffa1487a40072b4290c566b83b94309`
  - `mapping-v1.0.5.txt` *(standalone R8 deobfuscation copy)* — **`16,265,188` bytes** · SHA-256: `a686a1a46caf0e985522d08d2d44494d70320592d6e710198d2a96f71071c99b`
  - Live distribution copies: `WebRadio/WebRadio.apk`, `WebRadio/dist/WebRadio.apk`, `WebRadio/dist/WebRadio-playstore.aab`, `WebRadio/dist/WebRadio-v1.0.5-playstore-signed.aab`
  - Preserved backup folders: `WebRadio/backups/v1.0.5/` and `apk-backups/webradio-v1.0.5/` *(previous `v1.0.0`–`v1.0.4` archives preserved untouched)*
- **What Changed**:
  - **FIXED Google Play Target API Error (`targetSdk 35 → 36`)**: Upgraded `targetSdk` to **API 36 (Android 16)** matching `compileSdk = 36` (verified via `aapt2 dump badging`).
  - **FIXED Google Play Deobfuscation Warning (R8 + Embedded `proguard.map`)**: Enabled `isMinifyEnabled = true` and `isShrinkResources = true` with verified ProGuard keep rules (`app/proguard-rules.pro`) preserving `WebRadioJsBridge` (`@JavascriptInterface`), manifest components/widgets, `SourceFile`/`LineNumberTable`, and `HlsMediaSource$Factory` reflection. Automatically embeds `BUNDLE-METADATA/com.android.tools.build.obfuscation/proguard.map` inside the `.aab`.
  - **Release-Signed & Ready for Internal/Closed/Production Testing**: Bumped `versionCode` `5 → 6` (`1.0.5`) and signed with permanent PKCS12 upload key `webradio_upload` (`jarsigner -verify` → `jar verified.`).

### `v1.0.4` (`versionCode 5`) — `2026-12-07 03:58 +08:00` *(Archived Backup)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.4.apk` — **`7,416,853` bytes** · SHA-256: `d559bc805738f669ed6d4877ba4445dc14b1bb7c0d588e488047149b470088b4`
  - `WebRadio-v1.0.4-playstore.aab` — **`6,740,181` bytes** · SHA-256: `6de34282a13b82a6348066fd4518d056d92f7f962d79b8ff43b8c251b940f880`
  - Live distribution copies: `WebRadio/WebRadio.apk`, `WebRadio/dist/WebRadio.apk`, `WebRadio/dist/WebRadio-playstore.aab`
  - Preserved backup folders: `WebRadio/backups/v1.0.4/` and `apk-backups/webradio-v1.0.4/` *(previous `v1.0.0`, `v1.0.1`, `v1.0.2` & `v1.0.3` archives preserved untouched)*
- **Bug Fixes & Streaming Engine Upgrade**:
  - **FIXED — Repeated ~2-Second Disconnecting / Reconnecting & `"SYNCING"` Loop**:
    - **Triton Digital / StreamTheWorld `32,768`-byte (`~2.0s`) cutoff root cause solved:** Replaced spoofed `Mozilla/5.0 Chrome/126` User-Agent + manual `Connection: keep-alive` header (which triggered CDN anti-bot cuts at exact `32,768` bytes on `MOR Philippines FM`, `CNA 938`, `Sky News AU`, `LOS40 Spain`, `La 100 Argentina`, `RFM Portugal`, `Lesedi FM`, and `Rock en Español Mexico`) with authentic Android **`stagefright/1.2 (Linux;Android 14)`** — verified continuous across **both** StreamTheWorld **and** SomaFM (which rejected custom `WebRadio/...` tokens).
    - **Upgraded Playback Engine to AndroidX Media3 `ExoPlayer` `1.5.1` + `HLS`**: Replaced legacy `android.media.MediaPlayer` (`NuPlayer`, which starved on `1.3–2.1s` `Transfer-Encoding: chunked` gaps) with a **volatile RAM-only continuous live buffer** (`minBuffer=15s`, `maxBuffer=45s`, `start=2s`, `afterRebuffer=4.5s`). **Strictly NO offline disk saving and NO live looping** (`REPEAT_MODE_OFF` on live streams; pausing clears RAM so pressing Play always joins the real-time live broadcast edge). Also unlocks native **HLS (`.m3u8`)** streaming, built-in `C.WAKE_MODE_NETWORK` (CPU + Wi-Fi lock), headphone-unplug safety, and automatic post-call audio-focus resume.
    - **Stopped Background Probe Congestion**: Disabled automatic startup/country-switch `probeStreamsBatch` bursts (up to 44 parallel sockets) that competed for mobile bandwidth and hit CDN IP limits while listening. Stream probing now runs *only* when the user explicitly taps `⟳ Sync & Verify` while paused.
    - **Calm HUD & Real-Time ICY Song Metadata**: Added `4.0s` rebuffer pill debounce (replaced rapid `"SYNCING"` flashes with `"TUNING"` / `"BUFFER"` / `"RETRY"`), relaxed widget visualizer `Bitmap` refresh from `3s` → `15s`, calmed fatal error backoff to `3s → 6s → 10s → 15s → 20s`, added a dark-pill live session clock rendered immediately on load (`● LIVE 05:15`), and added **live ICY broadcast song/artist titles (`♫`)** in the player & lock-screen notification.
  - **Full 7-Second Continuous Stream Audit (`64 / 64` across `33` Countries)**: Replaced 3 mid-stream-timing-out streams (`SEED-PH-2`, `SEED-PH-3`, `SEED-HK-1`) with 7s-continuous verified **`DZRH Manila 666 AM News`**, **`Star FM Manila`**, **`Talkonly Radio Hong Kong`**, and added **`koolFM Philippines`** (`100%` `64/64` continuous live audio verified, plus automatic legacy URL migration for existing installs).

### `v1.0.3` (`versionCode 4`) — `2026-12-07 02:46 +08:00` *(Archived Backup)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.3.apk` — **`5,372,792` bytes** · SHA-256: `e55b3c432f762f480dc07fbaa78b16edd45ae1c59c6aec5c38a88663189b2a83`
  - `WebRadio-v1.0.3-playstore.aab` — **`4,725,469` bytes** · SHA-256: `6e8d800a7cfb1d395f78a2282bff01de5f039cb95abd2810bb3cdafffeeb1d15`
  - Live distribution copies: `WebRadio/WebRadio.apk`, `WebRadio/dist/WebRadio.apk`, `WebRadio/dist/WebRadio-playstore.aab`
  - Preserved backup folders: `WebRadio/backups/v1.0.3/` and `apk-backups/webradio-v1.0.3/` *(previous `v1.0.0`, `v1.0.1` & `v1.0.2` archives preserved untouched)*
- **Bug Fixes & Improvements**:
  - **FIXED — Unwanted Channel Switching After a Few Seconds**: Root cause was `v1.0.2`'s aggressive `8.5s` prepare timeout + `onError`/`onCompletion` calling `autoTuneNext(...)` automatically (plus stale callbacks from previously released `MediaPlayer` instances on rapid taps). Replaced with **🔒 Channel Lock (ON by default)** via fresh preference key `auto_switch_on_error_v2 = false` (auto-protects users upgrading from `v1.0.2`!) and monotonic `playSessionId` + instance guards (`mp === player`) inside `RadioPlaybackService.kt` and HTML5 fallback `index.html`. Your chosen station now stays strictly locked until **you** pick another channel.
  - **Continuous Interruption-Free Streaming**: Added `25s` international stream prepare timeout, same-channel chunk/EOF renewal (`onCompletion` reconnects the *exact same* station instead of skipping), 6-step exponential-backoff same-station reconnect (`1.2s → 14s`), `WifiManager.WifiLock` (`WIFI_MODE_FULL_LOW_LATENCY` / `HIGH_PERF`) beside `PARTIAL_WAKE_LOCK`, `ConnectivityManager.NetworkCallback` instant resume when Wi-Fi/5G recovers, automatic resume after transient audio focus loss (phone calls/voice alerts), and bandwidth yielding (3 probe threads that cancel/yield while your chosen station is buffering).
  - **Real-Time Live Telemetry**: Added a high-contrast dark-pill ticking session uptime clock (`● LIVE 00:02:30`) on the visualizer and a `🔒 LOCKED` pill in the Now Playing hero card.
  - **Sustained 12 KB Stream Stability Audit (`63 / 63` Verified)**: Replaced stalled `SEED-TH-1` (`coolism-web3rd.cdn.byteark.com` returned `200 OK` headers with `0` bytes) with **`93.5 Top Radio FM Thailand`** (`https://a10.asurahosting.com:8250/radio.mp3`, `1.2s` for `12 KB` continuous `audio/mpeg`) + automatic migration off old URL.
  - **Simplified PayPal Developer Tip Section (PHP Currency)**: Removed extra denominations (`$25`, `$100` chip, `Custom`) — now displays **`$1`**, **`$5`**, **`$10`** direct USD buttons (`paypal.me/facebookgamer/1USD`, `/5USD`, `/10USD`, converted to PHP by PayPal) plus a primary direct button opening **`https://www.paypal.me/facebookgamer/100`** (**₱100 PHP**, noting the developer's Philippine Peso PayPal currency) and `Copy`. Keeps `-PwrHideExternalTip=true` Gradle toggle for Play Store strict review.
  - **Complete Up-to-Date Guides & Play Console Fill-Up Sheet**: Rewrote [PLAY_STORE_GUIDE.md](./PLAY_STORE_GUIDE.md) with copy-paste App Name, Short/Full Descriptions, every IARC/Data Safety/App Content answer, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` script, `\$1.00 USD` Merchant pricing, free tester promo codes, Automatic Integrity Protection, and troubleshooting table. Synced [PRIVACY_POLICY.md](./PRIVACY_POLICY.md), `privacy-policy.html`, and `app-ads.txt` to `v1.0.3`.

### `v1.0.2` (`versionCode 3`) — `2026-12-07 01:55 +08:00` *(Archived Backup)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.2.apk` — **`5,368,696` bytes** · SHA-256: `850f7d24dcc22017722f87fced0d53b3c951d0d9e5b5c33bae09c9897b4da2ec`
  - `WebRadio-v1.0.2-playstore.aab` — **`4,721,364` bytes** · SHA-256: `e879105026160dec683cf1f9ba0ebbc66b258e0f4833ab270769df86af9683a3`
  - Live distribution copies: `WebRadio/WebRadio.apk`, `WebRadio/dist/WebRadio.apk`, `WebRadio/dist/WebRadio-playstore.aab`
  - Preserved backup folders: `WebRadio/backups/v1.0.2/` and `apk-backups/webradio-v1.0.2/` *(previous `v1.0.0` & `v1.0.1` archives preserved untouched)*
- **What Changed**:
  - **100% Live-Verified Curated Catalog (`63 / 63` across `33` Countries)**: Fixed `SEED-PH-2` (`98.3 Love Radio Dagupan`) to `https://loveradiodagupan.radioca.st/stream` (`audio/mpeg` `200 OK`) and added **17 newly verified year-round international stations** (`ID`, `MY`, `MX`, `TH`, `VN`, `TW`, `HK`, `NZ`, `ZA`, `SE`, `NO`, `PL`, `AE`, `TR`, `AR`, `CL`, `PT`) so every single quick country chip plays immediately out of the box.
  - **Automatic Tuning & Native Live Stream Health Prober**: Added a 6-thread native Android `HttpURLConnection` audio stream prober (`MainActivity.probeStreamsBatch`) with cross-protocol redirect following, raw Shoutcast `ICY 200 OK` recognition, automatic `*.radioca.st/` → `/stream` repair, `● LIVE` + latency badges, verified-first sorting, automatic offline hiding, 20-minute periodic + reconnect auto-sync, and a **12-hop country-first Smart Auto-Tune engine** (`⚡` button + `8.5s` timeout failover in `RadioPlaybackService.kt`).
  - **Support / Tip the Developer (PayPal) Drawer**: Added a collapsible **💛 Support / Tip the Developer (PayPal)** panel inside the Settings drawer (`$1`, `$5`, `$10`, `$25`, **`$100`** default → `https://www.paypal.me/facebookgamer/100`, `Custom`, plus 1-tap `Copy`), clearly labeled as a 100% voluntary tip unlocking zero extra features. Added `-PwrHideExternalTip=true` Gradle build switch for Play Store strict-payments flexibility.
  - **`$1.00 USD` Paid App Edition & Full Play Store Guide**: Configured `IS_PAID_EDITION = true`, `TARGET_PRICE_USD = "1.00"`, `ADMOB_ENABLED = false` (Ad-Free Paid Edition badge in drawer), added optional 1-command release keystore signing properties (`-PwrKeystore=...`) in `app/build.gradle.kts`, and expanded **[PLAY_STORE_GUIDE.md](./PLAY_STORE_GUIDE.md)** with exact step-by-step instructions to publish `WebRadio` as a **`$1.00 USD` Paid App** on Google Play Console.
  - **Drawer Flex-Shrink Clipping Fix**: Added `flex-shrink: 0` on `details.wr-acc` so all expanded accordions scroll cleanly at 100% full height on narrow `360px` and `390px` phones.

### `v1.0.1` (`versionCode 2`) — `2026-12-07 01:21 +08:00` *(Archived Backup)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.1.apk` — **`5,356,408` bytes** · SHA-256: `5188011c169a726024d07ffd8db4aaef278c3d44548f9b7f8e43f288139be4f5`
  - `WebRadio-v1.0.1-playstore.aab` — **`4,708,365` bytes** · SHA-256: `35dcac127b46622051abda83ebc4453d75b9063ae60121c20612ef5030305f0b`
  - Live distribution copies: `WebRadio/WebRadio.apk`, `WebRadio/dist/WebRadio.apk`, `WebRadio/dist/WebRadio-playstore.aab`
  - Preserved backup folders: `WebRadio/backups/v1.0.1/` and `apk-backups/webradio-v1.0.1/`
- **What Changed**:
  - **Branding / Footer Credit**: Updated the main dashboard bottom footer (and 4×4 widget footer) to `Developed by: FuturisticSoftwares Owner: Cabin Castle`.
  - **International Radio Stream Repair (`45 / 46` Live-Verified)**: Audited all legacy `v1.0.0` seed stations (21/37 were dead), replaced dead links with live HTTP `200 OK` audio streams (`38` radio + `8` public podcasts), added automatic `SharedPreferences` station migration from old dead URLs, upgraded `RadioPlaybackService` with a standard browser `User-Agent` and 12-second hung-stream preparation timeout + auto-failover, and filtered unsupported `.m3u8` URLs from `radio-browser.info` results. *(Note: `SEED-PH-2` Shoutcast root `/` returns HTML to browser User-Agents and auto-fails over cleanly to `SEED-PH-3`.)*
  - **Maximize / Minimize Visualizer + 6 Optional Styles (App & Widgets)**: Added 6 futuristic visualizer styles (`neon_bars`, `laser_wave`, `orbital_ring`, `mirror_pulse`, `matrix_led`, `starfield`), inline `🎨` style cycle, `⊟`/`⊞` minimize/restore, and `⛶` Fullscreen Visualizer Stage (`#wr-viz-fs`). Synced the active visualizer style to all 3 Android Home-Screen Widgets (`2×2`, `4×4`, `6×1`) using native Android `Canvas` → `Bitmap` rendering (`ACTION_CYCLE_VIZ` tap-to-cycle + 3-second active-playback ticker that halts immediately on pause/stop).
  - **Strict Email / Gmail Validation & One-Way Guest Lockout**: Added strict email/Gmail validation with typo detection, disposable-domain blocking, and domain-only Google DNS MX verification (`dns.google`). Updated placeholders to `e.g. kevin` (Listener Name) and `email or gmail` (Local Profile Email). Permanently hides `Continue as Guest` after a valid email sign-in via dedicated `webradio_install_lock_v1` storage until app reinstall.
  - **About WebRadio Accordion**: Added a collapsible **📻 What is WebRadio? (Purpose & Usage)** section inside the settings drawer.
  - **Versioned Backups & Changelog**: Preserved `v1.0.0` untouched before building `v1.0.1` and established this timestamped release log.

### `v1.0.0` (`versionCode 1`) — `2026-12-06 23:48 +08:00` *(Archived Backup)*
- **Artifacts & Checksums**:
  - `WebRadio-v1.0.0.apk` — **`5,344,120` bytes** · SHA-256: `61e795dd827bfe80547631a4e5f87c66ae758eaf3a765766a72e33d16a46d758`
  - `WebRadio-v1.0.0-playstore.aab` — **`4,695,679` bytes** · SHA-256: `9dd0d344506e0e81d5e62e7134b436207c795c41048190a89257cf90047b9206`
  - Preserved backup folders: `WebRadio/backups/v1.0.0/` and `apk-backups/webradio-v1.0.0/`
- **What Changed**:
  - Initial standalone release of `WebRadio` (`com.WebRadio.FuturisticSoftwares`, local commit `cab2241`): Year-3000 HUD interface inspired by `spoofingbrowser.vercel.app`, 250-country `radio-browser.info` mirror sync, native `ForegroundService` background playback & hide mode, `MediaSession` lock-screen controls, sleep timer, 3 home-screen widgets (`2×2`, `4×4`, `6×1`), Offline Audio Vault (`files/offline_audio/`), 4 Web Audio API ambient synth channels, Google Play `minSdk 26` / `targetSdk 35` compliance, and local optional listener profile + Guest mode.

## Building from Source

```powershell
# Standard build (Windows PowerShell)
cd WebRadio
gradle assembleRelease bundleRelease --no-daemon

# Optional: place Gradle build intermediates on another drive (e.g. D:)
gradle assembleRelease bundleRelease -PwrBuildDir=D:/wr-build --no-daemon
```

See [PLAY_STORE_GUIDE.md](./PLAY_STORE_GUIDE.md) for upload keystore creation, Google Play Console submission, Data Safety declarations, and enabling Google AdMob / AdSense monetization.

## Privacy Policy

See [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) (also bundled offline inside the app via `app/src/main/assets/www/privacy-policy.html`).
