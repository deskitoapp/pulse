# Deskito Pulse: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The Android app has no network permission: measurements and recordings stay on the device.

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Pulse<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **RECORD_AUDIO** | To analyse machine sound. Audio is processed in memory and saved only if you enable recordings. |
| **HIGH_SAMPLING_RATE_SENSORS** | To read the accelerometer fast enough for vibration analysis. |
| **VIBRATE** | Haptic feedback at the end of a capture. |

You can check them on your phone in **Settings → Apps → Deskito Pulse → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\DeskitoPulse`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device. Audio is saved only if you enable it.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
