---
name: foto-bildauswahl
description: "Automatische Bildauswahl (Culling) je Ereignisordner im Foto-Archiv von Oliver: Serien, Belichtung, Schärfe am Autofokuspunkt, Sichtprüfung, Bewertungsvorschlag als CSV und erst nach Freigabe XMP-Rating."
---

# Foto-Bildauswahl je Ordner

Antworte auf Deutsch (du-Form). Vault "Oliver Memory" vorher prüfen, Ergebnisse als Notiz speichern. Originale (RAW, JPG) nie verändern. Sidecars erst nach ausdrücklicher Freigabe schreiben.

## Ausgangslage
- Archiv: /Volumes/Archive/_photo/<Jahr>/<JJMMTT_ort_anlass>/_raw/ (CR3, CR2, CRW, RW2, ARW, RAF). X3F wird nicht unterstützt.
- Shell: Bridge-VM (Linux). Kein pip/Netz. ExifTool als Perl-Variante: perl ~/mnt/Claude/tools/Image-ExifTool-13.60/exiftool (Mac: ~/Claude/tools/...). Python mit numpy, OpenCV (headless, ohne Gesichtsdetektor-Modelle), Pillow.
- Skripte im Repo foto-workflow/auswahl/ (Mac mini: ~/Claude/foto-workflow/auswahl/): selektion.py, bewerten.py, sheet.py, schaerfe2.py, afsheet.py. Cache und CSVs in ~/prev/<ordner>/ der Bridge-VM.
- Jede CR3 enthält ein Voll-JPEG (6960x4640): ExifTool -b -JpgFromRaw. Daraus werden alle Messwerte berechnet, kein RAW-Entwickler nötig.

## Ablauf
1. selektion.py <ordner> : Vorschauen (1600 px), Belichtung, Perzentile, dHash, Zeit. Resumierbar (Zeitbudget ca. 100 s).
2. bewerten.py <ordner-name> : Serien (dHash-Abstand höchstens 14, Zeitabstand höchstens 12 s), Belichtungs-Flags (ausgebrannt: über 8 % Pixel größer gleich 250; sehr dunkel: Median unter 30 und p99 unter 100).
3. schaerfe2.py <ordner> : Schärfe in voller Auflösung am Autofokus-Feld plus Verwacklungsrisiko. Canon-AF-Position: x = Breite/2 + AFAreaXPositions, y = Höhe/2 + AFAreaYPositions (Y negativ = oberhalb der Mitte), Feldgröße AFAreaWidths. Risiko = Belichtungszeit mal (Brennweite mal 1,6); über 1,5 = Verwacklungsrisiko.
4. Kandidaten = Verwacklungsrisiko, AF-Wert unter 4 bei scharfem Rest (Fokus verfehlt) oder AF-Wert unter 4 bei insgesamt weichem Bild. Messwerte sind nur Kandidatenliste.
5. Sichtprüfung der Kandidaten: Kontaktbögen (sheet.py) und 100-%-Ausschnitte am Fokuspunkt (afsheet.py). Entscheidung trifft Claude nach Ansehen.
6. bewertung_final.csv: Rating und Grund je Datei. Kontaktbogen der Grenzfälle an Oliver.
7. Nach Freigabe: Rating als xmp:Rating in <datei>.xmp (Sidecar-Skelett aus skripte-archiv/sidecar_vorlage.xmp, bestehende Sidecars nicht ersetzen, nur Rating-Feld ergänzen).

## Bewertung
- 4 = bestes Bild einer Serie. 3 = Einzelbild, ok. 2 = schlechteres Serienbild oder weich, aber brauchbar, oder Lichter ausgebrannt. 1 = Ausschuss (Fehlauslösung, klare Verwacklung), nur nach Sichtprüfung.
- Entwicklung ab 3 Sternen (Schwelle mit Oliver abstimmen).

## Lehren
- Reine Schärfe-Messwerte (Laplace-Varianz) sind unzuverlässig: inhaltsarme Motive (Himmel, Wand, Decke) wirken unscharf, Porträts mit weichem Hintergrund ebenso. Nie automatisch aussortieren.
- Porträts bei offener Blende sind bei 100 % oft weich, aber brauchbar: Rating 2, nicht 1.
- Vorschau-JPEGs sind nicht nach EXIF-Orientation gedreht; für Anzeige, Crop und Export Orientation beachten.
- Kamerauhr der EOS M6 Mark II kann falsch sein (Datum 2020): für Serien nur relative Zeitabstände nutzen.
- Bridge-Shell hat etwa 175 s Limit pro Aufruf: Zeitbudget und resumierbare CSVs verwenden.

