# FH6 Drift Assist

**Real-time drift assist for Forza Horizon — gyro & counter-steer assistance through your Xbox controller.**

![Platform](https://img.shields.io/badge/platform-Windows-blue)
[![Discord](https://img.shields.io/discord/1514663032079253679?label=Discord&logo=discord&color=5865F2)](https://discord.gg/6KCkfTrVT4)
[![Website](https://img.shields.io/badge/Website-l3g3nd2410.github.io-91d2a0?logo=googlechrome&logoColor=white)](https://l3g3nd2410.github.io/fh6-drift-assist/)

FH6 Drift Assist is a **Forza Horizon 6 controller drift assist** tool. It reads your real controller input together with live Forza telemetry (speed, slip angle, yaw rate) in real time, applies a configurable counter-steer and gyro assist algorithm, and outputs the corrected input through a virtual Xbox 360 controller — so drifting on a gamepad feels closer to a wheel setup, without touching the game itself.

## 📥 Download

FH6 Drift Assist is distributed through our Discord server, where you'll find the latest download, setup instructions, and support.

### 👉 [Join the Discord to download FH6 Drift Assist](https://discord.gg/6KCkfTrVT4)

## ✨ Features

- Real-time drift / counter-steer assist using live Forza Horizon telemetry (UDP Data Out)
- Adjustable gyro strength, counter gain, slip deadband, and output smoothing
- Works with any Xbox-compatible controller — outputs through a virtual controller so Forza never sees double input
- Live telemetry dashboard (speed, yaw rate, slip angle)
- Save and switch between multiple assist profiles
- Automatic updates, one-click installer

## 🛠 How it works

FH6 Drift Assist sits between your physical controller and Forza Horizon. It reads your raw stick input, blends it with a correction calculated from Forza's live telemetry (slip angle, yaw rate, speed), and sends the result to a virtual Xbox 360 controller that Forza reads from — giving you drift assistance without ever touching the game's memory or files.

## 📋 Requirements

- Windows 10/11 (64-bit)
- Forza Horizon with UDP telemetry output enabled
- Administrator rights (required to create the virtual controller)
- [ViGEmBus](https://github.com/ViGEm/ViGEmBus) and [HidHide](https://github.com/nefarius/HidHide) — detected and installed automatically by the setup if missing

## ❓ FAQ

**Is this a cheat, or does it modify the game?**
No. FH6 Drift Assist never reads or writes Forza's memory or game files — it only reads controller input and telemetry over UDP, and emulates a standard Xbox controller. It's the same category of tool as force-feedback wheel software.

**Does it work with other Forza Horizon games?**
For now no (no demand for other forza games)
Ask on the Discord if you're interested in this kind of assist for other forza games.

**Where do I download it or get support?**
Everything happens on our Discord — [join here](https://discord.gg/6KCkfTrVT4).

## 🔗 Links

- 💬 [Discord — download, support, updates](https://discord.gg/6KCkfTrVT4)
- 🌐 [Website](https://l3g3nd2410.github.io/fh6-drift-assist/)

---

*FH6 Drift Assist is a fan-made, unofficial tool. Not affiliated with, endorsed by, or associated with Playground Games, Microsoft, or the Forza franchise.*
