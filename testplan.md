# Testplan: Portfolio-Website

Abgeleitet aus den Akzeptanzkriterien in [PRD.md](PRD.md). Stand: 17.12.2026.

Legende: ✅ bestanden · ⏳ offen (du prüfst) · ⚠️ Hinweis

| # | Kriterium | So prüfe ich es | Ergebnis |
|---|---|---|---|
| 1 | Die Seite ist online unter einer öffentlichen Adresse erreichbar. | Nach Schritt 8: Adresse in einem privaten Fenster öffnen. | ⏳ nach Schritt 8 |
| 2 | Alle sieben Rubriken sind sichtbar und über die Navigation erreichbar. | Doppelklick auf index.html, nacheinander jeden Navigationslink anklicken: Die Seite springt zur passenden Überschrift. | ✅ alle 7 Anker vorhanden (automatisch) · ⏳ Klick-Test durch dich |
| 3 | In Projekte führt ein Link zur Consulting-Präsentation, und er funktioniert. | Bei Projekte auf „Präsentation öffnen" klicken (alle drei Karten). | ✅ Zieldateien liegen im Ordner · ⏳ Klick-Test durch dich |
| 4 | Der Werdegang steht als Text, es gibt keinen PDF-Link zum Lebenslauf. | In Werdegang nachsehen, mit Cmd+F nach „pdf" suchen. | ✅ sechs Stationen als Text, 0 PDF-Verweise |
| 5 | Nirgends stehen Telefonnummer, Privatadresse oder Geburtsdatum. | Cmd+F nach „+49", dem Straßennamen deiner Privatadresse und „Geburt" auf der Seite und in den verlinkten Präsentationen. | ✅ index.html und beide Präsentationen sauber (Hinweis A erledigt) |
| 6 | Im Ordner liegen keine Passwörter oder Schlüssel. | Suche im Ordner nach „passwort", „key", „secret", „token". | ✅ nichts gefunden |
| 7 | Die Seite ist auf dem Handy lesbar, ohne seitlich zu scrollen. | Chrome: Cmd+Option+I, dann Cmd+Shift+M, iPhone SE wählen, durchscrollen. Zusätzlich am echten Handy nach Schritt 8. | ✅ bei 360 px keine Überbreite (gemessen) · ⏳ Sichtprüfung und echtes Handy |
| 8 | Der Kontakt nennt die drei Wege (Gespräch einladen, E-Mail schreiben, Projekt anfragen). | Rubrik Kontakt ansehen: drei Buttons. | ✅ vorhanden (automatisch) · ⏳ Sichtprüfung |
| 9 | Der Kontakt-Link öffnet eine E-Mail an die gewählte Adresse. | Einen Button anklicken: Mail-Programm öffnet sich mit hch413599@gmail.com und passendem Betreff. | ⏳ Klick-Test durch dich |
| 10 | Die Seite besteht aus einer index.html, ohne Build-Schritt. | Ordner ansehen: index.html öffnet sich per Doppelklick, kein npm. | ✅ kein Skript, keine externen Dateien außer dem Startbild |
| 11 | (Zusatz) Es stehen keine Platzhalter mehr auf der Seite. | In VS Code Cmd+Shift+F, Suche nach „Platzhalter". | ✅ 0 Treffer (Hinweis B erledigt) |
| 12 | (Zusatz) Das Ski-Kurzfilm-Video spielt ab, auch auf dem Handy. | Bei Projekte auf Play drücken; in der Geräte-Ansicht wiederholen. | ⏳ Klick-Test durch dich |
| 13 | (Zusatz) Die W&W-Seite zeigt nur die Grafik, ohne Links. | Bei Projekte „Übersicht öffnen" klicken, in der Grafik klicken: nichts verzweigt. | ✅ 0 Links, 0 Skripte (automatisch) |
| 14 | (Zusatz) Rechtliche Mindestangaben vorhanden (Impressum, Datenschutz). | Fußzeile ansehen: beide Seiten erreichbar. | ✅ Impressum und Datenschutz vorhanden, im Footer verlinkt · ⏳ Klick-Test durch dich · ⚠️ bewusst ohne Anschrift, nur befristet öffentlich |

## Hinweise

**A. Weitere E-Mail-Adressen in der Consulting-Präsentation: erledigt.** Beide anderen Adressen wurden durch die Kontaktadresse hch413599@gmail.com ersetzt (Autor-Feld und Zustimmungs-Link).

**B. Platzhalter: erledigt.** Kurzvorstellung aus dem Lebenslauf-Kurzprofil formuliert, Kurse auf den Kurs KI-Consultant reduziert.
