# Datenmodell

Die Grundidee im Datenmodell für den SehKOn besteht darin, dass zur erfassten Originalpublikation ggf. eine weitere Manifestation für die umgesetzte Version der Publikation erfasst wird. Dadurch entstehen also ggf. zwei Datensätze zur selben Publikation, aber mit unterschiedlichen Angaben zur Erscheinungsform.

Es werden zwei Fälle unterschieden:

1. Fall: Die Originalpublikation vom Verlag kann als E-Ressource (z.B. PDF-Datei) nachgenutzt werden.
2. Fall: Die Originalpublikation wird (ggf. zusätzlich) in einer angemessenen Form aufbereitet und zur Verfügung gestellt.

Im ersten Fall ist nur die Originalpublikation im System zu erfassen und ggf. mit Kommentaren zu versehen. Beispiel: https://sehkon.ub.tu-dortmund.de/mms/retrieve/Monograph/0337430f-b0ab-4dd3-8958-1a1657e5f490/

Im zweiten Fall sind zusätzlich zur Originalpublikation noch Angaben zur Umsetzung zu machen. Beispiel: https://sehkon.ub.tu-dortmund.de/mms/retrieve/Monograph/47f1558b-752b-42a6-8bc4-390875ce9630/
Hierzu sind im Formulat- bzw. Datensatzbereich "Andere Version" ("other_version") Daten zu Umsetzung zu hinterlegen. 

[<img src="https://github.com/UB-Dortmund/SehKOn-Dokumentation/blob/master/SehKOn-MMS_Formular-Andere-Version.png" width="800" />](
https://github.com/UB-Dortmund/SehKOn-Dokumentation/blob/master/SehKOn-MMS_Formular-Andere-Version.png)

Das System erzeugt dann automatisch einen weiteren Datensatz für die "umgekehrte" Richtung. Für das genannte Beispiel also https://sehkon.ub.tu-dortmund.de/mms/retrieve/Monograph/5caabb69-be4a-43b0-b0f3-be348245e962/

# Workflow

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

