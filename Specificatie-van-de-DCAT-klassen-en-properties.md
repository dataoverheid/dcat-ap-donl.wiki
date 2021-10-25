status: `Nog te bespreken`

# Specificatie DCAT toepassingsprofiel voor data.overheid.nl

Deze pagina inventariseert alle klassen en properties die onderdeel zijn van de DCAT2 standaard en het Europese toepassingsprofiel en geeft vervolgens aan of en hoe deze worden overgenomen in het toepassingsprofiel voor data.overheid.nl. 

> **Opmerking**: Deze specificatie staat nog niet vast. Het is de bedoeling om deze inventarisatie met de werkgroep te bespreken, zodat ze uiteindelijk kan vaststellen welke klassen en properties verplicht, aanbevolen of optioneel zijn. Bij het opstellen van deze pagina hebben we onze vragen aan de werkgroep aangegeven met een duidelijk markering en verwijzing naar het issue waarin over het desbetreffende vraagstuk kan worden gediscussieerd. 

De onderstaande paragrafen beschrijven de klassen en properties zoals gespecificeerd in de W3C standaard. Hierbij zijn de definities van de properties naar het Nederlands vertaald. Bij elke property wordt de naam, het bereik en de cardinaliteit aangegeven. De naam bevat een link naar de DCAT2 specificatie op https://www.w3.org/TR/vocab-dcat-2/. Als een property niet wordt opgenomen in het toepassingsprofiel van data.overheid.nl, dan wordt deze keuze gemotiveerd in een extra Opmerking.

## Class: Catalog

Een catalogus beschrijft de collectie van metadata van resources, namelijk datasets en dataservices en catalogi. Een catalogus zelf is dus ook een resource die onderdeel kan zijn van een catalogus.

> Opmerking: Een catalogus op data.overheid.nl vervult twee functies: (1) Een catalogus is zelf een soort dataset en vormt dus een informatie-object op het portaal, en (2) Het biedt de mogelijkheid om de datasets, dataservices en catalogi op het dataportaal te groeperen, bijvoorbeeld de datasets die afkomstig zijn van een bepaalde organisatie, of datasets die betrekking hebben op een bepaald onderwerp.

Pagina [Catalogus](Catalogus) beschrijft de eigenschappen van een catalogus. Daarnaast bevat een catalogus eigenschappen die volgens het informatiemodel zijn opgenomen in de super-class [Cataloged Resource](Cataloged-Resource).

## Class: Cataloged Resource volgens W3C

Een catalogus-resource is de super-class van `dcat:Dataset`, `dcat:DataService` en `dcat:Catalog`. Het beschrijft de algemene eigenschappen van datasets, dataservices en catalogi die voorkomen in een catalogus.

Bij de uitwerking van de eigenschappen in [Resource](Cataloged-Resource), wordt telkens ook bij de cardinaliteit aangegeven of de eigenschap verplicht, aanbevolen of optioneel is. Deze aanduiding geldt dan voor dataset, dataservice als catalogus, tenzij anders aangegeven.
 
## Class: Dataset

Een dataset is een gegevensverzameling, samengesteld of gepubliceerd door een (overheids-)organisatie, die digitaal beschikbaar is in een of meer representaties.

Dataset is een sub-klasse van de klasse [Cataloged Resource](Cataloged-Resource). Dit betekent dat het alle eigenschappen van resource bevat, aangevuld met enkele specifieke eigenschappen. Deze eigenschappen worden in de volgende paragrafen toegelicht.

De eigenschappen worden beschreven in [Dataset](Dataset)

## Class: Distribution

Een distributie beschrijft een specifieke representatie van een dataset. De aanbieder van een dataset kan de gegevens aanbieden in meerdere verschillende formaten en/of samenstellingen die zijn afgestemd op de behoeften van afnemers. Deze worden elk als afzonderlijke distributies beschreven en gerelateerd aan de dataset. Als een dataset (ook) wordt aangeboden in de vorm van een dataservice, dan worden hierover aanvullende gegevens opgenomen in een voorkomen van de klasse DataService en gerelateerd aan de bijbehorende distributie.

De eigenschappen worden beschreven in [Distribution](Distribution)