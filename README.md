[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)

<img width="1024" height="250" alt="DienstOrbit Logo mit Schriftzug 1024x250" src="https://github.com/user-attachments/assets/56cda79c-a78e-4284-b28b-5f27dacadd27" />


## Dienstpläne im Orbit: smart planen, sauber exportieren.

DienstOrbit ist ein Dienstplan-Generator für THW-Ortsverbände und ähnliche Organisationen. Die Anwendung berücksichtigt Feiertage und Ferien nach Bundesland und ermöglicht den Export der Termine als CSV, PDF, ICS und Excel.

## Features

- **Daten sichern/laden:** Alle Eingaben (inkl. Terminreihen, Terminblöcke und Notizen) als JSON-Datei speichern und später wieder importieren.
- **Terminblöcke:** Bis zu 5 mehrtägige Blöcke (Von/Bis, z. B. eine Übung über ein Wochenende); jeder Tag wird ein eigener Termin.
- **Einzeltermine:** Beliebige einzelne Tage (bis zu 50) per Button hinzufügen, mit Uhrzeit oder ganztägig.
- **Dienstreihen anlegen:** Bis zu 9 Terminreihen mit individuellen Einstellungen (Bezeichnung, Wochentag, Turnus inkl. Einzeltermin, Zeitraum, Uhrzeit).
- **Feiertage & Ferien:** Automatische Ermittlung und Kennzeichnung von Terminen an Feiertagen und in Ferien (OpenHolidaysAPI).
- **Export:** Ergebnisse können als CSV, PDF, ICS (Kalender) und Excel (.xlsx) heruntergeladen werden.
- **Auto-Badges:** Vorschlagswerte für Zeiten und Daten werden automatisch gesetzt und als "⚡ auto" markiert.
- **Validierung:** Eingabefelder werden live geprüft und Fehler angezeigt.
- **Floating Buttons:** Schneller Zugriff auf Tabelle, Export und Seitenanfang.
- **Lokale Speicherung:** Eingaben werden im Browser gespeichert.

## Installation

Download die index.html und logo_dienstorbit.png und im gleichen Verzeichnis ablegen.

## Nutzung

1. Öffne die Datei [`index.html`](index.html) in einem modernen Browser.
2. Fülle die allgemeinen Angaben aus (Ortsverband, Bundesland, Optionen).
3. Lege die gewünschten Terminreihen an und passe die Einstellungen an.
4. Klicke auf **Termine ermitteln**.
5. Die Ergebnistabelle erscheint. Exportiere die Termine über die gewünschten Buttons.

## Hinweise

- Die Anwendung benötigt eine Internetverbindung für die Abfrage von Feiertagen und Ferien.
- Beim Turnus **Einzeltermin** wird das Enddatum automatisch auf das Startdatum gesetzt und ist deaktiviert.
- Die Datenquelle für Feiertage und Ferien ist [OpenHolidaysAPI](https://openholidaysapi.org/).
- Die Nutzung ist frei unter der MIT-Lizenz. Siehe [`LICENSE`](LICENSE).

## Lizenz

MIT License – siehe [`LICENSE`](LICENSE).

---

## Autor

© 2025 Wolfgang Saal, Böllenborn
