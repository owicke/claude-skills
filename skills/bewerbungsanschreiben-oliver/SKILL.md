---
name: "bewerbungsanschreiben-oliver"
description: "Anschreiben für Olivers Bewerbungen (Schweiz, DE/EN): Motivationsinterview, Thread aus dem ganzen CV, Haltung und Begeisterung, kritisch prüfen, PDF im Layout bauen, CV-Prozess, Dossier, Ablage."
---

# Bewerbungsanschreiben für Oliver

Gilt für jedes neue Anschreiben (Deutsch oder Englisch) und für das ganze Bewerbungspaket (Brief, CV-Varianten, Zeugnis-Dossier). Ergänzt das Skill `schweizer-lebenslauf-dossier` (CV, Dossier, Grenzgänger-Regeln). Dieses Skill ist der eine Ort für: Ablauf in Stufen, Thread und Haltung, kritische Prüfrunde, Copywriting-Methoden, PDF-Bau, CV-Prozess aus dem Leica-Projekt und Ablage. Beim Briefschreiben zusätzlich die Skills `copywriting` und `copy-editing` aufrufen (nach der Faktensammlung, vor dem PDF-Bau). Ansprache: du. Keine Emojis, Halbgeviertstrich statt Gedankenstrich. Mac-mini-Zugriff vorher mit `mac-mini-pruefen` klären, Aktionen dort mit Oliver abstimmen.

Grundregel: Ein Brief, der nur korrekt, belegt und fehlerfrei ist, ist zu wenig. Der erste LLB-Entwurf (04.12.2026) erfüllte alle Regeln und war trotzdem flach: CV-Fakten in Reihenfolge, ohne Thread, ohne Energie. Oliver: "So würde ich mich nicht einstellen." Belegt sein ist die Mindestanforderung, ein Brief muss zusätzlich einen Menschen mit Haltung und Lust auf genau diese Stelle zeigen.

## 0. Ablauf in Stufen (so entstand das Leica-Paket, so ab jetzt arbeiten)
1. Anzeige sichern, CV-Master und frühere Briefe lesen (Abschnitt 1).
2. Faktenbasis aus dem GANZEN CV (Abschnitt 2a): jede Zeile der aktuellen Stationen, Zusatzinformationen, Weiterbildungen, Skills, dazu die Gedächtnisnotizen und die Vault-Notizen. Nicht nur die Spitzen-Kennzahlen.
3. Motivationsinterview mit Oliver (Abschnitt 2a2): Er diktiert, was ihn an dieser Stelle selbst begeistert. Ohne dieses Interview wird kein Brief geschrieben. Danach den Thread festlegen (Abschnitt 2b), erst dann schreiben.
4. Entwurf v1 bauen und das ganze Paket ablegen (Brief, CV, Zeugnisse, Gesamt-PDF). Nicht auf Rückfragen warten, wenn Standardannahmen tragen: mit Annahmen bauen und sie offen nennen (Lehre vom 04.12.2026: Wer auf Antworten wartet, hat nichts abgelegt).
5. Kritikrunde (2d), Umschreiben, Copy-Prüfung (2e). Jede neue Briefversion sofort auf dem Mac mini ablegen (Standing-Freigabe von Oliver vom 04.12.2026, er liest dort): Brief und Gesamt-PDF ersetzen, die alte Fassung wandert vorher nach `_alt_<datum>/`. Die Vorschau zusätzlich im Chat senden. Keine Rückfrage vor dem Ablegen.
6. Mehrere kleine Runden sind der Normalfall. Der Leica-Brief wurde von einer Aufgabenaufzählung zu einem Einstieg über den Kundennutzen mit eigener Haltung ("ein Launch beginnt mit einer klaren Value Proposition") umgebaut, der CV brauchte rund 30 Versionen. Früh zeigen, kritisieren, nachziehen.
7. Abschluss: PDFs prüfen (eine Seite, Textebene, Bild), Gesamt-PDF neu bauen, Vault-Notiz und Projektdokument nachziehen.

