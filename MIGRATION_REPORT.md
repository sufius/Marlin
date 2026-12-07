# MPCNC → offizielles Marlin 2.1.3

Stand: 2026-12-07. Migration abgeschlossen; abschließender PlatformIO-Build erfolgreich.

## Basis und Schutz des Ausgangsstands

- Quelle: `/home/sabur/Marlin`, `bugfix-2.1.x`, HEAD `3c709e5362639fe62d9b87c52dbf62c9b317f489`, anfangs sauber.
- Ziel: `/home/sabur/Marlin-mpcnc-2.1.3`, neuer Branch `mpcnc-2.1.3`, direkt auf offiziellem Tag `2.1.3` = `1f3bcf236341b088251353026ab3757dd101e4d4`. Tag-Hash mit `git ls-remote upstream refs/tags/2.1.3` bestätigt.
- Keine alten Konfigurationsdateien kopiert: einzelne Definitionen auf den neuen Release-Dateien angepasst. Sämtliche Änderungen bleiben ungestagt/uncommittet; kein Push, kein Flash, keine Tags überschrieben.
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
| Bewegung XYZ | Limits 50 / 50 / 8 mm/s, MaxAccel 200 / 200 / 50 mm/s²; Normalbeschleunigung 150, Fahrtbeschleunigung 200 mm/s². G0 2700 mm/min und `VARIABLE_G0_FEEDRATE` aktiv. |
| Geometrie | 830 × 580 × 200 mm, Minima 0. Min-Softwaregrenze X/Y aktiv, Z-Min wie zuvor aus (negative Z-Koordinaten möglich); XYZ-Maxgrenzen aktiv. |
| Homing / Handbetrieb | XYZ zu Min, 3000/3000/240 mm/min; Bump 5/5/2 mm, Divisoren 2/2/4. Einzelachs-Homingmenü, feiner Handweg 0.025 mm; manuell 3000/3000/240 mm/min. |
| Motorhalten | Timeout 1200 s für X/Y; Z nicht zeitgesteuert abschalten. `HOLD_MULTIPLIER 0.5` erhalten (nominal ca. 450 mA RMS Standstrom). |
| Bewegungsplanung | Junction Deviation 0.013 und Behandlung kleiner Segmente erhalten, Classic Jerk aus; G2/G3 aktiv, Kreisminimum 24, Max-Segmentlänge 1 mm, Korrekturintervall 25, kein Mindestlängenverlust bei kleinen Kreisen. |
| EEPROM / SD / LCD | EEPROM einschließlich AutoInit und M503, Flash-Emulation wie bisher; SD aktiv, RepRap FullGraphic für TFT-Marlin-Emulation, Bootscreen-Dauer wieder 4000 ms. |
| Bestehender Temperaturpfad | `TEMP_SENSOR_BED 1` bewusst erhalten: Bang-Bang-Bettregelung, thermischer Schutz, Min/Max 5/150 °C, Watch 60 s / 2 °C, Schutzzeit/Hysterese 20 s / 2 °C. Altes `TEMP_SENSOR_0 1` wird bei null Extrudern weiterhin intern entfernt; kein Hotend. |

Wichtig für Z: Wie zuvor führt SD-Jobende ausdrücklich `SD_FINISHED_RELEASECOMMAND "M84"` aus und gibt **auch Z** frei. `DISABLE_IDLE_Z` aus verhindert nur Inaktivitätsabschaltung, keine expliziten M18/M84-, Notfall- oder Stromabschaltungen. SD-Abbruch bleibt Quickstop plus `EVENT_GCODE_SD_ABORT "G28XY"`, ohne implizite Motorfreigabe. Dieses vorhandene Verhalten wurde nicht stillschweigend geändert.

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
| `MM_PER_ARC_SEGMENT 1`, `MIN_ARC_SEGMENTS 24` | `MAX_ARC_SEGMENT_MM 1`, `MIN_CIRCLE_SEGMENTS 24`, `MIN_ARC_SEGMENT_MM 0.0`. Null ist zulässig und verhindert die neue 0.1-mm-Untergrenze: Kreis R=0.1 mm behält 24 statt nur 6 Segmente. Der neue offizielle Algorithmus bleibt erhalten; strengere Maximalgrenze/Helixberechnung können die Segmentierung ändern (z.B. R=100 mm nun 629 statt 628 Segmente). |
| `MINIMUM_PLANNER_SPEED 0.05` | Entfernt und vom neuen Release verboten. Neuer Planner berechnet die minimale Übergangsgeschwindigkeit aus Beschleunigung und Schrittauflösung (`v² = 0.5 * acceleration / steps_per_mm`, auf Nominaltempo begrenzt); keine Rückportierung des alten Planners. |
| `SQUARE_WAVE_STEPPING` aus | Neues `EDGE_STEPPING` ebenfalls aus; vorgesehene Bestätigung `NO_EDGE_STEPPING_WARNING` erhält einflankige STEP-Pulse. Keine thermische Schutz-/Endstop-/Notfallfunktion entfernt. |

