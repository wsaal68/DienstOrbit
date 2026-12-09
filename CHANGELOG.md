# Changelog

## [Unveröffentlicht]

### Geändert
- PDF und Ergebnistabelle: Samstag (blau) und Sonntag (violett) sind in den Spalten Datum/Tag farbig hinterlegt und mit einem Balken am Zeilenanfang markiert; Montag bis Freitag bleiben neutral. Bei Feiertag/Ferien hat deren Färbung Vorrang.

## [1.1.1] – 2026-12-04

### Geändert
- PDF: engere Zeilen und kleinerer unterer Rand, ca. 3 Termine mehr pro Seite (37 → 40).

## [1.1.0] – 2026-12-03

### Neu
- Eigene Notizen in der Spalte „Bemerkungen“ der Ergebnistabelle. Sie gelten für die laufende Sitzung, bleiben bei erneutem „Termine ermitteln“ erhalten und sind in CSV, Excel, ICS (Beschreibung) und PDF enthalten.
- PDF: Chips „Feiertag“ und „Ferien“ in der Bemerkungsspalte, lange Notizen brechen um.

### Geändert
- Fällt ein Termin auf Feiertag und Ferien, werden beide Hinweise angezeigt.
- PDF: Spaltenbreiten angepasst.

### Behoben
- Monatliche Terminreihe: Ein Termin genau am Startdatum fehlte.
- Fehlgeschlagener Abruf von Feiertagen/Ferien wird gemeldet, statt stillschweigend ignoriert zu werden.
- ICS: Zeilenfaltung nach UTF-8-Bytes (RFC 5545).
- Dienstbezeichnung wird in der Tabelle als Text eingefügt (Sonderzeichen).

## [1.0.0]
- Erstveröffentlichung.
