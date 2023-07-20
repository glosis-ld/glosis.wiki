## Query 1

Retrieve the average value for the total nitrogen soil property in the top soil of a certain spatial area. 
Starting from the _glosis_lh:NitrogenTotal_ observation, the query identifies all related results, layers, soil profiles and respective geometries. FILTER clauses are then used to restrain the selection to soil layers above 30 cm depth that are part of profiles within a geodesic bounding box. Finally, the AVG operator is employed to obtain the average nitrogen value.

```
PREFIX sosa: <http://www.w3.org/ns/sosa/>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX glosis_lh: <http://w3id.org/glosis/model/layerhorizon/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX iso28258: <http://w3id.org/glosis/model/iso28258/2013/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX glosis_proc: <http://w3id.org/glosis/model/procedure/>
PREFIX ramon: <http://rdfdata.eionet.europa.eu/ramon/ontology/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX glosis_sp: <http://w3id.org/glosis/model/siteplot/>

SELECT AVG(?value)
WHERE {
    ?obs a glosis_lh:NitrogenTotal ;
         sosa:hasResult ?res ;
         sosa:hasFeatureOfInterest ?lay .
    ?res qudt:numericValue ?value .
    ?lay iso28258:ProfileElement.lowerDepth ?depth .
    ?site iso28258:Site.typicalProfile/iso28258:Profile.element ?lay ;
         geo:hasGeometry/geo:asWKT ?geom .
    FILTER (xsd:integer(?depth) <= xsd:integer("30"))
    FILTER (geof:sfIntersects(?geom, "POLYGON((-79 19, -79 25, -85 25, -85 19, -79 19))"^^geo:wktLiteral))
}
```

Using the LUCAS dataset in our triplestore, we can try this query with real coordinates, but without depth (not available in dataset), [here](https://www.foodie-cloud.org/sparql?default-graph-uri=&query=PREFIX+sosa%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsosa%2F%3E%0D%0APREFIX+qudt%3A+%3Chttp%3A%2F%2Fqudt.org%2Fschema%2Fqudt%2F%3E%0D%0APREFIX+glosis_lh%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Flayerhorizon%2F%3E%0D%0APREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0D%0APREFIX+geof%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Fdef%2Ffunction%2Fgeosparql%2F%3E%0D%0APREFIX+iso28258%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fiso28258%2F2013%2F%3E%0D%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+glosis_proc%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fprocedure%2F%3E%0D%0APREFIX+ramon%3A+%3Chttp%3A%2F%2Frdfdata.eionet.europa.eu%2Framon%2Fontology%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+glosis_sp%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fsiteplot%2F%3E%0D%0A%0D%0ASELECT+AVG%28%3Fvalue%29%0D%0AWHERE+%7B%0D%0A++++%3Fobs+a+glosis_lh%3ANitrogenTotal+%3B%0D%0A+++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A+++++++++sosa%3AhasFeatureOfInterest+%3Flay+.%0D%0A++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A++++%3Fsite+iso28258%3ASite.typicalProfile%2Fiso28258%3AProfile.element+%3Flay+%3B%0D%0A+++++++++geo%3AhasGeometry%2Fgeo%3AasWKT+%3Fgeom+.%0D%0A++++FILTER+%28geof%3AsfIntersects%28%3Fgeom%2C+%22POLYGON%28%2815.130859375+53.608839752333274%2C22.25+53.608839752333274%2C22.25+50.69823629030404%2C15.130859375+50.69823629030404%2C15.130859375+53.608839752333274%29%29%22%5E%5Egeo%3AwktLiteral%29%29%0D%0A%7D+&should-sponge=&format=text%2Fhtml&timeout=0&debug=on&run=+Run+Query+)

```
PREFIX sosa: <http://www.w3.org/ns/sosa/>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX glosis_lh: <http://w3id.org/glosis/model/layerhorizon/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX iso28258: <http://w3id.org/glosis/model/iso28258/2013/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX glosis_proc: <http://w3id.org/glosis/model/procedure/>
PREFIX ramon: <http://rdfdata.eionet.europa.eu/ramon/ontology/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX glosis_sp: <http://w3id.org/glosis/model/siteplot/>

SELECT AVG(?value)
WHERE {
    ?obs a glosis_lh:NitrogenTotal ;
         sosa:hasResult ?res ;
         sosa:hasFeatureOfInterest ?lay .
    ?res qudt:numericValue ?value .
    ?site iso28258:Site.typicalProfile/iso28258:Profile.element ?lay ;
         geo:hasGeometry/geo:asWKT ?geom .
    FILTER (geof:sfIntersects(?geom, "POLYGON((15.130859375 53.608839752333274,22.25 53.608839752333274,22.25 50.69823629030404,15.130859375 50.69823629030404,15.130859375 53.608839752333274))"^^geo:wktLiteral))
} 
```
