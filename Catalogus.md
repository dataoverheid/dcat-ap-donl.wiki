## Class: Catalog

Een catalogus is een collectie van (metadata van) DCAT resources, bestaande uit datasets, dataservices en/of catalogi. Een catalogus zelf is dus ook een resource die onderdeel kan zijn van een catalogus. Een catalogus bestaat dus uit beschrijvingen van resources. De feitelijke data is niet opgenomen in de catalogus; hiernaar wordt verwezen.

DCAT 2 en het Europese toepassingsprofiel DCAT-AP specificeren en definiëren de klassen en eigenschappen. Al deze eigenschappen komen terug in deze DCAT-AP-DONL specificatie. Om het begrip en leesbaarheid te bevorderen, zijn de teksten vertaald in het Nederlands. 

> Vraag: Kent DONL op dit moment de resource dcat:Catalog? Je kunt nu op datra.overheid.nl wel catalogi vinden, maar deze zijn beschreven als datasets...

Deze pagina beschrijft de eigenschappen van een catalogus.

### Property: homepage

Deze eigenschap verwijst naar de homepage van de catalogus.

RDF&nbsp;Property: | [foaf:homepage](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_homepage)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 1..1
Opmerking | Een catalogus kan op meerdere dataportals worden gepubliceerd. Deze eigenschap verwijst naar de originele homepage. Dat is in de regel de homepage van de maker van de catalogus.

### Property: themes

Deze eigenschap verwijst naar de controlled vocabularies met thema's die (in `dcat:theme`) gekoppeld kunnen worden aan resources die onderdeel zijn van de catalogus.

RDF&nbsp;Property: | [dcat:themeTaxonomy](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_themes)
:--- | :---
Bereik | xsd:anyURI van een waardelijst, zoals gepubliceerd op https://waardelijsten.dcat-ap-donl.nl/
Cardinaliteit | 0..*, optioneel
DONL | Op dit moment bevat dcat:theme alleen de waarden uit de taxonomie beleidsagenda en is het dus niet nodig om afzonderlijke vocabulaires te registreren in `dcat:themeTaxonomy`. Ook staat DONL niet toe dat toeleverancier hun eigen thema-lijsten gebruiken, omdat de DONL website de taxonomie beleidsagenda gebruikt om de beschikbare datasets en dataservices naar onderwerp in te delen. Dit gegeven hoeft daarom niet te worden uitgewisseld en wordt daarom niet opgenomen in het toepassingsprofiel. 

### Property: has part

Deze eigenschap verwijst naar de resources die in de catalogus zijn opgenomen.

RDF&nbsp;Property: | [dct:hasPart](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_has_part)
:--- | :---
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel. In plaats hiervan maken we gebruik van de meer specifieke eigenschappen `dcat:dataset`, `dcat:service` en `dcat:catalog`. Overigens zijn deze eigenschappen sub-properties van `dct:hasPart`.

### Property: dataset

Deze eigenschap verwijst naar de (metadata van de) dataset die voorkomt in de catalogus.

RDF&nbsp;Property: | [dcat:dataset](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_dataset)
:--- | :---
Bereik | dcat:Dataset
Cardinaliteit | 0..*, Aanbevolen
DCAT-AP | Zie de discussie op https://github.com/SEMICeu/DCAT-AP/issues/180
DONL | Het lijkt logisch dat een catalogus tenminste één dataset bevat, omdat een catalogus op zich niet zo interessant is. Desondanks geven we hier de cardinaliteit 0..*, omdat een catalogus ook als resource in een andere catalogus kan voorkomen zonder verdere inhoud. In dat geval verwijst de catalogus door naar de homepage op een ander dataportaal die de inhoud wel toont.

### Property: service

Deze eigenschap verwijst naar de (metadata van de) dataservice die voorkomt in de catalogus.

Zie: https://github.com/w3c/dxwg/issues/1431

RDF&nbsp;Property: | [dcat:service](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_service)
:--- | :---
Bereik | dcat:DataService
Cardinaliteit | 0..*, aanbevolen
DONL | Dataservice is een nieuwe resource in DCAT2. Om de metadata van dataservices te kunnen uitwisselen krijgt data.overheid.nl een nieuwe API voorziening.

### Property: catalog

Deze eigenschap verwijst naar de (metadata van de) catalogus die voorkomt in de catalogus. Deze eigenschap maakt dus mogelijk om een catalogus te beschouwen ale een dataset en deze op te nemen in een catalogus.

> **Vraag**: Op dit moment is het op data.overheid.nl al mogelijk om catalogi op te nemen in een catalogus, maar worden deze catalogi geregistreerd als dataset. In DCAT2 is een catalogus, net als een dataset en dataservice, gemodelleerd als aparte resource. Hoe willen we hiermee omgaan?

RDF&nbsp;Property: | [dcat:catalog](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog)
:--- | :---
Bereik | dcat:Catalog
Cardinaliteit | 0..*, aanbevolen
Opmerking | De mogelijkheid om een catalogus op te nemen in een catalogus is nieuw ten opzichte van de huidige versie van data.overheid.nl.

### Property: catalog record

Deze eigenschap beschrijft de administratieve metadata van de registratie van een resource in een catalogus. HIerbij kan worden gedacht aan de datum/tijd waarop een bepaalde resource is geregistreerd.

RDF&nbsp;Property: | [dcat:record](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_catalog_record)
:--- | :---
Bereik | dcat:CatalogRecord
Opmerking | Deze property en de klasse dcat:CatalogRecord worden niet opgenomen in het toepassingsprofiel, omdat eerder is gebleken dat deze informatie weinig toevoegt en de uitwisseling van data nodeloos compliceert.

## Class: Cataloged Resource

Zie [Cataloged Resource](Cataloged-Resource)
