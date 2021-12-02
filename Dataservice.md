# Class: DataService

Een dataservice biedt toegang tot informatie om gegevens te verkrijgen of toe te voegen via een vraag query waarop na verwerking een antwoord gegeven wordt, met daarin gegevens of statusinformatie.

> Er lijkt enige overlap te bestaan tussen een `dcat:Distribution` die toegankelijk is via een `dcat:accessURL` en een `dcat:DataService` via `dcat:endpointURL`. Mogelijk wordt dat veroorzaakt doordat `dcat:DataService` nieuw is in DCAT 2, zodat bestaande instanties van `dcat:Distribution` (nog) niet geconverteerd hoeven worden. Het moet echter voor nieuwe gevallen wel duidelijk zijn hoe ze moeten worden geregistreerd.

Een dataservice beschrijft de toegang tot gegevens (van een dataset) speciaal voor *geautomatiseerde toegang*. Hiermee verschilt het van distributies, waarbij de gegevens via `dcat:downloadURL` ook handmatig kunnen worden verkregen. 

## Properties van Dataservice

### Property: endpoint URL

Deze eigenschap verwijst naar de locatie of het endpoint van de webservice (a Web-resolvable IRI)

RDF&nbsp;Property: | [dcat:endpointURL](https://www.w3.org/TR/vocab-dcat-2/#Property:data_service_endpoint_url)
:--- | :---
Bereik | xsd:anyURI
Cardinaliteit | 1..*, Verplicht