## 1. Vorbereitung
1. Vault "Oliver Memory" zuerst prüfen (`10 Business/Job und Karriere/`): Notizen zur Firma, `Anschreiben 2015–2025 – Analyse und Lehren`, `Bewerbungsvorbereitung und Vorlagen`, CV-Notiz.
2. Aktuellen CV lesen (`_lebenslauf/_CH_formell/build/`, neueste Version, EN-Fassung bei englischem Brief). Jede Aussage im Brief muss zum CV passen.
3. Frühere Anschreiben als Referenz im Bewerbungsordner (`_bewerbungen/<datum>_<firma>_<stelle>/cover_letter_owicke.pdf`). Wurde eine frühere Bewerbung bei derselben Firma erfolgreich, nur Layout und Aufbau übernehmen, die frühere Bewerbung im Brief nicht erwähnen. Fragenlisten und Gesprächsnotizen aus früheren Runden (Unterordner "Vorstellungsgespräch") zeigen Olivers echte Neugier und sind Quelle für Schluss und Motivation.
4. Stellenanzeige vollständig sichern: WebFetch liefert oft nur den Anfang. Zuverlässig: Anzeige im Browser auf dem Mac mini öffnen (`request_access` für die Domain), dann per `javascript_tool` den Text des Anzeigen-Iframes lesen (`document.querySelector('iframe').contentDocument.body.innerText`). Daraus ein PDF bauen (WeasyPrint auf dem Mac mini: `python3 -m weasyprint in.html out.pdf`), mit Quelle und Datum im Kopf, und im Bewerbungsordner als `stellenanzeige_<firma>_<stelle>.pdf` ablegen.

## 2. Inhaltliche Regeln (aus Olivers Korrekturen)
- Nur Aussagen, die Oliver selbst bestätigt hat oder die im aktuellen CV stehen. Keine Prozessdetails, Zahlen oder Fähigkeiten aus Annahmen ergänzen (Beispiel Fehler: Battlecards, Lead-Definition, "English contracts" waren erfunden).
- Zurückhaltend schreiben. Kein Produkt- oder Portfolio-Wissen der Zielfirma vorführen (keine Produktnamen, keine Aufzählung von Geräten). Der Bezug zur Firma entsteht über die Stelle.
- Banales und Selbstverständliches nicht aufzählen (Spec-Sheets, Info-Sheets, "Positionierung" als Einzelpunkt). Die Aufgaben der Anzeige in einem fließenden Absatz spiegeln, in Olivers Worten und nur mit bestätigten Punkten.
- Keine Texte als selbst geschrieben ausgeben, wenn KI-Unterstützung im Spiel war. Rolle genau benennen ("led" nur, wenn bestätigt; sonst "took part", "worked on").
- Noch nicht laufende Dinge nicht als laufend nennen (Beispiel Customer Satisfaction Survey). Aufbau-Stand ehrlich formulieren ("currently setting up").
- Tiefe der Kompetenz genau so benennen, wie Oliver sie beschreibt. Beispiel CRM: Er hat nur begrenzte CRM-Erfahrung und arbeitet immer an der Schnittstelle zum CRM (Lead-Qualifizierung MQL/SQL definiert, CRM-Anforderungen als User Stories, Formulare). Das so sagen und nicht "CRM-Erfahrung" behaupten. Eine Station, in der er die Kompetenz nicht hatte (SIMPLON: kein CRM-Einsatz, nur technische Koordination der Schnittstellen bis 08/2017), nicht als Beleg dafür benutzen.
- Keine Namen oder Randfakten, die dem Thread nicht dienen. Jeder Satz muss die Anzeige oder die These bedienen (Beispiel Fehler: Allianz als Freelance-Kunde ohne erkennbaren Zweck).
- Vor der Erwähnung einer früheren Station prüfen, wie es dem Arbeitgeber heute geht (SIMPLON ist in Insolvenz): Solche Stationen nur leise als Nebensatz nennen, nie als Aushängeschild. Arbeitgeberbewertungen und Betriebsklima (Kununu, Glassdoor, Bauchgefühl) nicht in den Brief schreiben, das Thema gehört ins Gespräch.
- Alte Stationen (SIMPLON, Freelance) nicht in den Einstieg stellen. Marketing war dort ein anderes Handwerk, der Einstieg gehört zur aktuellen, relevanten Arbeit. Ältere Stationen nur, wenn sie genau eine Anforderung belegen, die sonst fehlt.
- Englischumfang: "at least half of my daily work in recent years has been in English, in global teams" (ohne Verträge).
- Wohnort und Präsenz: Anzeigen mit Wohnsitz-Pflicht aktiv ansprechen (Immobiliensuche, geplanter Umzug der Familie, bis dahin Grenzgängerbewilligung G, Pendelzeit, Präsenz vor Ort). Ohne Pflicht nur einen Satz. Bei Anzeigen in der Schweiz und in Liechtenstein steht der geplante Umzug der Familie ins Schweizer Rheintal immer im Brief (Leica und LLB), nur als Plan, ohne Aussage zu Bewilligung oder Grenzgängerstatus. Der Satz gehört in einen thematisch passenden Absatz (zum Beispiel an den Firmenbezug), nie als einzelner Satz allein, und nennt den Bezug zur Region der Firma. Beispiel: "Meine Familie und ich wollen kurz- bis mittelfristig ins Schweizer Rheintal ziehen, in die Region der LLB."
- B2B-Erfahrung belegen, auch aus der Freelance-Zeit (Video, Animation und 3D-Content für Firmenkunden), wenn die Anzeige Erfahrungsjahre verlangt.
- Wortdoppelungen im ersten Satz vermeiden, Satzlänge unter etwa 25 Wörtern, kein Absatz über fünf Sätze.
- Fluss vor Faktenliste: Ein Brief darf nicht aus aneinandergereihten Kurzsätzen bestehen ("Ich bin X. Ich mache Y. Ich kenne Z."), das wirkt hölzern. Sätze verbinden (Nebensatz, Rückbezug auf den Einstieg, "doch", "dabei"), Fakten als Olivers Handlung formulieren ("habe ich vorgestellt" statt "durfte ich präsentieren"). Kein unterwürfiges "durfte", keine Wörter wie "Seniorität" im Brief. Ein Satz, der nur ein Fakt ohne Bezug zur Stelle ist, wird an den Absatz gehängt, zu dem er gehört. Dabei keine Fakten, Zahlen oder Haltungen ergänzen, die Oliver nicht bestätigt hat.
- Die aktuelle Stelle nicht zu eng fassen: Ein Satz wie "Diese Rolle übe ich heute bei PHENOGY aus" behauptet, die Aufgaben deckten sich mit der Zielstelle. Oliver macht in der Regel breiteres (bei PHENOGY zusätzlich Marketing Operations, Prozess, Website, Events). Die Verbindung über die Arbeitsweise herstellen ("arbeite dabei an vielen Schnittstellen") und die Aufgaben nennen, die zur Anzeige passen.
- Grenzen aus Olivers Korrekturen: Er besitzt bei PHENOGY nur den Prozess Product Marketing Management im ISO-System. Die Award-Einreichung hat er selbst geleitet, mit dem Product Manager nur für die technische Abstimmung. Bei Ivoclar hat er die Schnittstelle PM–PCM und die MDR-Freigabeprozesse nicht gestaltet.