## Individuelle Quellcode- und Buildänderungen

| Datei / alter Delta | Umsetzung |
| --- | --- |
| `src/lcd/dogm/status_screen_DOGM.cpp`: Heizbett-Status ohne Hotend | In 2.1.3 bereits korrekt durch `ANY(DO_DRAW_BED, DO_DRAW_HOTENDS)` vor `STATUS_HEATERS_BOT`; keine doppelte Änderung. |
| `src/lcd/menu/menu_temperature.cpp`: zwei Hotend-Guards | `do_preheat_end_m()` bereits upstream geschützt; verbleibenden eigenen `HAS_TEMP_HOTEND && HOTENDS == 1`-Guard am neuen Vorheiz-Untermenü übernommen. |
| `src/pins/stm32f4/pins_RUMBA32_common.h` | Eigenen Import-Delta `NEOPIXEL_PIN PB4` bewahrt. Herkunft vor Import nicht belegt; keine entsprechende offizielle Änderung gefunden. Für SKR1.4 ohne Wirkung, aktiviert keine LEDs. |
| `platformio.ini` | `default_envs = LPC1768`. Alte explizite Temperaturmenü-/M145-Sourcefilter werden von `ini/features.ini` über `HAS_MENU_TEMPERATURE` und `HAS_PREHEAT` korrekt ersetzt; keine alten Builddateien kopiert. Funktionslosen RUMBA-Kommentartippfehler ausgelassen. |
| `.gitignore` | `.history/` ergänzt. |

## TFT35 V3.0 / Firmware 3.0.28.x

