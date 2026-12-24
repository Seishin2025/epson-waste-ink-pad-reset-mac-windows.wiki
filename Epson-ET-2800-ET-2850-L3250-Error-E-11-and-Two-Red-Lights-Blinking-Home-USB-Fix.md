# Plain-Language Home Guide: How to Fix Epson Error E-11 & 2 Alternating Red Lights (`ET-2800`, `ET-2850`, `ET-2720`, `ET-2810`, `L3250`, `L3150`, `L3270`)

Did your Epson printer suddenly refuse to print right in the middle of homework, shipping labels, or office documents with:
- **`Error E-11: An ink pad needs service. Contact Epson.`** (on LCD models like `ET-2800`, `ET-2803`, `ET-2850`, `ET-2760`, `ET-2720`, `ET-2820`, `ET-4800`, `L3260`, `L5290`), or
- **Two Red Lights Blinking Alternately (Ink Drop + Paper LED)** while the Power light stays solid (on screenless models like `L3250`, `L3150`, `L3210`, `L3270`, `ET-2810`, `ET-2710`, `ET-2711`), or
- **`Service Required: A printer's ink pad is at the end of its service life`** on your computer screen?

Here is what is actually happening in plain English — and how to check and fix it safely at home on **Windows 10/11** or **Mac (`M1–M4` & Intel)**.

---

## 1. Why Did My Printer Lock Up Even Though the Ink Tanks Are Full?

Every time an inkjet printer turns on, runs a **Head Cleaning**, or prints borderless photos, it pumps a tiny amount of waste ink into absorbent sponge pads at the back of the printer.
- Entry and mid-range EcoTanks (`ET-2800`, `ET-2850`, `ET-2720`, `ET-2810`, `L3250`, `L3150`) do **not** have a physical liquid sensor in that sponge.
- Instead, the mainboard counts waste-ink points in an internal memory chip (**EEPROM**). When either the **Main Pad** or the **Borderless Platen Pad** counter hits `100.0%`, the printer hard-locks until two things are done:
  1. The physical rear sponge pad is inspected, washed/dried, or replaced (held by 1 rear screw on most EcoTanks), **and**
  2. The internal `100%` digital counter is calibrated back to `0%` over a USB cable.

*(Note: Each **Power Cleaning** adds `+15%` to `+25%` to this counter in a single flush!)*

---

## 2. Step-by-Step Home Fix (`Windows 10/11` & `macOS 12–15`)

### Step 1 — Plug In a Standard USB Printer Cable
Wi-Fi and Apple AirPrint block low-level waste-ink counter packets. Plug a standard USB-B printer cable directly between your Epson printer and your Windows PC or Mac (using a simple USB-C adapter on modern MacBooks). Turn the printer ON.

### Step 2 — Run the Free `$0` USB Counter Check First
Never buy a reset key blindly! Download and open **[InkDiag Studio v3.4.5](https://inkdiag.com/en/downloads)**:
- 🪟 **Windows 10 / 11:** [Official Microsoft Store (`9NQSJWRV9NCW`)](https://apps.microsoft.com/detail/9NQSJWRV9NCW) or [Direct Signed `.exe`](https://inkdiag.com/download/windows?lang=en)
- 🍎 **Mac (`Apple Silicon M1–M4` & Intel):** [Apple-Notarized macOS `.zip`](https://inkdiag.com/download/macos?lang=en) or [Uptodown Official Mac Mirror](https://inkdiag-studio.en.uptodown.com/mac)
- ⭐ **Verified Product Listing:** [InkDiag Studio on SaaSHub](https://www.saashub.com/inkdiag-studio)

Click **Check Printer**. Within 3 seconds, InkDiag Studio reads your printer's real **Main Pad `%`** and **Borderless Platen `%`** completely free (`$0`):
- If your counter is below `100%` and the lights are flashing due to a paper sensor or encoder strip (`Error 034004`), InkDiag shows you the real hardware error code for `$0` so you don't waste money on a key!
- If your printer actually uses a replaceable chipped box (`ET-3850`, `ET-4850`, `L3550`, `L8050` → `C9344` / `T04D1`), InkDiag warns you not to buy a software key.

### Step 3 — Clean/Swap the Sponge & `Copy–Paste` Your Key
1. Clean or replace the physical rear waste-ink sponge tray so old ink never overflows onto your desk.
2. Copy and paste your emailed license key (`Copy–Paste`) into InkDiag Studio. The app automatically saves a local JSON backup of your EEPROM registers, resets the saturated counter to `0%`, and prompts you to turn the printer **OFF and ON** once. The red lights turn off immediately and printing resumes!

---

## 🔗 Dedicated Model Guides (`inkdiag.com`)
- [Epson EcoTank ET-2800 / ET-2803 E-11 Guide](https://inkdiag.com/en/models/epson-ecotank-et-2800)
- [Epson EcoTank ET-2850 E-11 & Borderless Guide](https://inkdiag.com/en/models/epson-ecotank-et-2850)
- [Epson EcoTank ET-2720 Service Required Guide](https://inkdiag.com/en/models/epson-ecotank-et-2720)
- [Epson EcoTank ET-2810 / ET-2820 Red Lights Guide](https://inkdiag.com/en/models/epson-ecotank-et-2810)
- [Epson EcoTank L3250 / L3270 / L3150 Alternating Red Lights Guide](https://inkdiag.com/en/models/epson-ecotank-l3250)

👉 **[Back to Wiki Home](./Home)** • **[WIC Reset & iWIC Mac Alternative Comparison](./WIC-Reset-Utility-and-iWIC-Alternative-for-Mac-Apple-Silicon-M1-M2-M3-M4-and-Windows-11)**