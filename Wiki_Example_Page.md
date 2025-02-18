# My First Example
* This is a query that whowa the occupation of people who where born in 2000-01-01 at the midnight
SELECT ?person ?personLabel ?occupation ?occupationLabel WHERE {
  ?person wdt:P31 wd:Q5.  # The person is a human
  ?person wdt:P569 "2000-01-01T00:00:00Z"^^xsd:dateTime.  # Exact birth date and time (midnight)
  ?person wdt:P106 ?occupation.  # Occupation property (P106)

  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }  # Fetch English labels
}

LIMIT 10
