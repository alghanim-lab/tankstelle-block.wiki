# CRUD API für Tankstellen in Gutenberg (`edit.js`)

## 🔍 Übersicht  
Diese Dokumentation beschreibt, wie eine **CRUD-Schnittstelle (Create, Read, Update, Delete)** für die Tankstellen-Daten in einem Gutenberg-Block erweitert wird. Alle Änderungen erfolgen **rein in `edit.js`**, ohne zusätzliches PHP-Backend.  

## 📌 Voraussetzungen  
Bevor du beginnst, stelle sicher, dass du folgende Tools installiert hast:  

- **WordPress mit Gutenberg-Editor** ([Anleitung](https://developer.wordpress.org/block-editor/getting-started/devenv/))  
- **Code-Editor**: [Visual Studio Code](https://code.visualstudio.com/)  
- **Node.js** (für WordPress-Block-Entwicklung) → [Node.js installieren](https://nodejs.org/)  

## 🛠 CRUD-Funktionen in `edit.js` hinzufügen  

###  1. Neue Tankstelle erstellen 
 
- Erstellt eine Kopie der aktuellen data-Liste mit spread ([...]).

- Fügt das neue newTankstelle-Objekt hinzu.

- Aktualisiert den data-State mit setData().

- Speichert die aktualisierten Daten in den Block-Attributen mit setAttributes(). 

```js
// Diese Funktion fügt eine neue Tankstelle zur bestehenden Datenliste hinzu:
const createTankstelle = (newTankstelle) => {
    const updatedData = [...data, newTankstelle];
    setData(updatedData);
    setAttributes({ fallbackData: JSON.stringify(updatedData) });
};
```
### 2. Vorhandene Tankstelle aktualisieren

- Erstellt eine Kopie der aktuellen data-Liste.

- Greift mit index auf das entsprechende Objekt zu.

- Ändert den Wert (value) eines bestimmten Attributs (field).

- Speichert die neuen Daten wie bei createTankstelle().

```js
// Diese Funktion aktualisiert eine bestimmte Eigenschaft (field) einer Tankstelle:
const updateTankstelle = (index, field, value) => {
    const updatedData = [...data];
    updatedData[index].attributes[field] = value;
    setData(updatedData);
    setAttributes({ fallbackData: JSON.stringify(updatedData) });
};
```

###  3. Tankstelle löschen

- `data.filter((_, i) => i !== index)` Erstellt eine neue Liste mit filter(), die alle Elemente außer dem zu löschenden `(index)` enthält.
- `_` steht für das aktuelle Element, das nicht benötigt wird.

- Aktualisiert data und fallbackData.

```js
// Diese Funktion entfernt eine Tankstelle aus der Datenliste:
const deleteTankstelle = (index) => {
    const updatedData = data.filter((_, i) => i !== index);
    setData(updatedData);
    setAttributes({ fallbackData: JSON.stringify(updatedData) });
};
```