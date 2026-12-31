# IRIS Memory

IRIS Memory (called IRIS before 0.2.0-beta.2; the download files and folders still use that name) keeps a searchable memory of your notes and conversations on your own computer. This page is where you download it.

**Get it:** open [Releases](https://github.com/p0l4ris06/iris-releases/releases) and choose the newest version. Under **Assets**, download the file for your computer:

| Your computer | File |
| --- | --- |
| Windows 10 or 11 (64-bit) | `IRIS-Setup-<version>.exe` |
| Mac with Apple Silicon (M1 or later) | `IRIS-<version>-macos-arm64.dmg` |
| Linux (64-bit Intel or AMD), any distribution | `IRIS-<version>-linux-x86_64.AppImage` |
| Linux, Debian or Ubuntu | `iris_<version>_amd64.deb` |

Also download `SHA256SUMS` if you want to check your download (see [Check your download](#check-your-download)).

IRIS Memory is in testing (beta). Macs with an Intel processor and Linux on ARM are not supported yet.

## Install

IRIS Memory is not yet signed with a Microsoft or Apple developer certificate. Windows and macOS will warn you the first time you open it. The steps below show how to continue. Each one works with the keyboard alone, and there is a terminal alternative where one exists.

### Windows

1. Open the downloaded `IRIS-Setup-<version>.exe`. In File Explorer, select it and press Enter.
2. Windows SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**. With the keyboard: press Tab until "More info" is selected and press Enter, then Tab to **Run anyway** and press Enter. On a work or school computer your administrator may have switched this choice off.
3. Follow the installer (its window calls the app IRIS). It installs for your user account only and does not ask for administrator rights; if it asks who to install for, keep **Only for me**. IRIS Memory then appears in the Start menu.

Terminal alternative (PowerShell, in the folder with the download). This removes the "downloaded from the internet" mark from this one file, so SmartScreen does not ask about it, then starts the installer. [Check your download](#check-your-download) first:

```powershell
Unblock-File .\IRIS-Setup-<version>.exe
.\IRIS-Setup-<version>.exe
```

### macOS (Apple Silicon)

The app file is `IRIS.app`, so Finder and the menu bar show **IRIS**; its window says IRIS Memory.

1. Open the downloaded `.dmg` and drag **IRIS** into **Applications**. With the keyboard: in Finder, select IRIS, press ⌘C, open Applications (⌘⇧A) and press ⌘V.
2. Open IRIS from Applications. macOS will say it cannot check IRIS for malicious software; choose **Done** (not "Move to Bin").
3. Open **System Settings → Privacy & Security**. Near the bottom, next to the message about IRIS, choose **Open Anyway**, then confirm with your password or Touch ID. IRIS opens. From then on it opens normally.

With the keyboard: open System Settings with ⌘Space, type "Privacy" and press Return. If Tab only moves between text fields, turn on **System Settings → Keyboard → Keyboard navigation** first.

Terminal alternative (Terminal app). This removes the quarantine mark that causes the warning:

```sh
xattr -dr com.apple.quarantine /Applications/IRIS.app
open /Applications/IRIS.app
```

### Linux

**AppImage** (any distribution): make the file executable, then run it.

```sh
chmod +x IRIS-<version>-linux-x86_64.AppImage
./IRIS-<version>-linux-x86_64.AppImage
```

In a file manager you can instead open the file's Properties and turn on "Allow executing file as program". On Ubuntu 22.04 and newer, and other recent distributions, AppImages need the FUSE 2 library. Install it once:

```sh
sudo apt install libfuse2        # Ubuntu 22.04, Debian 12
sudo apt install libfuse2t64     # Ubuntu 24.04 and newer
```

**Debian or Ubuntu package**:

```sh
sudo apt install ./iris_<version>_amd64.deb
```

IRIS Memory then appears in your applications menu, or start it with `iris`.

## Check your download

Each release has a file called `SHA256SUMS` with a checksum for every download. If your file's checksum matches, your download is complete and is the file that list describes. To check the list itself, see [Check the signature as well](#check-the-signature-as-well-recommended). Put `SHA256SUMS` in the same folder as your download, then:

**Windows** (PowerShell in that folder):

```powershell
Get-FileHash .\IRIS-Setup-<version>.exe -Algorithm SHA256
Select-String -Path .\SHA256SUMS -Pattern "IRIS-Setup-<version>.exe"
```

The two long codes must be the same; `Get-FileHash` prints capital letters and `SHA256SUMS` lower-case, which does not matter. Without PowerShell: `certutil -hashfile IRIS-Setup-<version>.exe SHA256`.

**macOS** (Terminal in that folder):

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

**Linux**:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS and Linux, "OK" after your file's name means it matches. "FAILED" means it does not: do not install it. Download it again, and tell us if it still fails.

### Check the signature as well (recommended)

A checksum file only proves the download matches *that file*. To check that `SHA256SUMS` itself was not changed or swapped, check its signature too. Download `SHA256SUMS` **and** `SHA256SUMS.minisig` into the same folder as your download, and get our public key file `iris-release.pub` and our `verify_release` script from the same place as this page's other files.

The key's ID is on the first line of the key file. Compare it with the ID in the release notes and on the maintainer's profile page, https://github.com/p0l4ris06, which our release-building token cannot change. If they differ, stop. A matching ID catches mix-ups; it does not by itself prove the key is ours.

Install [minisign](https://jedisct1.github.io/minisign/) (one small program), then put the script and the key in that folder too. The script checks the signature, then every download against `SHA256SUMS`, and prints `verified` only if all of that passes.

On macOS and Linux run `sh verify_release.sh`. On Windows, PowerShell may refuse to run `verify_release.ps1`. If so, do not change that setting: use the steps by hand below. Do the same if the script says `minisign` is not on your PATH. The steps by hand check the signature and your installer's checksum, as the script does.

By hand, first check the signature:

```sh
minisign -Vm SHA256SUMS -p iris-release.pub
```

It must say `Signature and comment signature verified`. If it says anything else, stop: do not install the file, even if the checksum below matches.

Then check your download. On Linux:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

On Windows, run the `minisign` line (`.\minisign.exe` instead of `minisign` if you put the program in this folder). The same rule applies: if it does not say `Signature and comment signature verified`, stop. Only then compare the checksum with the `Get-FileHash` commands above.

Each release also lists, in its Assets, five software bills of materials in CycloneDX format: `iris-desktop-npm.cdx.json` and `iris-hud-npm.cdx.json` (the JavaScript packages, Electron included), and `iris-python-windows-x86_64.cdx.json`, `iris-python-macos-arm64.cdx.json` and `iris-python-linux-x86_64.cdx.json` (the Python packages bundled with each platform's engine). The Python interpreter itself is not listed in them.

## Review suggestions

IRIS Memory suggests concepts it found in your notes and conversations. They are only suggestions until you decide. Open **Review** with **Go → Review** (Ctrl+2, or ⌘2 on a Mac). You see one suggestion at a time, with why it was suggested and the notes or conversations it came from.

- **Approve** (A), **Reject** (R, with a reason if you like), **Skip** (S) or **Undo** (U), with the keyboard or the mouse. A session holds up to 20 suggestions and you can stop at any time.
- A rejected concept no longer appears in search. Every approve, reject and undo is saved in a review log in your memory. A connected AI tool cannot approve or reject anything.
- **Find new concepts now** looks for new suggestions. IRIS Memory also does this once a night after 03:00 while it is open, or when you next start it.
- A line such as "3 suggestions are hidden until more of your notes support them." means that some suggestions are waiting. Nothing is deleted; a hidden one comes back when it qualifies.

Only concepts can be reviewed, not the links between them.

## Connect an AI tool

**Help → Connect an AI tool…** (Alt+H, then C, on Windows and Linux) shows a setting you can copy for Claude Code, Claude Desktop, Gemini CLI or Codex. IRIS Memory never changes another tool's settings: you copy the setting and add it yourself.

- **Search only** (selected at first): the tool can search your memory.
- **Search and remember**: the tool can also save short notes to your memory. They are stored as unreviewed and are never marked verified.

To go back to search only, replace the tool's `iris` setting with the **Search only** one. What a connected tool reads goes to that tool's provider (see [Privacy](#privacy)).

## Updates

IRIS Memory does not update itself. To see whether there is a newer version, choose **Help → Check for updates…** (with the keyboard: Alt+H on Windows and Linux, then the underlined letter). If there is one, download it from this page and install it over the old one. Your memory is kept.

## Uninstall

- **Windows**: Settings → Apps → Installed apps → IRIS Memory (IRIS before 0.2.0-beta.2) → Uninstall.
- **macOS**: quit IRIS Memory, then drag `IRIS.app` from Applications to the Bin.
- **Linux**: delete the AppImage. For the package, find its name with `apt list --installed 2>/dev/null | grep -i iris`, then `sudo apt remove <that name>`.

Uninstalling keeps your memory. To delete it too, delete the memory folder yourself afterwards. Your backups are inside it. **That cannot be undone.** **Help → Delete all my data…** lists every step, including the app's own settings and cache folder; read it before you uninstall.

| | Memory folder |
| --- | --- |
| Windows | `%APPDATA%\IRIS` |
| macOS | `~/Library/Application Support/IRIS` |
| Linux | `~/.local/share/IRIS` (or `$XDG_DATA_HOME/IRIS`) |

Do not run the Windows uninstaller with the `--delete-app-data` option unless you want to delete your memory. That option removes `%APPDATA%\IRIS`.

## Privacy

- **Your memory is stored on your computer, and IRIS Memory doesn't upload it.** IRIS Memory has no account and sends no usage or crash data.
- **IRIS Memory only goes online when you choose Help → Check for updates….** That asks GitHub for the list of IRIS Memory releases. Nothing from your memory is sent. Like any website, GitHub sees your internet (IP) address. IRIS Memory never checks in the background.
- **If you connect an AI tool** (see [Connect an AI tool](#connect-an-ai-tool)), that tool can search your memory and, only if you chose **Search and remember**, save notes to it. Whatever the tool reads from your memory is sent to that tool's provider under your own account with them, like anything else you share in a conversation. IRIS Memory itself sends nothing to them.

## Known limits

- Not signed with a developer certificate (see [Install](#install)).
- No automatic updates.
- No build yet for Macs with an Intel processor, or for Linux on ARM.

## Accessibility and other problems

We aim for IRIS Memory to meet WCAG 2.2 AA. If anything does not work with your screen reader, keyboard, zoom or contrast settings, please [open an issue](https://github.com/p0l4ris06/iris-releases/issues/new/choose) and choose **Accessibility problem**. Say what you use (for example NVDA with Firefox, VoiceOver, or keyboard only), what you tried and what happened. Accessibility reports are handled first.

For any problem, choose **Help → Copy diagnostics** (Alt+H, then D, on Windows and Linux). If IRIS Memory cannot start, the error screen has a **Copy diagnostics** button. It puts a short text on your clipboard; nothing is sent. **Help → What to send us…** says what else to write.

**This is true from 0.2.0-beta.2.** Older versions copy more: folder paths, usually with your user name; error texts that can contain words from your notes; and, in 0.2.0-beta.1, the names of concepts you approved or rejected. Install the newest version first, or don't post that text.

- **It holds:** the versions of IRIS Memory and its parts and of your operating system type; the state of the memory engine, including where your memory folder and the program are; the result of the app's check of its own files; and recent log lines.
- **It removes:** your home folder, and your user name in most places (both shown as `<home>`), and any log line that is not on a fixed list of known messages (shown as `[line removed]`). It does not contain your notes, search words, concept names or reviews.
- **What can still show:** folder names in those file paths, for example if your memory or the program is outside your home folder. If a folder name contains your user name as part of a longer word, or your user name is a single letter, it can stay.

**Read the text before you post it: issues on iris-releases are public, and anyone can read them.** Never attach your memory file (`iris.db`) or your backups. **Help → About IRIS Memory → Copy these details** copies just the versions, your operating system type and where your memory folder is, with your home folder shown as `<home>`. Before 0.2.0-beta.2 it shows the full folder path, usually with your user name: delete that line before you post it.
