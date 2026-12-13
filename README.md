# FH6 Drift Assist

**Real-time drift assist for Forza Horizon — gyro & counter-steer assistance through your Xbox controller.**

![Platform](https://img.shields.io/badge/platform-Windows-blue)
[![Discord](https://img.shields.io/discord/1514663032079253679?label=Discord&logo=discord&color=5865F2)](https://discord.gg/6KCkfTrVT4)
[![Website](https://img.shields.io/badge/Website-l3g3nd2410.github.io-91d2a0?logo=googlechrome&logoColor=white)](https://l3g3nd2410.github.io/fh6-drift-assist/)

FH6 Drift Assist is a **Forza Horizon 6 controller drift assist** tool. It reads your real controller input together with live Forza telemetry (front slip angle, yaw rate, body slip, speed) in real time, blends in a gyro correction and a counter-steer correction that fade in only once you're actually sliding, and sends the corrected output to a virtual Xbox 360 controller — while your real controller is hidden from Forza at the driver level (via HidHide) so the game only ever sees one clean input, never two.

## 📥 Download (paid)

FH6 Drift Assist is distributed through our Discord server, where you'll find the latest download, setup instructions, and support.

### 👉 [Join the Discord to download FH6 Drift Assist](https://discord.gg/6KCkfTrVT4)

## ✨ Features

- Real-time drift / counter-steer assist using live Forza Horizon telemetry (UDP Data Out)
- Gyro correction and counter-steer correction fade in smoothly once slip passes your deadband — no interference while driving normally
- Built-in drift-transition detection blends the slip signal to stay smooth instead of twitchy when you first kick the tail out
- 8 tunable parameters: gyro strength, counter gain, slip deadband, input/output smoothing, assist fade range, max steer rate, min speed
- Your real controller is hidden from Forza at the driver level via [HidHide](https://github.com/nefarius/HidHide) — the game only ever sees the corrected virtual controller, never both at once
- Works with any Xbox-compatible controller; for the rare pad HidHide can't filter, the app falls back to disabling it at the device level and restores it automatically, even after a crash
- Live telemetry dashboard (speed, yaw rate, front slip) and a Live Charts view
- Save and switch between multiple assist profiles, drag-and-drop `.cfg` import
- Automatic updates, one-click installer

## 🛠 How it works

FH6 Drift Assist sits between your physical controller and Forza Horizon. It reads your raw stick input and Forza's live UDP telemetry (front slip, yaw rate, body slip, speed), computes a gyro correction and a counter-steer correction that fade in only once you're actually sliding past your slip deadband, and rate-limits/smooths the result so it never snaps the wheel. That corrected signal is sent to a virtual Xbox 360 controller created by ViGEmBus — and your real controller is hidden from Forza by HidHide, so the game only ever reads the one corrected input, never your raw stick and the assist output at the same time. Below your minimum speed, outside a race, or while reversing, the assist steps out of the way entirely and your raw input passes straight through. Nothing ever touches the game's memory or files.

## 📋 Requirements

- Windows 10/11 (64-bit)
- Forza Horizon with UDP telemetry output enabled
- Administrator rights (required to create the virtual controller)
- [ViGEmBus](https://github.com/ViGEm/ViGEmBus) and [HidHide](https://github.com/nefarius/HidHide) — detected and installed automatically by the setup if missing

## ❓ FAQ

**Is this a cheat, or does it modify the game?**
No. FH6 Drift Assist never reads or writes Forza's memory or game files — it only reads controller input and telemetry over UDP, and emulates a standard Xbox controller. It's the same category of tool as force-feedback wheel software.

**Does it work with other Forza Horizon games?**
Currently no (only FH6)
Ask on the Discord if you're intersted in this type of assist for other forza games.

**Where do I download it or get support?**
Everything happens on our Discord — [join here](https://discord.gg/6KCkfTrVT4).

## 🔗 Links

- 💬 [Discord — download, support, updates](https://discord.gg/6KCkfTrVT4)
- 🌐 [Website](https://l3g3nd2410.github.io/fh6-drift-assist/)

---

*FH6 Drift Assist is a fan-made, unofficial tool. Not affiliated with, endorsed by, or associated with Playground Games, Microsoft, or the Forza franchise.*
