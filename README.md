# FT86-cluster-retrofit

A guide on how to retrofit the instrument cluster from a 2017+ GT86/BRZ into a pre-facelift car.

**English** | [Deutsch](README.de.md)

## Toyota GT86 / Subaru BRZ (Pre-Facelift) – 2017+ Facelift Cluster Retrofit

Complete guide for retrofitting a **2017+ facelift instrument cluster** (with the 4.2" color LCD) into a **pre-facelift GT86 (tested on a 2013 EU model, Push-Button Start)** – including optional odometer mileage correction via `CH341A/B`, solving the permanent TPMS light, and wiring the LCD menu controls.

<!-- ![Installed 2017+ facelift cluster](images/cluster_installed_result.jpg) -->

> [!CAUTION]
> **Disclaimer:** I assume no responsibility or liability for any damage to your vehicle, instrument cluster, or electronics, and I give no guarantee that this guide will work for your specific setup. I am simply sharing what I learned during my own retrofit. Perform any work on your car or electronics entirely at your own risk.

## Table of Contents

- [1. Overview & Compatibility](#1-overview--compatibility)
- [2. Required Parts & Software](#2-required-parts--software)
- [3. Optional Odometer Correction (S93C86 EEPROM)](#3-optional-odometer-correction-s93c86-eeprom)
  - [A. Accessing the EEPROM on the PCB](#a-accessing-the-eeprom-on-the-pcb)
  - [B. Wiring / Pinout Mapping (CH341A/B ↔ S93C86)](#b-wiring--pinout-mapping-ch341ab--s93c86)
  - [C. Reading & Bit-Identical Verification](#c-reading--bit-identical-verification)
  - [D. Calculating & Safely Patching the Mileage](#d-calculating--safely-patching-the-mileage)
  - [E. Writing, Verifying & Needle Calibration](#e-writing-verifying--needle-calibration)
- [4. The Catch: Permanent TPMS Warning Light](#4-the-catch-permanent-tpms-warning-light)
- [5. Controlling the 4.2" LCD Display](#5-controlling-the-42-lcd-display)
- [6. Helpful Links & Videos](#6-helpful-links--videos)

---

## 1. Overview & Compatibility

- **Vehicle:** 2012–2016 Pre-Facelift Toyota GT86 / Subaru BRZ / Scion FR-S (tested on 2013 EU GT86, Keyless / Push-Button Start)
- **Upgrade:** 2017+ Facelift instrument cluster featuring the 4.2" multi-information color LCD (oil temp, coolant temp, battery voltage, G-meter, power/torque curves, etc.)
- **Fitment:** The 40-pin harness connector and mounting tabs are identical – physically **1:1 Plug & Play**.

> [!IMPORTANT]
> **Immobilizer Note:** On **Keyless / Push-Button Start** models, the instrument cluster is *not* paired to the immobilizer and works immediately once plugged in. On **Turn-Key** models, the cluster is part of the immobilizer system and requires key/immobilizer pairing.

---

## 2. Required Parts & Software

**For the basic swap:**
- 1× **2017+ Facelift Donor Cluster** (matching your transmission MT/AT and units km/h or mph)

**Optional for odometer mileage correction (~$15–20):**
- **CH341A** or **CH341B** USB programmer *(the `CH341B` is the official drop-in successor with identical pinout and drivers)*
- **SOIC8 test clip** with ribbon cable and small green clip adapter PCB
- **6× Female-to-Female Dupont jumper wires** – required for manual pin remapping
- **Software (Windows):**
  - `CH341PAR` driver (`CH341WDM.INF`)
  - **NeoProgrammer** (e.g., v2.2.0.10 – natively supports the Microwire protocol; the legacy Chinese CH341A software does *not* support Microwire)

<!-- ![Required programmer hardware](images/hardware_tools.jpg) -->

**Optional for TPMS & LCD controls:**
- Black electrical tape and/or a small piece of light-blocking black foam (for non-TPMS cars)
- Aftermarket 4-way joystick kit (e.g., *Gerald Just Projects*) or 2017+ facelift steering wheel retrofit

---

## 3. Optional Odometer Correction (S93C86 EEPROM)

> [!NOTE]
> **Legal Disclaimer:** This guide is strictly intended for restoring a vehicle's **true, verified mileage** when installing a replacement cluster. Always check your local laws and keep full documentation (photos of the original cluster, donor cluster before modification, and purchase receipts) for your vehicle records.

### A. Accessing the EEPROM on the PCB

1. Open the cluster housing by unclipping the front black shroud with the clear lens. Once it is removed, gently pull off the gauge needles by rotating them counterclockwise while pulling straight up (I found [this video](https://www.youtube.com/watch?v=wkWYxtLIRcs) helpful).
2. Remove the gauge face to uncover the white plastic housing. To access the underlying PCB, remove the screws and split the housing into two halves.
3. On the front side of the PCB, under the LCD display and just below the large square main MCU (`MB91F058BS`), locate the 8-pin EEPROM labeled **`IC6`** with chip marking **`S93C86`**.
4. A **small white silkscreen dot** next to/below the `IC6` label marks **Pin 1 (`CS`)**. The **red stripe wire** of your SOIC8 clip must go on this pin.

<!-- ![IC6 (S93C86) location and Pin 1 marking on PCB](images/pcb_ic6_pin1.jpg) -->

### B. Wiring / Pinout Mapping (CH341A/B ↔ S93C86)

> [!WARNING]
> **Never plug the green clip adapter PCB 1:1 directly into the `25 SPI` ZIF socket!**
> The `S93C86` (Microwire) uses a different pinout than `25XX` SPI chips (e.g., `GND` is on Pin 5 instead of Pin 4). Plugging it in 1:1 risks short-circuiting and permanently damaging the EEPROM or programmer. Additionally, always power the chip with **`3.3V`** (never `5V`) while reading/writing in-circuit to protect surrounding 3.3V components and prevent the main MCU from booting up and interfering on the bus.

Remove the green clip adapter PCB from the ZIF socket, verify the yellow jumper on the `CH341A/B` is set to **Pins 1–2** (Programmer mode), and connect **exactly 6 jumper wires** from the side pin header of the `CH341A/B` to the green clip PCB:

| `CH341A/B` Side Header | `S93C86` / Clip PCB Pin | Signal / Function | Notes |
| :--- | :--- | :--- | :--- |
| **`CLK`** | **Pin 2 (`SK`)** | Serial Clock | – |
| **`CS`** | **Pin 1 (`CS`)** | Chip Select | **Red wire** (at white silkscreen dot on `IC6`) |
| **`MOSI`** | **Pin 3 (`DI`)** | Data In (to chip) | – |
| **`MIOS`** *(PCB typo for MISO)* | **Pin 4 (`DO`)** | Data Out (from chip) | – |
| **`GND`** | **Pin 5 (`GND`)** | Ground | Diagonally opposite Pin 1 |
| **`3.3V`** | **Pin 8 (`VCC`)** | Power Supply | **Use `3.3V` in-circuit** |
| *(leave unconnected)* | **Pin 6 (`TEST`)** & **Pin 7 (`NC`)** | Test / No Connect | Do not connect |
| **`5V`** | *(leave unconnected)* | – | **Leave unconnected!** |

<!-- ![CH341B to S93C86 wiring diagram](images/wiring_diagram.jpg) -->

### C. Reading & Bit-Identical Verification

1. Double-check all 6 wires (especially `GND` ↔ Pin 5 and `3.3V` ↔ Pin 8).
2. Attach the SOIC8 clip cleanly onto `IC6` (**red wire on Pin 1 at the white dot**), then plug the programmer into your PC's USB port.
3. Open **NeoProgrammer**, go to *IC → Search*, and select **`_93C86_16bits`** (`Type: Microwire`, `2048 Bytes`).
4. Read the chip **twice** and save two separate backup files (e.g., `Cluster_1.bin` and `Cluster_2.bin`).
5. Verify in Windows PowerShell that both files are exactly **2,048 bytes** and 100% bit-identical:

```powershell
fc.exe /b .\Cluster_1.bin .\Cluster_2.bin
```

*(Note: Use `fc.exe` including `.exe` in PowerShell, as plain `fc` is aliased to `Format-Custom`.)*
Only proceed if it returns **`FC: no differences encountered`**.

<!-- ![SOIC8 clip attached to IC6](images/clip_attached_ic6.jpg) -->
<!-- ![NeoProgrammer chip settings and dump](images/neoprogrammer_settings.png) -->

### D. Calculating & Safely Patching the Mileage

The Denso `93C86` stores the odometer in the first two lines (`0x0000`–`0x001D`):

- **`0x0000`–`0x0011` (18 bytes / 9 words):** Single-kilometer counter (`+0` to `+9` km, e.g., `9× 80 FF` = `+9 km`)
- **`0x0012`–`0x001D` (3× 4-byte redundant copies):** Main odometer (tens digit and above) encoded as **bitwise-inverted packed BCD (`XOR FF`)** in reversed byte order (Little-Endian)

> [!TIP]
> **Preventing a frozen odometer:**
> On Denso clusters, the parity/counting direction of the 9-word block (`0x0000`–`0x0011`) depends on whether the tens digit is even or odd. The safest method to guarantee the odometer keeps incrementing properly is to **match the donor dump's exact tens and ones digits** and leave `0x0000`–`0x0011` completely untouched. You only edit the upper digits in the 3 redundant main copies.

**Real-world example (`70,489 km` → `149,489 km`, target `149,491 km`):**

1. **Original Dump (`70,489 km`):**

   ```text
   00000000   80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF
   00000010   80 FF 7F FB F8 FF 7F FB F8 FF 7F FB F8 FF FF FF
   ```

   - `7F FB F8 FF` → `XOR FF` (`80 04 07 00`) → reversed: `00 07 04 80` = **`70,480 km`** + `9× 80 FF` (`+9 km`) = **`70,489 km`**.

2. **New Value (`149,489 km` – just 2 km below target, preserving exact parity):**
   - `00 14 94 80` → reversed `80 94 14 00` → `XOR FF`: **`7F 6B EB FF`**
   - Patched lines:

   ```text
   00000000   80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF
   00000010   80 FF 7F 6B EB FF 7F 6B EB FF 7F 6B EB FF FF FF
   ```

3. **Generate the patched `.bin` via PowerShell (keeps original backup untouched):**

   ```powershell
   $b = [System.IO.File]::ReadAllBytes("$PWD\Cluster_1.bin")
   $b[0x13]=0x6B; $b[0x14]=0xEB
   $b[0x17]=0x6B; $b[0x18]=0xEB
   $b[0x1B]=0x6B; $b[0x1C]=0xEB
   [System.IO.File]::WriteAllBytes("$PWD\Cluster_149489.bin", $b)
   ```

4. **Verify differences against the backup before flashing:**

   ```powershell
   fc.exe /b .\Cluster_1.bin .\Cluster_149489.bin
   ```

   Confirm that **only the 6 intended bytes** (`0x13`, `0x14`, `0x17`, `0x18`, `0x1B`, `0x1C`) differ.

<!-- ![PowerShell fc.exe diff verification](images/powershell_fc_diff.png) -->

### E. Writing, Verifying & Needle Calibration

1. Open the patched `.bin` in **NeoProgrammer** (`_93C86_16bits`), click **Write IC**, and immediately run **Verify IC** (must pass with 100% match).
2. Plug the cluster into the car **without the front clear lens** and turn the ignition ON – the stepper motors will automatically home to their exact zero positions.
3. Gently press the needles onto the zero marks, cycle ignition OFF/ON to verify alignment, and snap the clear lens back on.
4. Go for a short test drive (2–3 km) to confirm the odometer increments normally (e.g., `149,489` → `149,493 km`), then reset Trip A/B using the cluster button.

---

## 4. The Catch: Permanent TPMS Warning Light

Early pre-facelift EU/non-US models (such as 2013 GT86s) do **not** have a factory TPMS module installed. Because the 2017+ facelift cluster expects a TPMS signal, the amber TPMS light stays illuminated permanently.

- **OBD/Modules:** Standard OBD tools cannot permanently code TPMS out. CAN-bus suppressors (like the *Trac-Box*) only disable the TPMS light on vehicles already equipped with a factory TPMS ECU.
- **Clean, 100% reversible fix (only for vehicles *without* factory TPMS):**
  1. Hold the gauge face up to a light to locate the exact TPMS icon position.
  2. Mask the TPMS symbol on the back of the gauge face using **2–3 layers of black electrical tape** (optionally adding a tiny light-blocking black foam plug inside the matching chamber of the white diffuser).
  3. Test with a phone flashlight before reassembly to ensure zero amber light bleeds through at night.

<!-- ![Masked TPMS icon on back of gauge face](images/tpms_masking.jpg) -->

> [!WARNING]
> **Never place exposed conductive materials on the PCB!** (If using aluminum foil to block light, attach it solely to the back of the gauge face and fully insulate it with black electrical tape.)

---

## 5. Controlling the 4.2" LCD Display

Without a facelift steering wheel, you cannot cycle through the 4.2" LCD menus out of the box. The cluster reads button presses via a resistive ladder network on **3 unpopulated pins of the 40-pin cluster connector** on 2012–2016 harnesses:

- **Pin 23, Pin 26, and Pin 29** on the 40-pin connector

**Three proven solutions:**
1. **Aftermarket 4-Way Joystick Kit (easiest, e.g., *Gerald Just Projects Retrofit Kit* or alternatively search on eBay for *GT86 retrofit gauge cluster control*):** Compact 4-way joystick with a 3-pin harness that pins directly into the empty slots (`23, 26, 29`) – no soldering or wire cutting required. Mounts cleanly via 3D-printed bezels in a center-console blank switch, near the trunk release, or inside the keyless ignition cylinder cover.
2. **OEM Facelift Steering Wheel Retrofit:** Swapping in a 2017+ steering wheel with the right-hand D-pad, matching facelift clockspring, and running the control wires to the cluster connector. 100% factory look, though more expensive and involved.
3. **DIY Custom Switches:** Building your own resistive button circuit wired into Pins 23, 26, and 29.

<!-- ![LCD control wiring and joystick installation](images/lcd_control_setup.jpg) -->

---

## 6. Helpful Links & Videos

- [17+ Digital Cluster Retrofit in 13–16 FR-S/BRZ/GT86 (Installation & Display Controls)](https://www.youtube.com/watch?v=-ykFcFmVHPA)
- [Retrofitting a Facelift 2017 Instrument Cluster in a 2013 BRZ – incl. TPMS fix (Part 2)](https://www.youtube.com/watch?v=pB8sRHmY-Xc)
- [Gauge Needle Removal Reference Video](https://www.youtube.com/watch?v=wkWYxtLIRcs)
