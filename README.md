<p align="center"><img src="forevercrypt-icon.png" width="112" alt="ForeverCrypt icon"></p>
<h1 align="center">ForeverCrypt</h1>
<p align="center"><b>Quantum-resistant chat, in any app.</b></p>
<p align="center">Encrypted Messaging · Windows 10/11 · x64 · ~3 MB · Free for personal use</p>
<p align="center"><a href="https://github.com/tapatchUSA/ForeverCrypt/releases/latest"><b>⬇ Download ForeverCrypt 1.0.9</b></a> &nbsp;·&nbsp; <a href="https://tapatch.com/tools/forevercrypt/">tapatch.com/tools/forevercrypt</a></p>

<p align="center">
<img src="screenshots/forevercrypt-v1.0.8-chat.png" alt="ForeverCrypt — Signed messages, laid out like a chat"><br>
<img src="screenshots/forevercrypt-v1.0.8-picture.png" alt="ForeverCrypt — A picture from your friend, signed and ready to save" width="49%"> <img src="screenshots/forevercrypt-v1.0.8-setup.png" alt="ForeverCrypt — Swap keys: copy yours, paste theirs, Randomize" width="49%"><br>
<img src="screenshots/forevercrypt-v1.0.8-walkthrough.png" alt="ForeverCrypt — Built-in walkthrough: proof it's really them" width="49%"> <img src="screenshots/forevercrypt-v1.0.8-themes.png" alt="ForeverCrypt — Ember theme" width="49%">
</p>

> Encrypted chat usually means talking someone into installing the same app you have. ForeverCrypt flips that: you keep chatting where you already do — Discord, texts, email — and just paste one short code. The words are never in the clear.

## What it does

ForeverCrypt turns any chat box into an encrypted one. You and a friend swap public keys once, then lock each message to each other and paste the short FC2.… code wherever you already talk. Only the private key on each PC can open a message — not the app, not Discord, not someone who merely downloaded ForeverCrypt. Every message is signed too, so you can tell it really came from your friend, and pictures and GIFs go the same way. Under the hood it uses ML-KEM-768 (NIST FIPS 203, post-quantum) to exchange a one-time secret to the recipient's key, seals the message with XChaCha20-Poly1305 and signs it with Ed25519. Your keypair is generated locally and saved locked to your Windows account; the private half never leaves your machine. A built-in Walkthrough explains the whole idea in plain language. 100% offline.

