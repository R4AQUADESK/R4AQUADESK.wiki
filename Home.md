# Welkom op de R4AQUADESK wiki!
## Weetjes
De originele DD-ECO-API implementatie staat [hier](https://ddeco.aquadesk.nl).
Er is echter ook een nieuwere versie, die de originele gaat vervangen. Die staat [hier](https://ddeco-test.aquadesk.nl).
De nieuwe versie is sneller, eenvoudiger in gebruik, en is voorzien van een [OpenAPI Specificatie](https://swagger.io/specification/).
Een [R](https://www.r-project.org/) package genaamd [rapiclient](https://github.com/bergant/rapiclient) kan de [DD-ECO-API](https://ddeco-test.aquadesk.nl/openapi/v1/openapi.json) [OAS](https://swagger.io/specification/) definitie lezen en alvast een code-skelet hiervoor produceren.

## Pagineren
Het antwoord van een opvraging in de DD-ECO-API kan resulteren in meerdere pagina's wanneer er meer dan het opgegeven aantal (of maximum aantal) resultaten worden teruggegeven.<br> 
Als parameters zijn page en pagesize beschikbaar. Iedere service heeft een eigen minimum, maximum en standaard pagesize. De standaard page heeft waarde 1.<br> In het antwoord wordt het totale aantal resultaten teruggegeven. Ook wordt aangegeven of er een volgende pagina is. Hiermee kan dus de volgende pagina worden opgevraagd.<br>
De volgende pagina kan worden opgevraagd door page te verhogen.<br>
De test-DD-ECO-API heeft echter ook de mogelijkheid om geen totaal aantal resultaten terug te geven (&nocount=true).<br>
Hierdoor worden de resultaten sneller teruggegeven. Het pagineren gaat dan echter anders: kijk of het aantal resultaten die zijn teruggegeven kleiner zijn dan de paginagrootte, dan is er geen volgende pagina.