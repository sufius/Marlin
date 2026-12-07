# TFT35 V3.0 – MPCNC Primo / SKR 1.4

Vorbereitet am 2026-12-07 für Marlin-Branch `mpcnc-2.1.3`, geprüfter HEAD `8eb44d0c49`. Dieses Paket aktualisiert das **Display**. Die Marlin-Firmware des SKR 1.4 ist unabhängig davon und wird nicht verändert oder mitgeflasht. Es wurde kein Flashvorgang ausgeführt.

## Offizielle Herkunft und Prüfung

BTT TouchScreenFirmware **3.0.28.x**, normales **TFT35 V3.0**. Alle Upstream-Dateien stammen aus demselben, festgelegten Commit:

`3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a`

[Offizieller BTT-Stand](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/tree/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a).

| Lokale Datei / Ordner | Herkunft relativ zum BTT-Repository |
| --- | --- |
| `BIGTREE_TFT35_V3.0.28.x.bin` | `Copy to SD Card root directory to update/BIGTREE_TFT35_V3.0.28.x.bin` |
| `config.ini` | Vollständige offizielle `Copy to SD Card root directory to update/config.ini`, direkt angepasst; einzige `config.ini` im Paket. |
| `TFT35/` | Vollständig aus `Copy to SD Card root directory to update/THEME_Unified Menu Material theme/TFT35/`. |

Die unveränderte Binärdatei hat **195.768 Byte** und SHA-256:

```text
5886f39f1c70746b9a1d7c3e1e8f36c677376e31e155ee43951bcc5d657eff58
```

Größe und Git-Blob-ID `00405edec3d390cbfcee4375eee8ce3273a484ff` wurden gegen das offizielle Upstream-Inventar geprüft. Eine unabhängige Gegenprüfung des Raw-Downloads mit dem über die GitHub-Git-Blob-API geladenen Inhalt ergab dieselbe Größe und SHA-256. Sämtliche 149 Ressourcen (9.427.063 Byte) wurden einzeln auf Größe und Git-Blob-ID geprüft: 143 Original-BMPs, 4 Original-FON-Dateien und die 2 zugehörigen Upstream-Readmes. Keine Bilder oder Schriften verändert oder neu erzeugt.

BTT bietet mehrere offizielle Themes und keinen Ordner namens „Standard“. Gewählt ist das im BTT-README zuerst gezeigte Referenzthema **Unified Menu Material**. Alle originalen Farb-, Layout-, Schrift-, Helligkeits- und sonstigen visuellen Konfigurationswerte bleiben erhalten; nur der ausdrücklich gewünschte Maschinenname wird gesetzt. Ob dies genau den bisher installierten Icons entspricht, lässt sich aus dem Firmwaredateinamen nicht feststellen.

**Hardwarevariante:** Der Dateiname entspricht deiner Angabe „normales TFT35 V3.0“. Die physische Platine wurde nicht ausgelesen; vor Installation muss ihr Aufdruck tatsächlich dazu passen. Dieses Paket ist **nicht** für TFT35 E3, B1 oder GD geeignet. Bei einem entsprechenden Zusatz auf Platine/MCU darf diese Binärdatei nicht verwendet werden.

## Maschinenkonfiguration

Die folgenden Pflichtwerte entsprechen der aktuellen Marlin-Konfiguration bzw. den angeforderten Touch-Einstellungen:

```text
serial_port:P1:6 P2:0 P3:0 P4:0
ack_notification:0
size_min:X0 Y0 Z0
size_max:X830 Y580 Z200
default_mode:1
marlin_show_title:0
marlin_title:MPCNC Primo
xy_speed:S300 N1000 F2700
z_speed:S60 N180 F420
```

