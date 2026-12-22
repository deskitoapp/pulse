<p align="center"><img src="assets/icon.png" width="96" alt="Deskito Pulse icon"></p>

<h1 align="center">Deskito Pulse</h1>

<p align="center"><strong>Hear if a machine is unhealthy with your phone — before it breaks.</strong><br>
Machine vibration meter (mm/s), FFT spectrum, RPM tachometer & dB noise check.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/pulse">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito Pulse"></p>

<p align="center">
<img src="assets/01-home.png" width="200" alt="Deskito Pulse screenshot">
<img src="assets/02-result.png" width="200" alt="Deskito Pulse screenshot">
<img src="assets/03-machine.png" width="200" alt="Deskito Pulse screenshot">
<img src="assets/04-tools.png" width="200" alt="Deskito Pulse screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoPulse) |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/pulse/releases/latest/download/DeskitoPulse-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/pulse/releases/latest/download/DeskitoPulse-windows-x64-portable.zip) — unzip anywhere and run `Deskito Pulse.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/pulse/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Deskito Pulse measures vibration, noise and RPM of electric motors, pumps, fans and compressors using your phone's accelerometer and microphone — with no external hardware and zero internet access.

Rest your phone on the machine, tap Listen and within seconds get a clear readout in mm/s, reference zone (A–D) and the most likely fault hypotheses explained in plain words.

### What IT does right away

- Guided capture with a short countdown: measures vibration velocity in mm/s against zones A–D for the machine class.
- Estimates rotational speed (RPM) from vibration and sound together, showing which sensors agree.
- Plain-language hypotheses (unbalance, misalignment, looseness, electrical hum, high-frequency bearing cues).

### Charts, trend history & strobe

- Interactive spectra (vibration, low-frequency sound, impact envelope and audible band) with 1×, 2×, 3× markers and cursor.
- Live mode with real-time spectrum and waterfall view.
- Machine profiles with power class, blade count, bearing geometry (BPFO, BPFI, BSF, FTF), baseline comparison and trend chart.
- Flashlight strobe (with safety notice and ÷2 / ×2 steps) to visually verify rotating speed.
- Workshop calculators: bearing fault orders, RPM ↔ Hz, motor pole synchronous speed, g → mm/s converter and zone limits.
- 4 built-in synthetic sample machines so you can explore every screen without a running machine nearby.

### Reports & privacy

- Export clean vector PDF reports, CSV data and WAV recordings (audio is kept only if you enable that option).
- Zero network permissions in the Android manifest, no accounts, no ads (`allowBackup="false"`).
- Note: quick field screening tool, not a replacement for calibrated or certified vibration analyzers.

Part of the Deskito family: simple apps that work offline, with no account. Privacy: https://deskito.app/en/privacy/pulse

## Guides

- [How to check motor or pump vibration with your phone and read ISO zones](docs/guides/en/check-motor-or-pump-vibration-phone-read-iso.md)
- [How to estimate machine RPM without a tachometer](docs/guides/en/estimate-machine-rpm-without-tachometer.md)

All guides and languages: [docs/guides](docs/guides/README.md) · [FAQ](docs/faq.md)

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito Pulse is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/pulse](https://www.deskito.app/en/pulse)
