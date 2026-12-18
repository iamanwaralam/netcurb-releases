<p align="center">
  <img src="images/icon.png" width="112" alt="Netcurb icon">
</p>

<h1 align="center">Netcurb</h1>

<p align="center">
  <b>Per-app internet firewall.</b> One switch per app: blocked apps can't reach the internet.<br>
  No account · no ads · no analytics · no data collected
</p>

<p align="center">
  <a href="https://github.com/iamanwaralam/netcurb-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/iamanwaralam/netcurb-releases?label=latest&color=2952CC"></a>
  <a href="https://github.com/iamanwaralam/netcurb-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/iamanwaralam/netcurb-releases/total?color=2952CC"></a>
  <img alt="Linux" src="https://img.shields.io/badge/Linux-deb%20%7C%20rpm%20%7C%20Arch-2952CC">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-2952CC">
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-2952CC">
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.techsavvyhelp.netcurb"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="80"></a>
  &nbsp;
  <a href="https://apps.microsoft.com/detail/9NRSVQMXJ23W?mode=direct"><img alt="Get it from Microsoft" src="https://get.microsoft.com/images/en-us%20dark.svg" height="54"></a>
</p>

<p align="center">
  <img src="images/hero.png" alt="Netcurb for Linux: app list with three apps blocked, app details, and dark mode">
</p>

## Download