## 2a. Faktenbasis und Thread (vor dem ersten Satz)
- Den ganzen CV lesen, nicht nur die Erfolgszahlen. Gerade die Details tragen den Brief: bei PHENOGY etwa Product Marketing zwischen Produktentwicklung und Vertrieb, Teams in Europa und den USA, Lead-Qualifizierung MQL/SQL, CRM-Anforderungen als User Stories, Formulare, Agentursteuerung, IT-Abstimmung, hauseigener Copywriter. Bei Ivoclar Product Owner der Kommunikationsstrategie mit Produktmanagement und lokalen Marketing Managern, drei Launch-Konzepte, präsentiert Direktoren und Leitern der Business Units (Oliver, 04.12.2026; der CV v1.21 sagt noch "Geschäftsleitung der Business Unit" und weicht damit ab, Oliver darauf hinweisen). Dazu Weiterbildungen (PSM I, agiles Projektmanagement, Copywriting-Kurs, KI-Kurse) und Zusatzinformationen.
- Anforderungstabelle: jeden Punkt der Anzeige gegen den Beleg im CV stellen (belegt / teilweise / Lücke) und die Schlüsselbegriffe der Anzeige notieren.
- Thread = der Kernbegriff der Anzeige, den Olivers Laufbahn am stärksten belegt. Beispiel LLB: "zentrale Schnittstelle". Olivers gesamte Arbeit liegt an Übergaben (Produkt und Markt, Marketing und Vertrieb, Marketing und CRM, Fachbereich und Agentur). Der Thread entscheidet Einstieg, Reihenfolge und was weggelassen wird. Nach dem Thread sortieren, nicht nach Arbeitgebern.
- Die grösste Lücke im Thread ehrlich einbauen (Beispiel: CRM nur von der Schnittstelle, keine Bankerfahrung), in einem Satz und mit Neugier statt Entschuldigung.
- Lieber kurz bei Oliver nachfragen, wenn der Thread unklar ist (Was reizt dich an der Stelle? Wo liegt deine Tiefe, wo nur Schnittstelle?). Antwortet er nicht, mit der besten belegten Annahme bauen und sie als "bitte bestätigen" markieren.

