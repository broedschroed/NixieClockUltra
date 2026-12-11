# NixieClockUltra – Entwicklungshistorie

Chronologische Übersicht aller Entwicklungsschritte, Architekturentscheidungen und Problemlösungen.

---

## Phase 1 – Initiales Firmware-Grundgerüst (2026-04-22)

**Ausgangspunkt:** Neue Hardware auf Basis ESP32-S3 mit 6 Nixie-Röhren, WS2812B NeoPixel, DS1302 RTC und IR-Empfänger.

**Was entstand:**
- Vollständige Basis-Firmware in einer einzigen `.ino`-Datei
- Nixie-Ansteuerung via Multiplex-ISR (Hardware-Timer)
- NeoPixel-Animationen (Rainbow, Static, Pulse)
- Web-Interface (WiFi AP, AsyncWebServer)
- IR-Fernbedienung mit web-basiertem Anlernmodus (7 Funktionen)
- Power-Save-Toggle (später wieder entfernt)
- DS1302 RTC-Integration

---

## Phase 2 – Modularisierung (2026-04-23)

**Problem:** Die einzige `.ino`-Datei war unübersichtlich geworden.

**Lösung:** Code aufgeteilt in separate Module:

| Datei | Inhalt |
|---|---|
| `mux_timer.ino` | Multiplex-ISR (Hardware-Timer) |
| `rtc.ino` | DS1302 readRTC / writeRTC |
| `display.ino` | setDisplayTime, Slot-Animation |
| `neo_animation.ino` | updateNeoPixel, Animationen |
| `buttons.ino` | Taster-Entprellung, Einstellmodus |
| `ir_remote.ino` | IR-Empfang, Anlernmodus |
| `web_server.ino` | HTML, WiFi-Setup, API-Endpoints |

**Problem dabei:** Der Arduino-Präprozessor erkennt Forward Declarations für `IRAM_ATTR`-Funktionen und Web-Server-Callbacks nicht automatisch → Forward Declarations manuell in `NixieClockUltra.ino` ergänzt.

---

## Phase 3 – Hardware-Inbetriebnahme & Fixes (2026-05-03)

### NeoPixel RGB-Swap
**Problem:** Die 4 Trennpunkt-LEDs (THT WS2812B) zeigten falsche Farben.  
**Ursache:** THT-WS2812B verwenden RGB-Bytereihenfolge statt GRB wie die SMD-Variante.  
**Lösung:** `rgbSwap` für Pixel 6–9 in `neo_animation.ino`.

### Kathoden-Mapping
**Problem:** Ziffern wurden auf falschen Nixie-Röhren angezeigt.  
**Lösung:** Kathoden-Mapping-Tabelle in ISR korrigiert.

### Trennpunkte dauerhaft an (`colonAlwaysOn`)
**Feature:** Neue Option, Trennpunkte permanent zu beleuchten statt sekündlich zu blinken. Steuerbar per langem Tastendruck (BTN_LIGHT) und per IR.

### Getrennte Helligkeit für Hintergrund und Trennpunkte
**Feature:** `neoBright` (Pixel 0–5) und `colonBright` (Pixel 6–9) separat einstellbar, da THT- und SMD-LEDs unterschiedliche Helligkeiten haben.

### Power-Save entfernt
**Entscheidung:** Power-Save-Funktion (`b1a83dd`) vollständig entfernt – Funktion zu wenig genutzt, verkomplizierte den Code.

### Anti-Ghosting – erste Versuche
**Problem:** Nixie-Röhren zeigten Geisterziffern (Ghosting) durch den Multiplex-Betrieb.  
**Versuch 1** (`ad6eb0b`): Anode vor Kathode schalten (dV/dt-Transiente) → kein Erfolg, revertiert (`1bcd7ff`).  
**Versuch 2** (`6502fd1`): Blank-Phase im Multiplex-Zyklus verlängert → reduziert, aber nicht beseitigt.

---

