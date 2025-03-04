# Entwicklung des WordPress-Plugins

## Voraussetzungen
Für die Entwicklung des Plugins wurden folgende Tools benötigt:
- **Code-Editor**: [Visual Studio Code](https://code.visualstudio.com/)
- **Node.js Development Tools**: [Node.js](https://nodejs.org/)
- **Lokale WordPress-Umgebung**: Eine lokale WordPress-Installation ([Anleitung](https://developer.wordpress.org/block-editor/getting-started/devenv/))

## Initialisierung des Plugins
Die initialen Dateien und die Struktur des Plugins wurden mit folgendem Befehl erstellt:
```sh
npx @wordpress/create-block@latest tankstelle-block --variant=dynamic
```
## Ordnerstruktur 

```pgsql
src/
│── frontend/  # Enthält alle Dateien, die die edit.js-Funktionalität betreffen
│   │── components/ 
│   │   │── BlockContent.js      # Zeigt die gefilterten und sortierten Tankstellendaten an
│   │   │── FuelStationCard.js   # Stellt eine einzelne Tankstelle als Karte dar
│   │   │── InspectorControls.js # Enthält Steuerelemente für den Gutenberg-Block
│   │── edit.js   # Bearbeitungsfunktion für den Gutenberg-Block
│   │── index.js  # Haupteinstiegspunkt und Registrierung des Blocks in WordPress
│   │── fetchData.js  # Holt Daten von der API
│   │── filterSort.js  # Beinhaltet Funktionen zum Filtern und Sortieren der Tankstellendaten
│── backend/  # Enthält alle Dateien, die für das Rendering mit render.php relevant sind
│   │── render.php  # Rendert die Tankstellendaten im Backend
│   │── script.js   # Backend-spezifische JavaScript-Logik (z. B. Sortierung & Live-Suche)
│   │── tankstelle_list.php  # Generiert das HTML für die Tankstellenliste
│── block.json  # Enthält Metadaten für den Gutenberg-Block
│── tankstelle-block.php  # Registriert den Block im Backend

```

## Zusammenarbeit im Team
Zur kollaborativen Entwicklung wurde das Projekt auf GitHub gehostet und mit Git verwaltet.

## Weiterführende Quellen
- [WordPress Block Editor Tutorial](https://developer.wordpress.org/block-editor/getting-started/tutorial/)
- [Entwicklungsumgebung für den Block-Editor](https://developer.wordpress.org/block-editor/getting-started/devenv/)
- [Block-Attribute API](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/)
- [Speicherung von Block-Daten mit Attributen](https://developer.wordpress.org/block-editor/getting-started/fundamentals/block-json/#data-storage-in-the-block-with-attributes)
- [WordPress Block Editor Komponenten](https://developer.wordpress.org/block-editor/reference-guides/components/)


