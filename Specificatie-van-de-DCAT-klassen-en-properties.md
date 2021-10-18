# Specificatie

Deze pagina inventariseert alle klassen en properties die onderdeel zijn van de DCAT2 standaard en het Europese toepassingsprofiel en geeft vervolgens aan of en hoe deze worden overgenomen in het toepassingsprofiel voor data.overheid.nl. 

> **Opmerking**: Deze specificatie staat nog niet vast. Het is de bedoeling om deze inventarisatie met de werkgroep te bespreken, zodat ze uiteindelijk kan vaststellen welke klassen en properties verplicht, aanbevolen of optioneel zijn. Bij het opstellen van deze pagina hebben we onze vragen aan de werkgroep aangegeven met een duidelijk markering en verwijzing naar het issue waarin over het desbetreffende vraagstuk kan worden gediscussieerd. 

## Class: Catalog

Een catalogus beschrijft de collectie van metadata van resources, namelijk datasets en dataservices en catalogi. Een catalogus zelf is dus ook een resource die onderdeel kan zijn van een catalogus.

> **Vraag**: Gaat het hier nu om een _willekeurige_ collectie, of is het gewenst om specifieke catalogi samen te stellen uit geselecteerde datasets en dataservices? Een van de aanwijzingen in de DCAT standaard voor het samenstellen van catalogi die bestaan uit specifieke resources is property [dcat:themeTaxonomy](https://www.w3.org/ns/dcat#themeTaxonomy). Deze bevat namelijk het bereik van thema's (dus de waardelijsten) voor de resources die in de catalogus zijn opgenomen.
 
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

## Class: Cataloged Resource

Een catalogus-resource is de super-class van dcat:Dataset, dcat:DataService en dcat:Catalog. Het beschrijft de algemene eigenschappen van datasets, dataservices en catalogi die voorkomen in een catalogus.

Bij de uitwerking van de eigenschappen in de onderliggende paragrafen, wordt telkens ook bij de cardinaliteit aangegeven of de eigenschap verplicht, aanbevolen of optioneel is. Deze aanduiding geldt dan voor dataset, dataservice als catalogus, tenzij anders aangegeven.

### Property: access rights

Deze eigenschap geeft informatie over het openbaarheidsniveau van de resource.

RDF Property: | [dct:accessRights](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_access_rights)
:--- | :---
Bereik | Waardelijst donl:Openbaarheidsniveau
Cardinaliteit | 0..1, optineel
Opmerking | De mogelijke waarden zijn afkomstig van het publicatiebureau van de EU en bevat de waarden `Publiek`, `Niet publiek` en `Beperkt`. Zie https://waardelijsten.dcat-ap-donl.nl/overheid_openbaarheidsniveau.json

### Property: conforms to

Deze eigenschap verwijst naar de vastgestelde standaard waaraan de data van de beschreven resource voldoet. Hierbij kan worden gedacht aan het model, schema, ontology, view of profiel.

RDF Property: | [dct:conformsTo](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_conforms_to)
:--- | :---
Bereik | Waardelijst donl:Specification
Cardinaliteit | 0..*, optineel
Opmerking | Deze waardelijst moet nog worden opgesteld.

### Property: contact point

Deze eigenschap beschrijft de contact-informatie van de beschreven resource.

RDF Property: | [dcat:contactPoint](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_contact_point)
:--- | :---
Bereik | Waardelijst donl:ContactPoint
Cardinaliteit | 1..1, verplicht
Opmerking | Deze waardelijst moet nog worden opgesteld.

### Property: resource creator

Deze eigenschap beschrijft de organisatie die verantwoordelijk is voor de beschreven resource.

RDF Property: | [dct:creator](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_creator)
:--- | :---
Bereik | Waardelijst donl:Organization
Cardinaliteit | 1..1, verplicht
Opmerking | Deze waardelijst bevat waarden van organisaties die afkomstig zijn uit OWMS. De OWMS-waardelijsten zullen op korte termijn worden vervangen door TOOI-waardelijsten. Dit betekent o.a. dat de identificatie van de organisaties zullen veranderen. De nu gebruikte OWMS waardelijst is beschikbaar op https://waardelijsten.dcat-ap-donl.nl/donl_organization.json.

### Property: description

Deze eigenschap beschrijft de beschreven resource. Op data.overheid.nl wordt deze tekst geïndexeerd, zodat eindgebruikers de desbetreffende dataset, dataservice of catalogus kunnen terugvinden op basis van een of meer woorden in deze beschrijving.

RDF Property: | [dct:description](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_description)
:--- | :---
Bereik | Waardelijst xsd:string
Cardinaliteit | 1..1, verplicht
Opmerking | De tekst kan in maximaal een taal worden geregistreerd. Meestal is dat Nederlands. De taal kan worden aangegeven in property `donl:metadataLanguage`.

### Property: Title

De naam van de beschreven resource. Op data.overheid.nl wordt deze naam geïndexeerd, zodat eindgebruikers de desbetreffende dataset, dataservice of catalogus kunnen terugvinden op basis van een of meer woorden in de naam.

RDF Property: | [dct:title](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_title)
:--- | :---
Bereik | Waardelijst xsd:string
Cardinaliteit | 1..1, verplicht
Opmerking | De naam kan in maximaal een taal worden geregistreerd. Meestal is dat Nederlands. De taal kan worden aangegeven in property `donl:metadataLanguage`.

### Property: release date

Deze eigenschap beschrijft de datum waarop de beschreven resource is gepubliceerd. Het betreft hier dus de eerste publicatiedatum. Wanneer de data later wijzigt, kan dit worden aangegeven in `dct:modified`.

RDF Property: | [dct:issued](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_release_date)
:--- | :---
Bereik | Waardelijst xsd:dateTime
Cardinaliteit | 0..1, aanbevolen

### Property: update/modification date

Deze eigenschap beschrijft de datum waarop de beschreven resource is gewijzigd.

RDF Property: | [dct:modified](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_update_date)
:--- | :---
Bereik | Waardelijst xsd:dateTime
Cardinaliteit | 0..1, aanbevolen
Opmerking | Hierbij kan alleen de meest recente wijzigingsdatum worden aangegeven, omdat maximaal een waarde is toegestaan.


