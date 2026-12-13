# Second Space

**A second, separate space on your Android phone for work apps and accounts. You choose what crosses between it and the rest of your phone, and you can switch it off when you are done for the day.**

[**Download**](https://github.com/ZainAjam/Second-Space-releases/releases) · [How to install](#install) · [What it does](#what-it-does) · [Questions](#questions)

<p align="center">
  <img src="screenshots/personal-side.png" width="240" alt="Second Space on the personal side">
  <img src="screenshots/work-side.png" width="240" alt="Second Space inside the work profile">
  <img src="screenshots/sharing.png" width="240" alt="Sharing and privacy switches">
</p>

> Second Space is free and is not on Google Play. It is shared here as a signed APK. Version 0.9.3 is a **pre-release**, so expect rough edges.

## What it is

Android has a built-in feature called a **work profile**: a walled-off second space on the same phone, with its own copy of apps, its own accounts and its own files. Second Space creates that space and manages it for you. You don't need a company or an IT department.

Use it to:

- keep work mail, chat and documents apart from your personal ones,
- sign in to a second account of an app,
- stop work notifications in the evening with one tap,
- keep an app away from your personal contacts, photos and files.

Work apps appear in a **Work** tab in your app drawer, marked with a small briefcase.

## What it does

### Set up in one tap

<p align="center">
  <img src="screenshots/setup.png" width="260" alt="Create work profile button">
  <img src="screenshots/welcome.png" width="260" alt="Welcome steps inside the new work profile">
</p>

Tap **Create work profile**, accept Android's own setup screens, and follow the three short steps.

### Add the apps you want

<p align="center">
  <img src="screenshots/built-in-apps.png" width="260" alt="Adding built-in apps to work">
  <img src="screenshots/work-apps.png" width="260" alt="Apps in the work profile with actions">
</p>

- Install from the work profile's own **Play Store** and **Galaxy Store**, or from APK files.
- **Add to work** copies across apps you already have, including built-in ones such as Phone, Calendar, Camera and Chrome. Each copy has its own data.
- Work widgets and shortcuts can sit on your normal home screen.
- Pause, pin, change permissions, schedule or remove each app from one list.

### Switch work off

<p align="center">
  <img src="screenshots/paused.png" width="260" alt="Work apps paused">
</p>

- **Pause all work apps** with one button, a Quick Settings tile or a shortcut on the app icon.
- A **schedule** can pause and resume work for you, for every app or for one.

### Decide what is shared

<p align="center">
  <img src="screenshots/sharing.png" width="260" alt="Sharing switches">
  <img src="screenshots/contacts-and-links.png" width="260" alt="Contacts, calendar and link switches">
</p>

Separate switches for sharing in each direction, files, copy and paste, screenshots and Bluetooth, and for work contacts, caller ID, calendar, links, email and phone numbers. Contacts and calendar stay private unless you turn them on.

### Lock it down if you want to

<p align="center">
  <img src="screenshots/lock-and-hardening.png" width="260" alt="Work lock and hardening options">
  <img src="screenshots/privacy-and-vpn.png" width="260" alt="Privacy rules and work-only VPN">
</p>

- An optional **separate lock** for work apps, with auto-lock, fingerprint control, PIN timing and expiry, and delete-after-wrong-PINs.
- A button that opens Android's security settings, where the lock is set up.
- Allow only built-in keyboards and accessibility services, block the camera or location, hide work notification text on the lock screen.
- A **VPN for work apps only**.
- Protect apps from being force-stopped or uninstalled by accident.

### Keep your setup

<p align="center">
  <img src="screenshots/backup-and-connected-apps.png" width="260" alt="Backup of settings and connected apps">
</p>

Copy your settings as text and apply them on another phone, keep a list of your work apps so you can add them back, and let an app such as a calendar show both sides together.

### Tablets

<p align="center">
  <img src="screenshots/tablet.png" width="640" alt="Second Space on a tablet">
</p>

On tablets and large screens the layout uses the extra width, and dark mode follows your system setting.

## Install

You need **Android 14 or newer**.

1. Open the [releases page](https://github.com/ZainAjam/Second-Space-releases/releases) on your phone and download the newest `.apk`.
2. Open the file. When Android asks, allow your browser or file manager to install unknown apps.
3. Open **Second Space** and tap **Create work profile**.

Your phone can have only one work profile. If you already have one, from your employer or from another app such as Dual Space or Shelter, remove it first. Removing a work profile deletes everything inside it.

To update, download a newer APK and open it. Your work profile stays.

**Coming from 0.9.2 or earlier?** 0.9.3 is signed with a new key, so Android will not install it over an older copy. First use **Remove work profile** inside the app (this deletes the work apps and their data), uninstall Second Space, then install 0.9.3.

## Questions

**Does it send my data anywhere?** The app does not ask Android for internet access.

**Which devices has it been tested on?** Samsung Galaxy S21 FE and Galaxy Tab A9+, both on Android 16. Not every release was tested on both. Other makes may behave differently.

**My work email app asks for a PIN even with fingerprint set up.** Apps managed by your employer (for example through Microsoft Intune) have their own rules, which Second Space cannot change.

**How do I uninstall it?** First use **Remove work profile** inside the app, then uninstall Second Space. Uninstalling on its own leaves the work profile behind.

**Found a problem?** [Open an issue](https://github.com/ZainAjam/Second-Space-releases/issues). The app's **Export diagnostics** button produces a report you can attach; read it before posting.
