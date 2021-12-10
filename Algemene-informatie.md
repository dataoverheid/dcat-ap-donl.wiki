Deze pagina bevat algemene uitgangspunten zodat die niet telkens herhaald hoeven te worden op andere plaatsen. Voorlopig wordt er veel informatie op deze pagina verzameld, die wellicht nog anders kan worden geordend. 

# Best Practices

## Catalogrecord: Bijhouden wijzigingen
Met het Catalogrecord worden wijzigingen bijgehouden van resources zoals `Catalog`, `Dataset` en `Dataservice`. Dit kan zowel een wijziging in de gegevens van een Dataservice betreffen, asl een wijzigingen in de DCAT gegevens zelf, zoals de wijzigingen van een titel.
Omdat iedere Catalogrecord een datum van wijziging heeft, kan hierbij een complete administratie van alle wijzigingen op een DCAT element worden bijgehouden.

De laatste wijziging worden bij in `Catalog`, `Dataset` en `Dataservice` ook met dct:modified bijgehouden. (overigens kent `Distribution` dezelfde property.)

# Structuur DCAT





# Tijdzones
Het is de bedoeling om gegevensverzamelingen te synchroniseren over landen heen, met name binnen de EU. Omdat landen in verschillende tijdzones liggen, kunnen er synchronisatie problemen optreden zonder tijdzone. Dezelfde problemen kunnen optreden als gegevens verzameld tijdens zomertijd worden vergeleken met die uit wintertijd. Omdat alle tijden, datums en periodes worden vastgelegd m.b.v. de XML schema definities voor deze types, is er ruimte om de tijdzone aan te geven. 

Voor de meest toepassingen is een verschil van één of twee uur niet significant, waardoor het probleem niet vaak speelt, Dit wordt versterkt doordat de tijdzones in de EU liggen dicht tegen elkaar aan liggen. Is systemen waar de overgang van winter- naar zomertijd en v.v. speelt, zijn meestal al oplossingen geïmplementeerd. 

## Impliciete tijdzone
Als er geen tijdzone wordt meegegeven, wordt er een impliciete tijdzone meegegeven voor het verwerkende systeem. Dat zal vaak de systeemtijd, die door verschillende systemen anders kan zijn, bevoordeeld de zomer- en wintertijd cyclus volgend of juist niet.
Het verdient daarom aanbeveling om datum en tijd informatie zoveel mogelijk inclusief de tijdzone uit te wisselen. Indien het systeem hiervoor geen mogelijkheid biedt bijvoorbeeld omdat de gebruikersinterface deze mogelijkheid niet biedt, dan moeten zowel verwerkende en zendende systemen duidelijk maken welke tijdzones worden gehanteerd.

# Gebruik van talen