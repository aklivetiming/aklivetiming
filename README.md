# AK's iRacing LiveTiming

A real-time timing overlay for iRacing. Shows live race positions, gaps, lap times, pit data, iRating predictions, and more in a clean, resizable table.

---

## Requirements

- Windows 10 or 11
- iRacing

---

## Installation

**Installer (`...Setup.exe`)** — recommended  
Run the installer and follow the prompts. Choose your install directory. Shortcuts will be created on your Desktop and in the Start Menu.

**Portable (`...exe`)** — no install needed  
Just run the exe directly. Nothing is written to your system outside of a settings file in `%AppData%`.

> **Windows SmartScreen warning:** Because the app is unsigned you may see a "Windows protected your PC" prompt on first launch. Click **More info → Run anyway** to proceed. This is expected for unsigned apps.

---

## Getting Started

1. Launch iRacing and enter a session
2. Open **AK's iRacing LiveTiming**
3. The timing table will populate automatically once the session is active

The app will stay open and keep showing the last data if iRacing is closed mid-session.

---

## Columns

| Column | Description |
|--------|-------------|
| P | Race position |
| G | Positions gained or lost from the qualifying grid |
| # | Car number, coloured by car class |
| Name | Driver name |
| iR | iRating |
| iR+- | Predicted iRating change based on current position |
| Lic | License class and safety rating |
| Gap | Time gap to the race leader |
| Int | Interval to the car directly ahead |
| Best | Fastest lap time this session |
| Last Lap | Last completed lap time |
| Laps | Laps completed |
| Spd | Current speed |
| Top | Session top speed |
| PC | Pit stop count |
| PL | Lap of last pit entry |
| PLT | Pit lane time last stop |
| PT | Pit box time last stop |
| OT | Off-track count |
| Tire | Tire compound |
| CL | Position within car class |
| Team | Team name |
| Flag | Active per-car flag (BLK / RPR / BLU / DQ) |

---

## Flags

| Badge | Meaning |
|-------|---------|
| BLK | Black flag — must pit to serve a penalty |
| RPR | Orange/meatball flag — car must pit for mechanical repair |
| BLU | Blue flag — being lapped, must yield |
| DQ | Disqualified |

---

## Settings

Open the settings panel via the gear icon in the top-right corner, or press **Ctrl+,**.

- **Imperial units** — toggle speed display between mph and km/h
- **Text size** — scale the table text up or down using the + / − buttons
- **Columns** — toggle columns on or off, and drag to reorder them
- **Reset Columns** — restores the default column layout

Column widths can also be adjusted by dragging the right edge of any column header directly in the table.

All settings and column preferences are saved automatically and persist between sessions.

---

## Privacy

On each launch the app sends a single anonymous ping to Google Analytics containing only the app version and a randomly generated install ID. No personal information, iRacing data, or usage details are ever collected or transmitted.

---

## Contact

Questions or feedback: **aklivetiming@gmail.com**
