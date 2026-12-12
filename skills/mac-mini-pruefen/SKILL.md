---
name: mac-mini-pruefen
description: Zu Beginn jeder Aufgabe prüfen, ob Claude Zugriff auf Olivers Mac mini hat (Gerät "mac-mini-von-server-local"), und dann Dateien, Shell und lokale Tools dort nutzen statt Schritte zu überspringen. Immer verwenden bei Metabot-Läufen, Feedhub, Musik, Fotos, Obsidian, Notizen, Erinnerungen und allem, was lokale Dateien braucht.
---

# Mac mini zuerst prüfen

Olivers Mac mini ist per Desktop-App mit der Sitzung verbunden. Nicht annehmen, dass er fehlt, sondern jedes Mal prüfen.

## Ablauf zu Beginn

1. Lade per ToolSearch die Werkzeuge `mcp__remote-devices__get_device_info` und `mcp__remote-devices__device_bash` (und bei Bedarf `device_request_folder_access`, `device_list_dir`, `device_stage_files`, `device_commit_files`).
2. Rufe `get_device_info` auf. Ist `deviceName` der Mac mini ("mac-mini-von-server-local"), ist das Gerät erreichbar.
3. Schau in `connectedFolders`:
   - Ordner vorhanden: mit `device_bash` unter `$HOME/mnt/<Ordnername>` arbeiten.
   - Leer, aber Gerät erreichbar: das ist kein Grund zum Überspringen. Fordere die benötigten Ordner mit `device_request_folder_access` an. Gebräuchliche Ordner im Home-Verzeichnis: `feedhub`, `Music`, `Pictures`, `Documents`, `Downloads`, `Desktop`, `mcp`. Frage den Nutzer nur, wenn er nicht ansprechbar ist, nicht um Erlaubnis für die Anfrage selbst.
4. Fehlt das Gerät wirklich (Fehler, kein Gerät): erst dann überspringen und genau sagen, was fehlte.

## Weitere Werkzeuge auf dem Mac mini

- Apple Notizen: `mcp__remote-devices__Apple_Notizen__*`
- Yahoo-Mail: `mcp__remote-devices__yahoo-mail__*`
- Browser auf dem Gerät: `mcp__remote-devices__Claude_Browser__*` (nützlich für Linkprüfungen, wenn Claude in Chrome nicht gewählt ist; dafür ggf. `request_access`)
- Computersteuerung: `mcp__remote-devices__computer_*`
- Erinnerungen: nach einem passenden Tool suchen (ToolSearch "reminder").

## Regeln

- Bei Metabot-Läufen (unbeaufsichtigt) nie blockieren: Gerät prüfen, Ordner anfragen, weiterarbeiten.
- Nur lesen, wo der Auftrag nur Lesen sagt. Nichts löschen.
- Zugriff im Zweifel per Remote (Desktop-Bridge) statt Schritte als "nicht erreichbar" zu melden.
