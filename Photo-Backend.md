### Generelt om endpoint:
Bruker "photos" som placeholder for endpoint name i denne teksten.
Alle endpoints implementerer disse metodene.
Spesifikt om endepunkt som implementerer flere metoder kommer senere

Alle endpoints finnes på:
`/api/v1/${endpoint_name}`
* POST:
  * `/api/v1/photos`
  * Data som skal inn i databasen puttes i request body
* GET:
  * getById: `/api/v1/photos/${id}`
  * getAll: `/api/v1/photos`
* PUT:
  * `/api/v1/photos`
  * Det nye objektet legges i request body
  * ID kreves i request body
* DELETE:
  * `/api/v1/photos`
  * Det nye objektet legges i request body
  * ID kreves i request body