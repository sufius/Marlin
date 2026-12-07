# MPCNC → offizielles Marlin 2.1.3

Stand: 2026-12-07. Migration und Bewegungsnachprüfung abgeschlossen; sensorlose SKR1.4-Firmware mit wiederhergestelltem normalem Startvorschub erneut erfolgreich gebaut. Nachträge zu TFT und Bewegungsverhalten unten.

## Basis und Schutz des Ausgangsstands

- Quelle: `/home/sabur/Marlin`, `bugfix-2.1.x`, HEAD `3c709e5362639fe62d9b87c52dbf62c9b317f489`, anfangs sauber.
- Ziel: `/home/sabur/Marlin-mpcnc-2.1.3`, neuer Branch `mpcnc-2.1.3`, direkt auf offiziellem Tag `2.1.3` = `1f3bcf236341b088251353026ab3757dd101e4d4`. Tag-Hash mit `git ls-remote upstream refs/tags/2.1.3` bestätigt.
- Keine alten Konfigurationsdateien kopiert: einzelne Definitionen auf den neuen Release-Dateien angepasst. Die ursprüngliche Migration wurde ohne Commit übergeben. Der Nutzer hat sie inzwischen als `87e9f0013f` committed und danach `TEMP_SENSOR_BED` auf 0 gesetzt; dieser Nachtrag erstellt keine weiteren Commits. Kein Push, kein Flash, keine Tags überschrieben.
- Gemeinsame **Git-Basis** von Quelle und Release: `19d7cd1a16a2b5305dfc4791f248592a03f366d6`, zugleich direkter Parent des großen Imports.
- Tatsächliche **Inhaltsbasis** des Imports `18101b712e`: offizielles `2.0.6.1` = `ca194ca52ee63fe319305a79e396b8b013b4c935`; 1915/1925 offiziellen Dateiblobs bytegleich. Sein Parent-Diff setzt überwiegend offiziellen Marlin-Code zurück und eignet sich nicht zum Cherry-Picken. Deshalb jeden verbleibenden Inhaltsdelta gegen 2.0.6.1 und seine Entsprechung in 2.1.3 geprüft.

## Individuelle Commits

Sieben eigene Folgecommits auf der Quelle, alle Autor **Sufian Abu-Rab**. Zusätzlich nach `sufius` gesucht; kein weiterer erreichbarer eigener Commit auf diesem Branch.

| Commit | Individueller Inhalt |
| --- | --- |
| `18101b712e` | Import der alten SKR1.4-Firmware samt Board-, CNC-, Serial-/SD-/Display-Konfiguration und zusätzlichem RUMBA32-Pin; offiziellen Versionsrücksprung herausgerechnet. |
| `7ca68e9097` | CNC-Konfiguration weiter angepasst, `.history` ignoriert. |
| `6cfa50098b` | Heizbettbetrieb ohne Hotend: DOGM-Status und Vorheizmenü abgesichert. |
| `da7026eb5d` | TMC2209, Motorströme und Treibermodus angepasst. |
| `81d385e874` | Inaktivität 1200 s; Z bei Inaktivität weiter bestromt. |
| `7f86abe272` | Kalibrierung, Dualmotoren und getrennte X/Y-Endstops. |
| `3c709e5362` | G0-Vorschub 2700 mm/min und variabler G0-Vorschub. |

`997355fd4e` („initial mpcnc commit for quran board“) liegt ausschließlich auf `origin/sar/mpcnc`, ist kein Vorfahr der Quelle und wurde nicht mit dieser Hardware vermischt.

Nicht als individuelle Firmwarefunktion übernommen: 16 `.history`-Editorstände (8 verschiedene Blobs), 41 reine Dateimodus-Deltas, ausgelassene Legacy-/Dokumentationsdateien (`Marlin/lib/readme.txt`, USB-Host-READMEs, CMakeLists, CHITU/MEEB `wirish/start.S`). Die Issue-Template-Labeländerung entspricht offiziellem Commit `9913333c33` und wurde ebenfalls ausgeschlossen. Keine alten offiziellen Sources oder Buildskripte zurückkopiert.

## Übertragene Konfiguration und erhaltenes Verhalten

