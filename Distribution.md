### Property: title

Deze eigenschap bevat de titel van de distributie.

RDF&nbsp;Property: | [dct:title](https://www.w3.org/TR/vocab-dcat-2/#Property:distribution_title)
:--- | :---
Bereik | rdfs:Literal
Cardinaliteit | 1..1, Verplicht
Opmerking | De titel wordt slechts in een taal opgenomen. Deze taal wordt aangegeven in eigenschap dct:language van de dfataset.


dct:description	description	rdfs:Literal
dct:issued	release date	rdfs:Literal
dct:modified	update/modification date	rdfs:Literal
dct:license	license	dct:LicenseDocument
dct:accessRights	access rights	dct:RightsStatement
dct:rights	rights	dct:RightsStatement
odrl:hasPolicy	has policy	odrl:Policy
dcat:accessURL	access URL	rdfs:Resource
dcat:accessService	access service	dcat:DataService
dcat:downloadURL	download URL	rdfs:Resource
dcat:byteSize	byte size	rdfs:Literal, typed as xsd:decimal
dcat:spatialResolutionInMeters	spatial resolution	xsd:decimal
dcat:temporalResolution	temporal resolution	xsd:duration
dct:conformsTo	conforms to, linked schemas	dct:Standard
dcat:mediaType	media type	dct:MediaType
dct:format	format	dct:MediaTypeOrExtent
dcat:compressFormat	compression format	dct:MediaType
dcat:packageFormat	packaging format	dct:MediaType
		
		
dcatap:availability 	availability	skos:Concept
spdx:checksum	checksum	spdx:Checksum
foaf:page	documentation	foaf:Document
dct:language	language	dct:LinguisticSystem
adms:status	status	skos:Concept
		
	distributionType	