<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Pulse icon"></p>

<h1 align="center">Deskito Pulse</h1>

<p align="center"><strong>Check vibration, noise and RPM of motors, pumps and fans with a phone or a PC microphone.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/pulse/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/pulse?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/pulse">Website</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="760" alt="Deskito Pulse"></p>

Deskito Pulse is a field screening tool for rotating machines. Rest a phone on the housing, tap Listen, and within seconds get vibration velocity in mm/s, the reference zone A–D for the machine class, the estimated RPM and the most likely causes in plain words. On a PC it analyses sound from the microphone or a USB measuring device.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app. |
| **Your data** | On the device. Audio is saved only if you enable it. |
| **Languages** | English and Italian, plus the guides in six languages |
| **Price** | Free for personal and educational use |

## Who it's for

- Maintenance technicians doing route checks on pumps, fans, compressors and motors
- Facility and plant managers deciding whether a noise needs a specialist
- Students and trainers learning vibration analysis
- Makers and hobbyists measuring RPM without a tachometer

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/pulse/releases/latest/download/DeskitoPulse-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/pulse/releases/latest/download/DeskitoPulse-windows-x64-portable.zip) — unzip anywhere and run `Deskito Pulse.exe`. |
| **winget** | `winget install Deskito.Pulse` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPulse) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/pulse/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Pulse on Android: home">
<img src="assets/02-result.png" width="190" alt="Deskito Pulse on Android: result">
<img src="assets/03-machine.png" width="190" alt="Deskito Pulse on Android: machine">
<img src="assets/04-tools.png" width="190" alt="Deskito Pulse on Android: tools">
</p>

<a id="features"></a>

## Features

### Answers in seconds

- Guided capture with a short countdown; vibration velocity in mm/s against zones A–D for the machine class.
- RPM estimated from vibration and sound together, showing which sensors agree.
- Plain-language hypotheses: unbalance, misalignment, looseness, electrical hum, bearing cues.

### Charts and history

- Spectra for vibration, low-frequency sound, impact envelope and audible band, with 1×, 2×, 3× markers and a cursor.
- Live mode with real-time spectrum and waterfall.
- Machine profiles with power class, blade count, bearing geometry (BPFO, BPFI, BSF, FTF), baseline comparison and trend chart.

### Tools

- Flashlight strobe with ÷2 / ×2 steps to verify speed visually (Android).
- Calculators: bearing fault orders, RPM ↔ Hz, synchronous speed by pole count, g → mm/s, zone limits.
- 4 synthetic sample machines to explore every screen without a running machine.

### Reports

- Vector PDF reports, CSV data and WAV recordings (audio is kept only if you enable it).

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Pulse<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no network permission: measurements and recordings stay on the device.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Measures** | Vibration velocity (mm/s), zone A–D, RPM, sound spectrum, dB |
| **Bearing frequencies** | BPFO, BPFI, BSF, FTF from bearing geometry |
| **Export** | PDF, CSV, WAV |
| **Sensors** | Android: accelerometer + microphone. Windows: microphone or USB audio input |

## On Windows

- Analyses sound from the PC microphone, a USB measuring microphone or a USB accelerometer that appears as an audio input.
- PCs have no built-in accelerometer: for vibration in mm/s, measure with the phone.
- Charts, machine profiles, calculators, sample machines and reports work as on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoPulse`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to check motor or pump vibration with your phone and read ISO zones](docs/guides/en/check-motor-or-pump-vibration-phone-read-iso.md)
- [How to estimate machine RPM without a tachometer](docs/guides/en/estimate-machine-rpm-without-tachometer.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>Can a phone really measure machine vibration?</b></summary>

It gives an indicative reading: the phone's accelerometer measures velocity in mm/s and compares it with the zone limits for the machine class. It helps decide where to look, not replace a certified instrument.

</details>

<details><summary><b>How do I estimate RPM without a tachometer?</b></summary>

Rest the phone on the machine and tap Listen: the app finds the rotation frequency in vibration and sound and shows which sensors agree. You can confirm it with the strobe.

</details>

<details><summary><b>What do zones A–D mean?</b></summary>

They are the vibration severity zones for the machine's power class: A good, B acceptable, C to plan maintenance, D risk of damage.

</details>

<details><summary><b>Can I test it without a running machine?</b></summary>

Yes. Four synthetic sample machines (healthy, unbalanced, misaligned, worn bearing) are included.

</details>

<details><summary><b>Does it record audio?</b></summary>

Audio is analysed in memory. WAV recordings are kept only if you turn that option on.

</details>

All 11 answers: [docs/faq.md](docs/faq.md)

## Good to know

- A quick field screening tool, not a replacement for calibrated or certified vibration analysers.
- Keep hands and phone clear of moving parts; the strobe shows a safety notice and is not suitable around photosensitive people.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Pulse is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
