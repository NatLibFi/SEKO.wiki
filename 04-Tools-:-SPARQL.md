## finto.fi
Search SEKO data from finto.fi - see examples at Kiwi https://www.kiwi.fi/spaces/Finto/pages/186484697/SPARQL-esimerkkej%C3%A4

1. Go to  http://yasgui.triply.cc/.
2. Follow the security guidance of your own organization, if you receive warnings when accessing the site.
3. Set the endpoint as `http://api.finto.fi/sparql` and click `enter`.
4. Copy any exdample from the previous Kiwi web-page - or from below. 
5. Click the play-button arrow (Run query), you should get the result of the query at thebottom of the page.

## Examples 
#### 1 Get all skos:note values in SEKO
```
# endpoint set at http://api.finto.fi/sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX yso: <http://www.yso.fi/onto/yso-meta/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

# Select any SEKO concept that has a note
SELECT * WHERE {
GRAPH <http://urn.fi/urn:nbn:fi:au:seko:> { 
    ?s skos:note  ?note .
}
}
```
URL to the query https://api.triplydb.com/s/F77H630fY

## FINTO.FI
Service: https://api.finto.fi/sparql

- Find all musical instrument concepts in KOKO ontology that are not YSO-concepts
[https://api.triplydb.com/s/3tINcLofB](https://api.triplydb.com/s/3tINcLofB)

```
PREFIX yso: <http://www.yso.fi/onto/yso-meta/>
PREFIX koko: <http://www.yso.fi/onto/koko-meta/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT *
WHERE {
SERVICE <http://api.finto.fi/sparql> {
<http://www.yso.fi/onto/koko/p32104>  skos:narrower+  ?kokoconcept .
?kokoconcept skos:prefLabel ?label .
?kokoconcept rdf:type ?type .
FILTER (lang(?label) = 'fi')
    FILTER NOT EXISTS { ?kokoconcept a yso:Concept }
#?kokoconcept skos:exactMatch ?yso .

}
#GRAPH <http://www.yso.fi/onto/yso/> {
#?yso skos:prefLabel ?ysolabel .
#FILTER (lang(?ysolabel) = 'fi')
}
```

### Check if the SEKO and YSO concepts have the same prefLabel (equalMatch)
- [https://api.triplydb.com/s/HrPjoGiTW](https://api.triplydb.com/s/HrPjoGiTW)

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?sekoConcept ?sekoLabel ?ysoConcept ?ysoLabel
WHERE {
  # Määritellään URI-parit rinnakkain
  VALUES (?sekoConcept ?ysoConcept) {
(  <http://urn.fi/urn:nbn:fi:au:seko:00027>  <http://www.yso.fi/onto/yso/p22040>  )
(  <http://urn.fi/urn:nbn:fi:au:seko:00032>  <http://www.yso.fi/onto/yso/p29787>  )
(  <http://urn.fi/urn:nbn:fi:au:seko:00033>  <http://www.yso.fi/onto/yso/p29967>  )
  }
  
  # Search SEKO-concept label in Finnish
  ?sekoConcept skos:prefLabel ?sekoLabel .
  FILTER(lang(?sekoLabel) = "fi")
  
  # Search YSO-concept label in Finnish
  ?ysoConcept skos:prefLabel ?ysoLabel .
  FILTER(lang(?ysoLabel) = "fi")
}
```


## Wikidata
### To find identifiers for Wikidata mapping

```sparql
# get all subclasses of "musical instrument" about 4300 and get identifiers from them
        SELECT DISTINCT ?item ?itemLabel ?SEKO_ID ?LCMPT_ID ?MIMO_ID ?MB_ID ?GMO_ID ?MOP_ID 
         WHERE {
           SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
           ?item wdt:P279+ wd:Q34379.
           OPTIONAL { ?item wdt:P10063 ?SEKO_ID. }
           OPTIONAL { ?item wdt:P8516 ?LCMPT_ID .}
           OPTIONAL { ?item wdt:P1330 ?MB_ID . }
           OPTIONAL { ?item wdt:P3763 ?MIMO_ID . }
           OPTIONAL { ?item wdt:P8591 ?GMO_ID . }
           OPTIONAL { ?item wdt:P11214 ?MOP_ID . }
         }
```  
- link to the above query https://w.wiki/6DFs 
- musical instrument http://www.wikidata.org/entity/Q34379

### Hornbostel-Sachs markings
 - sparql search on Wikidata https://w.wiki/6QPJ (2392 hits on 2026-07-05)
