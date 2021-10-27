## Class: Distribution

Een distributie beschrijft een specifieke representatie van een dataset. De aanbieder van een dataset kan de gegevens aanbieden in meerdere verschillende formaten en/of samenstellingen die zijn afgestemd op de behoeften van afnemers. Deze worden elk als afzonderlijke distributies beschreven en gerelateerd aan de dataset. Als een dataset (ook) wordt aangeboden in de vorm van een dataservice, dan worden hierover aanvullende gegevens opgenomen in een voorkomen van de klasse DataService en gerelateerd aan de bijbehorende distributie.

De eigenschappen worden hieronder beschreven.

### Property: title

Deze eigenschap bevat de titel van de distributie.

RDF&nbsp;Property: | [dct:title](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_title)
:--- | :---
Bereik | rdfs:Literal
Cardinaliteit | 1..1, Verplicht
Opmerking | De titel wordt slechts in een taal opgenomen. Deze taal wordt aangegeven in eigenschap dct:language van de dataset.

### Property: description

Deze eigenschap bevat een nadere beschrijving van de distributie.

RDF&nbsp;Property: | [dct:description](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_description)
:--- | :---
Bereik | rdfs:Literal
Cardinaliteit | 1..1, Verplicht
Opmerking | De beschrijving wordt slechts in een taal opgenomen. Deze taal wordt aangegeven in eigenschap dct:language van de dataset.

### Property: release date

RDF&nbsp;Property: | [dct:issued](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_release_date)
:--- | :---
Bereik | xsd:dateTime
Cardinaliteit | 0..1, Optioneel
Opmerking | De datum verwijst naar het eerste moment van publicatie door de data-eigenaar.

### Property: update/modification date

RDF&nbsp;Property: | [dct:modified](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_update_date)
:--- | :---
Bereik | xsd:dateTime
Cardinaliteit | 0..1, Optioneel
Opmerking | Deze datum betreft de meest recente datum waarop de distributie is gewijzigd door de data-eigenaar. Bij de eerstvolgende wijziging wordt dus de oude wijzigingsdatum overschreven.

### Property: license

RDF&nbsp;Property: | [license](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_license)
:--- | :---
Bereik | Waardelijst donl:License, zie https://waardelijsten.dcat-ap-donl.nl/donl_license.json
Cardinaliteit | 1..1, Verplicht

### Property: access rights

Deze eigenschap beschrijft de toegangsrechten tot de distributie.

RDF&nbsp;Property: | [accessRights](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_access_rights)
:--- | :---
Bereik | xsd:string
Cardinaliteit | 0..1, Optioneel

### Property: rights

RDF&nbsp;Property: | [rights](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_rights)
:--- | :---
Bereik | xsd:string
Cardinaliteit | 0..1, Optioneel

### Property: has policy

Deze eigenschap verwijst naar een instantie van de ODRL klasse, waarin gebruikscondities van de data zijn vastgelegd in een machineleesbare vorm.

RDF&nbsp;Property: | [odrl:hasPolicy](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_has_policy)
:--- | :---
Bereik | odrl:Policy
Cardinaliteit | 0..1, Optioneel
Opmerking | Deze eigenschap is onderwerp van een van de uitbreidingen voor data.overheid.nl zie nog verder moet worden uitgewerkt. 

### Property: access URL

Deze eigenschap bevat de URL die eindgebruikers toegang geeft tot het data-bestand, de landingpagina van de dataset of het SPARQL endpoint.

RDF&nbsp;Property: | [accessURL](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_access_url)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 1..1, Verplicht
Opmerking | dcat:accessURL SHOULD be used for the URL of a service or location that can provide access to this distribution, typically through a Web form, query or API call.

dcat:downloadURL is preferred for direct links to downloadable resources.

### Property: access service

Deze eigenschap is van toepassing wanneer de distributie een `dataservice` betreft. Het verwijst naar de instantie van Dataservice waarin nadere informatie over de dataservice is opgenomnen. 

		dcat:DataService


RDF&nbsp;Property: | [accessService]()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:downloadURL	download URL	rdfs:Resource


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:byteSize	byte size	rdfs:Literal, typed as xsd:decimal


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:spatialResolutionInMeters	spatial resolution	xsd:decimal


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:temporalResolution	temporal resolution	xsd:duration


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dct:conformsTo	conforms to, linked schemas	dct:Standard


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:mediaType	media type	dct:MediaType


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dct:format	format	dct:MediaTypeOrExtent


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:compressFormat	compression format	dct:MediaType


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dcat:packageFormat	packaging format	dct:MediaType


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 
		
dcatap:availability 	availability	skos:Concept


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

spdx:checksum	checksum	spdx:Checksum


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

foaf:page	documentation	foaf:Document


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

dct:language	language	dct:LinguisticSystem


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

adms:status	status	skos:Concept


RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 

### Property: 

distributionType

RDF&nbsp;Property: | []()
:--- | :---
Bereik | 
Cardinaliteit | 