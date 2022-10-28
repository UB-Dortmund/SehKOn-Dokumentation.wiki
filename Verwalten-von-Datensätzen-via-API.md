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

Rückgabe "eine Ressource existiert" inkl. LINK-HEADER für alle umgesetzten Manifestationen:

```
curl -v 'https://sehkon.ub.tu-dortmund.de/mms/api/work/978-3-8252-4959-5'
...
< HTTP/1.1 200 OK
< Server: nginx/1.10.3
< Date: Tue, 25 Oct 2022 07:29:17 GMT
< Content-Type: application/json
< Content-Length: 5582
< Connection: keep-alive
< Link: </api/work/29d8dc88-f369-4e54-9e8f-e786ce4d98f1>; rel="converted_version"
< Access-Control-Allow-Origin: *
< Strict-Transport-Security: max-age=15768000
...
```
und
```json
{
    "license_text": "",
    "number_of_volumes": "",
    "subtitle": "",
    "publisher": "Budrich",
    "changed": "2019-01-23 11:51:01.133",
    "sehkon_classification": [
        "22.1"
    ],
    "created": "2019-01-23 11:47:12.058",
    "person": [
        {
            "role": [
                "edt"
            ],
            "orcid": "",
            "gnd": "",
            "csrf_token": "",
            "name": "Sturm, Tanja"
        }
    ],
    "version": "publischers_version",
    "issued": "2018",
    "is_part_of": [
        {
            "is_part_of_id": "",
            "host_title": "UTB",
            "csrf_token": "",
            "volume": "4959: Erziehungswissenschaft, Sonderp\u00e4dagogik"
        }
    ],
    "number_of_pages": "334",
    "uri": "https://sfbs.tu-dortmund.de/handle/sfbs/3123",
    "language": [
        "ger"
    ],
    "ISBN": [
        "978-3-8252-4959-5",
        "3-8252-4959-X"
    ],
    "owner": [
        "birgit.koehler-kilian@tu-dortmund.de"
    ],
    "medium": "OnlineRessource",
    "license": "",
    "editorial_status": "processed",
    "abstract": [
        {
            "address": "",
            "language": "",
            "content": "Das Handbuch stellt zentrale Diskurse und theoretische Grundlagen zur schulischen Inklusion aus einer sozialwissenschaftlich gepr\u00e4gten p\u00e4dagogischen Perspektive dar. Es besch\u00e4ftigt sich mit Fragen von Inklusion und Exklusion im Bildungsbereich und bietet eine Einf\u00fchrung in die Thematik wie auch eine Reflexionsfolie f\u00fcr die Praxis schulischer Inklusion. Ein Grundlagenwerk f\u00fcr alle, die im Bereich Schule arbeiten.",
            "csrf_token": "",
            "shareable": false
        }
    ],
    "work_id": "21a44f26-60c8-455f-ab5d-522d248147f0",
    "publisher_place": "Opladen; Toronto",
    "edition": "",
    "keyword": [
        ""
    ],
    "other_version": [
        {
            "other_version_additions": "",
            "other_version_note": "Das Werk ist zitierf\u00e4hig.",
            "csrf_token": "",
            "other_version_edition": "",
            "other_version_file_format": "docx, pdf",
            "other_version_issued": "2019",
            "other_version_publisher": "Univ.-Bibliothek",
            "other_version_id": "29d8dc88-f369-4e54-9e8f-e786ce4d98f1",
            "other_version_version": "converted_version",
            "other_version_publisher_place": "Dortmund",
            "other_version_uri": "https://sfbs.tu-dortmund.de/handle/sfbs/3123",
            "other_version_license_text": "Die Dokumente liegen passwortgesch\u00fctzt auf dem Publikationsserver der UB Dortmund. Zugangsm\u00f6glichkeiten siehe \u201aRights\u2018 in der Langanzeige der Dokumentbeschreibung.",
            "other_version_medium": "OnlineRessource"
        }
    ],
    "id": "e0818ea5-d2a4-4365-bee6-8ef91b33b258",
    "title": "Handbuch schulische Inklusion",
    "publication_status": "published",
    "DOI": [
        ""
    ],
    "pubtype": "Monograph",
    "catalog": [
        "290"
    ],
    "license_management": "license_received"
}
```

