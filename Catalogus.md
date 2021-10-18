## Class: Catalog

Een catalogus beschrijft de collectie van metadata van resources, namelijk datasets en dataservices en catalogi. Een catalogus zelf is dus ook een resource die onderdeel kan zijn van een catalogus.

> **Vraag**: Gaat het hier nu om een _willekeurige_ collectie, of is het gewenst om specifieke catalogi samen te stellen uit geselecteerde datasets en dataservices? Een van de aanwijzingen in de DCAT standaard voor het samenstellen van catalogi die bestaan uit specifieke resources is property [dcat:themeTaxonomy](https://www.w3.org/ns/dcat#themeTaxonomy). Deze bevat namelijk het bereik van thema's (dus de waardelijsten) voor de resources die 

De onderstaande paragrafen beschrijven de eigenschappen van een catalogus. Daarnaast bevat een catalogus eigenschappen die volgens het informatiemodel zijn opgenomen in de super-klasse [Cataloged Resource](Cataloged-Resource).
in de catalogus zijn opgenomen.
 
### Property: homepage

Deze eigenschap verwijst naar de homepage van de catalogus.

> **Vraag**: Verwijst de URL van de homepage naar de pagina op data.overheid.nl, of naar de originele pagina op de site van de aanbieder/eigenaar van de catalogus?

RDF Property: | [foaf:homepage](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_homepage)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 1..1

### Property: themes

Deze eigenschap verwijst naar de codelijsten met mogelijke waarden voor thema's in `dcat:theme` van een resource. Deze eigenschap kan ertoe leiden dat op data.overheid.nl afzonderlijke catalogi ontstaan de verschillende kennisdomeinen.

> **Vraag**: Gaan we deze eigenschap ook gebruiken voor de uitbreiding met begrippen?

RDF Property: | [dcat:themeTaxonomy](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_themes)
:--- | :---
Bereik | xsd:anyURI van een waardelijst, zoals gepubliceerd op https://waardelijsten.dcat-ap-donl.nl/
Cardinaliteit | 0..*, optioneel
Opmerking | Op dit moment bevat dcat:theme alleen de waarden uit de taxonomie beleidsagenda. Dat is een waardelijst.

### Property: has part

Deze eigenschap verwijst naar de resources die in de catalogus zijn opgenomen.

RDF Property: | [dct:hasPart](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_has_part)
:--- | :---
Opmerking | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel. In plaats hiervan maken we gebruik van de meer specifieke properties `dcat:dataset`, `dcat:service` en `dcat:catalog`. Overigens zijn deze properties sub-properties van dct:hasPart.

### Property: dataset

Deze eigenschap verwijst naar de (metadata van de) dataset die voorkomt in de catalogus.

RDF Property: | [dcat:dataset](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_dataset)
:--- | :---
Bereik | dcat:Dataset
Cardinaliteit | 1..*, verplicht
Opmerking | Een catalogus heeft dus altijd tenminste een dataset.

### Property: service

Deze eigenschap verwijst naar de (metadata van de) dataservice die voorkomt in de catalogus.

RDF Property: | [dcat:service](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_service)
:--- | :---
Bereik | dcat:DataService
Cardinaliteit | 0..*, aanbevolen
Opmerking | Dataservice is een nieuwe resource in DCAT2. Om de metadata van dataservices te kunnen uitwisselen krijgt data.overheid.nl een nieuwe API voorziening.

### Property: catalog

Deze eigenschap verwijst naar de (metadata van de) catalogus die voorkomt in de catalogus. Deze eigenschap maakt dus mogelijk om een catalogus te beschouwen ale een dataset en deze op te nemen in een catalogus.

> **Vraag**: Op dit moment is het op data.overheid.nl al mogelijk om catalogi op te nemen in een catalogus, maar worden deze catalogi geregistreerd als dataset. In DCAT2 is een catalogus, net als een dataset en dataservice, gemodelleerd als aparte resource. Hoe willen we hiermee omgaan?

RDF Property: | [dcat:catalog](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog)
:--- | :---
Bereik | dcat:Catalog
Cardinaliteit | 0..*, aanbevolen
Opmerking | De mogelijkheid om een catalogus op te nemen in een catalogus is nieuw ten opzichte van de huidige versie van data.overheid.nl.

### Property: catalog record

Deze eigenschap beschrijft de administratieve metadata van de registratie van een resource in een catalogus. HIerbij kan worden gedacht aan de datum/tijd waarop een bepaalde resource is geregistreerd.

RDF Property: | [dcat:record](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_catalog_record)
:--- | :---
Bereik | dcat:CatalogRecord
Opmerking | Deze property en de klasse dcat:CatalogRecord worden niet opgenomen in het toepassingsprofiel, omdat eerder is gebleken dat deze informatie weinig toevoegt en de uitwisseling van data nodeloos compliceert.

