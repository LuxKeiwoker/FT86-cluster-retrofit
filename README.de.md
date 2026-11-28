# FT86-cluster-retrofit

Eine Anleitung zum Nachrüsten des Kombiinstruments aus einem 2017+ GT86/BRZ in ein Vorfacelift-Fahrzeug.

[English](README.md) | **Deutsch**

## Toyota GT86 / Subaru BRZ (Vorfacelift) – 2017+ Facelift-Tacho Retrofit

Komplette Anleitung zum Nachrüsten eines **2017+ Facelift-Kombiinstruments** (mit 4,2"-Farb-LCD) in einen **Vorfacelift-GT86 (getestet an einem 2013er EU-Modell, Keyless / Startknopf)** – inklusive optionaler Kilometerstand-Anpassung per `CH341A/B`, Lösung für die dauerhafte TPMS-Warnleuchte und Anbindung der Display-Steuerung.

<!-- ![Eingebauter 2017+ Facelift-Tacho](images/cluster_installed_result.jpg) -->

> [!CAUTION]
> **Haftungsausschluss (Disclaimer):** Ich übernehme keinerlei Verantwortung, Haftung oder Garantie dafür, dass diese Anleitung bei deinem Fahrzeug funktioniert oder frei von Fehlern ist. Ich teile hier lediglich das, was ich bei meinem eigenen Umbau selbst gelernt habe. Alle Arbeiten an Fahrzeug und Elektronik erfolgen vollständig auf eigene Gefahr.

## Inhaltsverzeichnis

- [1. Überblick & Kompatibilität](#1-überblick--kompatibilität)
- [2. Benötigte Teile & Software](#2-benötigte-teile--software)
- [3. Optionale Kilometerstand-Anpassung (S93C86 EEPROM)](#3-optionale-kilometerstand-anpassung-s93c86-eeprom)
  - [A. Chip auf der Platine freilegen](#a-chip-auf-der-platine-freilegen)
  - [B. Verkabelung / Pin-Mapping (CH341A/B ↔ S93C86)](#b-verkabelung--pin-mapping-ch341ab--s93c86)
  - [C. Auslesen & Bit-Identität prüfen](#c-auslesen--bit-identität-prüfen)
  - [D. Kilometerstand berechnen & sicher patchen](#d-kilometerstand-berechnen--sicher-patchen)
  - [E. Schreiben, Verifizieren & Nadeln kalibrieren](#e-schreiben-verifizieren--nadeln-kalibrieren)
- [4. Haken: Dauerhaft leuchtende TPMS-Lampe](#4-haken-dauerhaft-leuchtende-tpms-lampe)
- [5. Steuerung des 4,2"-LCD-Displays](#5-steuerung-des-42-lcd-displays)
- [6. Hilfreiche Links & Videos](#6-hilfreiche-links--videos)

---

## 1. Überblick & Kompatibilität

- **Ausgangsfahrzeug:** 2012–2016 Vorfacelift Toyota GT86 / Subaru BRZ / Scion FR-S (getestet an einem 2013er EU-GT86, Keyless / Startknopf)
- **Upgrade:** 2017+ Facelift-Kombiinstrument mit 4,2"-Multifunktions-Farb-LCD (Öltemperatur, Wassertemperatur, Batteriespannung, G-Sensor, Leistungs-/Drehmomentkurve u. v. m.)
- **Einbau:** Der 40-Pin-Stecker und alle Befestigungspunkte sind identisch – physisch **1:1 Plug & Play**.

> [!IMPORTANT]
> **Wegfahrsperre beachten:** Bei Modellen mit **Keyless / Startknopf** ist das Kombiinstrument *nicht* an die Wegfahrsperre gekoppelt und funktioniert direkt nach dem Anstecken. Bei Fahrzeugen mit klassischem Zündschlüssel (**Turn-Key**) ist der Tacho Teil der Wegfahrsperre und muss entsprechend angelernt werden.

---

## 2. Benötigte Teile & Software

**Für den reinen Umbau:**
- 1× **2017+ Facelift-Spendertacho** (passend zu Getriebeart MT/AT und Einheiten km/h bzw. mph)

**Optional für die Kilometerstand-Anpassung (ca. 15–20 €):**
- **CH341A** oder **CH341B** USB-Programmer *(der `CH341B` ist der offizielle Nachfolger mit identischer Pinbelegung und denselben Treibern)*
- **SOIC8-Testclip** inkl. Flachbandkabel und kleiner grüner Clip-Adapterplatine
- **6× Dupont-Jumperkabel (Buchse–Buchse / Female–Female)** – zwingend erforderlich für das manuelle Pin-Mapping
- **Software (Windows):**
  - `CH341PAR`-Treiber (`CH341WDM.INF`)
  - **NeoProgrammer** (z. B. v2.2.0.10 – unterstützt das Microwire-Protokoll nativ; die alte chinesische Standard-CH341A-Software unterstützt *kein* Microwire)

<!-- ![Benötigte Programmer-Hardware](images/hardware_tools.jpg) -->

**Optional für TPMS & Display-Steuerung:**
- Schwarzes Isolierband und/oder ein kleines Stück lichtdichten schwarzen Moosgummi (für Fahrzeuge ohne werkseitiges TPMS)
- Nachrüst-Joystick-Kit (z. B. *Gerald Just Projects*) oder 2017+-Facelift-Lenkrad mit Tasten

---

## 3. Optionale Kilometerstand-Anpassung (S93C86 EEPROM)

> [!NOTE]
> **Rechtlicher Hinweis (Deutschland):** Diese Anleitung dient ausschließlich der Wiederherstellung des **tatsächlichen, nachweisbaren Kilometerstands** beim Austausch eines Kombiinstruments (in Deutschland zulässig gemäß BVerfG, Beschluss vom 09.05.2006 – 2 BvR 1589/05). Prüfe in anderen Ländern stets die geltende Rechtslage und dokumentiere den Umbau lückenlos (Fotos vom alten Tacho, Spendertacho vor dem Umbau, Kaufbeleg) für die Fahrzeugunterlagen.

### A. Chip auf der Platine freilegen

1. Öffne das Tachogehäuse, indem du die vordere schwarze Blende samt transparenter Scheibe ausklipst. Sobald sie abgenommen ist, ziehst du die Zeiger vorsichtig ab, indem du sie sanft gegen den Uhrzeigersinn drehst und gleichzeitig nach oben abziehst (dabei fand ich [dieses Video](https://www.youtube.com/watch?v=wkWYxtLIRcs) sehr hilfreich).
2. Nun kannst du das Zifferblatt abnehmen und legst das weiße Kunststoffgehäuse frei. Um an die darunterliegende Platine zu gelangen, löse die entsprechenden Schrauben und trenne das Gehäuse in zwei Hälften.
3. Auf der Vorderseite der Platine befindet sich unterhalb des LCD-Displays und direkt unter dem großen quadratischen Hauptprozessor (`MB91F058BS`) der 8-Pin-EEPROM **`IC6`** mit der Aufschrift **`S93C86`**.
4. Ein **kleiner weißer Siebdruckpunkt** neben/unter der Beschriftung `IC6` markiert **Pin 1 (`CS`)**. Genau auf dieses Beinchen muss später die **rote Ader** des SOIC8-Clips.

<!-- ![Position von IC6 (S93C86) und Pin-1-Markierung](images/pcb_ic6_pin1.jpg) -->

### B. Verkabelung / Pin-Mapping (CH341A/B ↔ S93C86)

> [!WARNING]
> **Die grüne Clip-Adapterplatine niemals direkt 1:1 in den `25 SPI`-ZIF-Sockel stecken!**
> Der `S93C86` (Microwire) hat eine andere Pinbelegung als `25XX`-SPI-Chips (u. a. liegt `GND` auf Pin 5 statt Pin 4). Eine 1:1-Verbindung führt zu Kurzschlüssen und kann Chip oder Programmer zerstören. Verbinde außerdem im eingelöteten Zustand ausschließlich **`3.3V`** (niemals `5V`), um die umliegenden 3,3V-Bauteile auf der Tachoplatine zu schützen und das Hochfahren der MCU zu verhindern.

Ziehe die grüne Clip-Platine komplett aus dem ZIF-Sockel, prüfe ob der gelbe Jumper am `CH341A/B` auf **Pin 1–2** (Programmiermodus) sitzt, und verbinde **genau 6 Leitungen** von der seitlichen Stiftleiste des Programmers zur grünen Clip-Platine:

| Stiftleiste `CH341A/B` | Pin am `S93C86` / Clip-Adapter | Signal / Funktion | Hinweis |
| :--- | :--- | :--- | :--- |
| **`CLK`** | **Pin 2 (`SK`)** | Serial Clock (Takt) | – |
| **`CS`** | **Pin 1 (`CS`)** | Chip Select | **Rote Ader** (am weißen Punkt bei `IC6`) |
| **`MOSI`** | **Pin 3 (`DI`)** | Data In (zum Chip) | – |
| **`MIOS`** *(PCB-Tippfehler für MISO)* | **Pin 4 (`DO`)** | Data Out (vom Chip) | – |
| **`GND`** | **Pin 5 (`GND`)** | Masse (Ground) | Diagonal gegenüber von Pin 1 |
| **`3.3V`** | **Pin 8 (`VCC`)** | Versorgungsspannung | **Mit `3.3V` im eingelöteten Zustand arbeiten** |
| *(frei lassen)* | **Pin 6 (`TEST`)** & **Pin 7 (`NC`)** | Test / Unbelegt | Nicht verbinden |
| **`5V`** | *(frei lassen)* | – | **Frei lassen!** |

<!-- ![Verkabelung CH341B zu S93C86](images/wiring_diagram.jpg) -->

### C. Auslesen & Bit-Identität prüfen

1. Alle 6 Verbindungen doppelt kontrollieren (insbesondere `GND` ↔ Pin 5 und `3.3V` ↔ Pin 8).
2. SOIC8-Clip sauber auf `IC6` aufsetzen (**rote Ader = Pin 1 am weißen Punkt**) und erst danach den Programmer per USB an den PC anschließen.
3. In **NeoProgrammer** über *IC → Search* den Chip **`_93C86_16bits`** (`Type: Microwire`, Größe `2048 Bytes`) auswählen.
4. Chip **zweimal auslesen** und als getrennte Backups speichern (z. B. `Tacho_1.bin` und `Tacho_2.bin`).
5. In der Windows-PowerShell prüfen, ob beide Dateien exakt **2.048 Bytes** groß und zu 100 % bit-identisch sind:

```powershell
fc.exe /b .\Tacho_1.bin .\Tacho_2.bin
```

*(Hinweis: In der PowerShell muss `fc.exe` inkl. `.exe` geschrieben werden, da `fc` dort intern für `Format-Custom` reserviert ist.)*
Nur weitermachen, wenn **`FC: Keine Unterschiede gefunden`** erscheint.

<!-- ![Aufgesetzter SOIC8-Clip auf IC6](images/clip_attached_ic6.jpg) -->
<!-- ![NeoProgrammer Einstellungen und Dump](images/neoprogrammer_settings.png) -->

### D. Kilometerstand berechnen & sicher patchen

Der Denso-`93C86` legt den Kilometerstand in den ersten beiden Zeilen (`0x0000`–`0x001D`) ab:

- **`0x0000`–`0x0011` (18 Bytes / 9 Wörter):** Einerstellen-Zähler (`+0` bis `+9` km, z. B. `9× 80 FF` = `+9 km`)
- **`0x0012`–`0x001D` (3× 4 Bytes redundant):** Haupt-Kilometerstand ab Zehnerstelle aufwärts als **bitweise invertiertes gepacktes BCD (`XOR FF`)** in umgekehrter Byte-Reihenfolge (Little-Endian)

> [!TIP]
> **Praxis-Tipp gegen einfrierenden Kilometerzähler:**
> Bei Denso-Tachos hängt die Parität/Zählrichtung des 9-Wort-Blocks (`0x0000`–`0x0011`) von der Zehnerstelle ab. Um ein Einfrieren des Zählers sicher auszuschließen, übernimm einfach **exakt die Zehner- und Einerstelle deines Spendertachos** und lasse den Block `0x0000`–`0x0011` komplett unverändert. Im gesamten 2.048-Byte-Dump werden dann nur die oberen Stellen im 3× redundanten Hauptblock geändert.

**Praxisbeispiel (`70.489 km` → `149.489 km`, Zielwert `149.491 km`):**

1. **Original-Dump (`70.489 km`):**

   ```text
   00000000   80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF
   00000010   80 FF 7F FB F8 FF 7F FB F8 FF 7F FB F8 FF FF FF
   ```

   - `7F FB F8 FF` → `XOR FF` (`80 04 07 00`) → umgekehrt: `00 07 04 80` = **`70.480 km`** + `9× 80 FF` (`+9 km`) = **`70.489 km`**.

2. **Neuer Wert (`149.489 km` – nur 2 km unter Ziel, identische Parität):**
   - `00 14 94 80` → umgekehrt `80 94 14 00` → `XOR FF`: **`7F 6B EB FF`**
   - Gepatchte Zeilen:

   ```text
   00000000   80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF 80 FF
   00000010   80 FF 7F 6B EB FF 7F 6B EB FF 7F 6B EB FF FF FF
   ```

3. **Neue `.bin`-Datei per PowerShell erzeugen (Original-Backup bleibt unberührt):**

   ```powershell
   $b = [System.IO.File]::ReadAllBytes("$PWD\Tacho_1.bin")
   $b[0x13]=0x6B; $b[0x14]=0xEB
   $b[0x17]=0x6B; $b[0x18]=0xEB
   $b[0x1B]=0x6B; $b[0x1C]=0xEB
   [System.IO.File]::WriteAllBytes("$PWD\Tacho_149489.bin", $b)
   ```

4. **Vor dem Flashen gegen das Backup prüfen:**

   ```powershell
   fc.exe /b .\Tacho_1.bin .\Tacho_149489.bin
   ```

   Es dürfen ausschließlich die **6 Ziel-Bytes** (`0x13`, `0x14`, `0x17`, `0x18`, `0x1B`, `0x1C`) abweichen.

<!-- ![PowerShell fc.exe Vergleich](images/powershell_fc_diff.png) -->

### E. Schreiben, Verifizieren & Nadeln kalibrieren

1. In **NeoProgrammer** (`_93C86_16bits`) die gepatchte `.bin` öffnen, **Write IC** ausführen und direkt danach zwingend **Verify IC** klicken (muss 100 % Übereinstimmung melden).
2. Tacho zunächst **ohne vordere Plexiglasscheibe** im Auto anstecken und Zündung einschalten – die Schrittmotoren fahren automatisch auf ihre exakte Nullstellung.
3. Zeiger vorsichtig genau auf den Nullmarkierungen aufdrücken, Zündung aus/an testen und erst danach die Plexiglasscheibe wieder aufklipsen.
4. Kurze Probefahrt (2–3 km) durchführen und prüfen, ob der Kilometerstand sauber hochzählt (z. B. `149.489` → `149.493 km`). Trip A/B anschließend einfach über die Taste am Tacho nullen.

---

## 4. Haken: Dauerhaft leuchtende TPMS-Lampe

Frühe Vorfacelift-Modelle (z. B. EU/DE BJ 2013) haben ab Werk **kein TPMS/RDKS-Steuergerät** verbaut. Da der 2017+-Facelift-Tacho dieses Signal aber erwartet, leuchtet die orange TPMS-Warnleuchte dauerhaft.

- **Software/OBD:** Lässt sich über normale OBD-Diagnosetools nicht dauerhaft auscodieren. CAN-Zusatzmodule (wie die *Trac-Box*) unterdrücken TPMS laut Hersteller nur bei Fahrzeugen, die ab Werk bereits ein TPMS-Steuergerät besitzen.
- **Saubere, 100 % rückrüstbare Lösung (nur bei Fahrzeugen *ohne* werkseitiges RDKS):**
  1. Zifferblatt gegen eine Lampe halten, um die exakte Position des TPMS-Symbols zu bestimmen.
  2. Das Symbol auf der Rückseite des Zifferblatts mit **2–3 Lagen schwarzem Isolierband** (und optional einem winzigen Stück lichtdichten schwarzen Moosgummi in der entsprechenden Kammer des weißen Lichtverteilers) absolut lichtdicht abdecken.
  3. Vor dem Zusammenbau mit der Handy-Taschenlampe gegenprüfen, damit nachts kein oranges Restlicht durchschimmert.

<!-- ![Abgeklebtes TPMS-Symbol auf der Rückseite des Zifferblatts](images/tpms_masking.jpg) -->

> [!WARNING]
> **Keine leitfähigen Materialien offen auf der Platine verwenden!** (Falls Alufolie als Lichtsperre genutzt wird, ausschließlich auf der Rückseite des Zifferblatts anbringen und komplett mit schwarzem Isolierband abkleben.)

---

## 5. Steuerung des 4,2"-LCD-Displays

Ohne Facelift-Lenkrad lassen sich die Seiten des 4,2"-Displays zunächst nicht durchschalten. Die Steuerung erfolgt über ein Widerstandsnetzwerk an **3 freien Pins des 40-Pin-Tachosteckers**, die im Vorfacelift (2012–2016) ab Werk nicht belegt sind:

- **Pin 23, Pin 26 und Pin 29** am 40-Pin-Stecker

**Drei bewährte Optionen:**
1. **Aftermarket-Joystick-Kit (einfachste Lösung, z. B. *Gerald Just Projects Retrofit Kit* oder alternativ bei eBay nach *GT86 retrofit gauge cluster control* suchen):** Kompakter 4-Wege-Joystick inkl. 3-Pin-Kabelbaum zum direkten Einpinnen in die freien Kammern (`23, 26, 29`) – kein Löten oder Kabelschneiden nötig. Lässt sich mit passenden 3D-gedruckten Blenden unauffällig in einem Blindschalter der Mittelkonsole, neben dem Kofferraumöffner oder in der Zündschloss-Abdeckung (Keyless) montieren.
2. **OEM-Umbau (Facelift-Lenkrad):** Nachrüstung eines 2017+-Lenkrads inkl. passender Facelift-Wickelfeder (Clockspring) und Leitungen zum Tachostecker. 100 % OEM-Optik, aber deutlich teurer und aufwendiger.
3. **DIY-Eigenbau:** Nachbau des Tastenfelds mit den entsprechenden Widerstandswerten über Pin 23, 26 und 29.

<!-- ![Einbau und Verkabelung der Display-Steuerung](images/lcd_control_setup.jpg) -->

---

## 6. Hilfreiche Links & Videos

- [17+ Digital Cluster Retrofit im 13–16 FR-S/BRZ/GT86 (Einbau & Display-Steuerung)](https://www.youtube.com/watch?v=-ykFcFmVHPA)
- [Retrofitting a Facelift 2017 Instrument Cluster in a 2013 BRZ – inkl. TPMS-Lösung (Part 2)](https://www.youtube.com/watch?v=pB8sRHmY-Xc)
- [Referenzvideo zum Abziehen der Tachonadeln](https://www.youtube.com/watch?v=wkWYxtLIRcs)
