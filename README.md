# Fuzzy Clock (Aligned)

**Version:** 4.6  
**Author:** Mark Shelby (<mshelby1@gmail.com>)  
**License:** GPL-3.0+  
**Platform:** KDE Plasma 6 (`X-Plasma-API-Minimum-Version: 6.0`)

A clean, customizable desktop clock widget for KDE Plasma 6 that displays the time in natural fuzzy words alongside a pixel-snapped hairline divider, customizable color themes (+KDE-Material-You),  date display, live Open-Meteo weather, and a built-in calendar popup.

---

## Features

- **Fuzzy Time Phrases:** Displays human-friendly time phrases with four selectable precision levels:
  - *Accurate* (5-minute steps)
  - *Medium* (15-minute steps)
  - *Low* (Half-hour steps)
  - *Very Low* (Hour only)
- **Flexible Alignment & Dynamic Sizing:**
  - Independent horizontal (`Left`, `Center`, `Right`) and vertical (`Top`, `Center`, `Bottom`) positioning for the clock block.
  - Independent horizontal alignment (`Left`, `Center`, `Right`) for the date and weather row beneath the divider.
  - The divider line and bottom container automatically expand and contract to match the width of the active clock text.
- **Pixel-Snapped Divider Line:** Crisp `Canvas`-rendered horizontal divider with configurable thickness (`0.5 px` hairline, `1 px`, `2 px`, `3 px`), opacity, top/bottom margins, and Plasma theme or custom colors.
- **Customizable Date Display:** Supports standard Qt date format strings (`dddd, MMMM d`, `ddd, MMM d`, `MMMM d, yyyy`, `yyyy-MM-dd`, `dd/MM/yyyy`, or custom formats).
- **Live Weather (Open-Meteo):**
  - Built-in city search powered by the Open-Meteo Geocoding API, plus automatic IP geolocation fallback.
  - Displays weather status icons, temperature (`°F` or `°C`), and condition text with configurable refresh intervals (`10–180` minutes).
- **Interactive Mouse Actions:**
  - **Left-Click:** Opens an interactive KDE Plasma calendar popup (`MonthView`).
  - **Middle-Click:** Displays a temporary exact digital time overlay pill (`12-hour` or `24-hour`) and optionally copies the exact time to your clipboard.
- **Typography & Drop Shadows:** Full control over font family, point size, bold/italic styles, Plasma theme or custom text colors, and drop shadows for readability over any wallpaper.

---

## Installation

### Option 1: Install via `.plasmoid` Package (Recommended)
1. Right-click your KDE Plasma desktop and select **Add Widgets...** (or **Enter Edit Mode** > **Add Widgets...**).
2. Click **Get New Widgets...** > **Install Widget From Local File...**.
3. Select `org.kde.plasma.fuzzyclock.aligned-4.5.plasmoid`.
4. Search for **Fuzzy Clock (Aligned)** in the widget explorer and drag it onto your desktop.

Alternatively, install or upgrade from the terminal using `kpackagetool6`:
```bash
kpackagetool6 --type Plasma/Applet --install org.kde.plasma.fuzzyclock.aligned-4.5.plasmoid
```
*(Use `--upgrade` instead of `--install` if upgrading from a previous version.)*

### Option 2: Install via Shell Script
Run the included installer script to perform a clean installation, clear stale QML/Plasma caches, and restart `plasmashell`:
```bash
bash install_fuzzy_clock_aligned_v4_5.txt
```

---

## Configuration

Right-click the widget on your desktop and select **Configure Fuzzy Clock (Aligned)...**:

1. **Appearance & Alignment:** Configure fuzziness step size, horizontal/vertical alignment, clock font family, size, style, theme/custom text color, drop shadow, and middle-click behavior.
2. **Divider, Date & Weather:** Configure divider line visibility, thickness, opacity, spacing, bottom row alignment, date format, city search / automatic weather location, temperature unit (`°F`/`°C`), refresh interval, and bottom row typography.

---

## License

This project is licensed under the **GNU General Public License v3.0 or later (GPL-3.0+)**.
