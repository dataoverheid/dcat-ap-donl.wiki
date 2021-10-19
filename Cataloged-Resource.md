status: `Nog te bespreken`

## Class: Cataloged Resource volgens W3C

Een catalogus-resource is de super-class van `dcat:Dataset`, `dcat:DataService` en `dcat:Catalog`. Het beschrijft de algemene eigenschappen van datasets, dataservices en catalogi die voorkomen in een catalogus.

Bij de uitwerking van de eigenschappen in de onderliggende paragrafen, wordt telkens ook bij de cardinaliteit aangegeven of de eigenschap verplicht, aanbevolen of optioneel is. Deze aanduiding geldt dan voor dataset, dataservice als catalogus, tenzij anders aangegeven.

### Property: access rights

Deze eigenschap geeft informatie over het openbaarheidsniveau van de resource.

RDF Property: | [dct:accessRights](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_access_rights)
:--- | :---
Bereik | Waardelijst donl:Openbaarheidsniveau
Cardinaliteit | 0..1, Optioneel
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
Opmerking | De tekst kan in maximaal een taal worden geregistreerd. Meestal is dat Nederlands. De taal kan worden aangegeven in property `dct:language`.

### Property: title

De naam van de beschreven resource. Op data.overheid.nl wordt deze naam geïndexeerd, zodat eindgebruikers de desbetreffende dataset, dataservice of catalogus kunnen terugvinden op basis van een of meer woorden in de naam.

RDF Property: | [dct:title](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_title)
:--- | :---
Bereik | Waardelijst xsd:string
Cardinaliteit | 1..1, verplicht
Opmerking | De naam kan in maximaal een taal worden geregistreerd. Meestal is dat Nederlands. De taal kan worden aangegeven in property `dct:language`.

### Property: release date

Deze eigenschap beschrijft de datum waarop de beschreven resource is gepubliceerd. Het betreft hier dus de eerste publicatiedatum. Wanneer de data later wijzigt, kan dit worden aangegeven in `dct:modified`.

RDF Property: | [dct:issued](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_release_date)
:--- | :---
Bereik | xsd:dateTime
Cardinaliteit | 0..1, aanbevolen

### Property: update/modification date

Deze eigenschap beschrijft de datum waarop de beschreven resource is gewijzigd.

RDF Property: | [dct:modified](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_update_date)
:--- | :---
Bereik | xsd:dateTime
Cardinaliteit | 0..1, aanbevolen
Opmerking | Hierbij kan alleen de meest recente wijzigingsdatum worden aangegeven, omdat maximaal een waarde is toegestaan.

### Property: language

Deze eigenschap verwijst naar de natuurlijk taal van de tekstuele metadata die de resource beschrijft.

> **Let op**: W3C DCAT2 en DCAT-AP-EU definiëren deze eigenschap op verschillende manieren. Volgens DCAT2 gaat het om de natuurlijke taal van de metadata, terwijl DCAT-AP-EU de eigenschap definieert als de natuurlijke taal van de dataset zelf. Data.overheid.nl wil deze eigenschap graag gebruiken volgens de definitie van W3C.

RDF Property: | [dct:language](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_language)
:--- | :---
Bereik | Waardelijst donl:Language, zie https://waardelijsten.dcat-ap-donl.nl/donl_language.json
Cardinaliteit | 1..1, verplicht
Opmerking | Er kan altijd maar een taal worden vastgelegd. 
Opmerking | De waarde voor natuurlijke taal in de resources in een catalogus overrulen de waarde die is vastgelegd in de catalogus.

### Property: publisher

Deze eigenschap verwijst naar de organisatie die verantwoordelijk is voor de uitgifte/publicatie van de resource.

RDF Property: | [dct:publisher](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_publisher)
:--- | :---
Bereik | Waardelijst donl:Organization, zie https://waardelijsten.dcat-ap-donl.nl/donl_organization.json
Cardinaliteit | 0..1, Aanbevolen

### Property: identifier

Deze eigenschap identificeert de resource volgens de eigenaar van de data. Dit is bij voorkeur een URI.

RDF Property: | [dct:identifier](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_identifier)
:--- | :---
Bereik | xsd:string
Cardinaliteit | 1..1, Verplicht

### Property: theme/category

Deze eigenschap verwijst naar een thema uit de taxonomie beleidsagenda. Data.overheid.nl gebruikt dit thema om de datasets en andere resources naar onderwerp in te delen. Deze indeling wordt op de homepage weergegeven.

RDF Property: | [dcat:theme](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_theme)
:--- | :---
Bereik | Waardelijst Taxonomie beleidsagenda, zie https://waardelijsten.dcat-ap-donl.nl/overheid_taxonomiebeleidsagenda.json
Cardinaliteit | 1..*, Verplicht
Opmerking 1 | Er is hier geen relatie met property `dcat:themeTaxonomy` in de catalogus, omdat er maar een vaste waardelijst wordt gebruikt.
Opmerking 2 | Het is gewenst om de resources ook te kunnen verrijken met andere begrippenkaders. We onderzoeken of hiervoor een nieuwe property moet worden geïntroduceerd, of dat kan worden volstaan met deze property. Wel is het nodig om aan te geven welke begrippenkaders zijn toegestaan. Mogelijk kan dit worden opgelost door ze aan te geven in `dcat:themeTaxonomy` in de catalogus.