**Abfrage mittels DOI**

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/10.1515/abitech-2019-2005
```

Rückgabe "nichts gefunden": 

```
curl -v 'https://sehkon.ub.tu-dortmund.de/mms/api/work/10.1515/abitech-2019-2005'
...
< HTTP/1.1 404 NOT FOUND
< Server: nginx/1.10.3
< Date: Tue, 25 Oct 2022 07:49:43 GMT
< Content-Type: text/plain
< Content-Length: 63
< Connection: keep-alive
< Access-Control-Allow-Origin: *
< 
NOT FOUND: work resource '10.1515/abitech-2019-2005' not found! 
...
```

## Ergänzen einer vorhandenen Ressource um eine neue umgesetzte Version

Für das Ergänzen einer neuen Version zu einer bereits im System befindlichen Publikation, ist der Datensatz zur Verlagsversion um eine `other_version` anzureichern.

```json
{
    "catalog": [
        "..."
    ],
     "other_version": [
        {
            "other_version_publisher_place": "...",
            "other_version_file_format": "...",
            "other_version_license_text": "",
            "other_version_uri": "...",
            "other_version_medium": "...",
            "other_version_version": "converted_version",
            "other_version_additions": "",
            "other_version_edition": "",
            "other_version_note": "...",
            "other_version_issued": "...",
            "other_version_publisher": "..."
        }
    ]
}
```
Unter `catalog` ist die ID zur Einrichtung anzugeben, also z.B. 290 für die UB Dortmund, 015 für die UB Leipzig oder 088 für die TU Dresden.
Ferner sind die Felder `"other_version_version": "converted_version"`, `other_version_medium` sowie `other_version_publisher`, `other_version_publisher_place` und `other_version_issued` möglichst zu befüllen.

Damit kann dann folgender `PUT`-Befehl ausgeführt werden:

```
PUT https://sehkon.ub.tu-dortmund.de/mms/api/work/{ID}

HEADER: "Content-Type: application/json"
HEADER: "X-Client-ID: {CLIENT-ID}"
HEADER: "Authorization: Bearer {API-KEY}"

BODY: JSON-Daten
```

## Anlegen einer neuen Ressource im SehKOn

### Schritt 1: Ermittle Metadaten zur Verlagspublikation

**Fall: DOI**

Metadaten zu einem DOI werden über Crossref ermittelt.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata?doi=10.1515/abitech-2019-2005
```

liefert 

```json
{
    "person": [
        {
            "name": "Becker, Hans-Georg",
            "role": [
                "aut"
            ]
        },
        {
            "name": "Höhner, Kathrin",
            "role": [
                "aut"
            ]
        }
    ],
    "version": "publischers_version",
    "issued": "2019-6-25",
    "is_part_of": [
        {
            "volume": "39",
            "page_last": "129",
            "host_title": "ABI Technik",
            "page_first": "122",
            "issue": "2"
        }
    ],
    "title": "Die ORCID-Integration der Technischen Universität Dortmund",
    "publisher": "Walter de Gruyter GmbH",
    "DOI": [
        "10.1515/abitech-2019-2005"
    ],
    "sehkon_classification": [
        ""
    ],
    "changed": "2022-10-25 09:59:44.072993",
    "pubtype": "ArticleJournal",
    "id": "ed55f281-def8-4d68-936f-35ff8d7ef2a5",
    "editorial_status": "new",
    "created": "2022-10-25 09:59:44.072993"
}
```

**Fall: ISBN**