| Bereich | Ergebnis in den neuen Configuration.h / Configuration_adv.h |
| --- | --- |
| Hardware | `BOARD_BTT_SKR_V1_4`, normales LPC1768-Board, MPCNC Primo; `EXTRUDERS 0`. |
| Kommunikation | USB `SERIAL_PORT -1`; TFT `SERIAL_PORT_2 0`, beide 115200 Baud (`BAUDRATE_2` erbt). UART0 TX/RX P0_02/P0_03. |
| Antriebe | X/X2/Y/Y2/Z jeweils TMC2209 im UART-Modus. X2 automatisch E0-Sockel, Y2 E1-Sockel; STEP/DIR/ENABLE-Pins unverändert. |
| Treiberparameter | 900 mA RMS für alle fünf Motoren, 16 Mikroschritte, Interpolation, Rsense 0.11 Ω, 12-V-Chopper-Timing, spreadCycle; stealthChop und Hybridumschaltung aus. X2/Y2 erben die korrekten X/Y-Werte. Inaktive E0-Vorgabe ebenfalls 900 mA, E1 erbt sie. |
| Motor-/Endstoprichtung | XYZ DIR false/true/false; X2/Y2 gegenläufig. X/Y-Dualendstops, Zusatzpins E0_DIAG/P1_26 und E1_DIAG/P1_25, Korrekturen jeweils 0; Pullups und HIGH-Auslösepegel erhalten. Kein Sensorless Homing. |
| Kalibrierung XYZ | 100.42 / 100.62 / 408.16 Schritte/mm. |
| Bewegung XYZ | Limits 50 / 50 / 8 mm/s, MaxAccel 200 / 200 / 50 mm/s². `DEFAULT_ACCELERATION 150` bleibt definiert, aber ohne E-Schritte verwenden G0/G1/G2/G3 wie zuvor die Fahrtbeschleunigung 200 mm/s², zusätzlich achsweise begrenzt. G0 2700 mm/min variabel; normaler Startvorschub nach MCU-Neustart explizit wieder 1500 mm/min. |
| Geometrie | 830 × 580 × 200 mm, Minima 0. Min-Softwaregrenze X/Y aktiv, Z-Min wie zuvor aus (negative Z-Koordinaten möglich); XYZ-Maxgrenzen aktiv. |
| Homing / Handbetrieb | XYZ zu Min, 3000/3000/240 mm/min; Bump 5/5/2 mm, Divisoren 2/2/4. Einzelachs-Homingmenü, feiner Handweg 0.025 mm; manuell 3000/3000/240 mm/min. |
| Motorhalten | Timeout 1200 s für X/Y; Z nicht zeitgesteuert abschalten. `HOLD_MULTIPLIER 0.5` erhalten (nominal ca. 450 mA RMS Standstrom). |
| Bewegungsplanung | Junction Deviation 0.013 und Behandlung kleiner Segmente erhalten, Classic Jerk aus; G2/G3 aktiv, Kreisminimum 24, Max-Segmentlänge 1 mm, Korrekturintervall 25, kein Mindestlängenverlust bei kleinen Kreisen. |
| EEPROM / SD / LCD | EEPROM einschließlich AutoInit und M503, Flash-Emulation wie bisher; SD aktiv, RepRap FullGraphic für TFT-Marlin-Emulation, Bootscreen-Dauer wieder 4000 ms. |
| Tatsächliche Hardware ohne Temperaturpfad | Nutzer bestätigt: kein Heizbett und kein Temperatursensor angeschlossen. Daher jetzt `TEMP_SENSOR_BED 0`; kein Temperaturmess-/Heizbettpfad wirksam. Altes `TEMP_SENSOR_0 1` wird bei `EXTRUDERS 0` intern entfernt. Der vorherige Report hatte nur den Alt-Konfigurationswert 1 erhalten; das war kein Nachweis vorhandener Hardware. |

Wichtig für Z: Der Nutzer hat inzwischen `SD_FINISHED_RELEASECOMMAND "M84XY"` gesetzt; normales SD-Jobende gibt damit X/Y frei und hält Z weiter bestromt. `DISABLE_IDLE_Z` bleibt aus. Auf ausdrücklichen Nutzerwunsch ist jetzt auch `EVENT_GCODE_SD_ABORT` deaktiviert: Ein SD-Abbruch stoppt die laufende Bewegung und leert die reguläre Befehlswarteschlange, ohne selbst anschließendes X/Y-Homing oder eine Parkbewegung anzufordern. Der Abbruch gibt Z nicht ausdrücklich frei. Explizite M18/M84-, Notfall- oder Stromabschaltungen bleiben unabhängig davon möglich. Diese beiden CNC-Anpassungen weichen bewusst vom ursprünglichen Marlin-Verhalten ab.

## Nachtrag: SD-Abbruch ohne automatische Bewegung

`EVENT_GCODE_SD_ABORT "G28XY"` ist in Configuration_adv.h auskommentiert. Begründung: Der Fräser kann beim Abbruch noch im Werkstück stehen; automatisches horizontales Homing wäre deshalb unerwünscht. Keine automatische Z-Hub-/Parkfahrt als Ersatz eingeführt.

Quellcodeprüfung: `Marlin/src/MarlinCore.cpp:409` bricht das Lesen der SD-Datei ab, leert `queue`, ruft `motion.quickstop_stepper()` auf und beendet den Jobtimer. Die anschließende Hook-Injektion ist mit `#ifdef EVENT_GCODE_SD_ABORT` geschützt und entfällt nun vollständig. Vorhandene Abschaltung von Heizern/Lüftern bzw. einer konfigurierten Cuttersteuerung bleibt unverändert. Kein Eingriff in Sicherheits-/Stopproutinen erforderlich. Die aktuelle Maschine besitzt keine konfigurierte Firmware-Spindelsteuerung; ein extern bedienter Fräsmotor wird dadurch nicht gesteuert.

Der SD-Abbruch über M524 nutzt diesen Pfad bei laufendem Marlin-SD-Job. Weitere aktive Park-/Homing-Abbruchoptionen wurden unabhängig ausgeschlossen. Generische bereits injizierte Befehle, TFT-eigene Abbruchskripte oder später gesendete externe Befehle sind von der Hook-Deaktivierung unabhängig. Der abschließende LPC1768-Build ist erfolgreich (Lauf 7); praktische Hardwareprüfung nicht durchgeführt.

## Umbenennungen und funktionale Alternativen

