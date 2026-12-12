---
name: "darktable-raw-entwicklung"
description: "RAW-Dateien mit darktable entwickeln: Stil, Sidecars, darktable-cli-Batchexport nach _final und Metadaten mit exiftool, passend zu Olivers Foto-Archiv."
---

# darktable: RAW-Entwicklung im Foto-Archiv

Antworte auf Deutsch (du-Form). Prüfe vor Antworten den Obsidian-Vault "Oliver Memory" (Notizen unter `30 Haushalt und Freizeit/Freizeit/Foto-Workflow – *`) und speichere Ergebnisse als Notiz dort. Führe Aufgaben möglichst auf dem Mac mini aus, aber stimme dich vorher mit Oliver ab. Nichts löschen oder verschieben ohne Rückfrage. Quelle dieses Skills und der Skripte: Repo owicke/foto-workflow (Code auf dem Mac mini unter `~/Claude/foto-workflow`, Bridge: `~/mnt/Claude/foto-workflow`; Daten im Archiv unter `_photo/_workflow`).

## Archiv-Konventionen
- Archiv: `/Volumes/Archive/_photo/<Jahr>/<JJMMTT_ort_anlass>/`
- Unterordner: `_raw`, `_jpg_cam` (nur wenn RAW-Zwilling), `_video`, `_system`, `_other`, `_final` (nur Exporte)
- Bewertung und Bearbeitung liegen in XMP-Sidecars (`<datei>.xmp`, darktable-Schreibweise `IMG_0001.CR3.xmp`), nie als Kopien. Die Dateien sind die Wahrheit, Datenbanken (darktable, Immich) werden daraus aufgebaut.
- Vorhandene Orts-/GPS-Metadaten und Datumsangaben nie überschreiben und nie erfundene Werte schreiben. Ort und Datum nur aus Ordnername oder Quelle mit Plausibilitätsprüfung.

## Ablauf pro Ordner
1. Dry-run: Liste der RAWs, vorhandene Sidecars, Bewertungen, bereits vorhandene Exporte in `_final`.
2. Culling: Bewertung (Sterne) im Sidecar, Vorschläge über das Skill foto-bildauswahl. Externe Tools (z. B. QuickRawPicker) vor dem Import in darktable verwenden.
3. Stil: Fester Look kommt aus dem Basis-Stil. Bevorzugt beim Import anwenden (Auto-Apply-Preset oder Lua `autostyle`), weil `darktable-cli --style` laut Issue #22561 vom GUI-Ergebnis abweicht. Vor Massenexport mit einem Testbild vergleichen.
4. Export: nach den Export-Regeln unten, nur die Bilder der Auswahl, JPEG nach `_final`, vorhandene Exporte überspringen (idempotent).
5. Metadaten: Ort, Datum aus Sidecar bzw. Ordner per exiftool ins exportierte JPEG sicherstellen (Immich liest die JPEGs).
6. Log schreiben (CSV) und Ergebnis kurz berichten.

## Export-Regeln (Oliver, 29.11.2026) – Standard für jeden Export nach `_final`
Oliver will Exporte nicht vorab prüfen. Claude exportiert selbst nach diesen Regeln und prüft das Ergebnis selbst: Stichprobenbogen über alle Szenen, jede Drehung einzeln vorher/nachher mit Hilfslinien ansehen, Fehldrehungen zurücknehmen.

Skript: `export/entwickeln_v3.py <liste> <_final> --praefix <YYMMDD_kurzname> --lut <Datei.cube>` (Code unter `~/Claude/foto-workflow/export/`, Regeln auch im Skriptkopf; Prüfbögen landen in `_photo/_workflow/export/`). Auswahl = Bilder mit `entwickeln: true` in `auswahl.json`, Look = Feld `look` in `auswahl.json`. Quelle ist das eingebettete Voll-JPEG der CR3 (Originale nur gelesen).

