
**Crawler**: the publiccode.yml crawler
	- https://github.com/italia/publiccode-crawler/tree/main

**OSS-API**: the API for storing `publishers` and `softwareProjects` (op basis van: https://github.com/italia/developers-italia-api?tab=readme-ov-file)

**Publiccode.yml parser**: https://github.com/italia/publiccode-parser-go

- https://github.com/italia/developers-italia-api?tab=readme-ov-file
- https://elements-demo.stoplight.io/?spec=https://raw.githubusercontent.com/italia/developers-italia-api/main/developers-italia.oas.yaml
- https://api.developers.italia.it/v1/publishers
- https://api.developers.italia.it/v1/software

```mermaid  
sequenceDiagram
    Crawler->>OSS-API: Give me the list of publishers
    OSS-API->>Crawler: Returns {[publishers]}
    loop
	    Crawler->>Crawler: Crawl repo's for pc.yml based<br/> on endpoints of {[publishers]} 
	end
	Crawler->>OSS-API: POST the results back the the software endpoint
```


## Kunnen we beide componenten hergebruiken?
Beide componenten kunnen we inzetten voor wat we willen, namelijk;
	**Crawler:** inzetten voor het crawlen van projecten op github/gitlab
	**OSS-API:** het opslaan en aanbieden van de projecten/ repo's voor de OSS-catalogus front-end.

## Wat missen we
- Geen string query paramter: er is geen manier om te filteren op basis van een string query op het endpoint `software`.
- De publiccode.yml wordt niet geparsed, dit moeten we nog doen met [publiccode-parser-go](https://github.com/italia/publiccode-parser-go)
- Er is geen manier om te filteren op basis van organisatie. Dit zouden we moeten bouwen door het toevoegen van  het ophalen van organisatieData aan de hand van de organizationURL in de publiccode.yml.

## Wat werkt er out of the box?
- Pagination, je krijg in ieder geval de previous en next pagina terug. In het API-register hebben we ook alleen next/ previous. Dit werkt dus hetzelfde.
- We hebben natuurlijk gewoon alle content vanuit de publiccode.yml. 

## Opzet v1
- Beginnen met de opzet vanuit de properties in publiccode.yml.
- Bijbouwen search query parameter.
- Template bouwen met properties uit de publiccode.yml.
- De property "**Bijgewerkt**" komt te vervallen, wat vertelt dit?
	- Ook stars, forks, issues en PR's komen te vervallen. Focussen op belangrijkere data.

## Roadmap later
- Net tonen en ophalen van de bijbehorende organisatie middels TOOI url.
- Later kunnen we ook een quality check gaan doen op repo's. Misschien is iets als OpenSSF ScoreCard een idee: https://openssf.org/projects/scorecard/. Dit alles met als doel om inzichtelijk te maken of een repository een goede resource is om her te gebruiken.
- Scannen van het aantal dependencies. Grofweg genomen is minder beter beter project. Dit voorkomt de dependency hell.