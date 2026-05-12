# Alfred

A terminal system monitor themed as Alfred Pennyworth, Bruce Wayne's loyal butler. Tracks battery life and network performance with rich visuals, smooth animations, and dry British wit.

![Python](https://img.shields.io/badge/python-3.8+-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux-lightgrey)

## Features

- **Battery monitoring** -- capacity, power draw, time remaining, health percentage, cycle count
- **Network monitoring** -- WiFi signal quality, ESSID, frequency, bitrate, live download/upload sparkline graphs
- **151 unique Alfred quips** across 9 condition tiers, streaming in with a smooth typewriter effect at 30fps
- **Animated status bar** -- scanning beam, sine wave, pulsing orbs, braille spinners
- **Time-of-day greetings** that change based on when you launch

## Screenshot

```
╔══════════════════════════════════════════════════════════╗
║               ⚜  A L F R E D  ⚜                        ║
║  Good evening, Master Wayne. The night shift approaches. ║
║  Monday, May 12 — 21:48:45                               ║
╚══════════════════════════════════════════════════════════╝
╭──────────────────── ◈ RESERVES ◈ ────────────────────────╮
│  🔋 POWER CELL  DISCHARGING  ●                           │
│    48%  ██████████████░░░░░░░░░░░░░░░░░░                 │
│    Draw         7.3W                                      │
│    Remaining    2h 9m                                     │
│    Health       88.0%                                     │
│    Cycles       179                                       │
│  "Running a touch low, Master Wayne. Do consider a▌       │
╰──────────────────────────────────────────────────────────╯
╭───────────────────── ◈ NETWORK ◈ ────────────────────────╮
│  📡 COMMS LINK  EE-S9K3QP                                │
│    Signal  ▂▃▅▆█  71%  (-60 dBm)                        │
│    5.5 GHz  •  292.5 Mb/s                                │
│    Download    12.4 KB/s                                  │
│    ↓ ▁▁▁▁▃▅▇█▆▅▃▂▁▁▃▅▆▇█▇▅                             │
│    Upload      1.2 KB/s                                   │
│    ↑ ▁▁▁▂▃▂▁▁▁▂▃▅▃▂▁▁▁▂▃▂▁                             │
│  "Splendid reception, sir. Your network is as reliable▌   │
╰──────────────────────────────────────────────────────────╯
       ·····▒▓█▓▒·····································
        ·∘○◎●◎○∘· ·∘○◎●◎○∘· ·∘○◎●◎○∘· ·∘○◎●◎
          ⟨ ◆  ◇  ◆ ⟩  ⠋  WAYNE SYSTEMS ACTIVE  ⠴
```

## Requirements

- **Python 3.8+**
- **Linux** with `/sys/class/power_supply/` (battery) and `iwconfig` (WiFi)
- A terminal with true color support (Kitty, Alacritty, Ghostty, WezTerm, etc.)

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/alfred-monitor.git
cd alfred-monitor
pip install -r requirements.txt
```

## Usage

```bash
./alfred
```

Or:

```bash
python3 alfred
```

Press `Ctrl+C` to exit gracefully.

## Configuration

**Network interface** -- defaults to `wlan0`. Edit the `iface` variable in `get_network()` if yours differs.

**Battery path** -- defaults to `/sys/class/power_supply/BAT0`. Edit the `base` variable in `get_battery()` if yours differs (check `ls /sys/class/power_supply/`).

**ASCII art** -- there is a dedicated `ASCII_ART` block in the source you can paste art into. It renders centered in dim gold above the animations.

## License

MIT
