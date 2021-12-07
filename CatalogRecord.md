# Class: dcat:CatalogRecord

Een CatalogRecord beschrijft de registratie van een DCAT resource in een catalogus.

## Properties van CatalogRecord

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
Cardinaliteit | 0..1, Optioneel



