# Olympische Sommermedaillen in Europa (1996–2024)

Ein interaktives Dashboard zur Visualisierung der Gold-, Silber- und Bronzemedaillen europäischer Länder bei den Olympischen Sommerspielen von 1996 bis 2024. Die Daten werden auf einer interaktiven Europakarte sowie in Tabellen und Kennzahlen-Übersichten dargestellt.

🔗 **[Live-Demo ansehen](#)** https://marcelle237-alpha.github.io/DatenVisualisierung/


## Funktionen

- 🗺️ **Interaktive Europakarte** – Länder werden nach Anzahl der Goldmedaillen eingefärbt
- 📅 **Jahresfilter** – Auswahl eines einzelnen Olympia-Jahres oder des gesamten Zeitraums (1996–2024)
- 📊 **Kennzahlen-Übersicht** – Anzahl der Länder im Datensatz, Gold- und Gesamtmedaillen, Länder ohne Medaille
- 🏆 **Top-3-Ranking** – die drei erfolgreichsten Länder nach Goldmedaillen
- 🔍 **Detailansicht** – Klick auf ein Land zeigt detaillierte Medaillenstatistiken
- 📋 **Länderliste** – vollständige, durchsuchbare Übersicht aller Länder
- 💬 **Tooltips** – zusätzliche Informationen beim Hovern über die Karte
- ♿ **Barrierearm** – ARIA-Labels und semantisches HTML für bessere Zugänglichkeit

## Technologien

- **HTML5 / CSS3** – Struktur und Styling
- **JavaScript** – Anwendungslogik
- **[D3.js](https://d3js.org/)** (v7) – Datenvisualisierung und Kartendarstellung

## Projektstruktur

```
.
├── index.html          # Hauptseite des Dashboards
├── css/
│   └── style.css       # Styling
├── js/
│   └── main.js          # Logik für Karte, Filter und Datenverarbeitung
└── data/
    └── olimpia_medaillen.csv
    └── europa.geojson              # Medaillen- und GeoJSON-Daten 
```

## Nutzung

1. Repository klonen oder herunterladen:
   ```bash
   git clone https://github.com/marcelle237-alpha/DatenVisuallisierung.git
   ```
2. `index.html` in einem lokalen Server öffnen (z. B. mit der VS-Code-Erweiterung *Live Server*), da D3.js beim direkten Öffnen der Datei (`file://`) unter Umständen keine Daten laden kann:
   ```bash
   npx serve .
   ```
3. Im Browser die angezeigte lokale Adresse öffnen.

## GitHub Pages

Diese Seite kann direkt über GitHub Pages gehostet werden:

1. Im Repository unter **Settings → Pages**
2. Als Quelle den `main`-Branch und das Root-Verzeichnis (`/`) auswählen
3. Speichern – die Seite ist anschließend unter `https://marcelle237-alpha.github.io/DatenVisualisierung/` erreichbar

## Datenquelle
Die Medaillendaten stammen aus offiziellen Ergebnislisten der Olympischen Sommerspiele 1996–2024.

## Lizenz
Dieses Projekt steht unter der MIT-Lizenz.

## Autor
Erstellt von Marcelle Kenfack.