## 2a2. Motivationsinterview mit Oliver (immer Teil des Briefs)
Grund: Begeisterung lässt sich aus einem CV nicht ablesen. Der erste LLB-Entwurf war flach, weil Claude nur CV und Anzeige hatte. Wenn Oliver die Motivation in seinen eigenen Worten liefert, hat der Brief eine echte Stimme und Claude muss nichts erfinden.
- Wann: nach dem Sichern der Anzeige und der Anforderungstabelle (2a), vor dem ersten Entwurf. In derselben Antwort, in der Claude die Anzeige gesichert hat, die Fragen stellen und parallel schon den Entwurf v1 mit klar markierten Annahmen bauen, damit nichts stillsteht.
- Form: ein kurzer, auf die Anzeige zugeschnittener Fragenblock im Chat, 5 bis 7 nummerierte Fragen, Freitext. Oliver diktiert oder antwortet in Stichworten, ganze Sätze sind nicht nötig. Kein Multiple-Choice, weil die Antworten seine Worte sein sollen.
- Standardfragen (an die Stelle anpassen, Begriffe aus der Anzeige verwenden):
  1. Was an dieser Stelle findest du selbst am spannendsten? Ein bis zwei Sätze, so wie du es einem Freund erzählen würdest.
  2. Welche Aufgabe aus der Anzeige würdest du am liebsten sofort anpacken, und warum?
  3. Wann hast du etwas Ähnliches gemacht, und welcher Moment davon hat dir am meisten Freude gemacht? Eine konkrete Szene genügt.
  4. Was reizt dich an dieser Firma, Branche oder Marke wirklich? Nur was du tatsächlich denkst, "nichts Besonderes" ist eine gültige Antwort.
  5. Wo liegt bei dir echte Tiefe, wo arbeitest du eher an der Schnittstelle? Das entscheidet, wie der Brief die Kompetenzen benennt.
  6. Was willst du im Gespräch unbedingt fragen oder besprechen? Das wird der Schluss.
  7. Gibt es etwas, das der Brief nicht behaupten oder nicht erwähnen soll?
- Diktat und Spracherkennung: Namen werden oft verhört (PHENOGY als "Fenergy") und Arbeitgeber verwechselt ("im Moment für Ivoclar" war PHENOGY). Antworten immer gegen den CV lesen, die Lesart in einem Satz nennen und nicht stillschweigend übernehmen.
- Antworten wie "weiß nicht, ob man das erwähnen sollte" ernst nehmen: kurz sagen, ob es in den Brief gehört (Werte und Marke ja, wenn konkret; Klima oder Hörensagen nein) und warum.
- Firmenwerte: Wenn Oliver die Werte der Firma wissen oder nutzen will, die gelebten Werte aus Arbeitgeberprofil, Karriereseite und Geschäftsbericht recherchieren (Quelle und Stand nennen), drei bis fünf auflisten, jedem einen belegten Bezug aus Olivers Laufbahn zuordnen, einen empfehlen und von Oliver bestätigen lassen. Im Brief erscheinen ein bis zwei Werte in einem Satz, der den eigenen Bezug nennt (Beispiel LLB: "Dass sie sich als verbindend und kreativ versteht, entspricht meiner Arbeitsweise: Menschen und Themen zusammenzubringen und daraus Kampagnen zu entwickeln."), nie als Aufzählung und nie ohne Beleg. Der Wert, der den Thread der Stelle trägt (hier "verbindend"), steht an erster Stelle.
- Verarbeitung: Olivers Worte und Bilder behalten, nicht glätten oder aufblähen. Aus Antwort 1 und 2 entstehen Einstieg und Begeisterungssatz, aus 3 ein konkreter Beleg, aus 5 die genaue Kompetenzformulierung, aus 6 der Schluss, aus 7 rote Linien. Was er nicht beantwortet, bleibt aus dem Brief heraus oder wird als "bitte bestätigen" markiert.
- Ablage: Antworten als kurze Notiz "Motivation <Firma>" im Projektdokument und im Vault (`10 Business/Job und Karriere/`) festhalten. Sie sind zugleich Material für die Gesprächsvorbereitung (Selbstpräsentation, eigene Fragen an das Team).
- Gilt auch, wenn Oliver schnell sein will: Die Fragen sind in zwei Minuten diktiert und sparen mehrere Korrekturrunden.
- Nicht erreichbar oder keine Antwort (unbeaufsichtigter Lauf): mit der besten belegten Annahme aus Anzeige, CV und früheren Fragenlisten bauen, die Annahmen oben im Ergebnis nennen und die Fragen trotzdem mitschicken.

