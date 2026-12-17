# Design: Portfolio-Website

Die Farben stammen aus der Consulting-Präsentation (261207_Consulting_Praesentation_Final.html), damit beide Seiten zusammenpassen.

## Farben
| Name | Wert | Verwendung |
|---|---|---|
| paper | #f6f2e9 | Seitenhintergrund |
| ink | #152d26 | Haupttext, Überschriften |
| muted | #54665d | Nebentext, Datumsangaben |
| green | #226043 | Akzentfarbe: Links, Buttons, Linien unter Überschriften |
| blue | #145f97 | Zweite Akzentfarbe: Hover, Hinweise (sparsam) |
| line | #c8cec5 | Trennlinien, Rahmen |
| pale | #e5ebe0 | Hintergrund für Karten und abwechselnde Bereiche |
| pblue | #e4edf3 | Hintergrund für Hinweisboxen |
| red | #af372e | Nur für Fehler, in der ersten Version nicht nötig |

Kontrast: Text (ink) auf paper und pale ist gut lesbar. muted nur für Text ab 16 px verwenden.

## Schriften
- Die Präsentation nutzt die Schrift „Concept". Für die Portfolio-Seite entschieden: Arial, keine eingebettete Schriftdatei (hält die Seite klein und schnell).
- Schriftfamilie: `Arial, Helvetica, sans-serif`
- Fließtext: 18 px, Zeilenhöhe 1,6
- Überschrift H1: 40 px (Handy: 32 px), H2: 28 px, H3: 20 px
- Eine Schriftfamilie, Betonung nur über Gewicht (normal, fett)

## Abstände
- Grundeinheit 8 px
- Abstand zwischen Rubriken: 64 px (Handy: 40 px)
- Innenabstand von Karten: 24 px
- Maximale Textbreite: 720 px, mittig
- Seitenrand: 20 px auf dem Handy

## Bausteine
- **Navigation:** oben, Links zu allen Rubriken, bleibt beim Scrollen sichtbar, auf dem Handy umbrechend, ohne Menü-Skript
- **Hero:** Name, ein Satz Kurzvorstellung, Button „Kontakt"
- **Rubrik:** H2 mit kurzer grüner Linie darunter, danach Inhalt
- **Karte:** Hintergrund pale, runde Ecken 8 px, Rahmen line. Für Kurse, Projekte und Werte
- **Zeitleiste:** für den Werdegang, senkrechte Linie in line, Punkte in green
- **Button/Link:** Hintergrund green, Text paper, Hover blue. Textlinks in green, unterstrichen
- **Footer:** schlicht, Name und Jahr

## Update 17.12.2026: Stil an USM Haller angelehnt
Nur die Gestaltungsprinzipien (keine Bilder, Texte oder Logos von USM):
- Weißer Hintergrund (#ffffff), helle Flächen in #f3f3f0, dunkle Schrift (ink), Grün nur noch für Hover und Links
- Breites Layout bis 1240 px, großes Bild über die volle Breite oben, darunter Name und Kurzvorstellung
- Navigation: weiße Leiste, Name links, Rubriken rechts
- Überschriften der Rubriken in Großbuchstaben, dünn, mit Abstand
- Karten ohne Hintergrund und ohne Rundung: dünne dunkle Linie oben, Titel, Text. Drei Spalten auf dem Desktop, eine auf dem Handy
- Buttons eckig, dunkel, Hover grün
- Zeitleiste mit eckigen Punkten