| Alt | Entsprechung / Entscheidung |
| --- | --- |
| `X/Y_DUAL_STEPPER_DRIVERS` | Entfernt; `X2/Y2_DRIVER_TYPE` aktiviert die zusätzlichen Motoren automatisch. |
| `INVERT_X2/Y2_VS_*_DIR true` | Jetzt Enable-Flags ohne Wert. |
| `X2/Y2_USE_ENDSTOP _E0DIAG_/_E1DIAG_` | Symbolische `X2/Y2_STOP_PIN E0/E1_DIAG_PIN`. |
| `DEFAULT_STEPPER_DEACTIVE_TIME` | `DEFAULT_STEPPER_TIMEOUT_SEC 1200`. |
| `DISABLE_INACTIVE_X/Y true`, `...Z false` | `DISABLE_IDLE_X/Y` aktiv, `DISABLE_IDLE_Z` deaktiviert. Alte boolesche `DISABLE_X/Y/Z false` entsprechen deaktivierten neuen Flags. |
| `*_ENDSTOP_INVERTING false`, `USE_*MIN_PLUG` | `*_ENDSTOP_HIT_STATE HIGH`; Pinwahl aus Board/Homing-Richtung. |
| `NUM_Z_STEPPER_DRIVERS 1`, `INVERT_*_STEP_PIN false` | Keine Z2–Z4-Treiber; neue `STEP_STATE_* HIGH` entsprechen alten Pulsen. |
| `MINIMUM_STEPPER_PULSE` (µs) | Neue ns-Definition `MINIMUM_STEPPER_PULSE_NS`; offizielle TMC-Vorgabe 100 ns statt altem 0-µs-Minimum, DIR-Vor-/Nachlauf 100 statt 60 ns. Sichere neue Treiberzeiten beibehalten, maximale Schrittrate unverändert. |
| XYZE-Arrays | Kalibrierung, Geschwindigkeiten, Beschleunigungen, Relativmodi und manuelle Vorschübe auf XYZ gekürzt. Alte E-Werte 96 Steps/mm, 25 mm/s, 800 mm/s² sind bei null Extrudern wirkungslos; alle XYZ-Werte erhalten. |
| `HOMING_FEEDRATE_XY/Z`, `SHORT_MANUAL_Z_MOVE` | `HOMING_FEEDRATE_MM_M` und `FINE_MANUAL_MOVE`. |
| `MM_PER_ARC_SEGMENT 1`, `MIN_ARC_SEGMENTS 24` | `MAX_ARC_SEGMENT_MM 1`, `MIN_CIRCLE_SEGMENTS 24`, `MIN_ARC_SEGMENT_MM 0.0`. Null verhindert den Verlust der nominellen 24er-Auflösung durch die neue 0.1-mm-Untergrenze. Frühere Aussage „Kreis R=0.1 mm behält 24“ präzisiert: alt gilt das nur für CCW; der alte CW-Richtungsfehler wird mit der offiziellen neuen Implementierung korrigiert (siehe Bewegungsprüfung). Die 1-mm-Grenze bezieht sich auf nominelle XY-Bogenabschnitte, nicht auf garantierte 3D-Sehnenlänge oder Fräsgenauigkeit. |
| `MINIMUM_PLANNER_SPEED 0.05` | Entfernt und vom neuen Release verboten. Neuer Planner berechnet die minimale Übergangsgeschwindigkeit aus Beschleunigung und Schrittauflösung (`v² = 0.5 * acceleration / steps_per_mm`, auf Nominaltempo begrenzt); keine Rückportierung des alten Planners. |
| `SQUARE_WAVE_STEPPING` aus | Neues `EDGE_STEPPING` ebenfalls aus; vorgesehene Bestätigung `NO_EDGE_STEPPING_WARNING` erhält einflankige STEP-Pulse. Keine thermische Schutz-/Endstop-/Notfallfunktion entfernt. |

## Individuelle Quellcode- und Buildänderungen

| Datei / alter Delta | Umsetzung |
| --- | --- |
| `src/lcd/dogm/status_screen_DOGM.cpp`: Heizbett-Status ohne Hotend | In 2.1.3 bereits korrekt durch `ANY(DO_DRAW_BED, DO_DRAW_HOTENDS)` vor `STATUS_HEATERS_BOT`; keine doppelte Änderung. |
| `src/lcd/menu/menu_temperature.cpp`: zwei Hotend-Guards | `do_preheat_end_m()` bereits upstream geschützt; verbleibenden eigenen `HAS_TEMP_HOTEND && HOTENDS == 1`-Guard am neuen Vorheiz-Untermenü übernommen. |
| `src/pins/stm32f4/pins_RUMBA32_common.h` | Zusätzlichen Import-Delta `NEOPIXEL_PIN PB4` auf ausdrücklichen Nutzerwunsch wieder entfernt, da ausschließlich SKR1.4 verwendet wird. Header wieder bytegleich zum offiziellen Release 2.1.3; keine individuelle RUMBA32-Anpassung verbleibt. Für den SKR1.4-Build ohne Wirkung. |
| `platformio.ini` | `default_envs = LPC1768`. Alte explizite Temperaturmenü-/M145-Sourcefilter werden von `ini/features.ini` über `HAS_MENU_TEMPERATURE` und `HAS_PREHEAT` korrekt ersetzt; keine alten Builddateien kopiert. Funktionslosen RUMBA-Kommentartippfehler ausgelassen. |
| `.gitignore` | `.history/` ergänzt. |