## 2b. Begeisterung und Haltung
- Fakten allein lesen sich wie ein Lebenslauf in Sätzen. Ein Brief braucht mindestens eine Stelle, an der man merkt, dass Oliver diese Stelle will und warum.
- Begeisterung konkret festmachen: an einem Merkmal der Stelle aus der Anzeige ("Dass Ihre Stelle Marke, Content und CRM verbindet, reizt mich sehr") und nicht an der Firma im Allgemeinen. Erste Person, aktive Verben (reizt mich, freue mich, möchte mitentwickeln), ein bis zwei Sätze, keine Superlative, kein Ausrufezeichen.
- Der Einstieg darf eine Haltung vertreten, die sich aus Olivers Laufbahn ableiten lässt ("Kampagnen gelingen an den Übergaben"). Sie bleibt Olivers Standpunkt und wird im Chat zur Bestätigung aufgelistet.
- Der Schluss gibt dem Gespräch ein Thema aus Olivers echtem Interesse (Quellen: Fragenlisten, Gesprächsnotizen, Vault), zum Beispiel wie aus einer Markenkampagne ein CRM-Dialog wird und woran gemessen wird, ob er wirkt.
- Der Schluss im Brief bleibt vorsichtig und stellt keine Ansprüche an die Firma. Bei Senior-Stellen kein Alltagsfragen ("was macht man selbst, was steuert man", "wie sieht der Arbeitsalltag aus"), das klingt naiv, und keine Frage nach dem Erfolgsmassstab nach einem Jahr oder eine Aufzählung von Themen: Solche Fragen ("Woran zeigt sich der Erfolg der Position nach einem Jahr?") hebt Oliver für das Vorstellungsgespräch auf, sie gehören in die Gesprächsvorbereitung (Notiz im Projektdokument). Im Brief genau ein zurückhaltender Satz, zum Beispiel: "Ich freue mich auf ein Gespräch und darauf, mehr darüber zu erfahren, wie sich die Rolle bei der LLB definiert."
- Motivation nur aus dem Motivationsinterview (2a2), aus Olivers Worten oder aus der Anzeige ableiten. Eine erfundene Familiengeschichte oder Firmenliebe ist verboten.
- Anfang und Schluss bleiben am meisten hängen, dort gehören Haltung, Begeisterung und Gesprächsaufhänger hin.
- Kennzahlen stehen im CV und nicht im Brief. Im Brief zählen Urteil, Thread und Arbeitsweise.

## 2c. Aufbau
1. Einstieg: Haltung, Bezug zur Stelle, Begeisterung, Bewerbungssatz (Betreff wiederholen nur, wenn es den Satz nicht auslöst).
2. Ein bis zwei Absätze Beleg entlang des Threads, aktuelle Stationen zuerst.
3. Die Lücke oder die genaue Tiefe einer Kompetenz in ein bis zwei Sätzen, belegt.
4. Optionaler Wechselsatz: Was ist neu an der Branche, was ist vertraut (viele Beteiligte, erklärungsbedürftige Produkte).
5. Schluss mit konkretem Gesprächsthema.

## 2d. Kritikrunde: Berater- und Einstellungstest
Wenn Oliver sagt, ein Brief sei zu nüchtern, schwach oder gebe nur den CV wieder, oder vor jedem Versand:
1. Brief 30 Sekunden lesen wie ein Berater oder Entscheider, ohne CV daneben. Was bleibt hängen? Wer ist der Mensch? Was würde ich im Gespräch fragen? Merkt man, dass er die Stelle will?
2. Prüffragen: Wiederholt der Brief nur den CV? Gibt es einen Thread aus dem Kernbegriff der Anzeige? Besteht der erste Satz den Austauschtest? Beginnt er mit einer alten Station? Wird die naheliegende Gegenfrage beantwortet (Branche, Kompetenztiefe)? Dient jeder Satz dem Thread (Randnamen raus)? Ist Begeisterung konkret vorhanden? Gibt der Schluss dem Gespräch ein Thema?
3. Einstellungstest, ehrlich: Würde ich einladen? Als "muss ich treffen" oder nur "vielleicht"? Woran liegt es?
4. Ergebnis an Oliver: Befundliste (3 bis 6 Punkte), Urteil, was beibehalten wird.
5. Kritisiert Oliver die neue Fassung erneut, nicht verteidigen: seine Korrekturen kommen aus der Kenntnis seiner eigenen Laufbahn. Den ganzen CV und die Memory-Notizen erneut gegen den Brief lesen und den Thread ändern, nicht nur Formulierungen.
6. Challenge-Runde (bei jedem Entwurf, auch ohne Kritik von Oliver; Ergebnis kurz im Chat nennen):
   - Einstieg: Passt der erste Satz zur Stelle oder nur zu "Marke" im Allgemeinen (Austauschtest)? Mit Kernverb und Kernbegriff der Anzeige abgleichen (LLB: planen, steuern, realisieren; zentrale Schnittstelle), zwei bis drei Alternativen nennen, eine empfehlen und begründen.
   - Anzeigen-Abgleich: Jede Aufgabe, die der Brief als Interesse, Wunsch oder Fähigkeit nennt (Agenturen steuern, Budget, Führung, Events), muss in der Anzeige stehen. Sonst raus oder als Annahme markieren. Beispiel: "Steuerung von Agenturen" stand bei der LLB nicht in der Anzeige, nur "planen, steuern und realisieren" von Kampagnen.
   - CV-Abgleich: Jede Aussage gegen die aktuelle CV-Zeile lesen. Abweichungen an Oliver melden, auch wenn der CV falsch ist (Beispiel: CV nannte "Geschäftsleitung der Business Unit", Oliver meint Direktoren und Leiter der Business Units).
   - Fragen-Test: Wirft eine Formulierung mehr Fragen auf, als sie beantwortet ("vor allem über die Website")? Dann durch einen konkreten, im CV belegten Beleg ersetzen ("Website-Relaunch umgesetzt").
   - Bezugs-Test: Gilt eine Erfahrung über die ganze Laufbahn (zum Beispiel erklärungsbedürftige Produkte schon als Freelancer)? Dann so breit formulieren und nicht auf die letzten Stationen verengen. Umgekehrt keine Aussage breiter oder enger machen, als sie belegt ist (die aktuelle Stelle nicht auf die Zielrolle zuschneiden).
   - Wortwahl-Test: Verben auf falsche Bilder prüfen ("selbst produziert" klingt nach "alles selbst gefilmt"). Die Spannweite nennen (vom eigenen Dreh bis zur Leitung von Teams).
   - Schluss-Test: Gesprächsformeln sprechbar und vorsichtig? "Darüber komme ich gerne mit Ihnen ins Gespräch" klingt gestelzt, ein Katalog von Fragen oder die Frage nach dem Erfolgsmassstab im Schluss wirkt fordernd.

