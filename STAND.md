# Stand: Binärcode einfach erklärt

Stand: 2026-12-08

## Was es ist
Eine einzelne Datei `index.html` (Deutsch, ohne externe Abhängigkeiten, läuft offline und auf GitHub Pages), die Binärcode für eine Schülerin der 6. Klasse erklärt.

## Aufbau (7 Abschnitte)
1. Eine Lampe: an = 1, aus = 0, Begriff Bit
2. Lampenreihe mit 8 klickbaren Lampen (Werte 128…1), zeigt Bitfolge und Rechnung (z. B. 8 + 2 + 1 = 11)
3. Animation: Zählen von 0 bis 15 mit 4 Lampen
4. Zahlen-Spiel: Zielzahl mit Lampen schalten, 3 Stufen (bis 15 / 31 / 255), Zähler
5. Quiz: 5-Bit-Zahl, 4 Antwortmöglichkeiten, Lösungsweg wird angezeigt
6. Buchstaben: Namen eingeben → ASCII-Nummer + 8-Bit-Code pro Zeichen (Umlaute werden übersprungen)
7. Geheimbotschaft entschlüsseln (Wortliste im Script: HALLO, SUPER, CODE, KLASSE, PIZZA, BIT, SCHULE), A–Z-Hilfetabelle
Abschluss: Zusammenfassung (Bit, Stellenwerte, Byte = 8 Bit, 0–255)

## Fakten und Quellen
- ASCII-Codes (A = 65, a = 97, Z = 90, Großbuchstaben 65–90, Unterschied Groß/Klein = 32): https://de.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange
- Bit / Byte (8 Bit, 256 Werte 0–255): https://de.wikipedia.org/wiki/Bit , https://de.wikipedia.org/wiki/Byte
- Dualsystem / Stellenwerte als Zweierpotenzen: https://de.wikipedia.org/wiki/Dualsystem
- Codes im Script per JavaScript `charCodeAt` berechnet, nicht von Hand.

## Technik
- Reines HTML/CSS/JS, eine Datei. Funktionen: `buildLamps`, `setNumber`, `readLamps`, `explain`.
- Mobil getestet nur per CSS-Breakpoint (520 px), nicht auf echtem Gerät (Annahme: funktioniert).

## Offene Ideen
- Ton/Belohnungseffekte, Rückweg Zahl → Binär als Rechenweg (Teilen durch 2), Druckversion als Arbeitsblatt.
