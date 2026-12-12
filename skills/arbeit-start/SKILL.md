---
name: arbeit-start
description: "Zu Beginn jeder Aufgabe: Zugriff auf Olivers Mac mini (Gerät \"mac-mini-von-server-local\") prüfen und nutzen (Dateien, Fotos, Musik, Obsidian, Notizen, Metabot, Feedhub). Vor großen, langen Aufgaben zusätzlich Umfang, Modell und Freigaben einmal vorab klären."
---

# Arbeitsstart

Teil A gilt bei jeder Aufgabe. Teil B kommt bei großen, langen Aufgaben dazu (Wissen einarbeiten, Vault-Umbau, viele Dateien).

## Teil A: Mac mini prüfen


Olivers Mac mini ist per Desktop-App mit der Sitzung verbunden. Nicht annehmen, dass er fehlt, sondern jedes Mal prüfen.

### Ablauf zu Beginn

1. Lade per ToolSearch die Werkzeuge `mcp__remote-devices__get_device_info` und `mcp__remote-devices__device_bash` (und bei Bedarf `device_request_folder_access`, `device_list_dir`, `device_stage_files`, `device_commit_files`).
2. Rufe `get_device_info` auf. Ist `deviceName` der Mac mini ("mac-mini-von-server-local"), ist das Gerät erreichbar.
3. Schau in `connectedFolders`:
   - Ordner vorhanden: mit `device_bash` unter `$HOME/mnt/<Ordnername>` arbeiten.
   - Leer, aber Gerät erreichbar: das ist kein Grund zum Überspringen. Fordere die benötigten Ordner mit `device_request_folder_access` an. Gebräuchliche Ordner im Home-Verzeichnis: `feedhub`, `Music`, `Pictures`, `Documents`, `Downloads`, `Desktop`, `mcp`. Frage den Nutzer nur, wenn er nicht ansprechbar ist, nicht um Erlaubnis für die Anfrage selbst.
4. Fehlt das Gerät wirklich (Fehler, kein Gerät): erst dann überspringen und genau sagen, was fehlte.

### Weitere Werkzeuge auf dem Mac mini

- Apple Notizen: `mcp__remote-devices__Apple_Notizen__*`
- Yahoo-Mail: `mcp__remote-devices__yahoo-mail__*`
- Browser auf dem Gerät: `mcp__remote-devices__Claude_Browser__*` (nützlich für Linkprüfungen, wenn Claude in Chrome nicht gewählt ist; dafür ggf. `request_access`)
- Computersteuerung: `mcp__remote-devices__computer_*`
- Erinnerungen: nach einem passenden Tool suchen (ToolSearch "reminder").

### Regeln

- Bei Metabot-Läufen (unbeaufsichtigt) nie blockieren: Gerät prüfen, Ordner anfragen, weiterarbeiten.
- Nur lesen, wo der Auftrag nur Lesen sagt. Nichts löschen.
- Zugriff im Zweifel per Remote (Desktop-Bridge) statt Schritte als "nicht erreichbar" zu melden.

## Teil B: Großauftrag


Oliver hat oft keine Zeit, Zwischenstände zu prüfen. Ständige Rückfragen kosten ihn viel Zeit. Darum: einmal gründlich vorab klären, dann liefern.

### 1. Vorabcheck (eine einzige Rückfrage-Runde, höchstens vier Fragen)
- **Umfang messen**: Dateien zählen, Textmenge schätzen (Tokens ≈ Zeichen ÷ 4). Sagen, was realistisch vollständig lesbar ist und was nicht.
- **Modell prüfen**: Reicht das gewählte Modell für Tiefe und Umfang? Wenn nicht (z. B. viel Lesen und Synthese mit einem kleinen oder schnellen Modell), Oliver ausdrücklich darauf hinweisen und ein stärkeres Modell empfehlen.
- **Lesetiefe festlegen**: vollständig, Kernteil oder Auszug, und wofür. Nie still Auszüge lesen und als Vollauswertung ausgeben.
- **Relevanzfilter**: Olivers Bereiche und Ziele lesen (Memory `areas/lebensbereiche-und-ziele.md`, Vault `Lebensbereiche und Gremien – Landkarte`, `Jahresziele und Someday-Maybe`). Irrelevantes nicht ausarbeiten.
- **Vorhandenes lesen**: Vault-Struktur, `Claude Anleitung.md`, bestehende Notizen zum Thema, BEVOR Strukturen gebaut werden.
- **Freigaben holen**: Löschrechte (device_request_delete_permission für den genauen Ordnerpfad), Ablageort, ob umgebaut werden darf oder nur vorgeschlagen.
- **Abbruchkriterium**: Was tun, wenn das Budget nicht reicht (Prioritätenliste).

### 2. Durcharbeiten
- Nach der Klärung keine weiteren Rückfragen. Bei Unklarheit die vernünftigste Lesart wählen und in der Notiz vermerken.
- Aufgabenliste führen; Zwischenmeldungen nur, wenn sich am Ergebnis etwas Wesentliches ändert.
- Neuer Input zuerst in den Eingang des Vaults (sobald die neue Architektur gilt), mit Import-Notiz.
- Jede Quellennotiz mit `lesetiefe` und Abschnitt "Anwendung für Oliver".
- Vor dem Abschluss prüfen: Links, Dubletten, Frontmatter, Stichprobe der Inhalte.

### 3. Abschluss
Eine Meldung: was fertig ist, was offen ist und wo es liegt, welche Entscheidungen Oliver treffen muss. Deutsch, du-Form, Halbgeviertstrich.
