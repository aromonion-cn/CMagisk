# CMagisk 3.9 Stable

[中文版](README.md) | English

Author: aromonion

CMagisk is a highly customizable liquid-glass root manager based on Magisk core code. 3.9 is the stable release: feature freeze, polish and full audit fixes.

- Package: `com.aromonion.cmagisk`
- Version: **3.9** (versionCode 30717), installs over 3.8.5 keeping data.
- APK: `magisk-liquid-glass-cmagisk-3.9.apk` (SHA-256 `bba3f6b2a6f742d75a44452b69f64ba8b55b0f3938ddbbd536e406973bfc6189`)
- Patch: `cmagisk-3.9.patch` (complete diff vs upstream v30.7, no signing keys included)

## Links

- Gitee repo: https://gitee.com/aromonion/cmagisk
- GitHub download page: https://github.com/aromonion-cn/cmagisk/releases/latest
- GitHub repo home: https://github.com/aromonion-cn/cmagisk
- Bilibili: https://b23.tv/G8TJLRj
- Coolapk: https://www.coolapk.com/u/43240829

In-app follow links (Home + About): Gitee / Bilibili / Coolapk / GitHub. Tapping GitHub opens the CMagisk download page (releases/latest).

## Features

- Liquid-glass UI: bottom capsule navigation with a droplet lens (constant-speed distance-tiered movement, asymmetric drag stretch that grows with speed), long-press card custom background/move, personalization (glass tiers, frame rate, render mode, background and accent color), dark mode (light / dark / follow system).
- Language: follow system by default (resolved during the mask-icon splash) / Chinese / English; manual choice persists across updates.
- Home: real core/app versions, Zygisk (including ZygiskNext detection) / Ramdisk, three install methods (select and patch / direct install / inactive slot, strong confirmation + boot backup), reboot menu including soft reboot.
- Superuser: authorized/unauthorized two-column cards, real app icons, sliding switches to grant/revoke, search with switches.
- Logs: real logs, module cards, save/clear, custom log directory.
- Modules: local list (enable/disable/action/WebUI/output window/pending-removal greyed out), repository downloads (Magisk Modules Alt Repo), local module search with locate-and-flash, update checking (up-to-date greyed, checking spinners, "updates found" summary, confirm dialog cancel-left/update-right), flashing code-log window.
- Updates: parallel check during the mask-icon splash, popup immediately on entering Home (cancel left / download right), post-update changelog popup (OK left / cancel right); **selectable update source: Gitee (default) / GitHub**, in-app download (progress bar + percentage + speed, resumable, reuse of a complete downloaded package, verify then system installer); core prompts by functional revision, pure app updates do not nag to reflash the core.
- All dialogs/prompts are liquid-glass card windows following personalization settings; no black toast bars.

## What's New in 3.9

- Stable release: feature freeze, polish and full audit fixes (Chinese/English five pages, search scopes, dialogs, drag-card confirm bar, pending-removal/up-to-date grey states, navigation constant-speed tiers and droplet deformation in both render modes, follow-system language, in-app download reuse, startup update check, module-check spinners and summary).
- GitHub added to follow links (Home + About); tapping it in-app opens the download page.
- New update-source setting: Gitee or GitHub (Gitee by default, persisted); if the GitHub repo/release does not exist or the network fails, it clearly reports the check failed instead of "up to date".
- Leftover wording cleaned: user-visible "Magisk" remains only in About open-source attribution and the module repository source name; no coexist/debug/placeholder copy; follow links complete.
- Core unchanged (same revision); upgrading does not nag to reflash the core.

## Install

1. Already on CMagisk: install the 3.9 APK over the existing app; data and authorizations are kept, no core reflash needed.
2. First time: install the APK, then patch/flash boot via the three install methods on Home. Always back up the original boot first; direct install replaces the core with CMagisk and takes effect after reboot. Flashing carries risk; keep the stock boot image for fastboot rollback.
3. Switch the update source in Settings → CMagisk Settings → Update source (Gitee / GitHub).

## Open Source

- Derivative of official Magisk v30.7 source (tag v30.7, commit `e8a58776f1d7bdf852072ad0baa6eceb9a1e4aac`), licensed under **GPL-3.0**; upstream repo https://github.com/topjohnwu/Magisk , see the LICENSE file in this repo.
- `cmagisk-3.9.patch` is the complete diff vs upstream v30.7 (148 files). The repo holds README, LICENSE and the patch; the APK is a Release attachment only.
- Applying the patch and building, roughly:
  1. Clone upstream and check out v30.7: `git clone https://github.com/topjohnwu/Magisk && cd Magisk && git checkout e8a58776f1d7bdf852072ad0baa6eceb9a1e4aac`
  2. Apply the patch: `git apply cmagisk-3.9.patch` (or `git am`).
  3. Prepare JDK 21 / Android SDK / NDK per upstream docs, generate the page: `python3 liquidglass/build_coexist_html.py`.
  4. Configure your own signing (`config.prop`, see `config.prop.sample`), then build: `python3 build.py -r app`, output `out/app-release.apk`.
- The **signing keystore is not in this repo** and is not provided with the patch. Self-built packages use your own key (different signature from the official release; cannot install over it, uninstall/reinstall required, and the core manager identity changes with the signature — back up first).
