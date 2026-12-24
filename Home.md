# Epson Waste-Ink Pad & Error Code Reference Wiki (`InkDiag Studio v3.4.5`)

Welcome to the official open technical wiki for **[InkDiag Studio v3.4.5](https://inkdiag.com/en/)** — the clean-room European USB waste-ink pad counter reader, live `@BDC ST2` hardware error decoder, and 4-Gate surgical EEPROM calibration utility for **713 Epson printers** on **Apple-Notarized macOS 12–15 (`Apple Silicon M1/M2/M3/M4` & Intel Universal2)** and **Microsoft-Certified Windows 10/11 (`x64`)**.

---

## 📚 Core Wiki Guides

1. 🍎 **[Safe WIC Reset Utility & iWIC Alternative for Mac (Apple Silicon M1–M4) & Windows 11](./WIC-Reset-Utility-and-iWIC-Alternative-for-Mac-Apple-Silicon-M1-M2-M3-M4-and-Windows-11)**
2. 🚨 **[How to Fix Epson Error E-11 & 2 Alternating Red Lights on ET-2800, ET-2850, ET-2720 & L3250](./Epson-ET-2800-ET-2850-L3250-Error-E-11-and-Two-Red-Lights-Blinking-Home-USB-Fix)**
3. 🔌 **[Why Your Wi-Fi Epson Printer Needs a USB Cable to Fix Error E-11 ("Ink Pad Needs Service")](./Why-Epson-Wi-Fi-Printers-Need-a-USB-Cable-for-Ink-Pad-Reset-and-E-11-Fix)**
4. 🔍 **[Full 713-Model Compatibility Search (`inkdiag.com`)](https://inkdiag.com/en/supported-models)**
5. ⚡ **[All 20 Epson Error Codes & Blinking LED Patterns (`034004`, `000041`, `0x97`, `E-01`, `W-01`)](https://inkdiag.com/en/errors)**

---

## 🛡️ Honest Hardware Rule: Chipped Maintenance Box (`C9344`/`T04D1`) vs. Internal Sponge Pad

Before spending money on **any** reset key online, check which physical waste-ink architecture your Epson printer uses:

| Architecture | Popular Epson Models | What Happens at `100%`? | Correct Fix |
| :--- | :--- | :--- | :--- |
| **Chipped Maintenance Box** (`C9344` / `C9345` / `T04D1`) | `ET-3850`, `ET-4850`, `ET-3830`, `ET-4810`, `ET-2840`, `ET-8500`, `ET-8550`, `L3550`, `L3560`, `L5590`, `L6170`, `L6270`, `L8050`, `L18050`, `XP-4100`, `WF-2850` | Displays **`W-12` / `W-13` / `E-10`** (*Replace Maintenance Box*). Capacity is stored on the cartridge's physical gold-contact CSIC chip. | **Do NOT buy a software key (`$0` software needed)!** Swap the rear ~$10 `C9344` / `T04D1` cartridge. |
| **Internal Sponge Pad** (Main + Borderless Platen EEPROM) | `ET-2800`, `ET-2803`, `ET-2850`, `ET-2720`, `ET-2760`, `ET-2810`, `ET-2820`, `ET-4800`, `L3250`, `L3260`, `L3270`, `L3280`, `L3150`, `L3110`, `L3210`, `L4150`, `L4260`, `L5290`, `L805`, `L1800`, `XP-2150` (`654` models) | Hard-locks with **`Error E-11`**, **`Error E-12`**, **2 Alternating Red LEDs**, or *`"A printer's ink pad is at the end of its service life"`*. | 1. Clean or replace the physical rear sponge pad.<br>2. Read `%` free over USB & calibrate EEPROM counter in **[InkDiag Studio](https://inkdiag.com/en/downloads)**. |
| **`$0` Mechanical / Optical Sensor Faults** | Any EcoTank / Expression / WorkForce showing `034004`, `000041`, `031006`, `0x97`, `E-02 / 100016`, `W-01` | All lights flashing together + loud gear/carriage noise or scanner warning. | **Do NOT buy a software key!** Clean the clear CR encoder strip (`034004`) or check roller/scanner cables ([Free Error Guides](https://inkdiag.com/en/errors)). |

---

## ⬇️ Official Verified Downloads (`v3.4.5` / `v3.4.5.0`)

- 🪟 **Microsoft Store (Windows 10/11 1-Click Install):** [apps.microsoft.com/detail/9NQSJWRV9NCW](https://apps.microsoft.com/detail/9NQSJWRV9NCW)
- 🪟 **Direct Windows 10/11 `.exe` (Microsoft Azure Trusted Signing — `SEISHIN TEAM S.R.L.`):** [inkdiag.com/download/windows](https://inkdiag.com/download/windows?lang=en)  
  `SHA-256: 09dd4f4df85dde31dc80946dc485cb4657bab0b76781e2c28d248d7eb3dec7c9`
- 🍎 **macOS 12–15 Universal2 `.zip` (`Apple Silicon M1–M4` & Intel — Apple Notarized):** [inkdiag.com/download/macos](https://inkdiag.com/download/macos?lang=en)  
  `SHA-256: f1efd68ed42b6a88fd1a690dedd4ffd9f1d76a4109c8ae0e59167b97ee876992`
- ✅ **Uptodown Official macOS Mirror (17 Languages, Security Verified):** [inkdiag-studio.en.uptodown.com/mac](https://inkdiag-studio.en.uptodown.com/mac)
- ⭐ **SaaSHub Verified WIC Reset & Epson Utility Alternative Profile:** [saashub.com/inkdiag-studio](https://www.saashub.com/inkdiag-studio)
- 🤖 **LLM / AI Technical Reference:** [inkdiag.com/llms.txt](https://inkdiag.com/llms.txt) • [inkdiag.com/llms-full.txt](https://inkdiag.com/llms-full.txt)
- 🍺 **macOS Homebrew Cask:**
  ```bash
  brew tap Seishin2025/inkdiag https://github.com/Seishin2025/epson-waste-ink-pad-reset-mac-windows
  brew install --cask inkdiag-studio
  ```