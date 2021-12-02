# Class: DataService

Een dataservice biedt toegang tot informatie om gegevens te verkrijgen of toe te voegen via een vraag query waarop na verwerking een antwoord gegeven wordt, met daarin gegevens of statusinformatie.

>> Er lijkt enige overlap te bestaan tussen een dcat:Distribution die toegankelijk is via een dcat:accessURL en een dcat:DataService via dcat:endpointURL. Mogelijk wordt dat veroorzaakt doordat dcat:DataService nieuw is in DCAT 2, zodat bestaande instanties van dcat:Distribution (nog) niet geconverteerd hoeven worden. Het moet echter voor nieuwe gevallen wel duidelijk zijn hoe ze moeten worden geregistreerd.

Een dataservice beschrijft de toegang tot gegevens (van een dataset) speciaal voor *geautomatiseerde toegang*. Hiermee verschilt het van distributies, waarbij de gegevens via dcat:downloadURL ook handmatig kunnen worden verkregen. 

## Properties van Dataservice

### Property: dataset distribution

Deze eigenschap verwijst naar de distributie van de dataset. Hierbij is het vereist dat een dataset tenminste één distributie heeft, waarin wordt beschreven hoe data-eigenaar de gegevens in de dataset toegankelijk heeft gemaakt.

RDF&nbsp;Property: | [dcat:distribution](https://www.w3.org/TR/vocab-dcat-2/#Property:dataset_distribution)
:--- | :---
Bereik | dcat:Distribution
Cardinaliteit | 1..*, Verplicht