## Zukunft: Handybilder mit Kamera-RAWs abgleichen (Idee Oliver, 2026-10-29)
Oliver legt künftig auch Handybilder im Archiv ab. Bei jedem Event-Ordner mit Handy- und Kamerabildern prüfen und nutzen:
1. Handybilder finden: Dateien (HEIC/JPG/DNG/MOV) mit GPS und Aufnahmezeit per ExifTool lesen (`-json -n -GPSLatitude -GPSLongitude -DateTimeOriginal -OffsetTimeOriginal -Model`). Handyzeit ist verlässlich (Netzzeit) und hat Zeitzone; Kamerauhr (EOS M6 Mark II) ist es nicht.
2. Orte abgleichen: Passen die Handy-GPS-Orte zum Event-Ordner (z. B. Prag)? Abweichungen als Hinweis melden (falscher Ordner, anderes Datum).
3. Zeitversatz der Kamera bestimmen: Handy- und Kamerabilder derselben Szene (ähnlicher Inhalt, per dHash/Sichtprüfung) liefern den Offset. Mit dem Offset die Kamerazeit korrigieren und die Kamerabilder zeitlich in die Handy-Reihenfolge einsortieren.
4. GPS auf die RAWs übertragen: Die Kamera hat kein GPS. Für Kamerabilder, deren korrigierte Zeit zwischen Handyfotos liegt (Toleranz z. B. 10–15 Min.), den Ort der zeitlich nächsten Handyfotos als Vorschlag übernehmen. Nur als Vorschlag/Tabelle, in Sidecars erst nach Freigabe, Originale nie verändern. Nutzt vor allem den offenen Punkt „unbekannte Orte".
5. Bildauswahl: Handy- und Kamerabild vom selben Motiv gehören zur selben Serie (Serien pro Motiv nur 1–2 Favoriten). Handybilder bekommen eigene Bewertung; Vorteil Kamera (Schärfe/Dynamik) vs. Handy (Moment) bewusst abwägen.
6. Dateinamen/Typen: HEIC und Live-Photo-Videos beachten (OpenCV liest HEIC nicht, ggf. ExifTool-Vorschau oder sips auf dem Mac); Handyfotos haben keine CR3-Vorschau.
Status: noch nicht umgesetzt. Erst Prag-Ordner prüfen, ob Handybilder vorhanden sind.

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
- Vor der Entwicklung eines Events: Bilder ansehen (Kontaktbogen, Stichprobe über Szenen und Licht) und einen Stilvorschlag machen: ein LUT-Look pro Fotoprojekt (aus `_photo/_LUTs/_darktable`, Favoriten Cali Vibes, Portra 160/800), dazu je Bild angepasste Belichtung, Tonwert, Begradigung und Zuschnitt. Vergleichsbogen mit 3–4 LUT-Kandidaten auf 6 repräsentativen Bildern erstellen, Oliver wählt oder korrigiert; Wahl im Profil festhalten.
- Für Personen/Begleitung: Angabe je Album von Oliver, keine Gesichtszuordnung durch Claude.

## Dateinamen in `_final` (Regel seit 2026-11-01)
- Format: `<YYMMDD>_<kurzname>_<voller Originalname ohne Endung>.jpg`, z. B. `260730_prag-loebau-zittau_IMG_5105.jpg`. Der Originalname bleibt unverändert im Namen (nicht nur IMG, auch andere Präfixe), damit die RAW-Datei immer auffindbar ist.
- YYMMDD = Anfang des Ereignisordners, Kurzname = zwei bis drei Schlagwörter, pro Ereignis von Oliver bestätigt; Kleinbuchstaben, Bindestriche, keine Umlaute oder Leerzeichen.
- Zusätzlich steht der Originalname (mit Endung, z. B. IMG_5105.CR3) in den Metadaten (`XMP-xmpMM:PreservedFileName`).
- Umsetzung: `entwickeln.py ... --praefix 260730_prag-loebau-zittau`. Gilt nur für `_final`, RAW und Originale werden nie umbenannt.

## Code und Daten (seit 2026-12-12)
- Code nur in `~/Claude/foto-workflow` (interne Platte), nie wieder ins Archiv legen. Daten (Bewertungen, Galerien, Logs, CSVs, Prüfbögen) bleiben in `_photo/_workflow`.
- Skripte mit relativen Datenpfaden aus dem Datenordner starten (`cd ~/mnt/_photo/_workflow/<bereich> && python3 ~/mnt/Claude/foto-workflow/<bereich>/<skript>.py`).
- Galerie-Server startet über `~/Applications/Galerie-Server.app` aus `~/Claude/foto-workflow/server`.
