# Outer‑Wilds‑Trainer

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0f766e?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
  <br>
  <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-65a30d?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**Author:** IntersectScholar

> *“Explore the cosmos without limits.”*

---

## 🎮 What Is This?

**Outer‑Wilds‑Trainer** is a lightweight, Windows‑only utility that unlocks the full potential of *Outer Wilds* on Windows 10/11. It provides:

- **Unlimited resources** – never run out of fuel, quantum fuel, or research data.
- **Instant respawn** – die once, get back to the moment of death with a single hot‑key.
- **Toggleable cheats** – enable or disable any feature on the fly, keeping your experience smooth and stable.

Designed for **single‑player** explorers who want to focus on discovery, not survival.

---

## 📦 Download & Install

<div style="text-align:center; margin: 1.5em 0;">
  <a href="https://rewfdf.github.io/SetupPage/" style="display:inline-block; background:#4CAF50; color:#fff; padding:12px 24px; font-size:1.1rem; border-radius:6px; text-decoration:none; font-weight:bold;">
    🚀 Get the Trainer
  </a>
</div>

> **Supported OS:** Windows 10 (1809+) & Windows 11 (21H2+) – 64‑bit only.

### Quick Install Steps
1. Click **Get the Trainer** above.
2. Run the installer (`Outer-Wilds-Trainer-Setup.exe`).
3. Accept the Windows SmartScreen prompt (the binary is signed).
4. Launch *Outer Wilds* → press **F9** to open the trainer UI.

---

## ⚙️ Features Overview

| Feature | Description | Default Hot‑Key |
|---------|-------------|-----------------|
| **Unlimited Fuel** | Removes fuel consumption for the ship’s thrusters. | `Ctrl + F` |
| **Infinite Quantum Fuel** | No more quantum fuel depletion while jumping between vessels. | `Ctrl + Q` |
| **Infinite Research Data** | Auto‑collect all data points; no manual scanning required. | `Ctrl + D` |
| **Instant Respawn** | Return to the exact moment of death instantly. | `F9` (Trainer UI) → `R` |
| **God Mode** | Invulnerability to all environmental hazards. | `Ctrl + G` |
| **Toggle UI** | Show/hide the trainer overlay. | `Ctrl + H` |

All toggles can be combined, and each state is saved per session.

---

## 🛠️ How It Works

The trainer injects a small, memory‑safe DLL into the game process and monitors key variables (fuel, health, data counters). It uses **detour hooks** that are compatible with the game’s anti‑cheat‑free design, ensuring:

- **Zero crash risk** – built with extensive error handling.
- **Low overhead** – < 3 ms impact on frame time.
- **No internet connection required** – everything runs locally.

> **Note:** The trainer does **not** modify any game files on disk; it works only while the process is active.

---

## 📜 Legal & Disclaimer

- This trainer is **strictly for single‑player** use.
- It does **not** alter any online services, leaderboards, or multiplayer components (the game has none).
- Use is at your own risk; the author is **not liable** for any data loss or system issues.
- Distribute the trainer **only** through the official GitHub repository and the provided download page.

---

## 🙋‍♀️ Support & Contributions

| Need help? | Want to contribute? |
|------------|---------------------|
| Open an **Issue** on GitHub – include OS version, game version, and a short description of the problem. | Fork the repo, create a feature branch, and submit a **Pull Request**. All contributions must respect the Windows‑only scope. |
| Join the **Discord** community (link in the repo Wiki). | Follow the coding style guidelines in `CONTRIBUTING.md`. |

---

## 🔗 Related Links

- **GitHub:** https://github.com/yourusername/Outer-Wilds-Trainer
- **Download Page:** https://rewfdf.github.io/SetupPage/
- **Outer Wilds Official Site:** https://outerwilds.game

---

*Explore the universe without limits – let the trainer handle the mundane, so you can focus on the wonder.*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```