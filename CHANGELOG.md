# Changelog

## [Unveröffentlicht]

## [2.2.1] – 2026-12-20

### Geändert
- Seitentitel lautet „Dienstplan erstellen“.
- Ortsverband („OV THW Bad Bergzabern“) und Bundesland (Rheinland-Pfalz) sind vorbelegt.
- Bundesland-Auswahl hat dieselbe Höhe wie das Eingabefeld.

## [2.2.0] – 2026-12-20

### Geändert
- Die Terminauswahl vor dem Export gilt jetzt für alle Formate (PDF, Excel, Kalender, CSV). Der Schalter „Entfallene Termine“ bleibt nur beim PDF.
- PDF-Fußzeile nennt wieder den Autor („© 2025–2026 DienstOrbit – Wolfgang Saal“).

## [2.1.0] – 2026-12-20

### Neu
- PDF-Export öffnet eine Auswahl: Alle Termine (wie in „Meine Termine“) erscheinen mit Häkchen, nur die gewählten kommen ins PDF. Dort lässt sich auch einstellen, ob „Entfällt“-Termine ausgegeben werden.

## [2.0.0] – 2026-12-20

### Geändert
- Komplett neue Oberfläche in drei Schritten (Angaben, Termine, Plan & Export) mit THW-Design, Hell-/Dunkelmodus und Handy-Layout. Das Tailwind-CDN entfällt; die Seite lädt ohne externe Stile.
- Reihen, Blöcke und Einzeltermine werden in einer gemeinsamen Terminliste erfasst: „Termin hinzufügen“, Typ wählen, im Seitenpanel bearbeiten. Bearbeiten, Duplizieren und Löschen (mit „Rückgängig“) je Termin. Die Anzahl-Auswahlfelder und Mengenlimits (9 Reihen, 5 Blöcke) entfallen; neue Obergrenzen: 30 Reihen, 30 Blöcke, 100 Einzeltermine.
- Der Plan aktualisiert sich live; „Termine ermitteln“ entfällt. Feiertage und Ferien werden je Jahr zwischengespeichert. Bei Ladefehlern erscheint ein Hinweis mit „Erneut versuchen“.
- Export über ein Menü (PDF, Excel, Kalender, CSV); „Daten sichern/laden“ und „Alles zurücksetzen“ im Menü „Daten“. Die Export-Buttons sind erst mit gewähltem Bundesland aktiv.
- Eingaben bleiben im Browser gespeichert.
- Die ⚡-auto-Kennzeichnung entfällt; Vorschlagszeiten werden beim Wählen des Wochentags weiterhin gesetzt, bis sie geändert werden.
- Terminreihen können ganztägig sein. Der Turnus „Einzeltermin“ ist durch den Termintyp „Einzeltermin“ ersetzt (alte Dateien werden umgewandelt).
- PDF überarbeitet und kompakter: schmaler Kopf mit THW-Balken, „Dienstplan 2027“, Ortsverband und Logo in einer Zeile, Monatsüberschriften, Datum ohne Jahr, engere Zeilen und kleine Fußzeile mit Stand und Seitenzahl – so passt ein Jahresplan meist auf zwei Seiten (ein Blatt, vorne und hinten). Monatskürzel stehen im Seitenrand statt als Zeile (spart Platz), Wochentage sind gekürzt (MO, DI …). Im Export-Menü lässt sich einstellen, ob „Entfällt“-Termine im PDF erscheinen. Die Reihenfolge im PDF ist immer chronologisch, unabhängig von der Sortierung der Tabelle.
- Berechnung als eigene Funktion ausgelagert; mehrjährige Reihen holen Feiertage/Ferien für alle betroffenen Jahre.

### Behoben
- Das Logo fehlte im PDF-Export, wenn die Datei per Doppelklick geöffnet wurde. Es ist jetzt in die Seite eingebettet (Anzeige und PDF); die separate Datei logo_dienstorbit.png wird nicht mehr benötigt.

### Neu
- Einzeltermine: einzelne Tage ergänzen (Datum, Bezeichnung, Uhrzeit oder ganztägig, Feiertags-/Ferien-Regel); sie erscheinen in Tabelle und allen Exporten.
- Zuordnung je Termin: „ohne“, „Dienst Technischer Zug“, „Zugtrupp“, „Bergung“, „Fachgruppe N“, „THW-Jugend“ oder „Grundausbildung“ (blaues Zahnrad mit „GA“). Das Icon steht in der Terminliste, in der Ergebnistabelle und im PDF (Spalte „Dienst“, in Schrifthöhe).
- Filter im Plan nach Zuordnung, Terminart und „Nur mit Hinweis“.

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