## Phase 4 – Anti-Ghosting Redesign: MCP23017 Direct Drive (2026-05-09)

**Problem:** Multiplex-Ghosting war strukturell nicht lösbar – Ursache sind gemeinsame Kathoden beim Umschalten.

**Architekturentscheidung:** Kompletter Umbau der Nixie-Ansteuerung:
- **Alt:** 1× 74HC595 Schieberegister + Transistor-Matrix, Multiplex-ISR
- **Neu:** 4× MCP23017 I2C Port-Expander (Adressen 0x20–0x23), SMBTA42-Transistoren schalten Kathoden direkt, Anoden permanent auf HV

**Implementierung:**
- `nixie_driver.ino` (neu): MCP23017-Treiber via `Wire.h`, Shadow-Register, FreeRTOS-Mutex für I2C-Zugriff aus verschiedenen Tasks
- `mux_timer.ino` (gelöscht): ISR und Hardware-Timer nicht mehr benötigt
- Taster-Pins angepasst: SET=13, UP=14, DOWN=15, LIGHT=16

**Fix:** `nixieInit()` muss vor `setDisplayTime()` in `setup()` aufgerufen werden (Wire.begin muss vor I2C-Zugriffen stehen).

**Ergebnis (getestet 2026-06-15):** Ghosting vollständig beseitigt.

---

## Phase 5 – Dokumentation (2026-06-15)

### Steampunk-Bedienungsanleitung
Vollständige Bedienungsanleitung im Steampunk-Design (HTML → PDF):
- Kapitel I–IX: Übersicht, Inbetriebnahme, Tasten, Zeiteinstellung, Beleuchtung, IR, WLAN, Persistenz, Technische Daten
- SVG-Ornamente, Nixie-Illustration, gold/schwarz Farbschema

### Systemdokumentation
Technische Dokumentation (ODT) mit eingebetteten Schaltplänen:
- Hardware: PCBs, Pins, Inter-Board-Verbindungen
- Firmware: Module, API-Endpoints, NVS-Persistenz
- Bibliotheken: ArduinoJson v6.x (v7 inkompatibel wegen API-Änderungen)

**Fix:** IR-API-Label `COLTOGGLE` → `COLON_TOGGLE` in Dokumentation und Firmware korrigiert.

---

## Phase 6 – Slot-Intervall & Feinschliff (2026-06-17)

### Slot-Intervall-Redesign
**Problem:** Slot-Machine-Animation war Teil des `AnimMode`-Enums, was zu Konflikten führte (Slot lässt sich nicht als dauerhafte Animation verwenden).

**Lösung:** Slot-Intervall als eigene Einstellung (`SlotInterval`-Enum) ausgelagert:
- `SLOT_OFF`, `SLOT_10S`, `SLOT_1MIN`, `SLOT_15MIN`, `SLOT_1HR`
- Slot-Effekt als **Override-Schicht** über die eigentliche Animation (nicht als eigener AnimMode)
- `ANIM_SLOTS` aus `AnimMode` entfernt
- NVS-Schlüssel: `slotIval`
- Neuer API-Endpoint: `POST /api/slotinterval`

### IR-Empfang auf ESP32-S3
**Problem:** IR-Codes wurden nach `strip.show()` nicht mehr empfangen.  
**Ursache:** `irrecv.pause()` / `irrecv.resume()` um `strip.show()` resettete den RMT-Empfänger alle 20 ms und unterbrach den Empfang dauerhaft.  
**Lösung:** `pause()`/`resume()` vollständig entfernt. Auf dem ESP32-S3 sind RMT-TX (NeoPixel) und RMT-RX (IR) unabhängige Kanäle – kein Konflikt.

### colonStatic + colonAlwaysOn
**Problem:** `colonStatic` (Warmweiß-Modus für Trennpunkte) ignorierte `colonAlwaysOn` – Trennpunkte blinkten trotz `colonAlwaysOn=true`.  
**Lösung:** `colonStatic`-Logik prüft nun zusätzlich `colonAlwaysOn`.  
**Weiterer Fix:** `colonStatic` wird während der Slot-Animation korrekt übersprungen.