| Distribution | Package |
|---|---|
| Ubuntu 24.04+, Debian 13+, Kali, Linux Mint 22+, Pop!_OS 24.04+ | [**netcurb_1.1.2_amd64.deb**](https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb_1.1.2_amd64.deb) |
| Fedora, RHEL / Rocky / Alma 9+ | [**netcurb-1.1.2-1.x86_64.rpm**](https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb-1.1.2-1.x86_64.rpm) |
| Arch, Manjaro, EndeavourOS | [**netcurb-1.1.2-1-x86_64.pkg.tar.zst**](https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb-1.1.2-1-x86_64.pkg.tar.zst) |
| Android 8.0+ | [**Google Play**](https://play.google.com/store/apps/details?id=com.techsavvyhelp.netcurb) |
| Windows 10 / 11 (64-bit) | [**Microsoft Store**](https://apps.microsoft.com/detail/9NRSVQMXJ23W) (recommended) or `winget install 9NRSVQMXJ23W` · installer: [Netcurb-1.1.2.msi](https://github.com/iamanwaralam/netcurb-releases/releases/download/windows-v1.1.2/Netcurb-1.1.2.msi) |

All versions and checksums: [Releases](https://github.com/iamanwaralam/netcurb-releases/releases).
**macOS** is coming later.

## Features

- 🧱 **One switch per app.** Block or allow internet access for each app you have installed.
- 🖥️ **Your real apps, with icons.** Every app in your menu, including Snap and Flatpak. System tools are listed separately.
- 🔒 **Stays on.** Blocking keeps working when Netcurb is closed and after a reboot.
- 👤 **Only you change the rules.** Other users on the same computer can't unblock your apps.
- 🌙 **Light and dark theme**, plus search and filters (user apps, blocked, system).
- 🧹 **Clean uninstall.** Removing Netcurb also removes its firewall rules and background service.
- 🕵️ **Private.** Netcurb makes no network requests of its own and never inspects your traffic.

## Screenshots

| App list | App details | Settings | Dark mode |
|:-:|:-:|:-:|:-:|
| <img src="images/app-list.png" width="200" alt="App list"> | <img src="images/app-detail.png" width="200" alt="App details"> | <img src="images/settings.png" width="200" alt="Settings"> | <img src="images/app-list-dark.png" width="200" alt="Dark mode"> |

## Install

Open a terminal (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> on most desktops) and follow the steps for your
distribution. Each step is one command: copy it, paste it into the terminal, press <kbd>Enter</kbd>.

<details open>
<summary><b>Ubuntu, Debian, Kali, Linux Mint, Pop!_OS</b> (.deb)</summary>

1. Go to your Downloads folder:
   ```sh
   cd ~/Downloads
   ```
2. Download Netcurb:
   ```sh
   wget https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb_1.1.2_amd64.deb
   ```
3. *(Optional)* Check the download. It should print `netcurb_1.1.2_amd64.deb: OK`:
   ```sh
   wget -q https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/SHA256SUMS
   sha256sum -c SHA256SUMS --ignore-missing
   ```
4. Install it (enter your password when asked, then press <kbd>Y</kbd> if apt asks to continue):
   ```sh
   sudo apt install ./netcurb_1.1.2_amd64.deb
   ```
   Keep the `./` in front of the file name, so apt installs this file instead of searching online.
5. Open **Netcurb** from your app menu.

</details>

<details>
<summary><b>Fedora, RHEL, Rocky Linux, AlmaLinux</b> (.rpm)</summary>

1. Go to your Downloads folder:
   ```sh
   cd ~/Downloads
   ```
2. Download Netcurb:
   ```sh
   curl -LO https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb-1.1.2-1.x86_64.rpm
   ```
3. *(Optional)* Check the download. It should print `netcurb-1.1.2-1.x86_64.rpm: OK`:
   ```sh
   curl -LO https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/SHA256SUMS
   sha256sum -c SHA256SUMS --ignore-missing
   ```
4. Install it (enter your password when asked, then press <kbd>Y</kbd> to confirm):
   ```sh
   sudo dnf install ./netcurb-1.1.2-1.x86_64.rpm
   ```
5. Open **Netcurb** from your app menu.

</details>

<details>
<summary><b>Arch Linux, Manjaro, EndeavourOS</b> (.pkg.tar.zst)</summary>

1. Go to your Downloads folder:
   ```sh
   cd ~/Downloads
   ```
2. Download Netcurb:
   ```sh
   curl -LO https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/netcurb-1.1.2-1-x86_64.pkg.tar.zst
   ```
3. *(Optional)* Check the download. It should print `netcurb-1.1.2-1-x86_64.pkg.tar.zst: OK`:
   ```sh
   curl -LO https://github.com/iamanwaralam/netcurb-releases/releases/download/linux-v1.1.2/SHA256SUMS
   sha256sum -c SHA256SUMS --ignore-missing
   ```
4. Install it (enter your password when asked, then press <kbd>Y</kbd> to confirm):
   ```sh
   sudo pacman -U ./netcurb-1.1.2-1-x86_64.pkg.tar.zst
   ```
5. Open **Netcurb** from your app menu.

</details>

<details>
<summary><b>Android 8.0+</b> (Google Play)</summary>

1. Open [**Netcurb on Google Play**](https://play.google.com/store/apps/details?id=com.techsavvyhelp.netcurb) and tap **Install**.
2. Open Netcurb and read the short intro. Tap **I understand, continue**, then **OK** when Android asks to set up a
   VPN connection. Netcurb's VPN is local: blocked apps' traffic is dropped on your phone, never sent anywhere.
3. Each app has a **Wi-Fi** and a **Mobile data** switch. Turn one off to block that app on that network.

On Android, Netcurb uses Android's VPN feature, so it can't run at the same time as another VPN app.

</details>

<details>
<summary><b>Windows 10 / 11</b> (Microsoft Store or .msi)</summary>

**Recommended: Microsoft Store.** Signed by Microsoft (no SmartScreen warning) and updates automatically.

1. Open [**Netcurb on the Microsoft Store**](https://apps.microsoft.com/detail/9NRSVQMXJ23W) and click **Get** (or
   **Install**). Or, in a terminal: `winget install 9NRSVQMXJ23W`.
2. Open **Netcurb** from the Start menu.

**Or the .msi installer** (no Microsoft account or Store needed). Use one or the other: uninstall the .msi version
before installing from the Store.

1. Download [**Netcurb-1.1.2.msi**](https://github.com/iamanwaralam/netcurb-releases/releases/download/windows-v1.1.2/Netcurb-1.1.2.msi).
2. *(Optional)* Check the download. Download
   [SHA256SUMS](https://github.com/iamanwaralam/netcurb-releases/releases/download/windows-v1.1.2/SHA256SUMS), then
   in PowerShell in your Downloads folder run the command below; the result must match the line for
   `Netcurb-1.1.2.msi`:
   ```powershell
   Get-FileHash .\Netcurb-1.1.2.msi
   ```
3. Double-click **Netcurb-1.1.2.msi**. The installer isn't signed yet, so Windows may show
   **"Windows protected your PC"**: click **More info**, then **Run anyway**.
4. Click **Yes** when Windows asks whether the installer may make changes.
5. Open **Netcurb** from the Start menu.

If **Smart App Control** blocks the installer, it's turned on for your PC (Windows Security → App & browser control →
Smart App Control). A signed installer is planned.

</details>

**Upgrading from NetLock?** Install Netcurb the same way. It replaces NetLock automatically (on Arch, answer
<kbd>Y</kbd> when pacman asks to remove `netlock`). Your blocked apps carry over; open Netcurb and turn the firewall on
once more.

**Updating to a newer Netcurb:** the Google Play and Microsoft Store versions update themselves. For the other packages, download the new package from [Releases](https://github.com/iamanwaralam/netcurb-releases/releases)
and install it with the same command as above.

## How to use

1. Open **Netcurb** from your app menu.
2. Tap the switch next to an app so it turns red, then turn the firewall **on**.
3. Enter your password **once** (on Windows: click **Yes** on the admin prompt). A small background service applies
   your rules from then on.
4. Close the app you blocked and open it again **from the menu or dock**. It now has no internet; everything else
   works as before.

To allow an app again, tap its switch, or turn the firewall off.

## Requirements

**Android**

- Android 8.0 or newer
- No other VPN app connected at the same time (Android allows one VPN)

**Linux**

- x86_64 PC with **systemd** and **cgroup v2** (standard on current distributions)
- **GNOME** or **KDE Plasma** desktop, on X11 or Wayland
- `nftables` and `pkexec` (installed automatically with the package)

**Windows**

- Windows 10 or 11, 64-bit
- **Windows Defender Firewall** turned on (Netcurb warns if it's off)

## Good to know

- **Restart an app after blocking it** (Linux and Windows). Connections it already opened, e.g. a browser's open
  tabs, can stay up until then: fully close it (also from the system tray) and open it again.
- **Linux: start blocked apps from the menu or dock.** Apps started from a terminal aren't blocked.
- **Windows: apps that show web pages through WebView2** (WhatsApp, Teams, new Outlook…) can't be fully blocked.
  Netcurb marks them "Can't be fully blocked".
- **XFCE, MATE, Cinnamon and LXQt** aren't supported yet. Netcurb installs there, but it can't block apps.
- **Not available yet:** an ARM build, and packages for Ubuntu 22.04 or Debian 12.

## Uninstall

Run the command for your distribution in a terminal:

| Distribution | Command |
|---|---|
| Ubuntu, Debian, Kali, Mint, Pop!_OS | `sudo apt remove netcurb` |
| Fedora, RHEL, Rocky, Alma | `sudo dnf remove netcurb` |
| Arch, Manjaro, EndeavourOS | `sudo pacman -R netcurb` |

This also removes Netcurb's background service and firewall rules. Your list of blocked apps is kept in
`~/.local/share/Netcurb`. To remove it too:

```sh
rm -rf ~/.local/share/Netcurb
```

**Windows:** Settings → Apps → Installed apps → **Netcurb** → Uninstall. This removes the background engine and all
Netcurb firewall rules. Your list of blocked apps is kept in `%LOCALAPPDATA%\Netcurb`; delete that folder to remove it
too.

## Privacy

Netcurb works entirely on your computer. It has no accounts, analytics or ads, makes no network requests of its own,
and doesn't inspect, log or send your traffic. Read the
[privacy policy](https://techsavvyhelp.com/netcurb-privacy-policy/).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/iamanwaralam/netcurb-releases/issues). Please include
your distribution, your desktop (GNOME or KDE) and what happened.

---

<sub>© 2026 TechSavvyHelp. Netcurb is free to use. Screenshots show example apps.</sub>