[![Watch on YouTube](https://img.youtube.com/vi/7PJtjNoZU98/hqdefault.jpg)](https://www.youtube.com/watch?v=7PJtjNoZU98)

## Features

Real post-quantum cryptography, wrapped in something you can hand to anyone.

**🔑 Swap keys, not secrets**  
You each share a public key (a padlock) once — safe to post anywhere. Messages lock to your friend's padlock and only their private key opens them, so sending a key over Discord gives nothing away.

**💬 Works in any app**  
Type a message, hit Send, and it becomes one short FC2.… code. Paste it into Discord, iMessage, email, a forum — anywhere you already chat. Paste a code back to read it, laid out like a conversation.

**✍️ Signed, so you know it's them**  
Every message carries the sender's signature. ForeverCrypt checks it against your friend's saved key: ✓ Signed by your friend means it really came from them and nobody changed it. A red warning means don't trust it.

**🖼️ Pictures and GIFs**  
Send a photo or an animated GIF the same way: it's locked into a small .fcrypt file you paste into the chat, and only your friend can open it. Hidden details, like where a photo was taken, are removed first.

**🛡️ Quantum-resistant**  
ML-KEM-768 (NIST FIPS 203) exchanges a one-time secret; XChaCha20-Poly1305 seals the words. Designed to stay unreadable even against a future quantum computer.

**🎲 Your key, always random**  
Each install generates its own keypair from the OS secure RNG, and a Randomize button makes a fresh one anytime. Two copies on one PC get two different identities — never a shared fingerprint.

**🔐 Key file locked to you**  
Your private key is saved locked to your Windows account. Copied to another PC or read by another Windows user, the file is useless.

**🕵️ The app being public is fine**  
Security doesn't depend on the program being secret — everyone has the same ForeverCrypt. The only secret is your private key, and it never leaves your PC.

**🧭 Plain-language walkthrough**  
A built-in 8-step guide explains public vs. private keys, why Discord can't reverse a code, and how signatures show a message really came from your friend — no crypto background needed.

**🔒 100% offline**  
No accounts, no servers, no telemetry. ForeverCrypt never connects to anything — it just turns text into codes and back, right on your machine.

## Limitations

- Windows 10/11 only. Security depends on verifying your friend's key fingerprint out of band (e.g. read it aloud on a call) so a pasted key can't be an impostor's. Your private key file is locked to your Windows account, so anyone who can sign in as you on your PC could still use it: keep your Windows account locked. ForeverCrypt encrypts the message; it can't hide from the app you paste codes into who you're talking to.

## What's new in 1.0.9

- Photos lose everything hidden, including videos some phones attach to the end of a photo
- Turned photos aren't re-saved, so they keep full quality and color
- Received pictures can only be saved as the picture type they really are
- Huge or broken pictures are refused instead of crashing the app
- Preview before sending a picture
- Small windows keep the message box in view
- Safer key file updates
- A clearer warning on "Randomize my key"

Release notes for every version are on the [Releases](https://github.com/tapatchUSA/ForeverCrypt/releases) page and in [release-notes/](release-notes/).

## Install

1. Download **ForeverCrypt-Setup-1.0.9.exe** from the [latest release](https://github.com/tapatchUSA/ForeverCrypt/releases/latest) or from [tapatch.com](https://tapatch.com/tools/forevercrypt/).
2. Run it. The installer and the app come in 10 languages.
3. Accept the Terms of Service on first launch.

Windows may show a SmartScreen warning for new downloads. Click **More info → Run anyway**.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add tapatch https://github.com/tapatchUSA/packages
scoop install tapatch/forevercrypt
```

## All versions

| Version | Released | Installer | VirusTotal | SHA-256 |
|---|---|---|---|---|
| [1.0.9](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.9) | 2026-12-01 | [ForeverCrypt-Setup-1.0.9.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.9/ForeverCrypt-Setup-1.0.9.exe) | [1 / 69](https://www.virustotal.com/gui/file/5b4ca74c0da823fcbb26709ab7c9453a5035dc1af8d77336ff1af9701726e858/detection) | `5b4ca74c0da823fc…` |
| [1.0.8](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.8) | 2026-12-01 | [ForeverCrypt-Setup-1.0.8.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.8/ForeverCrypt-Setup-1.0.8.exe) | [1 / 69](https://www.virustotal.com/gui/file/f5a4bbb4b46655c1ce84d2944e50fe35c75345ad66837191807b80ccf6a1467e/detection) | `f5a4bbb4b46655c1…` |
| [1.0.7](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.7) | 2026-11-27 | [ForeverCrypt-Setup-1.0.7.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.7/ForeverCrypt-Setup-1.0.7.exe) | [2 / 68](https://www.virustotal.com/gui/file/424ef3ff9cb37b327a5e30c71e7b09f65562e14d06e83cd43cfcc7fcec4466b6/detection) | `424ef3ff9cb37b32…` |
| [1.0.6](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.6) | 2026-11-11 | [ForeverCrypt-Setup-1.0.6.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.6/ForeverCrypt-Setup-1.0.6.exe) | [1 / 71](https://www.virustotal.com/gui/file/dde81c2635b2f67a65f0b0354fce2580d144b75e9f784e27751fc2f23135dc75/detection) | `dde81c2635b2f67a…` |
| [1.0.5](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.5) | 2026-11-07 | [ForeverCrypt-Setup-1.0.5.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.5/ForeverCrypt-Setup-1.0.5.exe) | [2 / 70](https://www.virustotal.com/gui/file/887f4c6df6d308270ac69fb9d7f97732586898662082b07be12ef8724ca82db6/detection) | `887f4c6df6d30827…` |
| [1.0.4](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.4) | 2026-11-05 | [ForeverCrypt-Setup-1.0.4.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.4/ForeverCrypt-Setup-1.0.4.exe) | [2 / 70](https://www.virustotal.com/gui/file/650cd3f99f4ed095c35ec3a72b1cc862953bf535907683e37f79042834079c42/detection) | `650cd3f99f4ed095…` |
| [1.0.3](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.3) | 2026-10-17 | [ForeverCrypt-Setup-1.0.3.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.3/ForeverCrypt-Setup-1.0.3.exe) | [1 / 71](https://www.virustotal.com/gui/file/9ce6c76f897415de7e36ed8c89782f384a576f08cb97f52da5dc627b906181b2/detection) | `9ce6c76f897415de…` |
| [1.0.2](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.2) | 2026-10-01 | [ForeverCrypt-Setup-1.0.2.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.2/ForeverCrypt-Setup-1.0.2.exe) | [1 / 71](https://www.virustotal.com/gui/file/befb4a81118a9c427a1f02fc95a767db16e1f5b0ce97b683b10c148e7d62ded9/detection) | `befb4a81118a9c42…` |
| [1.0.1](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.1) | 2026-09-30 | [ForeverCrypt-Setup-1.0.1.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.1/ForeverCrypt-Setup-1.0.1.exe) | [1 / 71](https://www.virustotal.com/gui/file/9a0a6a3843391be4e3cdc806f06d77deca885539febf2c62eb7a89eacdff1db0/detection) | `9a0a6a3843391be4…` |
| [1.0.0](https://github.com/tapatchUSA/ForeverCrypt/releases/tag/v1.0.0) | 2026-09-23 | [ForeverCrypt-Setup-1.0.0.exe](https://github.com/tapatchUSA/ForeverCrypt/releases/download/v1.0.0/ForeverCrypt-Setup-1.0.0.exe) | [1 / 71](https://www.virustotal.com/gui/file/71e7c0d5b85ee70d6c517fbbce62d767fe365d3e3a5e875dbb35df8feb620beb/detection) | `71e7c0d5b85ee70d…` |

## Security

Every installer is scanned on VirusTotal before release. ForeverCrypt 1.0.9: **1 / 69** engines flag it · [view report](https://www.virustotal.com/gui/file/5b4ca74c0da823fcbb26709ab7c9453a5035dc1af8d77336ff1af9701726e858/detection)

**SHA-256**
```
5b4ca74c0da823fcbb26709ab7c9453a5035dc1af8d77336ff1af9701726e858
```

## Built with

Rust · egui · eframe · ML-KEM-768 · XChaCha20-Poly1305 · Ed25519

## License

Free for personal use. Business or commercial use requires a paid license (see [tapatch.com/terms](https://tapatch.com/terms/)). Full terms: [tapatch.com/terms/software](https://tapatch.com/terms/software/). Summary: [LICENSE](LICENSE).

This repository holds the official installers and release notes.

---

**[tapatch.com](https://tapatch.com)**: small tools, serious quality. Built solo, shipped with care.