1. Begradigen: Die Automatik (Meereshorizont, Gebäude-Senkrechte) erkennt auf Booten nur wenige Bilder sicher. Deshalb jedes Bild mit sichtbarem Meereshorizont selbst auf Messstreifen mit Hilfslinien ausmessen und den Winkel in `export/drehung_<ordner>.csv` eintragen (`--drehung`; mit Liste dreht NUR die Liste). Hilfe: `export/wasserlinie.py` misst die Wasserkante (Blau-Maske + RANSAC); gemessene Winkel nach dem Drehen nachmessen, bis Rest < 0,25°. Danach das gedrehte Ergebnis nochmals mit Hilfslinien prüfen. Positiver Winkel = gegen den Uhrzeigersinn. Bootsteile (Reling, Baum, Bimini, Mast im Weitwinkel) und Küstenlinien täuschen Neigung vor, maßgeblich ist der ferne Meereshorizont. Bewusst schräge Bilder (Blick den Mast hinauf, Krängung als Bildidee) nicht drehen.
2. Zuschnitt: nach dem Drehen das größte Rechteck im Originalformat (keine leeren Ecken). Drittel-Regel: liegt der Horizont mittig (45–55 %), max. 12 % von der strukturärmeren Seite (Himmel oder Wasser) wegnehmen.
3. Weißabgleich: sanft (30 % Grauwelt auf ungesättigten Flächen, max. ±4 % je Kanal; Meer und Himmel zählen nicht).
4. Belichtung im Sinne von Ansel Adams: Schwarz-/Weißpunkt spreizen (max. ×1,15). Mitten-Ziel = Median des Kamerabilds mit Look, begrenzt auf 0,40–0,55; Mitten-Gamma nur 0,9–1,15. Bewusst dunkle oder helle Motive behalten ihren Charakter.
5. Tonwert und Kontrast: globale Tonkurve, keine lokale Aufhellung (die erzeugt Lichthöfe um Personen und fleckige dunkle Kleidung, IMG_5369, 5606). Schatten nie merklich dunkler als im Kamerabild (Gesichter im Gegenlicht, IMG_5488, 5246); wenn doch: erst Gamma zurück, dann Schatten anheben. Helle Flächen (Kalkfels, Deck) nur zurücknehmen, wenn sie wirklich ausfressen (p85 > 0,90 oder > 0,5 % weiß) – sonst wird Weiß grau und das Bild flau. Danach S-Kurve bis Spreizung p5–p95 ≥ 0,68 (Stärke max. 0,5).
5a. Gegencheck (Pflicht, Oliver 29.11.): Nach jedem Export `export/gegencheck.py <_final> <prev-Ordner> --lut <cube> --drehung <csv>` laufen lassen. Es misst jedes Bild gegen das Kamerabild mit Look (Schatten, Mitten, Spreizung, Ausbrennen, Sättigung dunkler Flächen, Resthorizont, Metadaten, defekte Dateien) und erzeugt Vorher/Nachher-Bögen nur der Verdachtsfälle. Claude sieht JEDEN Verdachtsfall an und entscheidet: korrigieren (Regel oder Winkel) und neu exportieren, oder begründet lassen. Dabei aktiv gegen sich selbst argumentieren: Was würde Oliver als Erstes bemängeln? Erst danach Oliver melden.
6. Look-LUT je Projekt, 3840 px lange Kante, JPEG q92. Metadaten aus der CR3 plus Sidecar (Ort, korrigiertes Datum), PreservedFileName, Log `_final/_log.csv` (Winkel, Zuschnitt, Belichtungswerte).
7. Alte Exporte vor einem Neuexport nicht überschreiben, sondern nach `_workflow/export/<name>_alt/` verschieben (mit Log).
8. Bei vielen Bildern die Liste in 3 Teile teilen und parallel laufen lassen (Remote-Shell-Limit). Abgebrochene Läufe hinterlassen halbe Dateien: danach alle JPEGs auf Lesbarkeit und Metadaten (City, PreservedFileName) prüfen, defekte neu erzeugen, `*_exiftool_tmp` entfernen.

## Technische Hinweise
- Binary: `/Applications/darktable.app/Contents/MacOS/darktable-cli` (nicht im PATH).
- Beispiel: `darktable-cli <raw> <raw>.xmp <out>.jpg --width 3840 --height 3840 --hq true --core --configdir <eigene-config>`
- Nicht parallel zur laufenden darktable-GUI mit derselben Config.
- Formate: CR3 (EOS M6 Mark II) geht. CR2, CRW, RW2, ARW, RAF mit Testdatei prüfen. X3F (Sigma) kann darktable nicht, vorher mit Sigma Photo Pro zu TIFF oder ausnehmen.
- ExifTool läuft als Perl-Variante aus `~/Claude/tools/Image-ExifTool-13.60` (Bridge: `~/mnt/Claude/tools/...`), Aufruf `perl .../exiftool`. IPTC-Ländercode 3-stellig, XMP-CountryCode 2-stellig.
- Skripte in kleinen, wiederaufnehmbaren Schritten mit Logs laufen lassen (Remote-Shell hat ca. 175 s Limit).

## Sicherheit
- Backup `/Volumes/Archive/__photo_backup/` nicht verändern.
- Zuerst Dry-run zeigen, dann nach Freigabe ausführen.
- Originale (RAW) nie überschreiben.

