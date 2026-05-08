# 🚀 NhảmIDM Pro

**NhảmIDM Pro** is a high-performance, portable download manager for Windows, designed as a lightweight and free alternative to premium download tools. It leverages multi-threading technology to split files into multiple parts and download them simultaneously, significantly boosting your download speed.

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Windows-0078d7)

---

## ✨ Key Features

- **⚡ Multi-Threaded Acceleration**: Automatically splits files into 8 segments (when supported by the server) to maximize bandwidth usage.
- **🔗 Smart Redirect & Filename Detection**: Correctly identifies the real filename even when hidden behind PHP scripts or complex URL redirects.
- **📋 Batch Download**: Paste a list of URLs from your clipboard and download them all at once.
- **📂 Download History**: Keeps track of your downloaded files with quick access to their storage folders.
- **🛠️ Portable & Lightweight**: No installation required. Runs as a single `.exe` file.
- **🎨 Professional UI**: Clean, tabbed interface built with Tkinter and enhanced with Pillow for high-quality icons.

---

## 🛠️ Technology Stack

- **Language**: Python 3.x
- **GUI Framework**: Tkinter (Themed with `ttk`)
- **Networking**: `requests` (for HTTP handling)
- **Image Processing**: `Pillow` (PIL) for high-quality asset rendering
- **Concurreny**: `concurrent.futures` & `threading`

---

## 🚀 How to Run from Source

1. **Clone the repository**:
   ```bash
   git clone [https://github.com/juverofan/NhamIDM-Pro.git](https://github.com/juverofan/NhamIDM-Pro.git)
   cd NhamIDM-Pro
   ```

2. **Install dependencies**:
   ```bash
   pip install requests Pillow
   ```

3. **Run the application**:
   ```bash
   python NhamIDM.py
   ```

---

## 📦 Building the Executable

To compile the source code into a standalone `.exe` file, use **PyInstaller**:

```bash
pip install pyinstaller
pyinstaller --onefile --noconsole --clean --icon=icon.ico NhamIDM.py
```

---

## 🛡️ Privacy & Telemetry
NhảmIDM Pro includes a minimal telemetry feature to help the developers understand the active user base. It pings a hardware ID (non-identifiable) to our analytics server. No personal files or data are ever collected.

---

## ☕ Support the Developer
If you find this tool useful, consider supporting the project!

- **Website**: [topvl.net](https://topvl.net)
- **Developer**: Nhảm Studio
- **Donate**: [Paypal.me/topvl](https://paypal.me/topvl)

---

## 📄 License
This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---
*Created with ❤️ by **Nhảm Studio***

<img src="https://topvl.net/images/nham-logo.png" width="300">
