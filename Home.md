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
│── frontend/ // test
│   │── components/
│   │   │── BlockContent.js
│   │   │── FuelStationCard.js
│   │   │── InspectorControls.js
│   │── edit.js
│   │── index.js
│   │── fetchData.js
│   │── filterSort.js
│── backend/
│   │── render.php
│   │── script.js
│   │── tankstelle_list.php
│── block.json
│   view.js
│── tankstelle-block.php
```
## Wichtige Dateien und deren Funktion
Während der Entwicklung standen drei zentrale Dateien im Fokus:
- **block.json**: Enthält die Konfiguration und Metadaten des Blocks.
- **edit.js**: Steuert die Darstellung und Bearbeitung im Gutenberg-Editor.
- **render.php** (serverseitige): Verarbeitet die Daten und erzeugt den HTML-Output für den Block.
- **script.js**: Enthält die clientseitige Logik für Sortierung und Live-Suche.
- **tankstellen_list.php**: Generiert den HTML-Code für jede einzelne Tankstelle und hält damit die Hauptlogik von der Präsentation getrennt.

## Zusammenarbeit im Team
Zur kollaborativen Entwicklung wurde das Projekt auf GitHub gehostet und mit Git verwaltet.

## Weiterführende Quellen
- [WordPress Block Editor Tutorial](https://developer.wordpress.org/block-editor/getting-started/tutorial/)
- [Entwicklungsumgebung für den Block-Editor](https://developer.wordpress.org/block-editor/getting-started/devenv/)
- [Block-Attribute API](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/)
- [Speicherung von Block-Daten mit Attributen](https://developer.wordpress.org/block-editor/getting-started/fundamentals/block-json/#data-storage-in-the-block-with-attributes)
- [WordPress Block Editor Komponenten](https://developer.wordpress.org/block-editor/reference-guides/components/)


