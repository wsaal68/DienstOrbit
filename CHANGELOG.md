# Changelog

## [Unveröffentlicht]

### Neu
- Zuordnung je Terminreihe, Terminblock und Einzeltermin: „ohne“, „Dienst Technischer Zug“, „THW-Jugend“ oder „Grundausbildung“. Im PDF steht in der Spalte „Dienst“ davor ein kleines Icon in Schrifthöhe. Die Zuordnung wird mit „Daten sichern/laden“ gespeichert.

### Neu
- Terminblöcke lassen sich einzeln über „Entfernen“ löschen (bisher nur der letzte über die Anzahl-Auswahl). Die übrigen Blöcke werden neu nummeriert.

## [1.4.0] – 2026-12-20

### Neu
- Einzeltermine: einzelne Tage per „+ Einzeltermin hinzufügen“ ergänzen (bis zu 50, je mit Datum, Bezeichnung, Uhrzeit oder ganztägig sowie Feiertags-/Ferien-Regel). Sie erscheinen als eigene Termine in Tabelle und allen Exporten und werden mit „Daten sichern/laden“ gespeichert.

### Geändert
- Eingabekarte der Terminblöcke ist grau statt indigo (passend zur Darstellung in Tabelle und PDF).

## [1.3.0] – 2026-12-16

### Geändert
- Wochenend-Färbung im THW-Design: Samstag helles THW-Blau, Sonntag THW-Blau mit gelbem Balken; Terminblöcke sind jetzt grau statt indigo (Tabelle und PDF).

### Neu
- „Daten sichern (JSON)“ und „Daten laden“: Alle Eingaben (Ortsverband, Bundesland, Terminreihen, Terminblöcke, Notizen) lassen sich als JSON-Datei speichern und später wieder einlesen. Nach dem Laden wird der Dienstplan mit „Termine ermitteln“ neu erstellt.

## [1.2.0] – 2026-12-09

### Neu
- Terminblöcke: bis zu 5 zusammenhängende Zeiträume (z. B. „Übung“ vom 20.08. bis 22.08.2027) mit Bezeichnung, Von/Bis, Uhrzeit je Tag sowie Feiertags-/Ferien-Regel. Jeder Tag erscheint als eigener Termin in Tabelle und allen Exporten. Blocktermine sind in Tabelle und PDF farblich (indigo) und mit „Block 1/3“ (PDF: „(1/3)“) gekennzeichnet; optional „Ganztägig“ ohne Uhrzeit (ICS als ganztägiger Termin). Überschneiden sich zwei Termine am selben Tag, erhalten beide den Hinweis „Überschneidung mit …“ (im PDF steht der Text unter dem Chip); ganztägige Blöcke stehen am Tag zuerst.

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
