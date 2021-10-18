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

### Property: title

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

RDF Property: | [dct:publisher](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_publisher)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: identifier

RDF Property: | [dct:identifier](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_identifier)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: theme/category

RDF Property: | [dcat:theme](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_theme)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: type/genre

RDF Property: | [dct:type](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_type)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: resource relation

RDF Property: | [dct:relation](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_relation)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: qualified relation

RDF Property: | [dcat:qualifiedRelation](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_qualified_relation)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking | 

### Property: keyword/tag

RDF Property: | [dcat:keyword](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_keyword)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking |

### Property: landing page

RDF Property: | [dcat:landingPage](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_landing_page)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking |

### Property: qualified attribution

RDF Property: | [prov:qualifiedAttribution](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_qualified_attribution)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking |

### Property: license

RDF Property: | [dct:license](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_license)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking |

### Property: rights

RDF Property: | [dct:rights](https://www.w3.org/TR/vocab-dcat-2/#Property:resource_rights)
:--- | :---
Bereik | 
Cardinaliteit | 
Opmerking |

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