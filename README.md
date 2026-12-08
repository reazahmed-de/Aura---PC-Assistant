<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img alt="Aura - PC Assistant. Finds what slows your PC. Fixes it safely. Undoes anything, with one click." src="docs/assets/banner-light.svg" width="100%">
</picture>

<br>

[![Latest version](https://img.shields.io/github/v/release/reazahmed-de/lumen-releases?style=flat-square&label=version&color=14161a)](https://github.com/reazahmed-de/lumen-releases/releases/latest)
[![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0a66c2?style=flat-square&logo=windows11&logoColor=white)](#install)
[![Undo](https://img.shields.io/badge/every%20change-undoable-6c5ce0?style=flat-square)](#safe-by-design)
[![Privacy](https://img.shields.io/badge/runs-on%20your%20PC-2f9e6f?style=flat-square)](#privacy)

**[Download for Windows](https://github.com/reazahmed-de/lumen-releases/releases/latest)** &nbsp;·&nbsp; [What it does](#what-aura-does) &nbsp;·&nbsp; [Measured results](#measured-not-promised) &nbsp;·&nbsp; [Safety](#safe-by-design) &nbsp;·&nbsp; [FAQ](#faq)

</div>

<br>

<p align="center">
  <img src="docs/screenshots/overview.png" alt="Aura overview: health score, startup, network, storage, power, stability and battery at a glance" width="92%">
</p>

Most "PC optimizers" scare you with a red number, clean the registry, and ask for money. Aura does the opposite: it **explains** what is actually slowing your PC, fixes only what is safe, **measures** whether the fix helped, and lets you **undo every single change** - one by one, or all at once.

<table>
<tr>
<td width="33%" valign="top">

### 🩺 It explains
"Why is my PC slow?" answers in about a second: the app hogging the CPU, the disk at 100%, memory pressure, heat, or Windows Update working in the background - in plain words.

</td>
<td width="33%" valign="top">

### 🛟 It undoes
Every change is written to a journal with its old value. History shows it, **Undo** puts it back, and **Undo everything Aura did** restores the PC exactly as it was.

</td>
<td width="33%" valign="top">

### 🔒 It stays private
Everything runs on your PC. No account, no ads, no tracking. An optional, anonymous weekly report helps improve Aura - only if you switch it on.

</td>
</tr>
</table>

---

## What Aura does

| | Area | In one line |
|---|---|---|
| ⚡ | **Live** | Why your PC is slow right now, a background tamer that calms busy background apps, and an auto game mode. |
| 🚀 | **Boot doctor** | Where every second of your start goes - BIOS, Windows, sign-in, apps - and one-click fixes that are measured afterwards. |
| 🧩 | **Startup** | Turn apps off, or start them **later**: one at a time, once the PC is calm. |
| 📦 | **Apps** | Update all apps in one click, and uninstall cleanly - leftovers included. |
| 🗂️ | **Storage** | Safe junk cleaning every hour, big and duplicate files (to the Recycle Bin only). |
| 🌡️ | **Power & cooling** | Smart cooling on any brand, battery health over months, efficient turbo. |
| 👀 | **Change watch** | Tells you the moment an app adds itself to startup, a service, a task or your browser. Keep it, or undo it. |
| 🚫 | **Aura Shield** | Blocks ads, trackers and pop-ups in every browser, YouTube included. Skips sponsor segments in videos and hides sponsored posts. No extension needed. Pause it per site, or switch it off in one click. |
| 🏎️ | **Shield Speed** | Faster browsing on any site: links open almost instantly, videos stop autoplaying, YouTube picks formats your PC plays without strain, and Aura warns you about a background tab that eats your CPU. |
| 🛡️ | **Security** | Encrypted DNS, risky leftovers, broken registry entries with a provable fault - never "registry cleaning". |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/boot-doctor.png" alt="Boot doctor: phases of the last start, trend of the last 10 starts and one-click fixes"><br><sub><b>Boot doctor</b> - the last start split into phases, the trend of the last 10, and what to do about it.</sub></td>
<td width="50%"><img src="docs/screenshots/power-cooling.png" alt="Power page with smart cooling and power fixes"><br><sub><b>Power & cooling</b> - live temperatures, smart cooling that never slows the app you are using.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/screenshots/shield.png" alt="Aura Shield page: ads, trackers and YouTube ads blocked today, filter lists, per-site pause"><br><sub><b>Aura Shield</b> - ads, trackers and YouTube ads blocked in every browser, with a per-site pause and Speed switches.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/screenshots/shield-extras.png" alt="Shield extras: Speed switches (instant links, no autoplay videos, YouTube light, heavy tab warning), sponsor skip, zap anything, sponsored posts, ads in apps, self-healing, AI helper"><br><sub><b>Shield extras</b> - Speed for every site, sponsor skip, zap anything, sponsored-post hiding and self-healing fixes.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/screenshots/history-proof.png" alt="History page: what changed since Aura started, every scan, and undo"><br><sub><b>History</b> - what improved since Aura started, every scan, and <b>Undo everything Aura did</b>.</sub></td>
</tr>
</table>

---

## Measured, not promised

Aura shows real numbers, measured on real PCs - and so does this page.

<p align="center"><img src="docs/assets/chart-boot-phases.svg" alt="Where 49 seconds of a real start went: BIOS 8.6 s, Windows starting 20.2 s, sign-in 4.4 s, apps settling 15.6 s" width="760"></p>
<p align="center"><img src="docs/assets/chart-scan-time.svg" alt="Full health scan: 202 s in v1.0.8.12, 23 s in v1.0.8.13, 11 s in v1.0.9" width="760"></p>
<p align="center"><img src="docs/assets/chart-footprint.svg" alt="Background helper memory: 66-160 MB before, 5-9 MB now" width="760"></p>

Shield Speed was measured in a real Chromium browser: with **Instant links**, a click on a link loaded the page in **18 ms instead of 626 ms**. On a PC without hardware video decoding, **YouTube light** used about **26-29% less CPU**.

Every fix in the Boot doctor is measured over your next starts. If it did not help, Aura says so and offers to undo it.

---

## Safe by design

```mermaid
flowchart LR
    S(["Scan, read only"]) --> E["Explain in plain words"]
    E --> Y{"You choose"}
    Y -->|"Fix"| J[("Journal keeps the old value")]
    J --> C["Change applied"]
    C --> M["Measured afterwards"]
    M -->|"did not help"| U["Undo offered"]
    C -.->|"any time"| U
```

<details>
<summary><b>What Aura never touches</b></summary>
<br>

- Your files, browser passwords, cookies and history
- Windows Defender, Windows Update service settings, the page file, SysMain/Prefetch - for these Aura only shows step-by-step guides
- System folders, the driver store, Memory Integrity
- Services are never set to *Disabled* - at most "start when needed"
- Real software is only uninstalled when **you** press Uninstall

</details>

<details>
<summary><b>How undo works</b></summary>
<br>

Before every change Aura writes a journal entry with the old value - registry values, power settings, services, scheduled tasks, startup entries, boot settings. Removed leftovers go to a quarantine for 7 days. **History → Undo** reverses one set of changes; **Undo everything Aura did** reverses all of them, newest first. Big changes (uninstalls, drivers, Windows features) also get a Windows restore point first.

</details>

<details>
<summary><b>What runs in the background</b></summary>
<br>

One small native helper (about 5-9 MB, ~0.05% of one CPU core) handles smart cooling, the background tamer, game detection, change watch and a light 30-second recorder for "This week". Auto-clean runs hourly, autopilot every 2 hours with safe, undoable fixes only. Everything pauses while you play.

</details>

---

## Install

1. Download **`Aura-Setup-x.y.z.exe`** from the [latest release](https://github.com/reazahmed-de/lumen-releases/releases/latest).
2. Run it. Windows may show *"Windows protected your PC"* the first time - click **More info → Run anyway**.
3. Press **Scan**. Nothing changes until you press a fix.

Aura keeps itself up to date: small improvements arrive within minutes, without a restart; bigger releases install the next time Aura is idle.

> **Requirements:** Windows 10 (1803 or newer) or Windows 11, 64-bit. About 360 MB of disk space (116 MB download).

## Privacy

Aura works fully offline. If you switch on **Help improve Aura** (About page), it sends one anonymous report a week: PC model, Windows version, speed numbers, which fixes worked or failed, and Aura's own error messages - with user paths and the PC name removed. Never your name, files, apps, browsing or passwords. The data is private to the developer, kept for at most 26 reports per PC, and **Delete my shared data** removes all of it.

## FAQ

<details>
<summary><b>Will it make my PC 300% faster?</b></summary>
<br>
No tool honestly can. Aura finds the real causes - a slow start, a busy background app, a full disk, heat - fixes the safe ones, and shows you the measured difference.
</details>

<details>
<summary><b>Does it clean the registry?</b></summary>
<br>
No. Registry "cleaning" does not make Windows faster and can break apps. Aura only repairs entries with a provable fault (for example a startup entry pointing to a file that no longer exists), and keeps a backup.
</details>

<details>
<summary><b>Can I undo everything?</b></summary>
<br>
Yes - each change individually in History, or all at once with <b>Undo everything Aura did</b>. Cleaned junk files are the only exception: they were junk.
</details>

<details>
<summary><b>How does Aura Shield work, and is it safe?</b></summary>
<br>
Shield is a small filter that runs only on your PC (127.0.0.1). Browsers reach it through a Windows proxy setting, and it uses a certificate made only for your PC so it can filter secure pages. Banking, payment, government and sign-in pages skip the filter. If Shield stops, your internet keeps working without it. Switching it off removes the proxy setting, the certificate and the Firefox setting again. Nothing you browse leaves your PC.
</details>

<details>
<summary><b>Does Shield Speed change how websites work?</b></summary>
<br>
No. Instant links only loads a page early when you hover over a link to the same site, and never for sign-out, cart, checkout or download links. A video that stopped autoplaying still plays when you click it. YouTube light changes nothing on PCs whose graphics chip already plays the video efficiently. Each of the four Speed switches can be turned off on its own, or for one site.
</details>

<details>
<summary><b>Does it work on my laptop brand?</b></summary>
<br>
Yes. Everything works on any Windows 10/11 PC. Some extras adapt to the hardware: fan control on Lenovo, GPU temperatures on NVIDIA/AMD/Intel, charge-limit switching where the maker allows it (otherwise Aura shows the exact steps).
</details>

<br>

<div align="center">
<sub>© 2026 Mr.Rizzz · All rights reserved</sub>
</div>
