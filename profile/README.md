<div align="center">

<a href="https://github.com/WSA-Next/wsa-next">
  <img src="https://raw.githubusercontent.com/WSA-Next/wsa-next/main/assets/icon.png" alt="WSA Next by AT Tech Zone - Windows Subsystem for Android installer" width="120">
</a>

# WSA Next by AT Tech Zone (MR CYBER)

### One-Click Windows Subsystem for Android Installer for Windows 10/11 — Google Play Store, APK/XAPK Sideloading, WebDAV File Sharing

![Organization](https://img.shields.io/badge/Organization-WSA--Next-1B72C0?style=for-the-badge&logo=github)
![Public Repositories](https://img.shields.io/badge/Public_Repos-9-1B72C0?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-Source--Available-blue?style=for-the-badge)

**WSA Next** is an open-source project by **AT Tech Zone (MR CYBER)** that makes it effortless to install, repair, customize, and manage **Windows Subsystem for Android (WSA) with Google Play Store on Windows 10 and Windows 11** — one click, no manual patching, no terminal commands.

[🌐 Website](https://wsa-installer-website.vercel.app/) · [⬇️ Download WSA Next](https://github.com/WSA-Next/wsa-next/releases/latest) · [📖 Documentation](https://github.com/WSA-Next/wsa-next/tree/main/docs) · [📺 YouTube: AT Tech Zone](https://www.youtube.com/@AT_Tech_Zone)

</div>

---

## Our Mission

> Provide an easy, powerful, and reliable way to install, repair, update, customize, and manage **Windows Subsystem for Android (WSA) with Google Play Store on Windows 10 and Windows 11** — with a beautiful, intuitive interface and advanced automation.

---

## Why WSA Next?

| | |
|:--|:--|
| **One-Click Install** | System detection, virtualization bypass, WSA download, GApps patching, developer mode and ADB authorization — fully automated |
| **Google Play Store** | Install the Play Store package in Step 5 and use Android apps like on a phone |
| **APK / XAPK Sideloading** | Double-click any `.apk`, `.xapk`, `.apks` or `.apkm` to install it directly into WSA (WSA Pacman) |
| **WebDAV File Sharing** | Share files between Windows and Android from any browser via the WSA WebDev server |
| **Repair & Uninstall** | Fix a broken WSA setup or completely remove it, including services and registry entries |
| **Windows 10 & 11** | Supports Windows 10 (build 19041+) with WSAPatch crash fix, and all Windows 11 versions |

---

## Projects

| Repository | Description |
|:-----------|:------------|
| **[wsa-next](https://github.com/WSA-Next/wsa-next)** | **Main toolkit** — one-click WSA installer with Google Play Store, APK/XAPK sideloading, background service, self-update, repair and file sharing for Windows 10/11 |
| **[wsa-webdav](https://github.com/WSA-Next/wsa-webdav)** | Headless Android WebDAV server APK — access the WSA file system from any browser with root support |
| **[twrp-for-wsa](https://github.com/WSA-Next/twrp-for-wsa)** | Permanent TWRP recovery for WSA — one-click inject, boot toggle, NANDroid backup/restore |
| **[webdav-client-WSA](https://github.com/WSA-Next/webdav-client-WSA)** | Native read-write WebDAV FUSE client — mount Windows shares inside WSA as normal Android storage |
| **[wsa-website](https://github.com/WSA-Next/wsa-website)** | Official WSA Next website — downloads, documentation, installation guides and blog |
| **[.github](https://github.com/WSA-Next/.github)** | Organization profile and shared configuration |

---

## FAQ

**What is WSA Next?**
WSA Next is a free, open-source **one-click Windows Subsystem for Android installer** by **AT Tech Zone (MR CYBER)**. It installs WSA with Google Play Store on Windows 10 and Windows 11 and adds APK/XAPK sideloading, WebDAV file sharing, repair and uninstall tools.

**Is WSA Next free?**
Yes — 100% free. Download it from the [Releases page](https://github.com/WSA-Next/wsa-next/releases/latest).

**Who created WSA Next?**
**AT Tech Zone (MR CYBER)** — see [YouTube: @AT_Tech_Zone](https://www.youtube.com/@AT_Tech_Zone) for video guides.

**How is this different from other `wsa-next` repositories?**
WSA-Next/wsa-next is an **automated desktop installer toolkit**, not a custom Android image. See the comparison table in the [main README](https://github.com/WSA-Next/wsa-next#wsa-next-vs-other-wsa-next-projects).

**Where do I report bugs?**
Open an [issue](https://github.com/WSA-Next/wsa-next/issues) or join [Discussions](https://github.com/WSA-Next/wsa-next/discussions).

---

## Quick Start

### 1. Download

Grab the latest installer from **[WSA Next Releases](https://github.com/WSA-Next/wsa-next/releases/latest)** (~228 MB) or the full bundle with Play Store (~1.21 GB).

### 2. Install

Run `WSA_Installer_Setup.exe`, follow the 5-step wizard: **System Check → Install WSA → Add Play Store → Complete**. Silent install is supported: `WSA_Installer_Setup.exe /S`.

### 3. Enjoy

Android apps appear in the Start Menu as native Windows apps. Double-click APK/XAPK files to sideload, and use WebDAV to share files with Android.

---

## Technology Stack

- **Python 3.14** + **Flet** — cross-platform desktop UI
- **Rust** — native security gateway and Play Store patcher modules
- **NSIS** — professional Windows installer with silent mode
- **Kotlin** — Android-side WebDAV server
- **ADB / Hyper-V** — WSA lifecycle management

---

## Community & Links

- 🌐 **Website:** [wsa-installer-website.vercel.app](https://wsa-installer-website.vercel.app/)
- 📺 **YouTube:** [@AT_Tech_Zone](https://www.youtube.com/@AT_Tech_Zone)
- ☕ **Support:** [Buy Me a Coffee](https://buymeacoffee.com/mrcyberdev)
- 🐛 **Issues:** [github.com/WSA-Next/wsa-next/issues](https://github.com/WSA-Next/wsa-next/issues)
- 💬 **Discussions:** [github.com/WSA-Next/wsa-next/discussions](https://github.com/WSA-Next/wsa-next/discussions)

---

## Contributing

Contributions are welcome — see the [Contributing Guide](https://github.com/WSA-Next/wsa-next/blob/main/CONTRIBUTING.md) for details.

## License

Source-available — see [LICENSE.md](https://github.com/WSA-Next/wsa-next/blob/main/LICENSE.md) and [LICENSING.md](https://github.com/WSA-Next/wsa-next/blob/main/LICENSING.md).

---

*WSA Next by AT Tech Zone (MR CYBER) — Windows Subsystem for Android installer for Windows 10/11 with Google Play Store, APK/XAPK sideloading and WebDAV file sharing.*
