Deze pagina bevat algemene uitgangspunten zodat die niet telkens herhaald hoeven te worden op andere plaatsen. Voorlopig wordt er veel informatie op deze pagina verzameld, die wellicht nog anders kan worden geordend. 

# Best Practices

## Catalogrecord: Bijhouden wijzigingen

Zie [Issue #16](../issues/16) : _Openstaande vraag: In welke gevallen is het nuttig om om een Catalog record aan te maken van iedere wijziging?_

Met het Catalogrecord worden wijzigingen bijgehouden van resources zoals `Catalog`, `Dataset` en `Dataservice`. Dit kan zowel een wijziging in de gegevens van een Dataservice betreffen, als een wijzigingen in de DCAT gegevens zelf, zoals de wijzigingen van een titel.
Omdat iedere Catalogrecord een datum van wijziging heeft, kan hierbij een complete administratie van alle wijzigingen op een DCAT element worden bijgehouden.

Merk op dat de laatste wijziging bijgehouden wordt bij alle classes, zowel in `Catalog`, `Dataset` en `Dataservice` als in `Distribution` met dct:modified. (Zie onder)


# Opbouw DCAT

<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot; modified=\&quot;2021-12-14T21:57:08.360Z\&quot; agent=\&quot;5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.1.2 Safari/605.1.15\&quot; etag=\&quot;M89Amc0s-fxEuDixjYxt\&quot; version=\&quot;15.9.6\&quot;&gt;&lt;diagram id=\&quot;fpJ9_F8kZTD4BzimOWbM\&quot; name=\&quot;Page-1\&quot;&gt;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&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div>
<script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>

DCAT wordt gebruikt om een gegevensverzameling te beschrijven die wordt aangeboden. Indien de gegevens als een bestand worden aangeboden, wordt de informatie daarover in een `Distribution` vastgelegd. Indien de informatie met behulp van queries bevraagd kan worden maken we daarvoor een `Dataservice` aan.

Een `Dataservice` kan op zichzelf staan, maar een `Distribution` maakt altijd deel uit van een `Dataset`. Een `Dataset` beschrijft algemene informatie over de gegevens in één of meer `Distributies` en over de Distributies zelf. Een 'Dataset` kan behalve 'Distributies` ook één of meer `Dataservices` groeperen.  Een `Dataset` organiseert op die manier verschillende Distributies en Dataservices die dan over dezelfde gegevens gaan, maar die anders of anders ingedeeld aanbieden.

Indien er veel `Datasets` zijn, kunnen die gegroepeerd worden met behulp van een `Catalog`. Meerdere `Catalogs` kunnen in een andere `Catalog` verzameld worden.

Er zijn verschillende properties die op verschillende niveaus voorkomen. Hieronder wordt gedefinieerd hoe hiermee om te gaan.

Als algemene regel gaan we er van uit dat specifiekere instellingen voorrang hebben over die er boven. Dus een property van een `Distribution` beschrijft de gegevens in de distributie, terwijl dezelfde eigenschap in een `Dataset` slecht betekent dat deze eigenschap kan voorkomen bij een `Distributie` of `Dataservice`.

Verder kan een eigenschap op een hoger niveau nooit in tegenspraak zijn met die op een lager. Het mag bijvoorbeeld niet voorkomen dat de licentie van een `Distributie` "Open" is, maar die van de `Dataset` erboven "gesloten. 

Daaruit volgt dat properties meerdere keren kunnen voorkomen om daarmee alle resources en distributies daaronder te beschrijven. Als er verschillende talen voorkomen verspreid over een aantal `Datasets`, dan zal de `Catalog` waarin al deze `Datasets` voorkomen, iedere waarde van dct:language ook bevatten.




Property | Catalog | Dataset | Dataservice | Distribution
:--- | :--- | :--- | :--- | :--- 
release date | - | - | - | W
update/modification date | W | W | W | W
frequency | - | WE | - | -
dct: access rights / Licence /rights / has policy | W | W | W | W
dct:theme | W | W | W | -
dcat:keyword | W | W | W | -
dct:language| W | W | - | -


## Wijzigingen aangeven
Er zijn drie eigenschappen die aangeven wanneer een verandering heeft plast gevonden: release date, update/modification date en frequency. 
dct:modified

### release date
Type: dct:issued, een subproperty van xsd:Datetime stamp.

`Release date` is een optionele eigenschap die alleen voor `Distributies` bestaat. Hiermee wordt aangegeven wanneer deze voor het eerst werd aangeboden. Deze waarde wordt eenmalig ingesteld en daarna niet meer gewijzigd zolang de Distributie blijft bestaan, behalve om een fout te verbeteren.

### frequency

De eigenschap frequency bestaat alleen voor een `Dataset` en geeft aan hoe vaak de `Dataset` worden gepubliceerd. Deze waarde moet gelezen worden in aanvulling op de `update/modification date`. Als er veelvuldige en regelmatige wijzigingen zijn aan de `Dataset` hoeft de `update/modification date` niet telkens gewijzigd te worden, maar volstaat het de frequency eigenschap goed in te vullen.

**VRAAG**
Waarom is frequency gedefinieerd op het niveau van `Dataset` en niet op het niveau van `Distribution`. Het is eenvoudig om een scenario te zien waarbij verschillende verwachten op het niveau van de `Distributie` omdat dezelfde Dataset meerdere Distributies kan hebben met verschillende frequenties. 

Ook zou het 



### update/modification date

Het is belangrijk goed te definiëren wat er wordt vastgelegd met dct:modified. Zowel de gegevens als de DCAT gegevens kunnen gewijzigd worden. Ons 

# Tijdzones

Met DCAT worden gegevensverzamelingen gesynchroniseerd ook over landen heen, met name binnen de EU. Omdat landen in verschillende tijdzones liggen, kunnen er synchronisatie problemen optreden als datum en tijd gegevens zonder tijdzone worden uitgewisseld. Dezelfde problemen kunnen optreden als gegevens verzameld tijdens zomertijd worden vergeleken met die uit wintertijd. In alle tijden, datums en periodes types in DCAT is ruimte om de tijdzone aan te geven. 

Echter voor de meest toepassingen is een verschil van één of twee uur niet significant, waardoor het probleem niet vaak speelt, Dit wordt versterkt doordat de tijdzones in de EU liggen dicht tegen elkaar aan liggen. Is systemen waar de overgang van winter- naar zomertijd en v.v. speelt, zijn meestal al oplossingen geïmplementeerd. 

## Impliciete tijdzone

Als er geen tijdzone wordt meegegeven met gegevens, betekent dit dat er wordt uitgegaan van een "impliciete" tijdzone, namelijk die van het verwerkende systeem. Dat zal vaak de tijd zijn die het verwerkende systeem hanteert. Helaas kan deze systeemtijd in verschillende systemen anders kan zijn zonder dat externe partijen weten welke tijd wordt gehanteerd.

## Aanbevolen

Het verdient daarom aanbeveling om datum en tijd informatie zoveel mogelijk inclusief de tijdzone uit te wisselen. Indien het systeem hiervoor geen mogelijkheid biedt, bijvoorbeeld omdat de gebruikersinterface deze mogelijkheid niet biedt, dan moeten deze "impliciete" tijdzone bij voorkeur wel in DCAT worden opgenomen.

# Gebruik van talen
