Deze pagina bevat algemene uitgangspunten zodat die niet telkens herhaald hoeven te worden op andere plaatsen. Voorlopig wordt er veel informatie op deze pagina verzameld, die wellicht nog anders kan worden geordend. 

# Best Practices

## Catalogrecord: Bijhouden wijzigingen

Zie [Issue #16](../issues/16)

Met het Catalogrecord worden wijzigingen bijgehouden van resources zoals `Catalog`, `Dataset` en `Dataservice`. Dit kan zowel een wijziging in de gegevens van een Dataservice betreffen, asl een wijzigingen in de DCAT gegevens zelf, zoals de wijzigingen van een titel.
Omdat iedere Catalogrecord een datum van wijziging heeft, kan hierbij een complete administratie van alle wijzigingen op een DCAT element worden bijgehouden.

De laatste wijziging wordt bij alle classes, zowel in `Catalog`, `Dataset` en `Dataservice` als in `Distribution` met dct:modified bijgehouden.

_Openstaande vraag: In welke gevallen is het nuttig om om een Catalog record aan te maken van iedere wijziging?_

# Opbouw DCAT

Dcat wordt gebruikt om een gegevensverzameling te beschrijven die wordt aangeboden. Indien de gegevens als een bestand worden aangeboden, wordt de informatie daarover in een `Distribution` vastgelegd. Indien de informatie met behulp van queries bevraagd kan worden maken we daarvoor een `Dataservice` aan.

Een `Dataservice` kan op zichzelf staan, maar een `Distributuon` maakt altijd deel uit van een `Dataset`. Een `Dataset` beschrijft algemene informatie over de gegevens in één of meer `Distributies` en over de Distributies zelf. Een `Dataset` organiseert op die manier verschillende Distributies die dan over dezelfde gegevens gaan, maar die anders of anders ingedeeld aanbieden.

Een 'Dataset` kan behalve 'Distributies` ook één of meer `Dataservices` groeperen.

Indien er veel `Datasets` zijn, kunnen die gegroepeerd worden met behulp van een `Catalog`. Meerdere `Catalogs` kunnen in een andere `Catalog` verzameld worden.

Er zijn verschillende proeprties die op verschillende niveaus voorkomen. Hieronder wordt gedefinieerd hoe hiermee om te gaan.

Als algemene regel gaan we er van uit dat specifiekere instellingen voorrang hebben over die er boven. Dus een property van een `Distribution` beschrijft de gegevens in de distributie, terwijl dezelfde eigenschap in een `Dataset` slecht betekent dat deze eigenschap kan voorkomen bij een `Distributie` of `Dataservice`.

Verder kan een eigenschap op een hoger niveau nooit in tegenspraak zijn met die op een lager. Het mag bijvoorbeeld niet voorkomen dat de licentie van een `Distributie` "Open" is, maar die van de `Dataset` erboven "gesloten. 

Daaruit volgt dat properties meerdere keren kunnen voorkomen om daarmee alle resources en distributies daaronder te beschrijven. Als er verschillende talen voorkomen verspreid over een aantal `Datasets`, dan zal de `Catalog` waarin al deze `Datasets` voorkomen, iedere waarde van dct:language ook bevatten.




Property | Catalog | Dataset | Dataservice | Distribution
:--- | :--- | :--- | :--- | :--- 
dct:modified | X | X | X | X
dct: access rights / Licence /rights / has policy | X | X | X | X
dct:theme | X | X | X | -
dcat:keyword | X | X | X | -
dct:language| X | X | - | -


## dct:modified
Het is belangrijk goed te definiëren wat er wordt vastgelegd met dct:modified. Zowel de gegevens als de DCAT gegevens kunnen gewijzigd worden. Ons 

# Tijdzones
Het is de bedoeling om gegevensverzamelingen te synchroniseren over landen heen, met name binnen de EU. Omdat landen in verschillende tijdzones liggen, kunnen er synchronisatie problemen optreden zonder tijdzone. Dezelfde problemen kunnen optreden als gegevens verzameld tijdens zomertijd worden vergeleken met die uit wintertijd. Omdat alle tijden, datums en periodes worden vastgelegd m.b.v. de XML schema definities voor deze types, is er ruimte om de tijdzone aan te geven. 

Voor de meest toepassingen is een verschil van één of twee uur niet significant, waardoor het probleem niet vaak speelt, Dit wordt versterkt doordat de tijdzones in de EU liggen dicht tegen elkaar aan liggen. Is systemen waar de overgang van winter- naar zomertijd en v.v. speelt, zijn meestal al oplossingen geïmplementeerd. 

## Impliciete tijdzone
Als er geen tijdzone wordt meegegeven, wordt er een impliciete tijdzone meegegeven voor het verwerkende systeem. Dat zal vaak de systeemtijd, die door verschillende systemen anders kan zijn, bevoordeeld de zomer- en wintertijd cyclus volgend of juist niet.
Het verdient daarom aanbeveling om datum en tijd informatie zoveel mogelijk inclusief de tijdzone uit te wisselen. Indien het systeem hiervoor geen mogelijkheid biedt bijvoorbeeld omdat de gebruikersinterface deze mogelijkheid niet biedt, dan moeten zowel verwerkende en zendende systemen duidelijk maken welke tijdzones worden gehanteerd.

# Gebruik van talen