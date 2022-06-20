# Workflow "Verwalten von Datensätzen via API"

## Idee

Prüfe mittels einer API, ob eine Ressource (Verlagspublikation) bereits im SehKOn enthalten ist. Für den positiven Fall, hänge die eigene Ressource an. Für den negativen Fall, hole aus einer externen Quelle grundlegende Metadaten und schreibe diese nach lokaler Anreicherung in den SehKOn zurück.

## Abfrage, ob eine Verlagspublikation bereits im SehKOn enthalten ist

**Abfrage mittels ISBN**

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/978-3-8252-4959-5
```

Rückgabe "eine Ressource existiert": 

```
200 OK 
+ WORK in publishers_version 
+ LINK-HEADER für alle umgesetzten Manifestationen 'Link: </api/work/29d8dc88-f369-4e54-9e8f-e786ce4d98f1>; rel="converted_version"'
```

**Abfrage mittels DOI**

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/10.1515/abitech-2019-2005
```

Rückgabe "nichts gefunden": 

```
404 NOT FOUND
```

## Ergänzen einer vorhandenen Ressource um eine neue umgesetzte Version

```
PUT https://sehkon.ub.tu-dortmund.de/mms/api/work/{ID}

HEADER: "Content-Type: application/json"
HEADER: "Authorization: Bearer {API-KEY}"
```

**Details folgen ;-)**

## Ermittle Metadaten zur Verlagspublikation

**Fall: DOI**

Metadaten zu einem DOI werden über Crossref ermittelt.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata?doi=10.1515/abitech-2019-2005
```

**Fall: ISBN**

Metadaten zu ISBNs werden aktuell über die SRU-Schnittstelle des GBV ermittelt.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata/search?isbns=9780838913666
```

Diese Abfrage liefert im Erfolgsfall eine "200 OK" und eine Liste mit CSL-formatierten Ergebnissen.
Nach Auswahl eines dieser Treffer, wird die dortige ID in einer weiteren Abfrage verwendet, um die Daten für den SehKOn kompatibel zu erhalten.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata?id=845236393
```

## Anlegen einer neuen Ressource im SehKOn

Um eine neue Ressource im SehKOn anzulegen, ist folgender Befehl auszuführen:

```
POST https://sehkon.ub.tu-dortmund.de/mms/api/work

HEADER: "Content-Type: application/json"
HEADER: "Authorization: Bearer {API-KEY}"
```

**Details folgen ;-)**

Der Datensatz ist um folgende Felder zu ergänzen:

```
    "catalog": [
        "..."
    ],
    "version": "publischers_version",
    "other_version": [
        {
            "other_version_publisher_place": "...",
            "other_version_file_format": "",
            "other_version_license_text": "",
            "other_version_uri": "",
            "other_version_medium": "",
            "csrf_token": "",
            "other_version_version": "converted_version",
            "other_version_additions": "",
            "other_version_edition": "",
            "other_version_note": "",
            "other_version_issued": "...",
            "other_version_publisher": "..."
        }
    ],

```

