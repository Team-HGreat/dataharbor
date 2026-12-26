# HGreat's DataHarbor (Beta)

> **Beta:** DataHarbor ist neu. Prüfe wichtige Ergebnisse bitte nach und melde Fehler gern über die Issues.

**Excel-Dateien auswerten – Kennzahlen, Diagramme, Filter und Vergleiche.**
Datei öffnen, und DataHarbor rechnet Summe, Durchschnitt, Median, Veränderung zur Vorperiode, Verlauf, Anteile je Kategorie und Verteilung aus. Mehrere Dateien werden zu Reitern, die du ausführlich miteinander vergleichst: Jahr gegen Jahr, Filiale gegen Filiale.

Deine Dateien verlassen dein Gerät nicht: Sie werden nur in der App bzw. im Browser gelesen und nie verändert.

## Funktionen

- Excel (.xlsx, .xlsm, .xls), LibreOffice (.ods) und CSV/TSV, auch mehrere Dateien auf einmal
- erkennt Kopfzeile, Zahlen im deutschen Format, Datumsangaben und Summenzeilen am Ende selbst
- Filter für jede Spalte: Werte anhaken, Zahlenbereich, Zeitraum mit Schnellwahl, Suche über alle Spalten
- Vergleich: Kennzahlen im Detail, Verläufe (Werte, aufsummiert, Abweichung in %), Tabelle je Zeitraum, Kategorien mit Anteilen, größte Veränderungen, Verteilung, Wochentage
- Eigene Spalten berechnen, z. B. Gewinn = Umsatz − Kosten
- Trendlinie, Prognose mit Unsicherheitsbereich und Zielwerte mit Ampel
- Bericht als PDF, jedes Diagramm als PNG-Bild
- Ergebnisse kopieren und direkt in Excel einfügen
- Deutsch, Englisch, Spanisch, Französisch und Italienisch
- Anleitung in der App

## Installation

**Windows:** `DataHarbor-Setup-x.y.z.exe` aus dem [neuesten Release](https://github.com/Team-HGreat/dataharbor/releases/latest) – aktualisiert sich selbst. Ohne Installation: `DataHarbor-Portable-x.y.z.exe`.

**Linux:** AppImage (aktualisiert sich selbst) oder `.deb`.

**Server / NAS (Docker):**

```yaml
services:
  dataharbor:
    image: ghcr.io/team-hgreat/dataharbor:latest
    container_name: dataharbor
    restart: unless-stopped
    ports:
      - "8571:8571"
```

Dann im Browser `http://<server>:8571` öffnen.

---

Ein Hafen, viele Werkzeuge. **[Mehr aus der Harbor-Familie →](https://harbor.team-hgreat.com.de/)**

© 2026 Team HGreat
