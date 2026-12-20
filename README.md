[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)

<img width="1024" height="250" alt="DienstOrbit Logo mit Schriftzug 1024x250" src="https://github.com/user-attachments/assets/56cda79c-a78e-4284-b28b-5f27dacadd27" />


## Dienstpläne im Orbit: smart planen, sauber exportieren.

DienstOrbit ist ein Dienstplan-Generator für THW-Ortsverbände und ähnliche Organisationen. Die Anwendung berücksichtigt Feiertage und Ferien nach Bundesland und ermöglicht den Export der Termine als CSV, PDF, ICS und Excel.

## Features

- **Eine Terminliste:** Terminreihen (wöchentlich, zweiwöchentlich, monatlich), Terminblöcke (mehrtägig) und Einzeltermine in einer Liste; bearbeiten, duplizieren, löschen mit „Rückgängig“.
- **Zuordnung mit Icon:** „Dienst Technischer Zug“, „THW-Jugend“ oder „Grundausbildung“ – das Icon erscheint in Liste, Tabelle und PDF.
- **Live-Plan:** Der Plan aktualisiert sich bei jeder Änderung; Suche und Filter, eigene Notizen je Termin.
- **Feiertage & Ferien:** Automatische Ermittlung und Kennzeichnung je Bundesland (OpenHolidaysAPI); Überschneidungen werden markiert.
- **Export:** PDF, Excel (.xlsx), ICS (Kalender) und CSV.
- **Daten sichern/laden:** Alle Eingaben (inkl. Notizen) als JSON; zusätzlich automatische Speicherung im Browser.
- **Oberfläche:** Hell-/Dunkelmodus, geeignet für Handy und Desktop, THW-Design.

## Installation

Die Datei index.html herunterladen und im Browser öffnen. Das Logo ist eingebettet; eine zusätzliche Bilddatei ist nicht nötig.

## Nutzung

1. Öffne die Datei [`index.html`](index.html) in einem modernen Browser.
2. **Angaben:** Ortsverband und Bundesland eintragen.
3. **Termine:** „Termin hinzufügen“, Typ wählen und ausfüllen.
4. **Plan & Export:** Der Plan erscheint automatisch; über „Exportieren“ als PDF, Excel, Kalender oder CSV herunterladen.

## Hinweise

- Die Anwendung benötigt eine Internetverbindung für die Abfrage von Feiertagen und Ferien.
- Für Feiertage und Ferien ist ein gewähltes Bundesland nötig; ohne dieses bleibt der Export gesperrt.
- Die Datenquelle für Feiertage und Ferien ist [OpenHolidaysAPI](https://openholidaysapi.org/).
- Die Nutzung ist frei unter der MIT-Lizenz. Siehe [`LICENSE`](LICENSE).

## Lizenz

MIT License – siehe [`LICENSE`](LICENSE).

---

## Autor

© 2025 Wolfgang Saal, Böllenborn