### Taster-Entprellung
**Problem:** `pressed` wurde nie `true`, obwohl Taster gedrückt war.  
**Ursache:** Logikfehler in der Button-FSM: Das `debounced`-Flag wurde nie gesetzt, weil die Bedingung `lastState == HIGH` innerhalb des Debounce-Fensters niemals zutraf.  
**Lösung:** `Button`-Struct um `debounced`-Flag (bool) erweitert; `pressed` feuert einmalig nach Ablauf der Entprellzeit, `held` feuert alle `repeatMs` danach.

### Taster-Pins korrigiert
**Problem:** UP- und DOWN-Taster reagierten nicht.  
**Ursache:** Pins aus der MCP23017-Umbauphase waren noch auf alten Werten (14/15).  
**Lösung:** UP=IO12, DOWN=IO11, LIGHT=IO10 (SET=IO13 war korrekt).

### Farbabgleich Warmweiß
- `BG_WARM_R/G/B`-Defines für Hintergrund-Warmweiß eingeführt (statt Magic Numbers)
- `COLON_WARM_R/G/B`-Defines für Trennpunkt-Warmweiß
- Grünanteil Hintergrund: 180 → 130 nach visuellem Abgleich an der Hardware

---

## Phase 7 – WiFi-Fixes & mDNS (2026-06-20)

### WiFi-Scan funktionierte nicht
**Problem:** Scan lieferte keine Netzwerke.  
**Ursachen:**
1. `WiFi.mode(WIFI_AP)` beim ersten Start → STA-Radio deaktiviert → `scanNetworks()` funktionslos
2. `WiFi.scanNetworks()` (synchroner Aufruf) im ESPAsyncWebServer-Handler blockiert den LWIP/WiFi-Task → Response wird nie gesendet

**Lösung:** Scan-Funktion vollständig entfernt (Scan-Button, Select-Element, JS-Funktion, API-Endpoint). SSID wird manuell eingegeben.

### STA-Verbindung blieb nach Neustart im AP-Modus
**Ursachen:**
1. `WIFI_AP`-Modus beim ersten Start → nach Speichern der Credentials und Neustart manchmal kein Verbindungsaufbau
2. STA-Timeout von 10 Sekunden zu kurz (DHCP, Channel-Wechsel)

**Lösungen:**
- `WiFi.mode()` immer auf `WIFI_AP_STA` setzen (auch ohne gespeicherte Credentials)
- STA-Timeout: 10 s → 20 s

### mDNS-Hostname
**Feature:** Nach erfolgreicher STA-Verbindung meldet sich die Uhr per mDNS und DHCP unter einem konfigurierbaren Namen.  
**Implementierung:**
- `#define WIFI_HOSTNAME "nixieclockcs"` in `NixieClockUltra.ino`
- `WiFi.setHostname(WIFI_HOSTNAME)` vor `WiFi.mode()` → DHCP-Eintrag im Router
- `MDNS.begin(WIFI_HOSTNAME)` nach erfolgreicher Verbindung → `http://nixieclockcs.local` (funktioniert auf iOS, macOS, Windows 10+; nicht auf Android)

---

## Phase 8 – HV-Anodendimmung (2026-07-07)

**Problem:** Der Nacht-Modus dimmte die Röhren per Software-PWM auf den Kathoden (`nixiePwmOn`-Gate in `nixieWriteSafe()`, 20-ms-Rhythmus) – funktionierte, war aber unnötig kompliziert und erforderte einen Blitzschutz bei Sekundenwechsel.