## 2e. Copywriting- und Copy-Editing-Methoden für Briefe
- Diagnose zuerst, in einem Satz mit Beleg: A = leer oder generisch (aus Fakten und Anzeige aufbauen, nie Fakten erfinden). B = echte Stimme vorhanden (Olivers Wortwahl, Reihenfolge, Auslassungen sind Entscheidungen, behalten und schärfen). C = Punktkorrektur (nur das Verlangte ändern; bei Oliver heisst Korrektur: nur Rechtschreibung, Grammatik, Satzfluss).
- Zerlegen und sperren: Brief in Einheiten teilen (Einstieg, Beleg-Absätze, Lücke, Schluss). Je Einheit 2 bis 3 Kandidaten schreiben, den besten wählen, den schwächsten Mangel beheben, sperren. Danach das Ganze einmal auf Fluss lesen.
- Drei-Fragen-Test für jeden Satz: Kann man es sich vorstellen? Ist es beweisbar oder widerlegbar? Würde ein anderer Bewerber denselben Satz schreiben (Austauschtest)? Dreimal bestanden = behalten, sonst aus den Fakten neu schreiben oder im Chat als [NEED: ...] markieren (nie ins PDF).
- Pointen rationieren: ein bis zwei Stärkepunkte (Einstieg, Schluss), der Rest ist sachlich und konkret. Höchstens ein Weisheitssatz pro Brief.
- Verboten (KI-Muster): Kontrastformeln (nicht X, sondern Y), Negationslisten, nachgeschobene Aufzählungen am Satzende, selbstbeantwortete Fragen und Doppelpunkt-Enthüllungen, Stockphrasen, Gedankenstriche, Wörter wie nahtlos, robust, leistungsstark.
- Leave-it-alone-Test: Ist jede Änderung messbar besser oder nur anders? Änderungen ohne Grund zurücknehmen.
- Nicht belegbare Aussagen nie stillschweigend streichen: Aussage nennen, Grund nennen, nächstbeste belegte Variante anbieten, sagen welcher Beleg von Oliver sie freischalten würde.
- Copy-Editing-Durchgang vor dem PDF-Bau: Sätze über 20 Wörter einzeln prüfen, laut lesen, Doppelungen, Passiv, Füllwörter, Witwen in der letzten Zeile.
- Standpunkt-Aussagen (These, "am liebsten", "reizt mich", Motivation) nach jedem Entwurf als Liste zur Bestätigung an Oliver geben.
- Galant-Test vor dem PDF-Bau: Den Brief laut lesen. Stolpert man über Kurzsatz-Ketten, Abstraktionen oder Behördenwörter, neu verbinden und umformulieren, bis er klingt, wie ein erfahrener Mensch schreibt. Besonders die unteren Absätze (CRM-Lücke, Firmenbezug, Schluss), die sonst als Fakten stehen bleiben.
- Zielgruppen und Titel exakt aus Olivers Angabe übernehmen und nicht aufwerten (Direktoren und Leiter der Business Units statt Geschäftsleitung). Bei Gremien und Hierarchiestufen im Zweifel nachfragen.

