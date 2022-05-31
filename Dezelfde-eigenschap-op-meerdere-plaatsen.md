Er zijn verschillende eigenschappen die op verschillende niveaus voorkomen. Hieronder wordt gedefinieerd hoe hiermee om te gaan.

Als algemene regel gaan we er van uit dat specifiekere instellingen voorrang hebben over die er boven. Dus een property van een `Distribution` beschrijft de gegevens in de distributie, terwijl dezelfde eigenschap in een `Dataset` slechts betekent dat deze eigenschap kan voorkomen bij een `Distributie` of `Dataservice` uit de Dataset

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