## Ablageregel Ergebnisse
- Fertig entwickelte Bilder gehören immer in den Event-Ordner unter `_final/` (z. B. `2026/260730_prag_loebau_zittau_ferien/_final/`), nie nur nach `_workflow/export/`. `_workflow/export/` ist Arbeits- und Testbereich.
- Originale in `_raw/` bleiben unverändert.

## Listen pflegen: Gipfelliste und Städteliste
- Bei jedem neu ausgewerteten Event-Ordner (Tour oder Städtetrip) die Listen im Vault aktualisieren: `30 Haushalt und Freizeit/Reisen/Gipfelliste.md` (Berge, Skitouren, Wanderungen) und `30 Haushalt und Freizeit/Reisen/Städte- und Reiseliste.md` (Städte, Reisen). Zusätzlich die gleichnamigen Notizen in Apple Notizen aktuell halten.
- Zeile je Event: Datum (aus Ordnername/EXIF), Gipfel bzw. Ziel, Art, „Mit" (allein / Franziska / Namen), Ordner. Gipfel/Orte aus Ordnername, GPS (Handy, später Garmin Connect) und Sichtung ableiten.
- „Mit" kommt aus den Personen des Albums (Angabe Oliver je Album, später Personenerkennung Apple Fotos/Immich), nicht aus Gesichtserkennung durch Claude. Wenn unklar: „vermutlich allein" bzw. „?" und bei Oliver nachfragen.
- Familienbesuche, Hochzeiten, Feiern und Beerdigungen kommen nicht in die Städteliste.
- Garmin-Connect-Tracks (sobald verbunden) mit der Gipfelliste abgleichen und Touren ohne Fotos ergänzen.

## Stilprofil und Stilvorschlag
- Stilreferenzen von Oliver stehen in `_photo/_workflow/stilprofil.md` (Kopie im Vault: `30 Haushalt und Freizeit/Freizeit/Foto-Stilprofil.md`): Cartier-Bresson, Martin Parr, Ansel Adams, Guy Bourdin, Bernd und Hilla Becher, Philip-Lorca diCorcia, Helga Paris, Ostkreuz-Schule, Pasolini, Sherpas Cinema, Bücher „The Great Wide Open“ und „Autograph“ (Peter Sutherland), Flick Collection, Blabac (Skate-Fotograf). Vor jeder Auswahl und Entwicklung lesen und nach jedem Durchlauf mit den Korrekturen aus `auswahl.json` ergänzen.
- Vor der Entwicklung eines Events: Bilder ansehen (Kontaktbogen, Stichprobe über Szenen und Licht) und einen Stilvorschlag machen: ein LUT-Look pro Fotoprojekt (aus `_photo/_LUTs/_darktable`, Favoriten Cali Vibes, Portra 160/800), dazu je Bild angepasste Belichtung, Tonwert, Begradigung und Zuschnitt (siehe Export-Regeln). Vergleichsbogen mit 3–4 LUT-Kandidaten auf 6 repräsentativen Bildern erstellen, Oliver wählt oder korrigiert; Wahl im Profil festhalten.
- Für Personen/Begleitung: Angabe je Album von Oliver, keine Gesichtszuordnung durch Claude.

## Dateinamen in `_final` (Regel seit 2026-11-01)
- Format: `<YYMMDD>_<kurzname>_<voller Originalname ohne Endung>.jpg`, z. B. `260730_prag-loebau-zittau_IMG_5105.jpg`. Der Originalname bleibt unverändert im Namen (nicht nur IMG, auch andere Präfixe), damit die RAW-Datei immer auffindbar ist.
- YYMMDD = Anfang des Ereignisordners, Kurzname = zwei bis drei Schlagwörter, pro Ereignis von Oliver bestätigt; Kleinbuchstaben, Bindestriche, keine Umlaute oder Leerzeichen.
- Zusätzlich steht der Originalname (mit Endung, z. B. IMG_5105.CR3) in den Metadaten (`XMP-xmpMM:PreservedFileName`).
- Umsetzung: `entwickeln_v3.py ... --praefix 260730_prag-loebau-zittau`. Gilt nur für `_final`, RAW und Originale werden nie umbenannt.

## Code und Daten (seit 2026-12-12)
- Code nur in `~/Claude/foto-workflow` (interne Platte), nie wieder ins Archiv legen. Daten (Bewertungen, Galerien, Logs, CSVs, Prüfbögen) bleiben in `_photo/_workflow`.
- Skripte mit relativen Datenpfaden aus dem Datenordner starten (`cd ~/mnt/_photo/_workflow/<bereich> && python3 ~/mnt/Claude/foto-workflow/<bereich>/<skript>.py`).
- Galerie-Server startet über `~/Applications/Galerie-Server.app` aus `~/Claude/foto-workflow/server`.