## 3. Form
- Eine A4-Seite, vier bis fünf kurze Absätze, kein Fülltext.
- Anrede mit Vornamen und Namen, ohne Komma danach; erster Satz groß. Gruß ohne Komma ("Kind regards" bzw. "Freundliche Grüsse").
- Titelzeile "Senior Marketing Manager", Name ohne akademischen Zusatz (kein M.A.). Datum auf den kommenden Montag setzen, wenn Oliver am Wochenende vorbereitet.
- Kein Gehalt, kein Pensum nennen, solange die Anzeige es nicht verlangt (100 % im Gespräch klären).
- Anlagen wie in den früheren Briefen: CV, MA und BA certificate, Employment references.
- Vor Versand: Anschreiben gegen aktuellen CV und Anzeige gegenlesen (Rolle, Verantwortung, Zahlen). Widersprüche zuerst klären, dann ändern.

## 4. PDF im alten Layout bauen
- Vorlage: das Anschreiben-PDF der früheren Bewerbung. Mit `pypdf` den alten Fließtext und Untertitel aus dem Content-Stream entfernen (BT..ET-Blöcke des Textkörpers, damit keine versteckten Reste in der Textebene bleiben), mit `reportlab` ein Overlay mit neuem Text, Datum, Stellenreferenz und Unterschrift (Bild aus dem Original, bei 400 dpi zugeschnitten) darüberlegen. Header in Original-Schrift belassen, Fließtext in Liberation Sans, wenn Panton nicht verfügbar ist.
- Danach prüfen: eine Seite, Textebene ohne Altfirma (`pdftotext | grep`), Seite als Bild ansehen.
- Methode im Detail (LLB, Vorlage Leica-Brief): Content-Stream mit `pypdf.generic.ContentStream` operatorweise parsen und BT..ET-Blöcke nach zusammengesetztem Text und Schrift entfernen. Kein Regex `BT.*?ET`, er bricht bei "ET" in Wörtern wie LETTER. Die Unterschrift (FormXob) über den `cm`-Operand verschieben (y ab 229.9429). Overlay mit reportlab. Panton-OTF per fontTools (cu2qu, Skript `otf2ttf.py`) in TTF wandeln und nur für Überschrift und Adresszeile nutzen. Fliesstext Liberation Sans 8.4 pt, Zeilenabstand 12.4 pt, Absatzabstand 8.2 pt, links x=43.2, rechts x=546.2.
- Koordinaten (Ursprung unten): Überschrift (44; 787.39) Panton Black 11.5, Zeichenabstand 0.15. Adresszeile (44; 655.96) Panton SemiBold 9. Betreff (43.2; 598.23) Liberation Bold 9.6, Zeichenabstand 1.25. Datum rechtsbündig bei x=546.2, y=567.37. Anrede y=540.63, erste Textzeile y=514.74. Grussformel 22.2 unter der letzten Zeile, Unterschrift unten 56.2 darunter, Name 66.2 unter der Grussformel. Anlagenblock: Überschrift x=393.42, y=103.6, drei Zeilen bei 842-(767.3+14k).
- Fallen: Der Zeichenabstand (Tc) aus einer Hilfsfunktion läuft in den Folgetext, wenn er nicht in saveState/restoreState gekapselt ist. `page[NameObject("/Contents")] = None` wirft ValueError. Witwen durch Straffen des Absatzes beheben. Doppelleerzeichen in der Adresszeile vermeiden. Alle Reste der Vorlagenfirma (Firma, Stelle, Ort, Kontaktperson) mit `pdftotext | grep -ci` auf 0 prüfen.
- Passt der Text nicht auf eine Seite (name_y unter 140), den Text kürzen und nicht die Schrift verkleinern.
- Für 1:1 Panton im Fließtext die Pages-Vorlage mit Computersteuerung bearbeiten, nur nach Olivers Freigabe.

