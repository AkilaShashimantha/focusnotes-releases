# FocusNotes — Windows Installation Guide (`x64`)

## 1. Download
Download either package from [GitHub Releases](https://github.com/AkilaShashimantha/focusnotes-releases/releases/tag/v1.0.0):
- **Recommended (Setup Wizard):** [FocusNotes-Setup-1.0.0-x64.exe](https://github.com/AkilaShashimantha/focusnotes-releases/releases/download/v1.0.0/FocusNotes-Setup-1.0.0-x64.exe)
- **Portable (no install needed):** [FocusNotes-Portable-1.0.0-x64.exe](https://github.com/AkilaShashimantha/focusnotes-releases/releases/download/v1.0.0/FocusNotes-Portable-1.0.0-x64.exe)

> **System Requirement:** Windows 10 or Windows 11 (64-bit).

---

## 2. Install & First Launch
1. Double-click `FocusNotes-Setup-1.0.0-x64.exe` and follow the wizard (creates Desktop & Start Menu shortcuts), **or** run `FocusNotes-Portable-1.0.0-x64.exe` directly.
2. If **Windows Defender SmartScreen** displays *"Windows protected your PC"*:
   - Click **More info** → **Run anyway**.

---

## 3. Audio Setup
1. Allow **Microphone** access for desktop apps in **Settings → Privacy & security → Microphone** if prompted.
2. FocusNotes uses Windows system audio loopback to capture meeting audio from Zoom, Microsoft Teams, or Google Meet.
3. Make sure your meeting app outputs audio to your default Windows playback device (headphones recommended to prevent echo).

---

## 4. Activate Your License & Set Up Your API Key
1. Enter your **FocusNotes license key** (`FN-XXXX-XXXX-XXXX-XXXX`) and click **Activate License**.
   - Each license is locked to **1 device** and verified online every 6 hours (with a 24-hour signed offline grace window).
   - If your license ever expires, you can still click **Export History (.txt)** on the lock screen to save your notes.
2. In the Setup Dashboard, enter your **Google Gemini API key** (stored encrypted via Windows DPAPI).
3. In **Section 1**, create a profile, upload your CV, and add your custom **Self-Intro** and **Quick Notes** (with your own button label).

---

## 5. Essential Windows Shortcuts
| Action | Shortcut |
| :--- | :--- |
| Show / Hide Overlay | `Ctrl+Shift+H` |
| Show Saved Self-Intro | `Ctrl+Shift+I` |
| Show Quick Notes | `Ctrl+Shift+N` |
| Force Answer | `Ctrl+Shift+Enter` |
| Capture Screen & Solve | `Ctrl+Shift+S` |
| Cycle Audio Mode | `Ctrl+Shift+A` |
| Toggle Ghost (Click-through) Lock | `Ctrl+Shift+L` |
| Return to Setup Dashboard | `Ctrl+Shift+M` |