**Architekturentscheidung:** Dimmung direkt auf der Anodenspannung statt auf den Kathoden:
- **Neu:** TLP627-Optokoppler schaltet die ~170-V-Anodenspannung per LEDC-Hardware-PWM (~200 Hz) auf GPIO7 (`HV_SWITCH_PIN`)
- `hv_dimmer.ino` (neu): `hvDimmerInit()`, `hvDimmerSetDuty()`
- `nixieWriteSafe()` dadurch auf reinen Passthrough zu `nixieWrite()` reduziert – kein Blitzschutz mehr nötig
- TLP627 aktuell handverdrahtet ergänzt, noch nicht mit eigener Referenz im KiCad-Schaltplan

**Web-UI-Feinschliff:**
- Neuer Regler „Dimm-Helligkeit“ im Nacht-Modus, stufenlos 2–60 % (`hvDimPct`, NVS-Key `hvDimPct`)
- Nacht-Modus-Karte komplett auf AJAX umgestellt (kein „Übernehmen“-Button mehr, alle Felder speichern sofort wie im Abschnitt „Helligkeit & Animation“)
- Redundantes „Nixie-Helligkeit“-Dropdown entfernt (Stufen werden weiterhin von Tastern/IR genutzt); dafür `/api/bright`-Endpoint als totes Backend entfernt
- `BRIGHTNESS_LEVELS` für Taster/IR von `{10, 30, 50, 80}` auf `{10, 40, 80, 200}` angepasst

### Beobachtung: Web-UI-Verzögerung nach dem Umbau
**Beobachtung:** Nach dem Umbau wirkte die Web-UI sowohl im AP- als auch im WLAN-Modus spürbar verzögert.
**Erste Hypothese:** Das Schalten der vollen Anodenlast mit 200 Hz koppelt Störungen in den WLAN-Funkteil ein.
**Einwand (berechtigt):** Sowohl beim alten Kathoden-Software-PWM als auch beim neuen Anoden-Hardware-PWM wird pro leuchtender Ziffer dieselbe Strommenge geschaltet – die Störquelle wäre also nicht grundsätzlich neu.
**Status:** Bei einem erneuten Test trat die Verzögerung nicht mehr auf. Mangels Reproduzierbarkeit bleibt die genaue Ursache ungeklärt.

**Dokumentation:** Bedienungsanleitung, Systemdokumentation (`hardware.md`, `firmware.md`, `gen_sysdoc.py`) und Website (`features.html`, `aufbau.html` inkl. Spannungsfluss-Diagramm) auf den HV-Dimmer-Umbau aktualisiert.

---

## Phase 9 – Weicher Ziffernwechsel & Slot-Geschwindigkeit (2026-07-11)

**Ziel:** Ziffernwechsel sollen nicht mehr schlagartig, sondern per sanftem Crossfade erfolgen – getrennt zuschaltbar für den Sekundentakt und für den Übergang zwischen Uhrzeit- und Datumsanzeige. Zusätzlich sollte die Slot-Machine-Rollgeschwindigkeit einstellbar werden.

**Umsetzung (Branch `feature/soft-digit-transitions`, gemerged nach `master`):**
- `digit_fade_math.h` (neu): reine Interpolationsmathematik (`fadeDutyForStep()`), host-testbar ohne Arduino-Framework (`test/digit_fade_math_test.cpp`)
- `digit_fade.ino` (neu): `startDigitFade()`/`updateDigitFade()`/`cancelDigitFade()` – non-blocking State-Machine, dimmt über den vorhandenen HV-Dimmer-Duty ab (`DIGIT_FADE_MIN_DUTY`, ≈5 %), schreibt die Zielziffern bei Minimalhelligkeit um und blendet wieder auf
- `display.ino`: `commitDigits()` als zentrale Stelle für alle Ziffernänderungen (ersetzt das bisherige direkte `nixieWrite()`), `setDisplayTimeSoft()`/`setDisplayDateSoft()` neu
- `NixieClockUltra.ino`: weicher Wechsel im Sekundentakt und beim Zeit/Datum-Übergang verdrahtet; `displayDigits`-Sentinel gegen dunkles Display bei RTC-Kaltstart ergänzt
- Web-UI-Karte „Weicher Ziffernwechsel“ mit zwei Toggles (Sekundentakt/Datum), `/api/softfade` GET+POST
- Slot-Machine-Geschwindigkeit skalierbar gemacht (`slotSpeedPct`, 20–100 %) mit eigenem Web-UI-Regler, `/api/slotspeed` POST
- `cancelDigitFade()` vor `startSlotAnimation()` und beim Eintritt in den Edit-Modus ergänzt (Absicherung gegen Race zwischen laufendem Fade und neuer Display-Aktivität, aus Code-Review)

