# SmartMute 🎙️

**SmartMute** is a cross-platform desktop app that automatically mutes and unmutes your microphone based on voice activity.

It uses a lightweight Voice Activity Detection (VAD) engine to instantly detect when you start or stop speaking — no need to press buttons. Everything runs **locally**, with **no audio recording or cloud processing**, ensuring privacy and minimal CPU usage.

---

## 🚀 Features

- 🎧 **Auto Mute / Unmute** — microphone switches automatically when you speak or stop.  
- 🧠 **Smart VAD** — based on `webrtcvad` or `silero-vad`, tuned for different noise levels.  
- ⚙️ **Cross-platform** — works on **Windows**, **Linux**, and **macOS**.  
- 🔒 **Privacy first** — no data leaves your device, no recordings saved.  
- 🎚️ **Adjustable sensitivity**, hangover time, and profiles ("Office", "Home", "Cafe").  
- 🖥️ **System tray** with quick actions and mic status indicator.  
- ⌨️ **Hotkeys** — push-to-talk / push-to-mute support.  
- 🛡️ **Fail-safe** — mic stays ON if something goes wrong.

---

## 🧩 Tech Stack

- **Python 3.10+**
- **Sounddevice (PortAudio)** — audio input
- **WebRTC VAD / Silero VAD**
- **PySide6 (Qt)** — GUI and tray
- **pycaw / pulsectl / pyobjc** — system mic control
- **loguru**, **PyInstaller** — logging and build

---

## 🛠️ Installation

```bash
git clone https://github.com/yourusername/smartmute.git
cd smartmute
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
python -m smartmute
```

---

## ⚙️ Configuration

Default config is stored in:
- Windows: `%APPDATA%\SmartMute\config.yaml`
- macOS: `~/Library/Application Support/SmartMute/config.yaml`
- Linux: `~/.config/smartmute/config.yaml`

You can edit thresholds, hangover time, and device preferences.

---

## 🧪 Building Executables

```bash
pyinstaller smartmute.spec
```
or use one of the provided scripts in `/scripts` (`build_win.ps1`, `build_mac.sh`, `build_linux.sh`).

---

## 🧭 Troubleshooting

- 🎙️ **Mic not muting on macOS** → check input permissions in *System Preferences > Security & Privacy > Microphone*  
- 🔊 **Too sensitive / too slow** → tweak VAD aggressiveness and hangover in `config.yaml`  
- ⌨️ **Hotkeys not working** → run app as Administrator (Windows) or grant accessibility permissions (macOS)

---

## 🧾 License

MIT License © 2025 Artem Levin

---

## 💬 About

Created with ❤️ in Python to keep your meetings quiet and your privacy intact.