Alle **20 angefragten Einstellungen sind effektiv aktiv**, anhand der resultierenden Präprozessormakros geprüft. Referenz: [BTT Marlin Dependencies](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware#marlin-dependencies), geprüft am 2026-12-07.

| Gruppe | Aktivierte / erhaltene Optionen und Abhängigkeiten |
| --- | --- |
| Persistenz / Feinbewegung | `EEPROM_SETTINGS`, `BABYSTEPPING`. Nur reguläres Z-Babystepping, keine Probe-/Hotend-Offsets, kein XY, kein Babystepping ohne Homing; Babystepping selbst umgeht Endstops gemäß Marlin-Funktion. |
| Berichte | `AUTO_REPORT_TEMPERATURES` (bestehender Bett-Sensor erfüllt Abhängigkeit), `AUTO_REPORT_POSITION`, `EXTENDED_CAPABILITIES_REPORT`, `M115_GEOMETRY_REPORT`, `M114_DETAIL`, `REPORT_FAN_CHANGE`. Neuer übergeordneter `CAPABILITIES_REPORT` ebenfalls aktiv. |
| Medien | `SDSUPPORT`, `LONG_FILENAME_HOST_SUPPORT`, `AUTO_REPORT_SD_STATUS`, `SDCARD_CONNECTION ONBOARD`. Bewusst angefragter Wechsel vom alten impliziten LCD-Slot zum SKR-Slot; ONBOARD-SPI kollidiert nicht mit EXP-/ST7920-Anschluss. |
| Host-Dialog | `EMERGENCY_PARSER`, `SERIAL_FLOAT_PRECISION 4`, `HOST_ACTION_COMMANDS`, `HOST_PROMPT_SUPPORT`, `HOST_STATUS_NOTIFICATIONS`. Emergency Parser wird auf USB-CDC und UART0 unterstützt; kein Advanced Pause als Abhängigkeit nötig. |
| Fortschritt / Datenfluss | `SET_PROGRESS_MANUALLY`, `M73_REPORT`, `ADVANCED_OK`. Prozent und Restzeit aktiv; neue Beschränkung `M73_REPORT_SD_ONLY` deaktiviert, damit TFT-gestreamte Jobs ebenfalls Reports bekommen. |

Keine geforderte Option musste entfallen. Keine unnötigen Filamentwechsel-, Extruder- oder Bed-Leveling-Funktionen aktiviert: `ADVANCED_PAUSE_FEATURE`, `FILAMENT_LOAD_UNLOAD_GCODES`, Runout, alle Leveling-/Probeverfahren aus. Auch zuvor deaktivierte `G38_PROBE_TARGET`, `CNC_COORDINATE_SYSTEMS`, `CNC_WORKSPACE_PLANES`, `GCODE_MOTION_MODES` und Spindel-/Lasersteuerung bleiben aus. Keine Änderungen an TFT-Binärdatei, Icons, Theme oder Touch-UI; bestehende TFT-Firmware bleibt unangetastet.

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
| 5 | **SUCCESS**, 55.563 s nach Kreisbogenkorrektur; Flash **149800/475136 Byte (31.5%)**, RAM **13968/32736 Byte (42.7%)**. |

Alte und neue effektive Makros und Pinzuordnung separat präprozessiert; alle eigenen wirksamen Werte, alle 20 TFT-Anforderungen und fehlende Extruder-/Leveling-Funktionen unabhängig geprüft. Alle 25 Motor-/Endstop-/UART-Pins identisch. Vollständiges Kompilieren/Linken inklusive EEPROM, G2/G3, M145, Babystepping, Hostdialog und SD erfolgreich. `git diff --check` erfolgreich. Kein Hardware-/Laufzeittest durchgeführt.

Bewusst sichtbare Restwarnungen: erwartete automatische Motorzuweisung X2→E0 / Y2→E1; physische TMC-DIAG-Pins bei mechanischen Endstops; bestehendes `REINIT_NOISY_LCD` vermutlich unnötig; offizielles C-Buildflag `-Wno-volatile`. Keine Hardwarezustände durch Warnungsunterdrückung behauptet.

## Offene Punkte und Abschlussstatus

- Kein bekanntes offenes Software-/Buildproblem. Abschließend Original-HEAD, Branch, Indexbaum, Dateistatus und sämtliche Tags gegen Ausgangssnapshot geprüft: unverändert. Ziel-HEAD bleibt der Release-Commit, keine neuen Commits und keine gestagten Dateien; sechs geänderte Dateien plus dieser ungetrackte Report.
- Physische Verdrahtung nicht aus dem Repository prüfbar: mechanische Endstops benötigen isolierte/entfernte TMC-DIAG-Verbindung. Die Meldung bleibt sichtbar, `DIAG_PINS_REMOVED` wird nicht unbelegt gesetzt.
- Neuer EEPROM-Datensatz ist nicht binär kompatibel. Alle im Repo vorhandenen Kalibrierungswerte sind übertragen; zusätzliche nur im Maschinen-EEPROM gespeicherte M92/M666/M906 usw. sind nicht zugänglich. Vor späterer Inbetriebnahme vorhandene Laufzeitwerte sichern/abgleichen; AutoInit kann beim Versionswechsel neue Defaults speichern. Es wurde kein EEPROM beschrieben.
- Vorhandene Z-Freigabe durch SD-Ende-M84 sowie offizielle Änderungen von Planner/Bogenalgorithmus sind oben ausdrücklich dokumentiert.
- Buildlogs und Detailaudits: `/tmp/mpcnc-migration-audit/`; Report enthält die relevanten Ergebnisse auch unabhängig davon. Die Firmware liegt nach erfolgreichem Build unter `.pio/build/LPC1768/firmware.bin` im neuen Worktree.

Finale Binärdatei: `.pio/build/LPC1768/firmware.bin`, 149800 Byte, SHA256 `e0cad482dfe23ebb9c98a4430e764d8b53739ac752321a6811afa3527bbb9dc9`. Finales Buildlog zur lokalen Prüfung zusätzlich unter `.pio/build/LPC1768/migration-build.log`.