**Feinschliff nach Hardware-Test:** Fade-Dauer von ursprünglich 100 ms (Sekundentakt) bzw. 200 ms (Datum-Übergang) einheitlich auf 400 ms erhöht.

**Dokumentation:** Bedienungsanleitung, Systemdokumentation (`firmware.md`, `gen_sysdoc.py`, `SUMMARY.md`), Marketing (`gen_werbetext.py`) und Website (`features.html`, `geschichte.html` Phase 9) aktualisiert. Dabei auch einen veralteten Verweis auf das inzwischen entfernte `nixieWriteSafe()` in der Systemdokumentation korrigiert.

---

## Phase 9.1 – Website-Sprachumschalter (2026-07-12)

**Ziel:** Die Projektwebseite (`docs/website/`) sollte zusätzlich auf Englisch lesbar sein – ohne Build-Schritt, damit der GitHub-Pages-Workflow den Ordner weiterhin unverändert hochladen kann.

**Umsetzung:**
- Client-seitiger Umschalter Deutsch/Englisch auf allen 6 Seiten, ohne Seiten-Reload und ohne URL-Wechsel
- Wörterbücher `js/i18n-de.js` und `js/i18n-en.js` (ein Key pro Textbaustein, z. B. `nav.*`, `geschichte.phase9.*`), übersetzbare Elemente per `data-i18n`-Attribut markiert
- `js/i18n.js` setzt die Texte und merkt sich die Sprachwahl in `localStorage` (Standard: Deutsch), damit sie über die Seitennavigation hinweg erhalten bleibt

---

## Phase 9.2 – Röhrentest (2026-07-19)

**Ziel:** Diagnosefunktion, um jede Ziffer jeder Röhre optisch zu prüfen (defekte Kathode, kalte Lötstelle an Transistor/MCP23017). Die Slot-Machine-Animation reicht dafür nicht, da die Röhren dort nie synchron auf einer Ziffer stehen bleiben.

**Umsetzung:**
- `tube_test_math.h` (neu): reine Logik (`tubeTestFillDigits()`, `tubeTestIsFinished()`), host-testbar (`test/tube_test_math_test.cpp`)
- `tube_test.ino` (neu): non-blocking State-Machine, angetrieben von `updateTubeTest()` in `loop()` – alle 6 Röhren zeigen gleichzeitig nacheinander die Ziffern 0–9 für je 2 s (20 s Gesamtlaufzeit), in voller Helligkeit
- Start/Abbruch ausschließlich über die Web-UI (Button in der Karte „Slot-Animation“), Endpunkte `/api/tubetest/start` und `/api/tubetest/stop`, Fortschritt über `/api/status`
- Nacht-Modus-Helligkeitsumschaltung in `loop()` während des Tests gesperrt (sonst hätte sie die volle Testhelligkeit mitten im Lauf überschrieben)

**Bewusst akzeptierter Randfall:** Die IR-Fernbedienung (SLOT/DATE/SET) kann einen laufenden Test unterbrechen, da `handleIR()` vor der Röhrentest-Prüfung in `loop()` läuft – analog zum bestehenden Verhalten im Nacht-Modus nicht gefixt.

**Hardware-Test:** Auf der echten Uhr bestätigt, läuft wie erwartet.

---

## Phase 10 – Pro-Röhre-HV-Dimmer (2026-07-25)

