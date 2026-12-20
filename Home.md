# Liquid Switcher Wiki

Welcome to the **Liquid Switcher** documentation!

Liquid Switcher is a fluid, translucent obsidian-glass app switcher dock for **Android TV** and **Google TV**, designed for effortless remote-triggered app switching with spring-physics magnification and zero-latency hardware key interception.

---

## Documentation Pages

- **[Developer Guide](Developer-Guide)** — Building from source, `./dev.sh` CLI reference, ADB Wi-Fi deployment, unit/Robolectric tests, formatting, and logcat debugging.

---

## Quick Overview

### Highlights
- **Liquid Glass Dock**: Translucent obsidian gradient with specular highlights, frosted borders, and native GPU drop shadows.
- **Physics-Driven Motion**: Dynamic `SpringAnimation` bell-curve magnification with elevation lift on focused apps.
- **Global Key Capture**: Intercepts remote buttons (`CH+` / `CH-`, color keys, numeric keys) via Android Accessibility Service.
- **Flexible Switching**: Dual-key cycling, single-key repeat mode, or direct one-touch hardware shortcuts.
- **App Management & Live Preview**: Filter hidden/system apps, reorder with D-Pad **Grab & Move**, and tune scale, transparency, margin, dimming, tooltip, and countdown bar live on the overlay.

### Quick Sideload & Setup
1. Download the latest APK from [Releases](https://github.com/underdos3/LiquidSwitcher/releases/latest) or install via ADB:
   ```bash
   adb connect <TV_IP>:5555
   adb install -r LiquidSwitcher-v2.0.apk
   ```
2. Launch **Liquid Switcher** on your TV.
3. Open **Service Status** and enable **Liquid Switcher Service** in Android Accessibility settings.
4. Configure trigger keys, switch delay, and dock appearance.

---

## Project Links

- [GitHub Repository](https://github.com/underdos3/LiquidSwitcher)
- [Releases](https://github.com/underdos3/LiquidSwitcher/releases/latest)
