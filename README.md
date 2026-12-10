# LC-PROJECT
⚡ Lightweight, serverless LAN chat in Windows CMD with a Hacker/Geek vibe. Built with Rust. Single .exe, zero setup.



# ⚡ LC PROJECT (Local Chat)

> **"No internet. No central server. Just pure terminal communication over LAN."**

**LC PROJECT** is a lightweight, fast, and serverless Local Area Network (LAN) chat application built specifically for Windows Command Prompt (`CMD`). Written in **Rust**, it compiles into a single portable `.exe` file—drop it on any machine in the same network, run it, and start chatting immediately with a classic Geek/Hacker terminal vibe.

---

## 🚀 Key Features

* **Zero Configuration & Serverless:** Automatic peer discovery over LAN. Just run `lc.exe` and go.
* **Single Portable Executable:** No dependencies, no installation required.
* **Thai Language Support:** Full UTF-8 support for smooth Thai & English messaging inside Windows Terminal/CMD.
* **Hacker/Geek TUI:** Clean, high-contrast terminal interface with custom nicknames and status indicators.
* **Group & Private Messaging:** Broadcast to everyone on the LAN or whisper directly to a specific user.
* **ASCII Image Preview:** Send images over the terminal—rendered as compact ASCII art previews first, with an `/open` command to view the full-resolution image locally.

---

## 🛠️ Tech Stack

* **Language:** Rust 🦀
* **Interface:** Windows CMD / Terminal UI
* **Networking:** UDP Broadcast (Discovery) & TCP (Messaging/File Transfer)

---

## ⚡ Quick Start

1. Download the latest `lc.exe` from the [Releases](#) page (or build from source).
2. Double-click `lc.exe` or run it via CMD:
   ```cmd
   lc.exe
   ```
3. Enter your **Nickname** when prompted.
4. Start chatting with everyone connected to the same Wi-Fi / LAN!

---

## ⌨️ Commands

| Command | Description |
| :--- | :--- |
| `/help` | Show all available commands |
| `/users` | List online users in the current LAN |
| `/msg <user> <text>` | Send a private message (whisper) |
| `/img <path>` | Send an image as an ASCII preview |
| `/open` | Open the last received image in default viewer |
| `/clear` | Clear the terminal screen |
| `/exit` | Disconnect and close the application |

---

## 🏗️ Build from Source

Make sure you have [Rust & Cargo](https://rust-lang.org) installed:

```bash
git clone https://github.com
cd lc-project
cargo build --release
```
The compiled executable will be available at `target/release/lc.exe`.

---

## 📌 Roadmap

- [x] Project initialization & architecture design
- [ ] LAN auto-discovery & group chat core
- [ ] Thai font/encoding optimization for Windows CMD
- [ ] Private messaging (`/msg`)
- [ ] Image-to-ASCII renderer & file transfer (`/img`, `/open`)
- [ ] End-to-end basic encryption

---

*Built for speed, privacy, and pure terminal nostalgia.*