## TFT35 V3.0 / Firmware 3.0.28.x

Nach Korrektur der Hardware sind **19 der 20 angefragten Einstellungen effektiv aktiv**. Einzige sachlich begründete Ausnahme ist `AUTO_REPORT_TEMPERATURES`, das Marlin ohne Sensor automatisch entfernt. Die frühere 20/20-Angabe bezog sich auf den übernommenen, tatsächlich nicht vorhandenen Bett-Sensor und ist damit überholt. Referenz: [BTT Marlin Dependencies](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware#marlin-dependencies), geprüft am 2026-12-07.

| Gruppe | Aktivierte / erhaltene Optionen und Abhängigkeiten |
| --- | --- |
| Persistenz / Feinbewegung | `EEPROM_SETTINGS`, `BABYSTEPPING`. Nur reguläres Z-Babystepping, keine Probe-/Hotend-Offsets, kein XY, kein Babystepping ohne Homing; Babystepping selbst umgeht Endstops gemäß Marlin-Funktion. |
| Berichte | `AUTO_REPORT_POSITION`, `EXTENDED_CAPABILITIES_REPORT`, `M115_GEOMETRY_REPORT`, `M114_DETAIL`, `REPORT_FAN_CHANGE`. Neuer übergeordneter `CAPABILITIES_REPORT` ebenfalls aktiv. |
| Medien | `SDSUPPORT`, `LONG_FILENAME_HOST_SUPPORT`, `AUTO_REPORT_SD_STATUS`, `SDCARD_CONNECTION ONBOARD`. Bewusst angefragter Wechsel vom alten impliziten LCD-Slot zum SKR-Slot; ONBOARD-SPI kollidiert nicht mit EXP-/ST7920-Anschluss. |
| Host-Dialog | `EMERGENCY_PARSER`, `SERIAL_FLOAT_PRECISION 4`, `HOST_ACTION_COMMANDS`, `HOST_PROMPT_SUPPORT`, `HOST_STATUS_NOTIFICATIONS`. Emergency Parser wird auf USB-CDC und UART0 unterstützt; kein Advanced Pause als Abhängigkeit nötig. |
| Fortschritt / Datenfluss | `SET_PROGRESS_MANUALLY`, `M73_REPORT`, `ADVANCED_OK`. Prozent und Restzeit aktiv; neue Beschränkung `M73_REPORT_SD_ONLY` deaktiviert, damit TFT-gestreamte Jobs ebenfalls Reports bekommen. |

`AUTO_REPORT_TEMPERATURES` ist für die vorhandene CNC-Hardware nicht anwendbar; der begründete Fallback steht im folgenden Nachtrag. Keine unnötigen Filamentwechsel-, Extruder- oder Bed-Leveling-Funktionen aktiviert: `ADVANCED_PAUSE_FEATURE`, `FILAMENT_LOAD_UNLOAD_GCODES`, Runout, alle Leveling-/Probeverfahren aus. Auch zuvor deaktivierte `G38_PROBE_TARGET`, `CNC_COORDINATE_SYSTEMS`, `CNC_WORKSPACE_PLANES`, `GCODE_MOTION_MODES` und Spindel-/Lasersteuerung bleiben aus. Keine Änderungen an TFT-Binärdatei, Icons, Theme oder Touch-UI; bestehende TFT-Firmware bleibt unangetastet.

## Nachtrag: TFT-Kommunikation ohne Temperatursensor

**Ergebnis: `TEMP_SENSOR_BED 0` ist für diese MPCNC richtig. Die TFT-Verbindung benötigt keinen echten oder simulierten Temperatursensor und kein M155.** Die BTT-Abhängigkeitsliste ist eine Vorgabe für den vollen Funktionsumfang einschließlich Temperaturanzeige; die Firmware selbst implementiert einen Betrieb ohne Temperatur-Autoreport.

- `Marlin/src/inc/Conditionals-5-post.h:2796` entfernt `AUTO_REPORT_TEMPERATURES`, wenn `HAS_TEMP_SENSOR` fehlt. Frischer Präprozessordump bestätigt: keine Hotends, kein Heizbett, kein Temperatursensor, kein Temperaturmenü/Preheat und kein Temperatur-Autoreport. `AUTO_REPORT_POSITION`, SD-Reports, Capabilities und Watchdog bleiben aktiv. Die Definition in Configuration_adv.h darf bestehen bleiben; sie ist in dieser Konfiguration wirkungslos. Kein Konditionalcode wird umgangen.
- `Marlin/src/gcode/host/M115.cpp:164` meldet folgerichtig `Cap:AUTOREPORT_TEMP:0`; M155 ist dann nicht verfügbar.
- `Marlin/src/gcode/temp/M105.cpp:45` besitzt ausdrücklich den sensorlosen Verbindungs-Fallback: **`M105` → `ok T:0`**. Das ist eine offizielle Protokollantwort, keine aktivierte Messung/Heizung. Ohne T-Parameter ist sie auch bei `EXTRUDERS 0` erreichbar; `motion.extruder` ist dann konstant 0. `M105 T0` wäre dagegen ungültig und darf nicht als sensorloser Verbindungstest benutzt werden.
- TFT **28.x** direkt nachgewiesen am offiziellen Version-28-Commit [`ebb1ddb764`](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/commit/ebb1ddb764282fb70445743c649a10e2021af507) (`platformio.ini:82`, SOFTWARE_VERSION=28.x): [`Mainboard_AckHandler.c:389`](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/ebb1ddb764282fb70445743c649a10e2021af507/TFT/src/User/API/Mainboard_AckHandler.c#L389) akzeptiert ausdrücklich `T:0` für Marlin mit null Extrudern und setzt verbunden=true. Derselbe Parser speichert bei Zeile 1308 die Capability `AUTOREPORT_TEMP:0` und sendet M155 nur bei positiver Capability. [`Temperature.c:256`](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/ebb1ddb764282fb70445743c649a10e2021af507/TFT/src/User/API/Temperature.c#L256) verwendet andernfalls regelmäßig **`M105` ohne T0**; `ok T:0` wird normal bestätigt. Beide Dateien sind mit dem geprüften aktuellen Master `3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a` identisch.
- Bereits gespeicherte TFT-Maschineneinstellungen können noch Heizerkacheln anzeigen; daraus folgt keine Sensorpflicht für die Kommunikation. Die vorhandene Oberfläche wurde wie gewünscht nicht verändert. Der generische Dateiname 3.0.28.x identifiziert kein eindeutiges installiertes Binärabbild; die Untersuchung belegt den offiziellen Quellstand, keinen Hardwarelauf. Das gilt auch für das unverändert weiter funktionierende TFT-Marlin-Emulationsdisplay, das keine UART-Temperaturabfrage für seine Verbindung nutzt.
- Es wird kein Thermistor, Dummy-Sensor oder Heizbett vorgetäuscht. TFT-Binärdatei, Icons, Theme und UI bleiben unverändert; die Marlin-Änderung dieses Temperaturnachtrags war ausschließlich die bereits vom Nutzer gesetzte `TEMP_SENSOR_BED 0`. Mechanik, Treiber und Z-Halteverhalten bleiben unangetastet.

Die frühere Sensor-Abhängigkeit war nur für **Temperatur-Autoreports** richtig, nicht für die allgemeine TFT-Kommunikation. Ein Hardwaretest der konkreten aufgespielten 3.0.28.x-Unterversion wurde nicht durchgeführt.

## Nachprüfung: Planner, Kreisbogeninterpolation und G0

Verglichen wurden die tatsächlich eingesetzten Quellen: alter MPCNC-HEAD `3c709e5362639fe62d9b87c52dbf62c9b317f489` (2.0.6.1) gegen `5e6a24132f` plus unten genannter Konfigurationskorrektur. Planner, G0/G1- und G2/G3-Quellen bleiben bytegleich zum offiziellen Release 2.1.3. **Gleiche Kalibrierung bedeutet keine identischen Geschwindigkeitsprofile oder identische Bogensegmentierung.**

### Vorschub und unveränderte Achslimits

**Gefunden und korrigiert:** Der allgemeine Startvorschub nach MCU-Neustart war alt fest 1500 mm/min, neu ohne Vorgabe 4000 mm/min (`module/motion.cpp:167–170`). Deshalb jetzt ausdrücklich `DEFAULT_FEEDRATE_MM_M 1500` in Configuration_adv.h. Andernfalls hätte ein erstes G1/G2/G3 ohne F schneller fahren können, z.B. reine X-Fahrt auf dem neuen 50-mm/s-Achslimit statt alt 25 mm/s. Dies ist die einzige Firmware-Konfigurationsänderung dieser Nachprüfung.

- Separater G0-Speicher bleibt in beiden Versionen initial 2700 mm/min (=45 mm/s); `G0 F...` ändert nur diesen Speicher. G1/G2/G3 teilen den normalen F-Speicher. Beispiel reine Zustandsfolge `G1 F600; G0; G0 F1800; G1; G0`: ausgewählte F-Werte 600/2700/1800/600/1800 mm/min, alt und neu identisch. Ohne Achskoordinaten erzeugt diese Beispielsequenz selbst keine Fahrt.
- M220 skaliert weiterhin auch G0. Die F-Speicher sind RAM-Zustand, nicht EEPROM: MCU-Neustart normal1500/G02700/M220100%; M500/M501/M502 speichern bzw. initialisieren diese Vorschubvariablen nicht. GCODE_MOTION_MODES bleibt aus; keine neu aktivierte Interpretation alleinstehender X-/F-Zeilen. Homing nutzt unverändert eigene 50/50/4 mm/s, unabhängig vom G0-Speicher.
- F bleibt koordinierter Bahnvorschub. Bei F2700 und M220=100% sind die theoretischen Achsenobergrenzen unverändert: nur X oder XY-Diagonale 45 mm/s Bahntempo, nur Z 8 mm/s, gleichmäßige XZ-Diagonale 11.314 mm/s. Beschleunigung, Bremsung, JD und SLOWDOWN können weiter reduzieren; dies sind keine gemessenen Geschwindigkeiten.
- Ohne E-Schritte verwenden **auch G1/G2/G3 wie zuvor travel_acceleration=200 mm/s²**; DEFAULT_ACCELERATION150 ist hier nicht die aktive Basis. Begrenzung je Achse X200/Y200/Z50 mm/s², Geschwindigkeiten X50/Y50/Z8 mm/s, Schrittauflösung und Richtungen bleiben erhalten. Tatsächliche EEPROM-/M-Code-Werte können diese Defaults überschreiben.

### Planner: Auswirkungen trotz gleicher Grenzwerte

- Lange Geraden behalten ihre gewünschte Reisegeschwindigkeit. Für ausreichend lange rechtwinklige XY-Schenkel bleibt bei a200 und JD0.013 die geometrische Junction-Grenze ca. **2.5054 mm/s**. JD begrenzt die Geschwindigkeit an einer G1-Ecke; daraus folgt kein geometrisch eingefügter Rundungsbogen.
- Alt plante mit MINIMUM_PLANNER_SPEED0.05, setzte im Trapezgenerator aber Start-/Endrate mindestens auf **120 Schritte/s**. Auf dem LPC1768 entspricht das X1.195/Y1.193/Z0.294 mm/s. Neu gilt `v_min²=min(0.5*a/steps_per_mm,nominal_speed²)` und der 32-Bit-LPC-Timerboden ist nur1 Schritt/s. Bei normalen schnellen reinen Achsfahrten ergeben sich gerundet ca.100/100/101 Schritte/s, entsprechend X0.996/Y0.994/Z0.247 mm/s. Ein Vergleich „alt real0.05 gegen neu1“ wäre falsch. Dies sind erste/letzte Schrittintervalle, keine Weiterfahrt nach Bewegungsende.
- Trapezrundung und Lookahead sind geändert: alt Bremsweg FLOOR, neu CEIL; z.B. isolierte X-Fahrt100 mm bei45 mm/s, a200: Bremsbeginn alt Schritt9534, neu9533 (ca.0.010 mm früher). Der neue Planner übernimmt außerdem bereits laufende Blockgeschwindigkeiten anders. Gesamtfahrzeiten lassen sich aus diesen lokalen Formeln nicht gleichsetzen.
- **Kurze G1-Segmente können weniger abbremsen:** JD_HANDLE_SMALL_SEGMENTS ist weiter aktiv, aber seine Winkelapproximation ist geändert. Bei 10 X-Schritten (0.09958 mm), a200 und gewünschtem F2700 liefert die lokale Junction-Begrenzung für gerade Fortsetzung alt24.623, neu bis45 mm/s; bei1° Richtungsänderung alt24.176, neu33.804 mm/s. Nur lokale Obergrenzen bei ausreichend vorausgeplantem Weg, keine zugesagten Geschwindigkeiten eines ganzen Kurzsegment-Streams.
- Puffer16, SLOWDOWN mit Divisor2/20 ms und MIN_STEPS_PER_SEGMENT6 sind unverändert. Bei nur2–7 nichtbusy Blöcken kann SLOWDOWN winzige Segmente weiterhin stark drosseln. Unter sechs Schrittereignissen werden Ziele verworfen bzw. ihre Differenz im nächsten akzeptierten Ziel aufgeholt; reine6 Schritte entsprechen ca.X0.05975/Y0.05963/Z0.01470 mm. Tatsächlicher Befehlsnachschub bleibt wesentlich.
- Echte G2/G3 übergeben neu Radius- und Restbogen-Hints: innere Übergänge verwenden `v²≤a_junction*R`, und die Queue darf mit sicherer Geschwindigkeit in den bekannten Restbogen weiterlaufen. Bei XY,a200,F45 begrenzen R1/R10 theoretisch auf14.142/44.721 mm/s; alte idealisierte JD-Segmentformeln ca.14.308/44.979. Das kann einzelne Kurven etwas stärker begrenzen und zugleich unnötiges Abbremsen beim Nachladen vermindern. Keine pauschale Geschwindigkeitssteigerung/-senkung aller Jobs ableitbar.

### G2/G3: numerisch bestätigte Geometrieunterschiede

54 Fälle je Version mit den **unverändert extrahierten echten plan_arc()-Funktionen** auf dem Host ausgeführt; nur Hardware, Planner-Schnittstelle und Datentypen sind Stubs. Folgende Zahlen zählen erzeugte `buffer_line()`-Ziele und nominale XY-Polylinien, **keine garantierten ausgeführten Motorsegmente oder gemessenen Fräsabweichungen**. Float-/libm-Rundung kann auf ARM in letzten Bits abweichen; der volle Planner/Stepper ist nicht simuliert.

| Fall | Generatorziele alt → neu | Praktische Änderung |
| --- | ---: | --- |
| Vollkreis CW R0.1 mm | 1 → 24 | Alter Richtungsfehler: nur identisches Endziel, also kein XY-Kreisweg; neu echte nominelle Kreisfahrt. Unterhalb6 Schritt-Ereignissen kann der reale Planner Ziele zusammenfassen. |
| Vollkreis CW R1 mm | 6 → 24 | Nominaler maximaler radialer Polylinienfehler ca.0.262 → 0.0128 mm. |
| Vollkreis CCW R1 mm | 24 → 24 | Nominale erzeugte XY-Ziele unverändert. |
| Viertelkreis CW R1 mm | 18 → 6 | Alter komplementärer CCW-Mindestwinkel entfällt; nominaler Radialfehler ca.0.0010 → 0.0094 mm, also hier gröber als früher. |
| Vollkreis R5 / CCW R100 mm | 31→32 / 628→629 | Nominale XY-Bogenabschnitte halten die1-mm-Sollgrenze strenger ein. |
| CCW-Helix R5, ΔZ100 mm | 104 → 32 | Neue Aufteilung nur nach XY-Bogenlänge; Z je nominalem Abschnitt ca.0.962→3.125 mm, XY-Polylinienfehler ca.0.00235→0.0312 mm. Gleiches Endziel. |
| CCW-Helix R10, ΔZ−5 mm | 63 → 63 | Flache Helix: gleiche XY-Ziele, Z-Zwischenwerte nur anders gerundet. |

Der alte Code berechnete sein Mindestsegmentmaß vor der CW-Richtungsumkehr; nur CCW hatte zuverlässig24/Kreis. Neu ist die Aufteilung richtungssymmetrisch. Beide behalten die Kleinwinkelnäherung mit Korrekturintervall25; **24 Segmente/1 mm sind keine Maßtoleranzgarantie**. Beispielsweise beträgt der nominale Radialfehler im neuen R4-Vollkreis trotz26 Zielen ca.0.042 mm. Kein zusätzliches Auflösungstuning durchgeführt.

MIN_ARC_SEGMENT_MM0 bleibt zulässig: Der Zweig mit Division durch MIN wird bei gültigen endlichen Bögen und nichtnegativer Segmentlänge nicht ausgeführt. In den54 Proben keine Invalid-/Zero-Division-/Overflow-Ausnahme. Neue Mikrobögen können zusätzliche unterhalb der Maschinenauflösung liegende Ziele erzeugen; keine Garantie für beliebige NaN/Inf-/Überlaufeingaben. Neu gelten XY-Endpunkte innerhalb1 nm je Achse als gleich; extrem nahe, noch als Float verschiedene Endpunkte können daher statt eines winzigen Teilwegs einen Vollkreis ergeben. Das liegt weit unter der Schrittauflösung, ist aber eine geänderte numerische Eingabegrenze.

I/J bleiben relativ zum Bogenstart, normale Endkoordinaten und F-Einheit bleiben erhalten. Bei Helices ist F weiterhin räumlicher XYZ-Bahnvorschub, nicht nur XY-Vorschub. Z bleibt auf8 mm/s begrenzt; Radius-/Restbogen-Hints verwenden trotzdem XY-Größen und können steile Helices konservativer begrenzen. CNC_WORKSPACE_PLANES und P-Kreise bleiben aus.

**Offene offizielle Verhaltensgrenze bei Endzielen außerhalb der Softwaregrenzen:** Beide Generatoren clippen die an den Planner übergebenen Ziele; neu speichert motion.position anschließend aber das ungeclippte Sollziel. Beispiel mit aktivem/gehomtem Y-Max580: Start(830,575,20), CCW/I−10/J0 nach(820,585,20) → letzter Plannerpunkt beiderseits(820,580,20); logischer Endstand alt(820,580,20), neu(820,585,20). Ein folgendes relatives G1 Y−1 kann deshalb anders ausfallen. Source- und Stubprobe bestätigt; kein vollständiger Parser-/Hardwarelauf. Dieses Verhalten wurde nicht durch einen Eingriff in den offiziellen Bogen-Code verändert. Für innerhalb der Grenzen verbleibende Endziele tritt diese Differenz nicht auf.

### Validierung und Aussagegrenzen

Finale ELF zusätzlich geprüft: initiale Datenwerte `Motion::feedrate_mm_s`=25 mm/s (1500 mm/min) und `fast_move_feedrate`=45 mm/s (2700 mm/min) sind im erzeugten Firmwareabbild enthalten. Abschlussvergleich: Original-Worktree, Ziel-HEAD/Index und Tags unverändert; nur Configuration_adv.h und dieser Report geändert.

Quellbelege: `module/motion.cpp:167`, `gcode/motion/G0_G1.cpp:44–106`, `module/planner.cpp:815–881,2211–2228,2366,2473–2475,2545–2668`, `gcode/motion/G2_G3.cpp:82–122,235–397`. Details/Formelprogramme/CSV unter `/tmp/mpcnc-migration-audit/`: `motion-{planner,arc,g0}-review.md`, `planner-numbers.cpp`, `make_arc_probe.py`, `arc-probe-{old,new}.cpp/.csv`. Nachträge oben korrigieren die frühere pauschale Gleichsetzung alter/neuer CW-Segmentierung. Mechanische Genauigkeit, Schrittverluste, ISR-/TFT-Streaminglast und reale Jobdauer bleiben ohne Hardwaretest ungeprüft.

## Build und Prüfung

Befehl im neuen Worktree:

```sh
/home/sabur/.platformio/penv/bin/platformio run -e LPC1768
```

PlatformIO 6.2.0; LPC-Plattform 0.1.3, Framework Arduino LPC176x 0.2.9 (Release-Pin `ab41696b64`), ARM GCC 10.3.1, TMCStepper 0.8.10, U8glib-HAL 0.5.5, Servo 1.0.0. Abhängigkeiten installiert; neue offizielle Buildinfrastruktur beibehalten.

| Lauf | Ergebnis / behobene Ursache |
| --- | --- |
| 1 | Neue Empfehlung `EDGE_STEPPING` blockiert per `#error`; vorgesehene Bestätigung für den bewahrten Single-Edge-Modus ergänzt. |
| 2 | Strikter `AXIS_RELATIVE_MODES`-Längencheck: ungenutzten E-Eintrag entfernt, XYZ weiter absolut. |
| 3 | Strikter `MANUAL_FEEDRATE`-Längencheck: ungenutzten E-Eintrag entfernt, XYZ-Vorschübe unverändert. |
| 4 | **SUCCESS**, 76.220 s; Flash 149808/475136 Byte (31.5%), RAM 13968/32736 Byte (42.7%). |
| 5 | **SUCCESS**, 55.563 s nach Kreisbogenkorrektur; Flash 149800/475136 Byte (31.5%), RAM 13968/32736 Byte (42.7%); vor Entfernung des Bett-Sensors. |
| 6 | **SUCCESS**, 71.179 s mit `TEMP_SENSOR_BED 0`; Flash **142416/475136 Byte (30.0%)**, RAM **12224/32736 Byte (37.3%)**. Keine zusätzlichen Softwarekorrekturen erforderlich. |
| 7 | **SUCCESS**, 74.15 s ohne SD-Abbruch-Homing; Flash **142160/475136 Byte**, RAM **12224/32736 Byte**. |
| 8 | **SUCCESS**, erneuter Clean-Build des Nutzer-Stands `5e6a24132f`, 81.896 s; Flash 142160 Byte, RAM 12224 Byte. |
| 9 | **SUCCESS**, 75.230 s nach Wiederherstellung `DEFAULT_FEEDRATE_MM_M 1500`; Flash **142160/475136 Byte (29.9%)**, RAM **12224/32736 Byte (37.3%)**. |

Alte und neue effektive Makros und Pinzuordnung separat präprozessiert; alle eigenen wirksamen Werte und fehlende Extruder-/Leveling-Funktionen unabhängig geprüft. Sensorloser Nachtrag: 19/20 TFT-Einstellungen wirksam, Temperatur-Autoreport entfällt begründet; alle übrigen TFT-Einstellungen erhalten. Alle 25 Motor-/Endstop-/UART-Pins identisch. Vollständiges Kompilieren/Linken inklusive EEPROM, G2/G3, Babystepping, Hostdialog und SD erfolgreich. M145/Preheat/Temperaturmenü werden ohne Heizer nicht mehr benötigt und regulär ausgefiltert. `git diff --check` erfolgreich. Kein Hardware-/Laufzeittest durchgeführt.

Bewusst sichtbare Restwarnungen: erwartete automatische Motorzuweisung X2→E0 / Y2→E1; physische TMC-DIAG-Pins bei mechanischen Endstops; bestehendes `REINIT_NOISY_LCD` vermutlich unnötig; offizielles C-Buildflag `-Wno-volatile`. Keine Hardwarezustände durch Warnungsunterdrückung behauptet.

## Offene Punkte und Abschlussstatus

- Keine offenen Buildfehler. Verbleibende offizielle Verhaltensänderungen von Planner/Kreisbögen und der Grenzfall geclippter Bogen-Endziele sind oben dokumentiert; eine vollständige Bewegungsidentität wird nicht behauptet. Bei Abschluss der initialen Migration wurden Original-HEAD, Branch, Indexbaum, Dateistatus und sämtliche Tags gegen Ausgangssnapshot unverändert bestätigt. Die sensorlose Marlin-Konfiguration und SD-Endfreigabe M84XY stammen vom Nutzer. Auf Nutzerwunsch zusätzliche RUMBA32-Pindefinition entfernt (Headergleichheit mit 2.1.3 bestätigt) und danach automatisches SD-Abbruch-Homing deaktiviert; Report entsprechend aktualisiert. Danach Bewegungsprüfung und expliziter normaler Startvorschub1500 ergänzt. Clean-Build, finaler Build und `git diff --check` erfolgreich; aktuelle Änderungen nur an Configuration_adv.h und diesem Report, uncommittet. Keine weiteren Commits, kein Staging/Push/Flash.
- Physische Verdrahtung nicht aus dem Repository prüfbar: mechanische Endstops benötigen isolierte/entfernte TMC-DIAG-Verbindung. Die Meldung bleibt sichtbar, `DIAG_PINS_REMOVED` wird nicht unbelegt gesetzt.
- Neuer EEPROM-Datensatz ist nicht binär kompatibel. Alle im Repo vorhandenen Kalibrierungswerte sind übertragen; zusätzliche nur im Maschinen-EEPROM gespeicherte M92/M666/M906 usw. sind nicht zugänglich. Vor späterer Inbetriebnahme vorhandene Laufzeitwerte sichern/abgleichen; AutoInit kann beim Versionswechsel neue Defaults speichern. Es wurde kein EEPROM beschrieben.
- Z bleibt durch das vom Nutzer gesetzte SD-Ende-M84XY bestromt; SD-Abbruch löst keine automatische Fahrt mehr aus. Offizielle Änderungen von Planner/Bogenalgorithmus sind oben ausdrücklich dokumentiert.
- Buildlogs und Detailaudits: `/tmp/mpcnc-migration-audit/`; Report enthält die relevanten Ergebnisse auch unabhängig davon. Die Firmware liegt nach erfolgreichem Build unter `.pio/build/LPC1768/firmware.bin` im neuen Worktree.

Finale sensorlose Binärdatei ohne SD-Abbruch-Homing, mit normalem Startvorschub 1500 und G0-Startvorschub 2700 mm/min: `.pio/build/LPC1768/firmware.bin`, 142160 Byte, SHA256 `8cf95853334e3bca9d2d0e0a38b5e6cd4e14639bc4a5a24f0b0714b65adb19f3`. Buildlog: `.pio/build/LPC1768/migration-build.log`.
