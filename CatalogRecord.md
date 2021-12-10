# Class: dcat:CatalogRecord

Een Catalog Record geeft informatie over de *registratie* van een DCAT resource in een catalogus. Catalog Record bevat dus administratieve metadata.

***

## Properties van Catalog Record

### Property: title

Deze eigenschap beschrijft de naam van het record.

RDF&nbsp;Property: | [dct:title](https://www.w3.org/TR/vocab-dcat-2/#Property:record_title)
:--- | :---
Bereik | rdfs:Literal
Cardinaliteit | 0..*, Optioneel
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat het geen waarde toevoegt. Deze titel zal in praktijk altijd gelijk zijn aan de titel van de bijbehorende DCAT resource.

### Property: description

Deze eigenschap beschrijft het record.

RDF&nbsp;Property: | [dct:description](https://www.w3.org/TR/vocab-dcat-2/#Property:record_description)
:--- | :---
Bereik | rdfs:Literal
Cardinaliteit | 0..*, Optioneel
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat de praktijk leert dat aanbieders van datasets dit gegeven niet aanleveren.

### Property: listing date

Deze eigenschap bevat de datum waarop het record is opgenomen in de catalogus.

RDF&nbsp;Property: | [dct:issued](https://www.w3.org/TR/vocab-dcat-2/#Property:record_listing_date)
:--- | :---
Bereik | xsd:date
Cardinaliteit | 0..1, Optioneel
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl.

### Property: update/modification date

Deze eigenschap bevat de datum waarop het record is opgenomen in de catalogus.

RDF&nbsp;Property: | [dct:modified](https://www.w3.org/TR/vocab-dcat-2/#Property:record_update_date)
:--- | :---
Bereik | xs:date
Cardinaliteit | 1..1, Verplicht
DONL | Wanneer gegevens van CatalogRecord worden uitgewisseld (dat is optioneel) moet de wijzigingsdatum worden aangeleverd. Dit is in lijn met DCAT-AP-EU.

### Property: primary topic

Betreft de verwijzing naar de `dcat:Resource` (dataset or service) die het record beschrijft.

RDF&nbsp;Property: | [foaf:primaryTopic](https://www.w3.org/TR/vocab-dcat-2/#Property:record_primary_topic)
:--- | :---
Bereik | dcat:Resource (dataset or service)
Cardinaliteit | 1..1, Verplicht
DONL | Wanneer gegevens van CatalogRecord worden uitgewisseld (dat is optioneel) moet foaf:primaryTopic worden aangeleverd. Dit is in lijn met DCAT-AP-EU.

### Property: conforms to

Deze eigenschap verwijst naar het toepassingsprofiel waaraan de beschreven DCAT resource voldoet.

RDF&nbsp;Property: | [dct:conformsTo](https://www.w3.org/TR/vocab-dcat-2/#Property:record_conforms_to)
:--- | :---
Bereik | Waardelijst met toepassingsprofielen
Cardinaliteit | 0..*, Optioneel
Opmerking | In DCAT-AP heet deze eigenschap `application profile`, maar is de naam van de property op `dct:conformsTo`. 
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat deze informatie geen waarde toevoegt.

### Property: change type (alleen DCAT-AP-EU)

Deze eigenschap bevat een type-aanduiding van de laatste wijziging van de resource in de catalogus.

RDF&nbsp;Property: | [adms:status](https://www.w3.org/TR/vocab-adms/#status)
:--- | :---
Bereik | Waardelijst
Cardinaliteit | 0..1, Optioneel
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl.

### Property: language (alleen DCAT-AP-EU)

Deze eigenschap bevat een aanduiding van de (natuurlijke) taal van de metadata die de dataset, service en distributie beschrijven.

RDF&nbsp;Property: | [adms:status](https://www.w3.org/TR/vocab-adms/#status)
:--- | :---
Bereik | Waardelijst
Cardinaliteit | 0..*, Optioneel
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat de taal van de metadata al wordt aangegeven in de metadata van de DCAT resource. De taal van de data zelf wordt aangegeven in de distributie.

### Property: source metadata (alleen DCAT-AP-EU)

Deze eigenschap verwijst naar de bron van de metadata die is gebruikt voor de metadata van de DCAT resource.

RDF&nbsp;Property: | dct:source
:--- | :---
Bereik | dcat:CatalogRecord
Cardinaliteit | 0..1, Optioneel
Opmerking | Het bereik van deze eigenschap is opnieuw een dcat:CatalogRecord. Het is niet duidelijk wat DCAT-AP-EU hiermee precies bedoelt en beoogt.
DONL | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl.