P1-Code6 bedeutet **115200 Baud** und passt zu SKR-UART0 (`SERIAL_PORT_2 0`, BAUDRATE115200); weitere TFT-Ports sind aus. `default_mode:1` startet den **Touch-Modus**, nicht die Marlin-Emulation. Der Titel ist gespeichert, bleibt wegen `marlin_show_title:0` ausgeblendet. Für Marlin-Emulation ist das bestehende EXP1/EXP2-Displaykabel erforderlich; Touch-Kommunikation läuft über das serielle TFT-Kabel.

Touch-Vorschübe sind mm/min: XY maximal2700=45 mm/s, Z maximal420=7 mm/s, unter Marlins XYZ-Limits50/50/8 mm/s. Die Display-Achsrichtung bleibt logisch normal; Marlins Motor-Richtungsinvertierung wird nicht nochmals im TFT gespiegelt. Die Geschwindigkeitsstufen werden bei `G0`-Jogfahrten benutzt und können dadurch den variablen Rapid-Vorschub im Marlin-RAM ändern; G1/G2/G3 behalten ihren getrennten normalen Vorschub.

Weitere funktionale Anpassungen gegenüber der vollständigen BTT-Konfiguration:

| Einstellung | Wert / Begründung |
| --- | --- |
| `hotend_count`, `ext_count`, `heated_bed` | Jeweils0; keine Extruder/Heizer. `heated_chamber:0` bleibt erhalten. |
| `emulated_m600`, `emulated_m109_m190` | Jeweils0; keine Filamentwechsel- oder Heizwarte-Emulation. |
| `pause_retract` | R0.0/P0.0; kein Retract/Purge. |
| `pause_feedrate` | XY2700/Z420/E600; nur wirksame XY-/Z-Vorschübe reduziert, E ist ohne Extruder inaktiv. |
| `probing_z_offset` | 0; keine zusätzliche Z-Tastung. Auto-Leveling, TouchMI und Z-Autolevel bleiben0. |
| `pl_recovery` | 0; keine ungeprüfte Wiederaufnahme nach Strom-/Positionsverlust. Runout, Mini-UPS und automatische Netzabschaltung bleiben0. |
| `custom_gcode_1` | `M84XY`, Beschriftung „Disable XY steppers“: bewusste manuelle Freigabe nur X/Y, Z bleibt versorgt. |
| Custom-Funktion4 | Label und `M420 S1` gemeinsam auskommentiert; kein Leveling-Kurzbefehl. |
| Start-/Endskripte | Weiterhin deaktiviert. Inaktive Textfallbacks enthalten nun nur `M400` bzw. `M400`+`M84XY` statt Homing/Heizbefehlen/globalem M18. |
| Abbruchskript | `cancel_gcode_enabled:1`, ausschließlich `M410` als Bewegungs-Quickstop, ohne Homing, Parkfahrt oder Motorfreigabe. |

