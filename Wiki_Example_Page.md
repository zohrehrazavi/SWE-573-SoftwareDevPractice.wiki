# My First Example
* This is a query that shows the occupation of people who were born in 2000-01-01 at the midnight.

```sparql
SELECT ?personLabel ?occupationLabel WHERE {
  ?person wdt:P569 "2000-01-01T00:00:00Z"^^xsd:dateTime.
  ?person wdt:P106 ?occupation.

  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 10
