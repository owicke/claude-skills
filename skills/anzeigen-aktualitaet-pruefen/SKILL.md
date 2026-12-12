---
name: "anzeigen-aktualitaet-pruefen"
description: "Vor jeder Ausgabe oder jedem Export von Stellen, Immobilien- und Deal-Anzeigen (Job-Radar, Immo-Radar, Dealboard, Zeitung) prüfen, ob die Anzeige noch online ist."
---

# Anzeigen auf Aktualität prüfen

Oliver (du-Form, Deutsch, keine Emojis, Gedankenstrich als Halbgeviertstrich) will in Job-Radar, Rheintal Immo-Radar, Dealboard und in der Zeitung (Feedhub) nur Anzeigen sehen, die tatsächlich noch online sind. Daten aus einem Artefakt oder einem früheren Lauf zu übernehmen, ohne den Link zu öffnen, ist ein Fehler.

## Wann anwenden
- Immer, bevor Anzeigen angezeigt, zusammengefasst, bewertet oder in den Eingangsordner der Zeitung (inbox/jobs.json, immo.json, deals.json) geschrieben werden.
- Bei jedem Lauf der Artefakte Job-Radar, Immo-Radar und Dealboard, auch beim Auffrischen alter Einträge.
- Wenn Oliver meldet, dass Anzeigen nicht mehr online sind.

## Vorgehen
1. Jeden Link einzeln öffnen, mit dem Browser (Claude in Chrome oder eingebauter Browser). Die Shell und einfache Abrufe werden von den Portalen oft geblockt (403) und reichen nicht aus.
2. Als nicht mehr online zählt: HTTP 404 oder 410, Weiterleitung auf eine Such- oder Übersichtsseite, oder Hinweise wie "nicht mehr verfügbar", "Stelle besetzt", "Inserat entfernt", "abgelaufen", "no longer available", "has expired".
3. Online-Anzeigen übernehmen, tote Anzeigen weglassen. Im Radar-Artefakt den Status auf abgelaufen setzen und das Prüfdatum notieren.
4. Nicht prüfbare Links (Login-Wand, Bot-Sperre) nicht stillschweigend als aktiv ausgeben: als "nicht geprüft" kennzeichnen oder weglassen.
5. Im Export und in der Antwort das Prüfdatum nennen ("Stand 31.10., Links geprüft") und die Zahl der entfernten Anzeigen angeben.

## Je Artefakt
- Job-Radar: Stellen mit Status neu oder aktiv vor der Auswahl der besten Treffer prüfen. Abgelaufene nie in die Top-Liste aufnehmen. Fristen und Ablaufdaten aus dem Inserat beachten.
- Rheintal Immo-Radar: Kauf- und Mietinserate prüfen. Inserate sind oft nach wenigen Wochen vergeben. Das Datum der letzten Aktualisierung immer mitführen. Daten, die älter als eine Woche sind, nie ungeprüft ausgeben.
- Dealboard: Aktionen haben Ablaufdaten und Codes. Abgelaufene Aktionen und nicht mehr gültige Codes entfernen, Enddatum anzeigen.
- Zeitung (Feedhub): Auf dem Mac mini läuft der Job linkcheck (alle 3 Stunden) und entfernt tote Karten aus jobs, immo und deals. Das ersetzt die Prüfung im Lauf nicht, sie fängt nur Anzeigen ab, die später verschwinden.

## Nicht tun
- Keine Anzeige aus dem Gedächtnis oder aus dem Artefakt-Bestand als aktuell ausgeben.
- Keine Anzeige löschen, nur weil ein Portal Bots blockt. Dann ist das Ergebnis unklar.