**Abbruchverhalten:** Beim Abbrechen eines TFT-SD/USB-Jobs führt die offizielle Firmware zunächst ihren Cancel-/ACK-Handshake aus. Danach sendet das aktivierte Skript `M410`; Marlins bereits aktiver Emergency Parser verarbeitet den Quickstop auf UART0. Ohne dieses Skript würde der TFT-Standardabbruch gepufferte Marlin-Bewegungen nicht zwingend stoppen. Dies ist **kein zeitlich garantierter Hardware-Not-Aus**. Bei SKR-Onboard-SD wird zusätzlich regulär M524 verwendet. Das Skript selbst deaktiviert keinen Motor; ein manuell betriebener Fräsmotor wird dadurch nicht abgeschaltet. [Offizieller Abbruchpfad](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a/TFT/src/User/API/Printing.c#L552).

Onboard-SD und lange Dateinamen bleiben auf automatischer Erkennung (`onboard_sd:2`, `long_filename:2`), passend zu den Marlin-Capabilities. Konservative offizielle Übertragungsdefaults einschließlich `advanced_ok:0` bleiben erhalten; Marlins ADVANCED_OK erfordert keine TFT-Optimierung. Fananzahl1 bleibt passend zum vorhandenen Marlin-Lüfterkanal;0 wäre im TFT-Parser ungültig. Inaktive Maximaltemperaturen, Preheat- und Extrudervorschübe bleiben Originalwerte und aktivieren bei den Nullzählwerten keine Heizer/Extruder. Es wird kein Sensor simuliert.

Alle eigenen Befehle in einer Jobdatei bleiben wirksam. Die INI macht aus der offiziellen Drucker-Oberfläche keine vollständig neue CNC-Oberfläche; vorhandene generische Menü-Icons werden nicht entfernt oder umgezeichnet. Die vorhandene Marlin-Firmware bleibt unverändert.

## Automatische Abmessungen und Grenzen

`M115_GEOMETRY_REPORT` ist im aktuellen Marlin aktiv. Ohne G92-/Home-Offset meldet Marlin in `area:{...work:{...}}` Minima0/0/0 und Maxima830/580/200. Der TFT-28.x-Parser liest **work**, setzt seine Minima auf0 und übernimmt **max−min** als Ausdehnung. Damit überschreibt eine erfolgreiche `M115`-Antwort die Fallbackwerte im TFT-RAM; erneutes `M115` kann sie aktualisieren. Logische Werkstück-/Home-Offsets verändern nicht die Ausdehnungen. Die INI-Werte bleiben für fehlende Geometrieantworten konsistent. [TFT-Geometrieparser](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a/TFT/src/User/API/Mainboard_AckHandler.c#L800).

**Diese Größen sind keine zusätzlichen Jog-Sperren.** Das Move-Menü sendet relative G0-Bewegungen ohne Abgleich mit size_min/max. Tatsächliche Begrenzung erfolgt in Marlin und hängt u.a. von Soft-Endstops/Homing ab. Marlins Z-Minimum-Softwareendstop ist bewusst aus; daher blockiert `size_min Z0` negative Z-Jogs nicht. Dieses CNC-Verhalten wurde nicht verändert. [TFT-Move-Code](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a/TFT/src/User/Menu/Move.c#L11).

Positionsanzeige/`M154` funktioniert ohne Extruder und Sensor. Marlin meldet `EXTRUDER_COUNT:0` sowie `AUTOREPORT_TEMP:0`; das TFT akzeptiert die offizielle sensorlose `M105`-Antwort `ok T:0` und pollt bei Bedarf M105 ohne T-Parameter. Ein Sensor oder M155 ist für die Verbindung nicht erforderlich. [Sensorloser Verbindungszweig](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a/TFT/src/User/API/Mainboard_AckHandler.c#L389).

## Bekannte Grenze der offiziellen Touch-Firmware

**Die normale Touch-Pause bei TFT-SD/USB-Jobs ist kein bewegungsloser CNC-Hold:** Bei bekannten Koordinaten hebt der offizielle Code Z mit den vorhandenen Pausewerten um bis zu10 mm an und parkt bei X10/Y10. Die Parkfahrt besitzt in dieser Firmware keinen per INI abschaltbaren Schalter. Es wurde kein vermeintlicher „−1“-Abschaltwert erfunden und keine eigene TFT-Firmware erzeugt. Die Parkposition ist nicht automatisch für dein eingespanntes Werkstück geeignet. Die Vorschübe dieser vorhandenen Funktion sind auf XY2700/Z420 mm/min reduziert. Die Parklogik bleibt vorhanden; alle Werte der bestehenden Konfiguration sind kein allgemeiner Schalter zum Halten an der aktuellen Position. [Offizieller Pausecode](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/blob/3c46b699ca7c265e3ce5c6bf5964f956a6bdb36a/TFT/src/User/API/Printing.c#L640).

## Installation mit SD-Karte

1. Passende TFT-Hardwarevariante prüfen. Eine vom BTT-Handbuch unterstützte SD-Karte bis8 GB mit **FAT32** verwenden, nicht exFAT.
2. **Den Inhalt dieses Ordners**, nicht den Ordner `tft35` selbst, direkt ins Stammverzeichnis der Karte kopieren. Dort müssen die Binärdatei, genau eine `config.ini` und `TFT35/bmp` sowie `TFT35/font` liegen. README.md darf zusätzlich auf der Karte liegen.
3. Display stromlos machen, Karte in den **SD-Slot des TFT35** stecken; nicht in den Onboard-SD-Slot des SKR. Dann einschalten bzw. den TFT-Reset betätigen.
4. Firmware-, Schrift-, Icon- und Konfigurationsupdate vollständig abwarten; währenddessen die Stromversorgung nicht unterbrechen. Eine eventuell angezeigte Touch-Kalibrierung ausführen.
5. Nach erfolgreicher Verarbeitung benennt die Firmware Dateien/Ordner auf der Karte um: Firmware zu `BIGTREE_TFT35_V3.0.28.x.CUR`, Ressourcenordner zu `TFT35.CUR`, Konfiguration zu `config.ini.CUR`. Die Quelldateien in diesem Repository bleiben für spätere Kopien unverändert.
6. Nach dem Neustart Verbindung bei115200 Baud, Firmwaremodell und Maschinenwerte kontrollieren. Die README ist für das Display ohne Bedeutung. Kein `admin.txt` mit auf die Karte legen, da es die normale Umbenennung unterbindet.

## Später ausschließlich config.ini aktualisieren

- Die **vollständige bestehende** `tft35/config.ini` bearbeiten; keine verkürzte Delta-INI erstellen. Der TFT-Parser initialisiert vor dem Einlesen seine Einstellungen neu; fehlende Werte würden auf Firmwaredefaults zurückfallen. Bestehende UI-/Farbwerte deshalb erhalten.
- Auf einer FAT32-Karte nur die bearbeitete Datei unter dem exakten Namen **`config.ini`** im Stammverzeichnis bereitstellen. Keine `.bin` und keinen aktiven `TFT35/`-Ressourcenordner erneut mitkopieren. Für den Konfigurationsimport auch eine alte `config.ini.CUR` auf der Karte entfernen/ersetzen, damit das neue Ergebnis eindeutig ist.
- Karte in den TFT-Slot stecken und das Display neu starten bzw. resetten. Import abwarten und die Umbenennung zu **`config.ini.CUR`** prüfen. Dabei werden Firmware und Ressourcen nicht neu installiert.
- Konfiguration und Firmware müssen zum gleichen BTT-Versionsstand passen. Das SKR/Marlin wird auch hierbei nicht aktualisiert.

## Abschlussprüfung

Abschlussprüfung: 152 Dateien, davon149 bytegleich geprüfte offizielle Ressourcen, eine richtige TFT-BIN, genau eine vollständige `config.ini` und diese README. Keine Fremdvarianten, Sprachpakete, Templates, Forks/Submodule, Flash-Resetdateien oder zusätzliche Konfigurationen. 130 aktive bekannte/einmalige INI-Schlüssel; alle Pflichtwerte, Parser-Wertebereiche, Literal-Backslash-n-Skriptlängen und43 unveränderte visuelle/akustische Defaultwerte geprüft. Gegenüber dem Original sind22 funktionale/angeforderte Zeilen geändert oder auskommentiert.

`config.ini`: 45.502 Byte, SHA-256 `1d25b96c1dae57f5110cccdfb93e0e86fa35f77d03c100ebe3f21c6b54329799`.

Der Ordnerinhalt kann unmittelbar auf die FAT32-SD-Karte kopiert werden. Alle bestehenden getrackten Dateien beider Worktrees wurden per SHA-256 gegen den Ausgangssnapshot unverändert bestätigt; beide Branch-HEADs, Index und Tags sind ebenfalls unverändert. Alle neuen Paketdateien bleiben uncommittet; kein Commit, Push, Flash oder Hardwaretest durch diesen Auftrag.
