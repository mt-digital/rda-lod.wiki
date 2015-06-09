- Video From [_Learning SPARQL_](http://www.amazon.com/Learning-SPARQL-Bob-DuCharme/dp/1449306594) author Bob DuCharme: [SPARQL in 11 minutes](http://www.snee.com/bobdc.blog/)

- Some good background on GeoSPARQL: [Enabling the Geospatial Semantic Web with Parliament and GeoSPARQL](http://www.semantic-web-journal.net/content/enabling-geospatial-semantic-web-parliament-and-geosparql)

```
In [1]: from SPARQLWrapper import SPARQLWrapper, JSON

In [8]: sparql = SPARQLWrapper('http://dbpedia.org/sparql')

In [11]: sparql.setQuery("""
select * where {?s ?p ?o} limit 10
"""
)

In [12]: sparql.setReturnFormat(JSON)

In [13]: results = sparql.query().convert()

In [14]: results
Out[14]:
{u'head': {u'link': [], u'vars': [u's', u'p', u'o']},
 u'results': {u'bindings': [{u'o': {u'type': u'uri',
     u'value': u'http://www.openlinksw.com/schemas/virtrdf#QuadMapFormat'},
    u'p': {u'type': u'uri',
     u'value': u'http://www.w3.org/1999/02/22-rdf-syntax-ns#type'},
    u's': {u'type': u'uri',
     u'value': u'http://www.openlinksw.com/virtrdf-data-formats#default-iid'}},


In [19]: q.geturl()
Out[19]: 'http://dbpedia.org/sparql?query=%0Aselect+%2A+where+%7B%3Fs+%3Fp+%3Fo%7D+limit+10%0A&output=json&results=json&format=json'
```