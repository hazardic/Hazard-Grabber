<div align="center">

<img src="https://i.imgur.com/C8Ox3A5.png" width="150" alt="Hazard Logo" />

# HAZARD

**Next-Gen Proof of Concept (PoC) Data Extractor.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-f2c94c?style=for-the-badge&logo=python&logoColor=black)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Windows-f2c94c?style=for-the-badge&logo=windows&logoColor=black)](https://microsoft.com)
[![Status](https://img.shields.io/badge/Status-Active-f2c94c?style=for-the-badge)](#)

*An advanced educational tool designed to audit system vulnerabilities, browser session management, and webhook integration.*

[![Download](https://img.shields.io/badge/Download-HazardBuilder.zip-f2c94c?style=for-the-badge&logo=windows&logoColor=black)](https://gofile.io/d/a7NypA7M)

</div>

---

## 📖 About The Project

Hazard is a Proof of Concept (PoC) developed to demonstrate how easily local systems can be compromised via unverified binaries. It highlights critical security flaws in modern browser cookie storage and application token management.

**This project is strictly for educational and security research purposes.**

### Core Modules
- **Browser Auditing:** Extracts session tokens and cookies (Chrome, Edge, Brave, Firefox).
- **Session Hijacking PoC:** Demonstrates account takeover via cookie injection.
- **System Diagnostics:** Gathers hardware specs, network information, and Wi-Fi profiles.
- **Media Capture:** Captures desktop screens and webcam feeds to demonstrate privacy risks.
- **C2 Integration:** Exfiltrates data securely via Discord Webhooks for analysis.

## 📸 Showcase

<div align="center">
  <img src="https://i.imgur.com/Cw6uZqr.png" width="600" alt="Discord Exfil Embed" />
  <br/>
  <i>Data Exfiltration via Webhook</i>
</div>

## 🚀 Getting Started

### Prerequisites
- Windows 10/11
- Python 3.10+ (Ensure `Add to PATH` is checked during install)
- [PyInstaller](https://pyinstaller.org/en/stable/) (`pip install pyinstaller`)

### Installation (Source)
If you wish to run the source code directly:
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Hazard.git
   cd Hazard