**Problem:** Beim weichen Ziffernwechsel (Phase 9) wurde die gemeinsame Anodenspannung aller 6 Röhren ab- und wieder aufgeblendet – auch die Röhren, deren Ziffer sich gar nicht ändert. Im Sekundentakt flackerten dadurch Stunden und Minuten sichtbar mit. Außerdem lief der weiche Wechsel nur bei normaler Helligkeit, nicht im gedimmten Nacht-Modus.

**Architekturentscheidung:** Das Nixie Display Board bekommt optional 6 eigene TLP627-Anodenschalter (einen pro Röhre) statt des einen gemeinsamen. Weil die Nachrüstung optional ist, schaltet ein Compile-Switch `HV_PER_TUBE_DIMMER` in `NixieClockUltra.ino` zwischen beiden Varianten um; ohne ihn verhält sich die Firmware exakt wie vorher.

**Umsetzung:**
- Pins `HV_TUBE_PIN_0`…`_5` = GPIO 38/47/15/16/17/18 (HZ, HE, MZ, ME, SZ, SE), ausgewählt unter Vermeidung von Strapping-, USB-, JTAG- und PSRAM/Flash-Pins sowie der bereits belegten und reservierten Pins
- `hv_dimmer.ino`: Hardware-Abstraktion mit `hvDimmerSetDutyAll()` und `hvDimmerSetDutyTube()`, der `#ifdef`-Zweig ist komplett in dieser Datei gekapselt; ohne Switch ignoriert `hvDimmerSetDutyTube()` den Röhrenindex und steuert den gemeinsamen Schalter an
- `digit_fade_math.h`: neue host-testbare Funktion `computeChangedMask()` – Bitmaske der Röhren, deren Ziffer sich ändert
- `display.ino`: `commitDigits()` berechnet die Maske vor dem Überschreiben der Ziffern und übergibt sie an `startDigitFade(newDigits, changedMask, fadeMs)`; nur die markierten Röhren blenden ab
- Weicher Ziffernwechsel jetzt auch im Nacht-Dimm-Modus, dort zwischen Minimal-Duty und der reduzierten Ziel-Helligkeit (`hvDimPct`) statt bis 100 %

**Fixes am Folgetag (2026-07-26):**
- Integer-Underflow bei niedriger Dimm-Helligkeit (siehe unten)
- Röhren blieben nach `cancelDigitFade()` teilweise gedimmt hängen
- Alter gemeinsamer Schalter (GPIO7) wird im Pro-Röhre-Modus dauerhaft auf HIGH gehalten, damit er die Anodenspannung nicht sperrt, falls er bei der Umrüstung nicht entfernt oder überbrückt wurde

### Problem: Integer-Underflow bei niedriger Dimm-Helligkeit
**Beobachtung:** Bei sehr niedriger Nacht-Dimm-Helligkeit (≤ 5 %) lieferte die Fade-Berechnung statt einer gleichmäßigen Rampe zufällig springende Helligkeitswerte.
**Ursache:** Eine `uint8_t`-Subtraktion mit negativem Zwischenergebnis lief unter.
**Lösung:** Mindest-Dimm-Wert proportional zur Ziel-Helligkeit berechnet, dazu eine defensive Begrenzung in der Fade-Funktion.

**Dokumentation:** Systemdokumentation (`hardware.md`, `firmware.md`, `SUMMARY.md`), Bedienungsanleitung (Kapitel „Weicher Ziffernwechsel“, Technische Daten) und Website (`aufbau.html`, `features.html`, `geschichte.html` Phase 10, i18n-Wörterbücher) aktualisiert.

---

## Phase 11 – Brownout-Fix, Dimmung & weicherer Ziffernwechsel (2026-10-01 bis 2026-10-13)

