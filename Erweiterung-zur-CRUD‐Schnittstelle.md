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

- Aktualisiert den data-State mit `setData()` und somit setzt die neue Liste als aktuellen State `(data)`

- Speichert die aktualisierten Daten in den Block-Attributen mit `setAttributes()`, sodass sie auch nach einem Speichern erhalten bleibt.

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
- `i` ist der aktuelle `Index` – wenn er nicht dem index entspricht, bleibt das Element in der neuen Liste.
- Aktualisiert data und fallbackData.


```js
// Diese Funktion entfernt eine Tankstelle aus der Datenliste:
const deleteTankstelle = (index) => {
    if (window.confirm("Möchtest du diese Tankstelle wirklich löschen?")) {
        const updatedData = data.filter((_, i) => i !== index);
        setData(updatedData);
        setAttributes({ fallbackData: JSON.stringify(updatedData) });
    }
};
```

## CRUD-Logik in die UI integriert
### Die Funktionen `updateTankstelle`, `deleteTankstelle` und `createTankstelle` können jetzt direkt in der UI verwendet werden, indem sie mit folgenden React-Komponenten gestaltet werden:

- `TextControl` ermöglicht die Bearbeitung der Tankstellenadresse.

- Neuer `Button` zum Löschen einer Tankstelle aus der Liste.

- Neuer `Button` zum Erstellen einer Tankstelle mit einer zufälligen 'objectid'.

### Beispiel für eine erweiterbare CRUD-API in einem Gutenberg-Block zur Verwaltung von Tankstellen:
```jsx
{/* Bootstrap-Grid für die Tankstellenanzeige */}
<div className="row g-4">
    {sortedData.slice(0, maxItems || 5).map((item, index) => {
        const { objectid, adresse } = item.attributes;

        return (
            <div key={index} className="col-12 col-md-6 col-lg-4">
                {/* Bootstrap Card für jede Tankstelle */}
                <div className="card shadow-sm border-0 rounded-4">
                    <div className="card-body">
                        <h5 className="card-title fw-bold">⛽ Tankstelle {objectid}</h5>
                        
                        {/* Eingabefeld zur Bearbeitung der Adresse */}
                        <TextControl
                            label="Adresse"
                            value={adresse}
                            onChange={(value) => updateTankstelle(index, "adresse", value)}
                        />
                        
                        {/* Button zum Löschen der Tankstelle */}
                        <button onClick={() => deleteTankstelle(index)} className="btn btn-danger">
                            Löschen
                        </button>
                    </div>
                </div>
            </div>
        );
    })}
</div>

{/* Button zum Erstellen einer neuen Tankstelle */}
<button 
    onClick={() => createTankstelle({ attributes: { objectid: Date.now(), adresse: "Neue Adresse" } })} 
    className="btn btn-primary"
>
    Neue Tankstelle hinzufügen
</button>
```

##  Alternative Lösung zur CRUD-Schnittstelle 

### WordPress REST API

Statt die Daten nur lokal im Block-Attribut (setAttributes) zu speichern, kann die WordPress REST API genutzt werden, um die Tankstellen-Daten in der WordPress-Datenbank zu persistieren.

#### Vorteile der REST API:

- Die Daten bleiben erhalten, auch nach dem Entfernen des Blocks oder Plugins.. 
- Für umfangreiche Daten ist eine gute Lösung, dass die Performance höher bleibt 
- Mehrere Nutzer können auf die gleichen Daten zugreifen.
- Skalierbar und erweiterbar, z. B. mit Filter- oder Suchfunktionen.

#### Um die WordPress REST API umzusetzen, benötigt werden folgende Komponenten:
- Registrierung eigener REST-Endpunkte in der functions.php oder einem Plugin mit `register_rest_route()`.
- Handler-Funktionen für CRUD-Operationen in PHP (`WP_REST_Request` für POST, GET, PUT, DELETE).
- Authentifizierung & Berechtigungen, falls nur eingeloggte Nutzer Daten ändern dürfen `current_user_can()`.
- Client-seitige Fetch-Anfragen in edit.js, um mit der REST API zu kommunizieren.

## Weiterführende Quellen
- [Working with JSON Data in React]( https://www.reacttutorial.com/working-with-json-data-in-react)
- [Attributen in Gutenberg-Blöcken]( https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/)
- [Offizielle WordPress REST API-Dokumentation]( https://developer.wordpress.org/rest-api/)
- [`register_rest_route()` Funktion]( https://developer.wordpress.org/reference/functions/register_rest_route/)
- [`WP_REST_Request Klasse`](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-attributes/)
- [`current_user_can()` Funktion](https://developer.wordpress.org/block-editor/getting-started/fundamentals/block-json/#data-storage-in-the-block-with-attributes)

