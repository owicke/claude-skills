---
name: "apple-notizen-auf-mac-mini"
description: "Apple-Notizen auf Olivers Mac mini suchen, ergänzen oder umgliedern: erst Notizen-Werkzeuge, bei Umbau per Computersteuerung, mit Absprache und Prüfung."
---

# Apple-Notizen auf dem Mac mini bearbeiten

Gilt für Anfragen wie "schau in meinen Apple-Notizen", "füg das in die Notiz ... ein" oder "gliedere die Notiz um". Antworten auf Deutsch, per du.

## Vorbereitung
- Zuerst prüfen, ob die Sitzung mit dem Mac mini verbunden ist (mcp__remote-devices__-Werkzeuge vorhanden). Falls nicht: sagen, dass die Sitzung nicht verbunden ist, und Oliver bitten, den Chat in der Claude-Desktop-App auf dem Mac mini zu öffnen.
- Die Werkzeuge "Apple_Notizen__*" und die computer_*-Werkzeuge sind aufgeschoben und müssen vorher per ToolSearch geladen werden.
- Vor der Antwort auch im Obsidian-Vault "Oliver Memory" nachsehen (Documents/Obsidian auf dem Mac mini). Ist der Ordner nicht verbunden, kurz erwähnen, dass Oliver ihn in der Desktop-App neu hinzufügen muss.
- Aufgaben auf dem Mac mini immer mit Oliver abstimmen. Oliver kann von unterwegs nichts am Mac mini freigeben. Rückfragen deshalb im Chat stellen, nicht auf Dialoge am Mac mini warten.

## 1. Suchen und lesen
- search_notes mit mehreren Stichworten parallel (z. B. Weihnachten, Ausflug, Eltern), dann read_note für die passenden Treffer.
- Dem Nutzer die Kandidaten mit Ordner nennen und fragen, welche Notiz gemeint ist, wenn es mehrere gibt.

## 2. Nur ergänzen
- append_to_note hängt Text am Ende an. Das genügt, wenn nur etwas hinzukommt.
- Mit append_to_note lassen sich bestehende Zeilen nicht verschieben oder ändern.

## 3. Umgliedern oder ändern (Computersteuerung)
1. computer_resolve_access mit dem Namen "Notes" (nicht "Notizen"), dann computer_request_access mit dem zurückgegebenen Eintrag (com.apple.Notes).
2. Hintergrundsteuerung (computer_app_*) wählt in der Notizenliste keine Notiz aus. Der Editor zeigt weiter die zuvor geöffnete Notiz. Dort nicht tippen. Oft ist das eine geteilte Notiz.
3. Deshalb Vollsteuerung per computer_request_full_control anfordern und vorher im Chat sagen, warum.
4. computer_open_application "Notes", damit die App vorn ist. Sonst lehnt der Klick ab, weil der Finder vorn liegt.
5. Screenshot machen, die Notiz in der Liste anklicken und per Screenshot prüfen, dass im Editor der richtige Titel steht, bevor getippt wird.
6. Beim Ersetzen von Text zuerst in die Zeile klicken, cmd+links für den Zeilenanfang, dann mit cmd+shift+unten oder cmd+shift+rechts markieren. Per Screenshot prüfen, wo die Markierung beginnt. Home allein setzt den Cursor nicht zuverlässig an den Zeilenanfang.
7. Danach mit computer_zoom auf den Editor das Ergebnis kontrollieren und fehlerhafte Zeilen korrigieren.
8. Am Ende computer_release_full_control aufrufen.

## Abschluss
- Dem Nutzer kurz sagen, was in welcher Notiz geändert wurde. Bestehende Formulierungen nicht stillschweigend korrigieren, auch nicht offensichtliche Tippfehler. Stattdessen erwähnen, dass sie unverändert geblieben sind.
- Alles gemeinsam Erarbeitete (Skripte, Analysen, Ideen) zusätzlich als Notiz im passenden Ordner des Obsidian-Vaults ablegen, sobald der Vault verbunden ist.