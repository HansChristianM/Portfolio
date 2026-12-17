# Tech-Spec: Portfolio-Website (erster Dummy)

Ziel dieser Version: ein schlanker Dummy bis 15 Uhr. Platzhaltertexte sind erlaubt und klar als solche markiert. Echte Inhalte (Werdegang, Kompetenzen, Bilder) folgen später.

## Technik
- Reines HTML, CSS und JavaScript
- Eine Datei: `index.html`, CSS im `<style>`-Block, kein JavaScript nötig
- Kein Build-Schritt, kein npm, keine Frameworks, keine externen Bibliotheken oder Schriften
- Ansicht per Doppelklick auf die Datei; Veröffentlichung später über GitHub Pages

## Aufbau (eine Seite, Anker-Navigation)
1. Navigation (oben, bleibt sichtbar)
2. Hero: Name, ein Satz Kurzvorstellung (`#start`)
3. Werdegang (`#werdegang`): Platzhalter-Zeitleiste
4. Kurse (`#kurse`): Platzhalter-Karten (BTA)
5. Projekte (`#projekte`): eine Karte mit Link zur Consulting-Präsentation
6. Werte (`#werte`): Karten mit den Werten Authentizität, Klarheit, Freiheit, Loyalität (und weitere aus dem Board)
7. Nutzen (`#nutzen`): Platzhalter-Karten
8. Kontakt (`#kontakt`): E-Mail-Link
9. Footer

## Dateien
- `index.html`: die Seite
- `261207_Consulting_Praesentation_Final.html`: Consulting-Projekt, wird nur verlinkt (relativer Link)
- `medien/ski-kurzfilm.mp4` und `bilder/ski-kurzfilm-poster.jpg`: Ski-Kurzfilm (KI-generiert, ohne Ton)
- `WW_Praesentation.html`: nur die Übersichtsgrafik von W&W, ohne Links
- Nicht auf der Seite verwendet, aber im Ordner: Bilder (PNG) und PDFs. Die PDFs dürfen nicht veröffentlicht werden (siehe Regeln).

## Regeln
- Keine Telefonnummer, keine Privatadresse, kein Geburtsdatum auf der Seite
- Keine Lebenslauf-PDF und keine Kompetenzmatrix-PDF veröffentlichen
- Keine Passwörter, Schlüssel oder echten Kundendaten im Ordner
- Farben, Schrift, Abstände und Bausteine ausschließlich aus `design.md`
- Platzhaltertexte beginnen mit „Platzhalter:", damit sie nicht aus Versehen stehen bleiben
- Sprache der Seite: Deutsch, `lang="de"`
- Handy zuerst: lesbar ab 360 px Breite, ohne seitliches Scrollen
- Semantisches HTML (`header`, `nav`, `main`, `section`, `footer`), Bilder mit `alt`-Text
- Kontakt-E-Mail: hch413599@gmail.com (als `mailto:`-Link, wird öffentlich sichtbar)
