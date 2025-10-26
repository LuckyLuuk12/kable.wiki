# Installation Guide

## Download

Download the latest version from the [Releases page](https://github.com/LuckyLuuk12/kable/releases).

**Choose your platform:**
- 🪟 **Windows** - `.msi` installer
- 🍎 **macOS** - `.dmg` disk image
- 🐧 **Linux** - `.deb` package or `.tar.gz` archive

## System Requirements

- **Java** 8 or higher
- **Minecraft** Java Edition account (Microsoft or Mojang)
- **Operating System:**
  - Windows 10 or higher
  - macOS 10.15 (Catalina) or higher
  - Modern Linux distribution (Ubuntu 20.04+, Fedora 35+, etc.)

## Installation Steps

### Windows

1. Download `Kable-x.x.x-setup.msi`
2. Double-click the installer
3. Follow installation wizard
4. Launch Kable from Start Menu or Desktop

### macOS

1. Download `Kable-x.x.x.dmg`
2. Open the disk image
3. Drag Kable to Applications folder
4. Open from Applications (right-click → Open on first launch)

### Linux (Debian/Ubuntu)

Download the `.deb` file, then run:

```bash
sudo dpkg -i Kable-x.x.x.deb
sudo apt-get install -f
kable
```

### Linux (Other Distributions)

Download the `.tar.gz` archive, then run:

```bash
tar -xzf Kable-x.x.x.tar.gz
sudo mv kable /opt/
/opt/kable/kable
```

## ⚠️ Antivirus & Security Warnings

### Why You Might See Warnings

**Kable may trigger antivirus warnings** during download or installation. This is **completely normal** for new, unsigned applications and does **not** indicate malware.

**Common reasons:**
- **No code signing certificate** - These cost $300-500/year for individual developers
- **Low reputation score** - New applications haven't built trust with antivirus vendors
- **SmartScreen warnings** - Windows protects against unknown publishers
- **Heuristic detection** - Launchers modify game files, which can trigger false positives

### How to Safely Install

#### Windows Defender / SmartScreen

1. Click **"More info"** when SmartScreen appears
2. Click **"Run anyway"** button
3. Kable will install normally

##### If the "Run anyway" doesn't show up check out [this help article](https://learn.microsoft.com/en-us/answers/questions/4270245/no-option-to-run-anyways-on-uac-prompt)

#### Third-Party Antivirus

Add Kable to your antivirus **exclusions/whitelist**:

- **Norton** - Settings → Antivirus → Scans and Risks → Exclusions
- **Avast/AVG** - Menu → Settings → Exceptions
- **McAfee** - Settings → Real-Time Scanning → Excluded Files
- **Bitdefender** - Protection → Antivirus → Exclusions

#### Verify Download Safety

**Always download from official sources:**
- [Kable Website](https://kable.kablan.nl): `kable.kablan.nl` 
- [GitHub Releases](https://github.com/LuckyLuuk12/kable/releases): `github.com/LuckyLuuk12/kable/releases`
- **Never** from third-party sites

**Verify file integrity (optional):**

Windows:
```bash
certutil -hashfile Kable-setup.msi SHA256
```

macOS/Linux:
```bash
shasum -a 256 Kable.dmg
```

Compare the hash with the one on the release page.

### Our Security Commitment

- **Open source** - Full code review available on GitHub
- **Automated builds** - GitHub Actions (no manual tampering)
- **No telemetry** - Zero data collection by Kable
- **Minimal network access** - Only for Minecraft auth, mod browsing, and downloads
- **Reproducible builds** - Anyone can verify build integrity

### Still Concerned?

**Build from source:**

```bash
git clone https://github.com/LuckyLuuk12/kable.git
cd kable
npm install
npm run tauri build
```

**Review the code:**
- Browse source: [GitHub Repository](https://github.com/LuckyLuuk12/kable)
- Check network calls: Search for `invoke()` and `fetch()` in codebase

### Future Plans

We're working on:
- **Code signing certificate** (when budget allows)
- **Microsoft Store distribution** (built-in trust)
- **VirusTotal reports** (automated scan results)

As Kable gains users and reputation, these warnings will naturally decrease.

## Troubleshooting Installation

### "Windows protected your PC" won't go away

- Right-click installer → Properties → Unblock checkbox → Apply
- Disable SmartScreen temporarily (not recommended long-term)

### macOS "App is damaged and can't be opened"

```bash
xattr -cr /Applications/Kable.app
```

### Linux "Permission denied"

```bash
chmod +x kable
```

### Java Not Found

Install Java 8+ from:
- [Oracle Java (recommended)](https://www.oracle.com/java/technologies/downloads/)
- [Adoptium](https://adoptium.net)
- Package manager: `sudo apt install openjdk-17-jre`

## Next Steps

Installation complete? Continue to [Getting Started](Getting-Started) guide.

---

Need help? [Open an issue](https://github.com/LuckyLuuk12/kable/issues) on GitHub.