### Problem: Unsauberer Start je nach Netzteil
**Beobachtung:** Beim Einschalten blinkte die Uhr, die Uhrzeit blieb stehen oder die Röhren blitzten auf – abhängig vom verwendeten Netzteil.
**Ursache:** Zu hoher Röhrenstrom. Die Anodenwiderstände R65–R70 auf dem Display Board hatten 10 kΩ (Referenzuhr: 33 kΩ); mit 6 Röhren zog die Uhr über 1 A an 5 V, und je nach Netzteil brach die Versorgung ein.
**Lösung (Hardware):** R65–R70 auf 22 kΩ – damit ~760 mA, die Uhr läuft an allen getesteten Netzteilen. In der Doku waren R65–R70 zuvor fälschlich als I²C-Pull-ups geführt; korrigiert (die Pull-ups sind R1/R3 auf dem Logic Board).

**Firmware – Einschaltlasten zeitlich entzerren (`setup()`):**
- `hvDimmerInit()` startet mit geschlossenen Anoden (Duty 0); die Kathoden werden bereits gesetzt, die Röhren ziehen aber noch keinen Strom
- Zuerst startet das Funkmodul/der AP (`setupWifiRadio()`, HF-Kalibrierung = Stromspitze), solange die Röhren noch aus sind
- Danach blendet `hvDimmerSoftStart()` die Röhren nacheinander auf (6 × 200 ms in 10-ms-Schritten)
- Erst dann folgen die Heimnetz-Verbindung (`setupWifi()`) und der Web-Server

**Firmware – dauerhaftes Startprotokoll (`boot_diag.ino`/`boot_diag.h`, neu):**
- Pro Start ein Eintrag mit Reset-Grund (`esp_reset_reason()`), zuletzt erreichtem Start-Schritt (`BootStage`: Einstellungen, MCP23017, Funk, Röhren, Heimnetz, Web-Server, fertig, läuft 10 s/60 s/10 min) und Laufzeit
- Ringpuffer mit 20 Einträgen im NVS – überlebt auch vollständigen Spannungsverlust; die Uhr kann am problematischen Netzteil laufen und die Historie danach am PC ausgelesen werden
- Ausgabe auf der seriellen Konsole beim Booten und nochmals am Ende von `setup()`, falls der USB-CDC-Monitor die erste Ausgabe verpasst hat

Im selben Schritt wurde `HV_PER_TUBE_DIMMER` aktiviert (seitdem Standard in der Firmware) und `DIGIT_FADE_MIN_DUTY` auf 0 gesetzt.

### Problem: Dimm-Regler fast wirkungslos (2026-10-02)
**Beobachtung:** Im Nacht-Modus wurden die Röhren zwischen 60 % und 2 % Dimm-Helligkeit kaum dunkler, obwohl die Firmware nachweislich den richtigen Duty an die Pins lieferte.
**Ursache:** Abschaltverzögerung der Pro-Röhre-TLP627. Jeder Darlington-Koppler schaltet nur ~1,5 mA Röhrenstrom bei ~20 mA LED-Strom und ist dadurch tief übersteuert; die Verzögerung verlängert jeden Ein-Puls um einige Millisekunden – bei 200 Hz (5 ms Periode) blieb vom Dimmbereich kaum etwas übrig.
**Lösung:**
- `HV_PWM_FREQ_HZ` 200 → 100 Hz – die Verzögerung wirkt nur noch halb so stark, Dimmung auf der Hardware getestet und ausreichend
- LEDC mit 10 statt 8 Bit (`HV_PWM_RES_BITS`), weil der ESP32-S3-Core LEDC mit 40 MHz taktet und mit 8 Bit erst ab ~153 Hz einrichten kann; `hvDuty()` skaliert die firmwareweit genutzten Werte 0–255 auf 0–1023
- Startmeldung mit der tatsächlichen PWM-Frequenz (seit 2026-10-13 erst nach dem Aufblenden, da `ledcReadFreq()` bei Duty 0 nur 0 Hz meldet)

