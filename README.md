<p align="center">
  <img src="branding/solutions-hub-wordmark.png" alt="Solutions Hub" width="420">
</p>

<p align="center"><b>Your privacy apps, in one place. For Windows and Linux.</b></p>

## What it is

Solutions Hub is a desktop app that holds the Project Solutions privacy apps in one window. It comes with two:

- **Snicker** - link your phone and use your private chat account on your computer, over Wi-Fi or the internet. While it's linked the phone is paused until you disconnect, so only one device uses the account at a time. You can also join a server straight from the computer. Needs [Snicker 0.14](https://github.com/Project-Solutions-2026/Snicker-App) or newer on the phone.
- **Scrubber** - drop in files or whole folders and get cleaned copies, with hidden data such as location, device details and authors removed. Everything happens on your computer.

Vault, the crypto wallet, is now its own app, with all of its code public. Get it from the [Vault repository](https://github.com/Project-Solutions-2026/Vault).

Nothing is added until you choose it. Each app has its own tile on Home with an Add button, and you can remove any of them again, with the option to delete its data too. More apps will be added over time.

## Videos

Promo (58 s):

https://github.com/user-attachments/assets/80b633d8-9043-451a-a84d-d1262d6af5e1

How to use it (1 min 49 s). It covers installing, the hub password, adding apps, joining a Snicker server and chatting, linking your phone, Scrubber, and adding apps from GitHub, such as the seven free tools from Project Solutions:

https://github.com/user-attachments/assets/fb95f5c1-9311-482c-8fc6-6755ae935b0a

If you'd rather download them: [promo](media/solutions-hub-promo.mp4?raw=true), [how-to](media/solutions-hub-how-to.mp4?raw=true).

## Community apps

Anyone can make an app for the hub. Community apps are small web apps (HTML, CSS and JavaScript) kept in a public GitHub repository. To install one, go to Home, Community app, Add from GitHub, and paste the repository's link. The hub shows who made it and what it can do before anything is installed, and updates only when you press Check for update.

Each one runs in a sandbox. It can use the internet, but it can't see Snicker, your hub password or your files. It only gets what you hand it, such as a file you pick. Only install apps from people you trust. Apps from other people are made and looked after by whoever publishes them, and Project Solutions doesn't check or approve them.

Want to make one? See [Making an app for Solutions Hub](MAKING-APPS.md). For a working example to try or copy, install [Notepad](https://github.com/Project-Solutions-2026/Notepad-Demo).

### Apps from Project Solutions

These are made by us, open source under the MIT licence, and marked Project Solutions in the hub. None of them use the internet. Install them the same way, with Add from GitHub and the link below.

| App | What it does | Link to paste |
|---|---|---|
| Lockbox | Locks any file with a password before you store or send it | `https://github.com/Project-Solutions-2026/Lockbox` |
| Cipher | Scrambles a message with a password, to paste into any chat or email | `https://github.com/Project-Solutions-2026/Cipher` |
| Checksum | Checks a download is exactly the file that was published | `https://github.com/Project-Solutions-2026/Checksum` |
| Authenticator | Two-factor sign-in codes kept on your computer, with encrypted backups | `https://github.com/Project-Solutions-2026/Authenticator` |
| Passwords | Strong passwords and passphrases, and a strength checker | `https://github.com/Project-Solutions-2026/Passwords` |
| QR | Makes QR codes for links, Wi-Fi and contacts, and reads the one in any picture | `https://github.com/Project-Solutions-2026/QR` |
| Splitter | Splits a recovery phrase or secret into parts, so any few of them rebuild it | `https://github.com/Project-Solutions-2026/Splitter` |

## Download

Version 0.3 is a beta. Get it from the [latest release](../../releases/latest), under Assets.

Expect a few rough edges, and if something seems off, say so in [Discussions](../../discussions).

## Vault has moved

Vault is now a separate app, so anyone can read and check the code that looks after their coins. It's free and open source under the MIT licence: [Project-Solutions-2026/Vault](https://github.com/Project-Solutions-2026/Vault).

If you set up a wallet in the hub before 0.3, it's still there and nothing has been lost. To move it:

1. Open Vault in the hub and unlock it.
2. Press **Show recovery phrase**, or download it as a .txt file, and keep it somewhere safe and offline.
3. Install the [Vault app](https://github.com/Project-Solutions-2026/Vault/releases/latest) and choose **Restore** with the same phrase.

Your addresses and coins are exactly the same, so nothing needs to be sent anywhere. Once you've checked the new app shows your balances, you can remove Vault from the hub.

## How it works

- **Works offline.** Nothing is sent anywhere unless you choose to. Snicker talks only to your own servers.
- **One hub password.** It protects everything the hub keeps on your computer. There is no way to recover it, so keep it safe.
- **You decide on updates.** The hub never updates by itself. Press Check now when you want to, pick any version, and go back to an earlier one whenever you like.
- **Signed updates.** Every version and every app is signed with the Project Solutions key, and the hub refuses anything that does not match.
- **No forced updates.** Old versions keep working. Nobody can switch your copy off remotely.

## Platforms

| System | Download |
| --- | --- |
| Windows 10 and 11, 64-bit | .exe installer |
| Ubuntu, Mint, Debian | .deb package |
| Most other Linux | AppImage |

### A note for Windows

The installer is not signed with a paid Microsoft certificate, because that would tie the project to a real name. Windows may show "Windows protected your PC" the first time. Click **More info**, then **Run anyway**. Every release lists SHA-256 checksums so you can check the file is the one we published.

### A note for Linux

On Ubuntu, Mint or Debian, open the .deb file to install it. For the AppImage, allow it to run (right-click, Properties, Permissions, or `chmod +x` in a terminal) and open it.

## Free and public

Solutions Hub is free and public. No account, no tracking, no adverts.

## Support the project

Solutions Hub is free, with no ads, no tracking and no account. If you'd like to help keep it going, you can [donate in Bitcoin](https://github.com/Project-Solutions-2026/.github/blob/main/DONATE.md), or use the Sponsor button at the top of this page. It's always optional, and nothing in the hub is locked behind paying.

## Questions and feedback

Use [Discussions](../../discussions). Never post join codes, server keys, transfer codes or a recovery phrase anywhere public.

## Version history

### 0.3.2 (beta)

- Minor bug fixes.

### 0.3.1 (beta)

- Community apps can show who made them. Makers add an `author` to `solutions-app.json`, shown as "By ..." on Home and before installing, next to their GitHub link. See [MAKING-APPS.md](MAKING-APPS.md).
- Minor bug fixes.

### 0.3 (beta)

- Vault is now its own app, with all of its code public. If you used Vault in the hub, it helps you move your wallet across with your recovery phrase.
- Minor bug fixes.

### 0.2.1 (beta)

- The code for linking your phone is a little bigger and easier to scan.
- Minor bug fixes.

### 0.2 (beta)

- Community apps: install apps other people make, from a GitHub link. Each one runs in a sandbox, so it can't see Vault, Snicker, your hub password or your files.
- See who made an app and what it can do before installing, and update it only when you choose.
- Apps from the Project Solutions account are marked as ours.
- A guide for making your own apps, in [MAKING-APPS.md](MAKING-APPS.md).

### 0.1 (beta), the first release

- Snicker: link your phone over Wi-Fi or the internet, chat, send photos, videos and voice notes, block and shadow ban, and disconnect with one tap from either side.
- Scrubber: clean photos, videos, documents and audio, whole folders at a time, with a blur tool.
- Vault: a crypto wallet for BTC, LTC, DOGE, ETH, USDT, USDC and SOL, with its own password, recovery phrase as words or numbers, send and receive with QR codes, and your own node if you want one.
- Add and remove apps from Home, with their own tiles.
- One hub password, offline by default, and signed updates you choose when to install.

<sub>Privacy isn't a feature. It's the starting point.</sub>