## 5. Ablage
- Bewerbungsordner `_bewerbungen/<yymmdd>_<firma>_<stelle>/`. Englisch (Leica): `owicke_cover_letter.pdf`, `owicke_resume.pdf`, `owicke_certificates_references_2mb.pdf`. Deutsch (LLB): `owicke_bewerbungsschreiben.pdf`, `owicke_lebenslauf.pdf`, `owicke_zeugnisse_referenzen_2mb.pdf`, dazu `owicke_bewerbung_komplett.pdf`. Immer die Stellenanzeige als `stellenanzeige_<firma>_<stelle>.pdf`. Ersetzte Fassungen in `_alt_<datum>/` (Muster Leica: `_alt_2026-11-15/`). Originale (.pages) unverändert lassen, andere vorhandene Dateien (CV, Zeugnisse) nur mit Freigabe überschreiben. Ausnahme Briefversionen: Jede neue Fassung ersetzt sofort `owicke_bewerbungsschreiben.pdf` und `owicke_bewerbung_komplett.pdf` (Standing-Freigabe von Oliver, 04.12.2026); die ersetzte Fassung wandert vorher als `..._v<n>.pdf` nach `_alt_<datum>/`. Die Vorschau zusätzlich als `owicke_bewerbungsschreiben_v<n>.pdf` im Chat senden. Nach dem Ablegen den Ordner listen und Seitenzahlen prüfen.
- Vault-Notiz `<Firma> – <Stelle> <Jahr> (Anschreiben).md` unter `10 Business/Job und Karriere/`: Stelle, finaler Brieftext, Entscheidungen mit Datum, Prüfpunkte vor dem Absenden, Test gegen die Copywriting-Regeln. Bei jeder Textänderung Notiz und PDF gleichzeitig nachziehen.
- Auffälligkeiten im CV (Widersprüche, Klartext-Passwörter, fehlende Belege) als Liste an Oliver zurückgeben, nicht stillschweigend ändern.

## 6. Lebenslauf-Prozess (Erkenntnisse aus dem Leica-Projekt)
- Master zuerst: CH formell als HTML/CSS in `_lebenslauf/_CH_formell/build/` (Panton, graues Layout, PDF-Export). Reihenfolge: Inhalt klären, Layout bauen, PDF zeigen, nachschärfen, finales PDF.
- Viele kleine Versionen: Jede Iteration als Datei mit Versionsnummer ins `_archiv` (CH formell v0.2 bis v1.21, Englisch v0.1 bis v0.24). Den Master nie ohne Archivkopie überschreiben.
- Varianten per Skript ableiten und nicht von Hand pflegen. `make_varianten.py` ersetzt Textstellen im Master-HTML und prüft jede Ersetzung mit `assert count == 1`. CH informell = anderes Foto. AT formell = "M.A." in der Kopfzeile, keine Grenzgängerzeile. EN ohne Foto = Foto entfernt, Hintergrund `bg_other.svg`, Kontaktblock ohne Strassenadresse. Änderung im Master heisst: Skript neu laufen lassen.
- Dateinamen `owicke_<typ>_<variante>_<version>.pdf`. Brief und CV müssen zur selben Sprache und zum selben Stand passen.
- CV und Brief teilen sich die Arbeit: Der CV trägt Stationen und Zahlen, der Brief trägt Thread, Haltung und Gesprächsaufhänger.
- Die gleichen Grenzen wie in Abschnitt 2 gelten im CV.

## 7. Dossier, deutsches Anlagen-Deckblatt und Arbeit mit dem Mac mini
- Dossier: Brief, CV, Zeugnisse und Referenzen (Quelle `_zeugnisse/DE/_CH/owicke_zeugnisse_referenzen_2mb.pdf`), dazu ein Gesamt-PDF unter 5 MB (LLB: 20 Seiten, 2,96 MB).
- Deutsches Deckblatt für die Anlagen: aus `deckblatt_attachments_EN.html` adaptieren (Panton-CSS, `bg_other.svg`), mit `python3 -m weasyprint` bauen, Schriften und Hintergrund in den Arbeitsordner kopieren, danach die Seiten 2 bis 17 der Zeugnisquelle anhängen. Auffälligkeit: Seite 12 (Projektauswahl Freelance) trägt noch die Kopfzeile "Marketing Generalist" (Quelle `freiberufliche_Projektauswahl_DE.pages`). Oliver darauf hinweisen und nicht stillschweigend ändern.
- Desktop-Bridge: `device_bash` sieht den Ordner unter `$HOME/mnt/_bewerbung : job` (Pfad in Anführungszeichen). `device_stage_files` kopiert nach `/mnt/user-data/uploads/_bewerbung : job/...`. `device_commit_files` schreibt aus `/mnt/user-data/outputs/` auf absolute Mac-Pfade wie `/Volumes/Archive/_dokumente/_bewerbung : job/...`, der Zielordner muss vorher per `device_bash mkdir` existieren. Löschen ist aus, ersetzte Dateien nach `_alt_<datum>/` verschieben. WeasyPrint fehlt auf dem Mac mini, der Container baut die PDFs.
- Pages-Dateien lassen sich nicht per Textextraktion lesen. Nach dem Entpacken (`unzip`) zeigt `preview.jpg` Seite 1 und reicht für kurze Notizen wie Fragenlisten oder Selbstpräsentationen.