### Property: type/genre

Deze property beschrijft het type van de resource. Het gaat hierbij niet om het formaat, omdat hiervoor een andere property (dct:format) beschikbaar is.

RDF Property: | [dct:type](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_type)
:--- | :---
Opmerking | Deze property wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat deze niet nodig is. 

### Property: resource relation

Deze eigenschap maakt het mogelijk om een niet-gespecificeerde relatie te leggen met een andere resource in een catalogus.

RDF Property: | [dct:relation](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_relation)
:--- | :---
Opmerking | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat deze vooralsnog niet nodig is.

### Property: qualified relation

Onduidelijk wat hiervan precies de bedoeling is. Het betreft ook een relatie, maar lijkt een soort restpost.

RDF Property: | [dcat:qualifiedRelation](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_qualified_relation)
:--- | :---
Opmerking | Deze eigenschap wordt niet overgenomen in het toepassingsprofiel van data.overheid.nl, omdat deze vooralsnog niet nodig is.

### Property: keyword/tag

Deze eigenschap bevat vrije keywords of termen die de resource beschrijven.

RDF Property: | [dcat:keyword](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_keyword)
:--- | :---
Bereik | xsd:string
Cardinaliteit | 0..*, Aanbevolen
Opmerking | Het gaat hier om vrije tekst, niet te verwarren met dcat:theme. Bij deze laatste eigenschap komen de termen uit een controled vacabulary (of vastgesteld begrippenkader), en hebben een meer formele status. Overigens geldt voor beide vormen dat deze de vindbaarheid van de besbetreffende resource moeten verbeteren.

### Property: landing page

Deze eigenschap verwijst naar de webpagina die toegang geeft tot de dataset, de distributie en/of aanvullende informatie verschaft over de resource. Het gaat hierbij om de webpagina van de data-eigenaar.

RDF Property: | [dcat:landingPage](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_landing_page)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 0..1, Optioneel

### Property: qualified attribution

Deze eigenschap verwijst naar een persoon of organisatie die enige verantwoordelijkheid heeft voor de resource buten de maker of de uitgever. 

RDF Property: | [prov:qualifiedAttribution](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_qualified_attribution)
:--- | :---
Opmerking | Deze eigenschap nemen we niet over in het toepassingsprofiel omdat er geen behoefte is om deze informatie uit te wisselen.

### Property: license

Deze eigenschap verwijst naar het juridische document dat aangeeft ??.

> **Vraag**:  De DCAT standaard voorziet in `dct:rights`, `dct:license` en `dct:accessRights` om de rechten en plichten te beschrijven die rusten op de gegevens die ten grondslag liggen aan de resource. Ondertussen zijn er diverse initiatieven die ertoe moeten leiden dat deze rechten machine leesbaar worden. Welke van deze drie eigenschappen willen we opnemen in toepassingsprofiel?

RDF Property: | [dct:license](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_license)
:--- | :---
Bereik | Waardelijst donl:License, zie https://waardelijsten.dcat-ap-donl.nl/donl_license.json. De lijst is samengesteld uit waarden die zijn overgenomen van creativecommons.org en OWMS.
Cardinaliteit | 1..1, verplicht
Opmerking | Deze eigenschap is geen onderdeel van DCAT-AP-EU.
Opmerking | Omdat de OWMS-waardelijsten op korte termijn worden vervangen door TOOI, zal ook deze lijst moeten worden geupdatet.

### Property: rights

Een verklaring over de rechten die niet onder dct:license of dct:accessRights vallen, zoals copyrightverklaringen.

RDF Property: | [dct:rights](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_rights)
:--- | :---
Bereik | xsd:string
Cardinaliteit | 0..1, optioneel
Opmerking | Deze eigenschap is geen onderdeel van DCAT-AP-EU.

### Property: has policy

Deze eigenschap verwijst naar een ODRL-object dat uitdrukking geeft aan de gebruiksrechten van de desbetreffende resource. 

RDF Property: | [odrl:hasPolicy](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_has_policy)
:--- | :---
Bereik | odrl:Policy
Cardinaliteit | 0..*, aanbevolen
Opmerking | Data.overheid.nl doet onderzoek naar mogelijkheden om gebruiksrechten te specificeren in een machine leesbare vorm. Hierbij wordt nadrukkelijk gekeken naar de mogelijkheden van ODRL. Zie ook https://www.w3.org/TR/odrl-model/. 

### Property: is referenced by

Deze eigenschap verwijst naar een gerelateerde resource, bijvoorbeeld een publicatie die verwijst naar een resource in een catalogus.

RDF Property: | [dct:isReferencedBy](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_is_referenced_by)
:--- | :---
Opmerking | Deze eigenschap nemen we niet over in het toepassingsprofiel omdat er geen behoefte is om deze informatie uit te wisselen.

## Aanvullingen op class Cataloged Resource volgens het Europese toepassingsprofiel

## Aanvullingen op class Cataloged Resource volgens het data.overheid.nl