Metadaten zu ISBNs werden aktuell über die SRU-Schnittstelle des GBV ermittelt.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata/search?isbns=9780838913666
```

Diese Abfrage liefert im Erfolgsfall eine "200 OK" und eine Liste mit CSL-formatierten Ergebnissen.

```json
[
    {
        "author": [
            {
                "family": "Coyle",
                "given": "Karen"
            }
        ],
        "id": "845236393",
        "language": "eng",
        "publisher": "ALA Editions, an imprint of the American Library Association",
        "publisher-place": "Chicago",
        "title": "FRBR, before and after : a look at our bibliographic models",
        "type": "book"
    }
]
```

Nach Auswahl eines dieser Treffer, wird die dortige ID in einer weiteren Abfrage verwendet, um die Daten für den SehKOn kompatibel zu erhalten.

```
GET https://sehkon.ub.tu-dortmund.de/mms/api/work/metadata?id=845236393
```

liefert

```json
{
    "person": [
        {
            "name": "Coyle, Karen"
        }
    ],
    "pages": "Online-Ressource (xv, 179 pages) illustrations",
    "keyword": [
        "FRBR (Conceptual model)"
    ],
    "id": "bd712d97-a99a-4b98-85a3-6fc648e7d524",
    "title": "FRBR, before and after",
    "OCLC": [
        "930102338",
        "ocn930102338"
    ],
    "subtitle": "a look at our bibliographic models",
    "publisher": "ALA Editions, an imprint of the American Library Association",
    "ISBN": [
        "0838913644 (print)",
        "9780838913642 (print)",
        "0838913458 (print)",
        "9780838913451 (print)",
        "0838913652 (print)",
        "9780838913659 (print)",
        "0838913660 (print)",
        "9780838913666 (print)"
    ],
    "changed": "2022-10-25 10:03:34.152303",
    "ddc_subject": [
        {
            "label": "",
            "id": "025.3/2"
        }
    ],
    "pubtype": "Monograph",
    "language": "eng",
    "editorial_status": "new",
    "place": "Chicago",
    "note": [
        "Karen Coyle",
        "Includes bibliographical references (pages 161-172) and index",
        "Online-Ausg."
    ],
    "created": "2022-10-25 10:03:34.152303"
}
```

### Schritt 2: Anreichern um die Daten zur umgesetzen Version

Der Datensatz ist um folgende Felder zu ergänzen:

```json
    ...
    "catalog": [
        "..."
    ],
    "other_version": [
        {
            "other_version_publisher_place": "...",
            "other_version_file_format": "",
            "other_version_license_text": "",
            "other_version_uri": "",
            "other_version_medium": "",
            "other_version_version": "converted_version",
            "other_version_additions": "",
            "other_version_edition": "",
            "other_version_note": "",
            "other_version_issued": "...",
            "other_version_publisher": "..."
        }
    ]
```

Unter `catalog` ist die ID zur Einrichtung anzugeben, also z.B. 290 für die UB Dortmund, 015 für die UB Leipzig oder 088 für die TU Dresden.
Ferner sind die Felder `"other_version_version": "converted_version"`, `other_version_medium` sowie `other_version_publisher`, `other_version_publisher_place` und `other_version_issued` möglichst zu befüllen.

Hinweis: Sollte der Datensatz bereits fertig sein und somit nicht noch in der Redaktionssicht bearbeitet werden, so sollte das Feld `editorial_status` den Wert `imported` oder `finalized` erhalten.

### Schritt 3: Anlegen einer neuen Ressource im SehKOn

Um eine neue Ressource im SehKOn anzulegen, ist folgender Befehl auszuführen:

```
POST https://sehkon.ub.tu-dortmund.de/mms/api/work

HEADER: "Content-Type: application/json"
HEADER: "X-Client-ID: {CLIENT-ID}"
HEADER: "Authorization: Bearer {API-KEY}"

BODY: JSON-Daten
```


