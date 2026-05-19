# 💀 GhostShield – AI-Powered Kernel Firewall

GhostShield is a **Linux kernel module** that uses an **LSTM neural network** to detect and block zero-day attacks in real-time, with a **3D globe visualization** dashboard.

> **Multilingual Dashboard Supported:** English 🇺🇸 | Arabic 🇸🇦 | Chinese 🇨🇳

## 🚀 Features
- Runs inside kernel – no performance overhead for userspace.
- AI model (ONNX) embedded – detects novel attacks.
- Real-time 3D dashboard with attack mapping.
- IOCTL interface for control & statistics.

## 📦 Installation
```bash
git clone https://github.com/yourusername/GhostShield.git
cd GhostShield
sudo bash scripts/install.sh
```

## 🖥️ Usage
After installation, open `http://localhost:8080` to see the dashboard.
You can instantly switch the dashboard language between English, Arabic, and Chinese via the selector in the top left.

Control mode (block/alert):
```c
// From userspace, use ioctl on /dev/ghostshield
```

## 🧠 AI Engine
Train the AI using the Python scripts in `ai_engine`.

```bash
cd ai_engine
pip install -r requirements.txt
python train.py
python convert_to_onnx.py
```

## 🧪 Test
Send malicious test packets (e.g., using `nmap` or `scapy`). Monitor dashboard.

## ⚠️ Disclaimer
For educational & authorized testing only.
