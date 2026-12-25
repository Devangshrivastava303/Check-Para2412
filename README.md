<div align="center">
  <img src="assets/icon.png" alt="CheckPara app icon" width="104" />
  <h1>CheckPara</h1>
  <p><strong>Fix grammar or rewrite unclear messages — in the language you already write.</strong></p>
  <p>English &middot; हिंदी &middot; Hinglish</p>
  <p>
    <a href="https://github.com/Devangshrivastava303/Check-Para2412/releases/latest/download/CheckPara-android.apk"><strong>Download for Android (.apk)</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Devangshrivastava303/Check-Para2412/releases/latest/download/CheckPara_x64-setup.msi"><strong>Download for Windows (.msi)</strong></a>
  </p>
  <p><a href="https://github.com/Devangshrivastava303/Check-Para2412/releases">All releases</a></p>
</div>

---

## Download

| Platform | Installer | Requirements |
|----------|-----------|--------------|
| Android | [CheckPara-android.apk](https://github.com/Devangshrivastava303/Check-Para2412/releases/latest/download/CheckPara-android.apk) | Android 8.0 or newer |
| Windows | [CheckPara_x64-setup.msi](https://github.com/Devangshrivastava303/Check-Para2412/releases/latest/download/CheckPara_x64-setup.msi) | Windows 10/11, 64-bit |

Also try the hosted web trial: **[check-para328.vercel.app](https://check-para328.vercel.app/)** — 3 free checks per browser, then download the apps.

> CheckPara is not open source. This repository holds release downloads and
> screenshots only; the source code is private.

## What it does

- **Check** fixes spelling, grammar, punctuation and word choice while keeping
  your meaning and tone.
- **Rewrite** turns rough notes into a clear, complete, well-organized message
  without inventing facts or adding new information.
- **Same language, never translated** — works with English, Hindi (हिंदी), and
  Hinglish. You can also pick a language manually or leave it on Auto.
- **Works where you type** — Android text-selection menu, Windows global
  shortcuts and clipboard popup.
- **No account needed** — open the app and use it.

## Windows interface

| Main window | Correction result |
|:---:|:---:|
| ![CheckPara main window](assets/screenshots/windows-main.png) | ![CheckPara correction result](assets/screenshots/windows-result.png) |
| **Settings** | **Clipboard popup** |
| ![CheckPara settings](assets/screenshots/windows-settings.png) | ![CheckPara clipboard popup](assets/screenshots/windows-popup.png) |

### Use on Windows

1. Download and run **`CheckPara_x64-setup.msi`**.
2. CheckPara starts in the system tray. Closing the window hides it; it keeps
   running in the tray.
3. Select text in any app and press **`Ctrl+Alt+C`** to check it or
   **`Ctrl+Alt+R`** to rewrite it. CheckPara copies the selection, runs it, and
   opens the result window.
4. Click **Copy** to copy the result, or **Replace selection** to put it back.
5. With the clipboard popup enabled (default), simply copying text shows a
   small **Check / Rewrite** popup near your cursor.
6. Right-click the tray icon for **Check**, **Rewrite**, **Open CheckPara**,
   **Settings**, and **Quit**.

**Settings** lets you change the API URL and optional API key, or turn the
clipboard popup off. Most users should leave the defaults as they are.

## Android interface

The CheckPara launcher app is a full-screen text editor with:

- **Correct grammar** and **Rewrite clearly** tabs
- A language selector: **Auto**, **English**, **Hindi**, **Hinglish**
- Clear / Correct / Rewrite buttons, a result card, and **Copy**
- Optional **Settings** and text shared into the app from other apps

### Use on Android

1. Download **`CheckPara-android.apk`** and open it to install.
2. If asked, allow your browser or file manager to install unknown apps. If
   Play Protect warns about an unrecognized app, choose **Install anyway**
   (the APK is distributed directly from this repository, not Google Play).
3. Open **CheckPara** to type or paste text, pick Check or Rewrite, and copy
   the result.
4. To use it inside another app such as **WhatsApp**:
   - Type text in the message box, select the text, and open the selection
     menu.
   - If you don't see CheckPara, tap the overflow button (three dots) on the
     selection toolbar.
   - Choose **Check by CheckPara** or **Rewrite by CheckPara**.
   - CheckPara shows the result. Tap **Replace** to send it back and replace
     the selected text in that app, or **Copy** to copy it.
5. You can also share text from another app to **CheckPara** from Android's
   share sheet.

Android shows CheckPara in the standard text-selection menu. For read-only
text, Android may not offer replacement — copy the result or open CheckPara
and paste the text instead.

## Troubleshooting

- **Windows says "Windows protected your PC"** — the installer is not
  code-signed yet. Click **More info → Run anyway** only if you downloaded it
  from this repository.
- **Replace selection doesn't work on Windows** — replacement sends a
  simulated `Ctrl+V`; some apps block that. Use **Copy** and paste manually.
- **First request is slow** — the free hosted backend can take a few seconds
  to wake up. Try again if the first attempt times out.
- **Android update won't install** — uninstall the old CheckPara first, then
  install the latest APK.
- **No CheckPara in the selection menu** — the option only appears for text
  that the app allows to be processed. It is usually under the selection
  menu's overflow (three dots), and is most reliable in editable text fields
  such as a chat message box.
- **The text was not translated** — that is intentional. CheckPara corrects
  or rewrites in the same language you wrote in.

## Privacy

No account or sign-in is required. When you check or rewrite text, that text
is sent over HTTPS to CheckPara's hosted service and AI model provider to
produce the result. Avoid entering passwords, financial details, or other
sensitive information.

## Releases

- [Latest release](https://github.com/Devangshrivastava303/Check-Para2412/releases/latest)
  - `CheckPara-android.apk` — Android installer
  - `CheckPara_x64-setup.msi` — Windows 64-bit installer

---

<p align="center"><sub>CheckPara — write it right, in your own language.</sub></p>
