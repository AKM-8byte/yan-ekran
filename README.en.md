[Türkçe](README.md) | **English**

# YanEkran

Place your phone (Android, experimental iPhone support) next to your PC while gaming: **YanEkran** turns it into a second display.
It shows CPU/GPU temperatures and usage, RAM/VRAM, FPS, network and ping metrics, and the currently playing Spotify or YouTube Music track in large, glanceable tiles. You can control music from your phone.

- **Swipeable pages:** Gaming, Music and Details (default pages). Swipe left or right to switch.
- **Customizable display:** Long-press to add, remove, drag and resize tiles (S/M/L), change color thresholds and add or remove pages.
- **Music controls:** Track name, cover art, progress, previous/play-pause/next and a volume slider affecting only the selected app.
- **No phone app required:** Open a PWA in your browser (Chrome on Android, Safari on iPhone). Add it to your home screen for full-screen mode.
- **Local network only:** Nothing is sent to the internet. First-time connection requires a four-digit pairing code.
- **Lightweight:** Target average resource usage during gameplay: less than 1% CPU and 150 MB RAM.

## Download

**[Download the latest release →](https://github.com/AKM-8byte/yan-ekran/releases/latest)**. `YanEkran-<version>-win-x64.zip` runs without installation.
Extract the ZIP into a folder, right-click `kisayol-olustur.ps1` and choose Run with PowerShell, then open **YanEkran** from your desktop.

## Screenshots

Use the phone in landscape orientation and swipe between pages. Screenshots were captured using simulated data from the demo server.

| Gaming | Music |
|---|---|
| ![Gaming page: CPU/GPU temperature, RAM, VRAM, large FPS tile and track strip](docs/screenshots/oyun.jpg) | ![Music page: artwork, track details, progress and large playback and volume controls](docs/screenshots/muzik.jpg) |
| **Details** | **Edit mode** |
| ![Details: CPU clock, GPU power, fans, disk, network, ping and a 60-second CPU graph](docs/screenshots/detay.jpg) | ![Edit mode: remove and drag tiles, S/M/L sizes and color thresholds](docs/screenshots/duzenleme.jpg) |

## How it works

```
[Windows PC] YanEkran.exe (system tray, .NET 10)          [Phone] Chrome / Safari / PWA
  ├─ Windows performance counters (CPU, RAM, network)
  ├─ NVIDIA NVML (GPU temperature/usage/power/VRAM)
  ├─ PresentMon (ETW) (FPS, 1% low)       ◄── WebSocket, local network ──► tiles, swipe, edit mode
  ├─ Windows media sessions (Spotify, YouTube Music)
  └─ LibreHardwareMonitor + PawnIO (optional: CPU temperature, fans, disks)
```

## Requirements

- Windows 10/11 and a phone on the same Wi-Fi network: Android (Chrome) or iPhone/iPad (Safari, experimental).
- [.NET 10 SDK](https://dotnet.microsoft.com/download) for building from source.
- NVIDIA graphics card for GPU metrics; otherwise those tiles display "—".
- **Optional:** [PresentMon](https://github.com/GameTechDev/PresentMon/releases) for FPS. Place `PresentMon-<version>-x64.exe` at `tools/presentmon/PresentMon.exe` (tested with v2.6.0).
- **Optional:** [PawnIO](https://pawnio.eu/) driver for CPU temperature, fan and disk sensors. Without it, those tiles display "—" and the rest works normally.

## Build from source

```powershell
dotnet build src/TelefonPaneli.App -c Release
powershell -ExecutionPolicy Bypass -File scripts/create-shortcuts.ps1
```

This creates **YanEkran** and **YanEkran (FIFA mode)** shortcuts on the desktop. The program does not start automatically with Windows.

1. Open **YanEkran** (it requests administrator privileges for sensors, FPS and the firewall rule).
2. Double-click the tray icon and scan the QR code with your phone.
3. Enter the four-digit code shown on the screen. Pairing is accepted for five minutes after the program starts and displays the code.
4. Android: choose **Add to home screen** in Chrome. To keep the display on while charging, enable **Stay awake** in Developer options. For iPhone, see below.

## iPhone / iPad (experimental)

The phone interface is a web page and can work in Safari, but it has not been tested on a physical iPhone.

- **Add to home screen:** Tap Share → Add to Home Screen in Safari. On first launch from the home screen, enter the pairing code again (iOS separates home-screen app storage from Safari).
- **Keep the screen on:** Settings → Display & Brightness → Auto-Lock → Never. Browser wake lock on iPhone requires HTTPS.
- **Landscape:** iOS does not allow the page to lock its orientation. Turn off Orientation Lock and rotate the phone.
- If you encounter a problem, [open an issue](https://github.com/AKM-8byte/yan-ekran/issues).

## FIFA mode (anti-cheat compatibility)

Some anti-cheat systems (e.g. EA AntiCheat) may react to kernel drivers. When launched using the **YanEkran (FIFA mode)** shortcut, PawnIO is not loaded and is stopped. GPU, FPS and music features work normally; tiles requiring the driver display "— 🛡". If the driver cannot be stopped, a warning not to launch FIFA appears in the tray and on the phone. If PawnIO is not installed, this mode is unnecessary.

## Development

```powershell
dotnet test            # C# tests (hardware tests: $env:TP_HARDWARE=1)
npm test               # phone UI tests (Node 24)
dotnet run --project tools/DemoServer   # UI preview with simulated data: http://localhost:5051, code 1234
```

| Directory | Contents |
|---|---|
| `src/TelefonPaneli.Core` | Platform-independent logic: metrics, layout, pairing, FPS calculations and protocol |
| `src/TelefonPaneli.Windows` | Sensors, NVML, PresentMon, media and PawnIO lifecycle |
| `src/TelefonPaneli.App` | Tray app, web server and phone interface (`wwwroot`) |
| `tools/DemoServer` | Simulated-data server requiring no administrator privileges |
| `docs/superpowers` | Design document and implementation plan |

## License

[MIT](LICENSE) © 2026 AKM-8byte

PresentMon (Intel, MIT), LibreHardwareMonitor (MPL-2.0), NAudio (MIT) and QRCoder (MIT) are distributed under their respective licenses.
PresentMon.exe is not included in this repository; download it separately when building from source. Release packages include it with its license text.
