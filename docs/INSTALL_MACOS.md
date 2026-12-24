# FocusNotes — macOS Installation Guide (Apple Silicon `arm64`)

## 1. Download
Download either package from [GitHub Releases](https://github.com/AkilaShashimantha/focusnotes-releases/releases/tag/v1.1.0):
- **Recommended:** [FocusNotes-1.1.0-arm64.dmg](https://github.com/AkilaShashimantha/focusnotes-releases/releases/download/v1.1.0/FocusNotes-1.1.0-arm64.dmg)
- **Portable archive:** [FocusNotes-1.1.0-arm64-mac.zip](https://github.com/AkilaShashimantha/focusnotes-releases/releases/download/v1.1.0/FocusNotes-1.1.0-arm64-mac.zip)

> **System Requirement:** macOS 14.2 or later on Apple Silicon (M1 / M2 / M3 / M4).

---

## 2. Install
1. Open `FocusNotes-1.0.0-arm64.dmg` (or extract the `.zip`).
2. Drag **FocusNotes** into your **Applications** folder.
3. Because this build is not Apple-notarized, macOS Gatekeeper may show a warning on first launch:
   - **Option A:** Right-click **FocusNotes** in **Applications** → click **Open** → click **Open** again.
   - **Option B:** Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
   - **Option C (Terminal):** Run:
     ```bash
     xattr -cr /Applications/FocusNotes.app
     ```

---

## 3. Grant Required Permissions
On first launch, open **System Settings → Privacy & Security** and enable both for **FocusNotes**:
1. **Screen & System Audio Recording** — needed to hear meeting audio (Zoom, Teams, Google Meet) and capture on-demand screen context.
2. **Microphone** — needed to separate your voice from meeting audio.

Restart FocusNotes after granting permissions.

---

## 4. Activate Your License & Set Up Your API Key
1. Enter your **FocusNotes license key** (`FN-XXXX-XXXX-XXXX-XXXX`) and click **Activate License**.
   - Each license is locked to **1 device** and verified online every 6 hours (with a 24-hour signed offline grace window).
   - If your license ever expires, you can still click **Export History (.txt)** on the lock screen to save your notes.
2. In the Setup Dashboard, enter your **Google Gemini API key** (stored encrypted in macOS Keychain).
3. In **Section 1**, create a profile, upload your CV, and add your custom **Self-Intro** and **Quick Notes** (with your own button label).

---

## 5. Essential macOS Shortcuts
| Action | Shortcut |
| :--- | :--- |
| Show / Hide Overlay | `Cmd+Shift+H` |
| Show Saved Self-Intro | `Cmd+Shift+I` |
| Show Quick Notes | `Cmd+Shift+N` |
| Force Answer | `Cmd+Shift+Enter` |
| Capture Screen & Solve | `Cmd+Shift+S` |
| Cycle Audio Mode | `Cmd+Shift+A` |
| Toggle Ghost (Click-through) Lock | `Cmd+Shift+L` |
| Return to Setup Dashboard | `Cmd+Shift+M` |
