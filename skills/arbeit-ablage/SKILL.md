---
name: "arbeit-ablage"
description: "Immer anwenden, wenn Claude Notizen, Analysen, Entwürfe, Reviews, Quellenauswertungen, Skripte oder Ideen erzeugt und entscheidet, wo sie auf Olivers Mac mini abgelegt werden – und wenn ein Skill neu angelegt oder geändert wird (Ablage im Repo owicke/claude-skills)."
---

# Ablage: Notizen in den Vault, Arbeitsordner bleiben sauber

Grundregel: Alles, was Claude selbst erarbeitet und als Text festhält, gehört in den Obsidian-Vault "Oliver Memory" (Mac mini: Documents/Obsidian/Oliver Memory). Nie in Arbeits-, Projekt- oder Archivordner wie _bewerbung, _lebenslauf, Archive, Fotoordner, Musikordner oder Downloads.

## Was in den Vault gehört
Markdown-Dateien jeder Art: Analysen, Reviews, Entwürfe und Inhaltsstände, Quellenauswertungen, Zusammenfassungen, Skripte als Text, Ideen, Entscheidungsnotizen, Verlaufs- und Stand-Notizen (z. B. "Stand v0.9"), Verweis- oder Pointer-Dateien. Auch Zwischenergebnisse. Keine .md-Dateien "nebenbei" im Arbeitsordner anlegen, auch nicht als Quelle, README, Log oder Platzhalter.

## Was im Arbeitsordner liegen darf
Nur das, was Oliver als Ergebnis oder direktes Arbeitsmittel braucht: fertige Dokumente (PDF, DOCX, Pages), Medien, und die technischen Quelldateien, die zum Erzeugen eines Ergebnisses nötig sind (z. B. HTML/CSS, Schriften, Bilder im build-Ordner eines CV). Alte Versionen davon wandern in einen Unterordner _archiv desselben Ordners (nur verschieben, nichts löschen). Im Arbeitsordner steht dann immer nur der aktuelle Stand.

## Ablauf bei jedem neuen Text
1. Vorher im Vault nach vorhandenen Notizen suchen (Dateinamen, Volltext). Existiert eine passende Notiz, diese mit Datum ergänzen statt eine Dublette anlegen. Notizen von Oliver nie überschreiben oder löschen.
2. Zielordner nach der Ordnerstruktur in "Claude Anleitung.md" (Vault-Wurzel) wählen, z. B. 10 Business/Job und Karriere, 20 Investment und Finanzen, 30 Haushalt und Freizeit, 40 Wissen, 60 Ideen, 70 Tools. Neuer, ungeordneter Input zuerst nach 00 Eingang. Passt kein Ordner, in 00 Eingang ablegen und darauf hinweisen.
3. Mehrere zusammengehörige Notizen (Review, Entwurf, Quellen) in einen gemeinsamen Unterordner des Themas legen, z. B. "Lebenslauf 2026/", und mit einer Projektnotiz per [[Wikilink]] verbinden.
4. Interne Firmenzahlen, Performance-Reviews, Vertrags- und Personalthemen sowie Gesundheit und Beziehung in den Unterordner Sensibel des jeweiligen Bereichs.
5. Dateiname: sprechender Titel ohne / \ : * ? " < > |. Frontmatter am Anfang: type, erstellt, status, bereich, tags, quelle, verwandt (siehe Claude Anleitung).
6. Im Chat nur kurze Zusammenfassung plus Vault-Pfad nennen.

## Vor dem Anlegen prüfen
- Liegt der Ziel-Pfad im verbundenen Vault-Ordner? Wenn der Vault nicht verbunden ist, Ordner anfordern (device_request_folder_access) statt die Notiz im Arbeitsordner zu parken.
- Bei einem Fehlgriff (Notiz im Arbeitsordner gelandet): Kopie im Vault anlegen, Inhalt vergleichen, Original erst nach Prüfung entfernen (Löschrecht dafür anfragen) und Oliver kurz informieren.

## Ausnahme
Nur wenn Oliver ausdrücklich verlangt, eine Textdatei in einen bestimmten Ordner zu legen, wird sie dort abgelegt. Das ist dann ein Ergebnis, kein Arbeitsnotiz-Ablegen.

## Regel für eigene Skills
Legt Oliver mit Claude einen neuen Skill an oder ändert einen und sagt das dazu, legt Claude ihn direkt im privaten Repo `owicke/claude-skills` unter `skills/<name>/SKILL.md` ab (Namensschema laut README, Tabelle dort ergänzen), erhöht `version` in `.claude-plugin/plugin.json`, committet und pusht. Der Skill kommt per Marktplatz-Synchronisierung in die App. Keine Skill-Karte und kein Upload zusätzlich, sonst ist er doppelt. Ist das Repo in der Sitzung nicht erreichbar, das sagen statt ihn anderswo zu speichern.
