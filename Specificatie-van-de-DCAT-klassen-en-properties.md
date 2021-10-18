# Specificatie

Deze pagina inventariseert alle klassen en properties die onderdeel zijn van de DCAT2 standaard en het Europese toepassingsprofiel en geeft vervolgens aan of en hoe deze worden overgenomen in het toepassingsprofiel voor data.overheid.nl. 

> Opmerking: Deze specificatie staat nog niet vast. Het is de bedoeling om deze inventarisatie met de werkgroep te bespreken, zodat ze uiteindelijk kan vaststellen welke klassen en properties verplicht, aanbevolen of optioneel zijn. Bij het opstellen van deze pagina hebben we onze vragen aan de werkgroep aangegeven met een duidelijk markering en verwijzing naar het issue waarin over het desbetreffende vraagstuk kan worden gediscussieerd. 

## Catalogus

Een catalogus beschrijft de collectie van metadata van resources, namelijk datasets en dataservices en catalogi. Een catalogus zelf is dus ook een resource die onderdeel kan zijn van een catalogus.

> Vraag: Gaat het hier nu om een _willekeurige_ collectie, of is het gewenst om specifieke catalogi samen te stellen uit geselecteerde datasets en dataservices? Een van de aanwijzingen in de DCAT standaard voor het samenstellen van catalogi die bestaan uit specifieke resources is property [dcat:themeTaxonomy](https://www.w3.org/ns/dcat#themeTaxonomy). Deze bevat namelijk het bereik van thema's (dus de waardelijsten) voor de resources die in de catalogus zijn opgenomen.
 
### Property: homepage

Deze eigenschap verwijst naar de homepage van de catalogus.

> Vraag: Verwijst de URL van de homepage naar de pagina op data.overheid.nl, of naar de originele pagina op de site van de aanbieder/eigenaar van de catalogus?

RDF Property: | [foaf:homepage](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_homepage)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 1..1

### Property: themes

Deze eigenschap verwijst naar de codelijsten met mogelijke waarden voor thema's in `dcat:theme` van een resource. Deze eigenschap kan ertoe leiden dat op data.overheid.nl afzonderlijke catalogi ontstaan de verschillende kennisdomeinen.

RDF Property: | [dcat:themeTaxonomy](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_themes)
:--- | :---
Bereik | xsd:anyURI van een waardelijst, zoals gepubliceerd op https://waardelijsten.dcat-ap-donl.nl/
Cardinaliteit | 0..*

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
Cardinaliteit | 1..*
Opmerking | Een catalogus heeft dus altijd tenminste een dataset.

### Property: service

Deze eigenschap verwijst naar de (metadata van de) dataservice die voorkomt in de catalogus.

RDF Property: | [dcat:dataset](https://www.w3.org/TR/vocab-dcat-2/#Property:catalog_dataset)
:--- | :---
Bereik | dcat:DataService
Cardinaliteit | 0..*