### Problem: Sekundenwechsel wirkte wie Wegtauchen statt Überblenden (2026-10-13)
**Ursache:** Nixies werden erst bei kleinem Tastverhältnis sichtbar dunkler (logarithmische Wahrnehmung plus TLP627-Abschaltverzögerung); eine lineare Rampe verbrachte die meiste Zeit im unsichtbaren Bereich. Außerdem wurde der Sekundenwechsel bei 500-ms-RTC-Abfrage bis zu eine halbe Sekunde verspätet erkannt.
**Lösung (Firmware):**
- `fadeDutyCurve()` in `digit_fade_math.h`: Potenzkurve in 10 Bit (Abblenden max·(1−t)^γ, Aufblenden max·t^γ), `DIGIT_FADE_GAMMA` 4,0 an der Hardware abgestimmt; Host-Test erweitert
- `digit_fade.ino` rechnet direkt in 10 Bit über `hvDimmerSetDutyTube10()`; Auflösung, `HV_DUTY_MAX` und `hvDuty()` liegen jetzt in `hv_dimmer.h`
- `DIGIT_FADE_MS` 900 ms für Sekundentakt und Zeit/Datum-Wechsel
- `RTC_POLL_MS` 500 → 50 ms – der Sekundentakt schwankt nicht mehr sichtbar

**Lösung (Hardware):** R76 (LED-Vorwiderstand des TLP627 der Sekundeneiner) 100 Ω → 1,5 kΩ: Der Koppler ist nicht mehr übersteuert und schaltet schnell ab, der Wechsel wird richtig weich. R71–R75 bleiben bewusst bei 100 Ω – die übrigen Röhren blenden dadurch gestaffelt (gewollter Effekt bei 0, 10, 20 … Sekunden).

**Dokumentation:** Systemdokumentation (`hardware.md`, `firmware.md`, `gen_sysdoc.py`, ODT/PDF), KiCad-Schaltplan (R65–R70 = 22 kΩ, R76 = 1k5) samt Exporten und Leiterplatten-ZIP aktualisiert.

---

## Aktueller Stand (2026-12-11)

| Komponente | Status |
|---|---|
| Nixie-Anzeige (6 Röhren, MCP23017) | ✓ funktionsfähig, kein Ghosting |
| DS1302 RTC | ✓ funktionsfähig |
| NeoPixel (10×, Hintergrund + Trennpunkte) | ✓ funktionsfähig |
| Animationen (Rainbow, Static, Pulse) | ✓ funktionsfähig |
| Slot-Machine-Animation + Intervall, Geschwindigkeit einstellbar | ✓ funktionsfähig |
| Weicher Ziffernwechsel (Sekundentakt/Datum-Übergang, auch im Nacht-Modus) | ✓ funktionsfähig, auf Hardware getestet |
| Taster (SET, UP, DOWN, LIGHT) | ✓ funktionsfähig |
| IR-Fernbedienung (7 Funktionen) | ✓ funktionsfähig |
| Web-Interface | ✓ funktionsfähig |
| WiFi STA + AP | ✓ funktionsfähig |
| NTP-Synchronisation | ✓ funktionsfähig |
| mDNS (`nixieclockcs.local`) | ✓ funktionsfähig |
| WiFi-Scan | – entfernt |
| Nacht-Modus HV-Anodendimmung (TLP627, `hv_dimmer.ino`) | ✓ funktionsfähig, auf Hardware getestet |
| Pro-Röhre-HV-Dimmer (6× TLP627, `HV_PER_TUBE_DIMMER`, 100 Hz/10 Bit) | ✓ funktionsfähig, auf Hardware getestet, Switch aktiviert |
| Röhrentest (Ziffern 0–9 auf allen Röhren, Web-UI) | ✓ funktionsfähig, auf Hardware getestet |
| Einschalt-Sanftanlauf (Funk vor Röhren, Röhren nacheinander) + Anodenwiderstände 22 kΩ | ✓ funktionsfähig, an allen getesteten Netzteilen |
| Boot-Diagnose (Startprotokoll im NVS, `boot_diag.ino`) | ✓ implementiert |
| Website-Sprachumschalter DE/EN | ✓ funktionsfähig |
