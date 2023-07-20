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

Using the LUCAS dataset in FOODIE triplestore, we can try this query with real coordinates, but without depth (not available in dataset), [here](https://www.foodie-cloud.org/sparql?default-graph-uri=&query=PREFIX+sosa%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsosa%2F%3E%0D%0APREFIX+qudt%3A+%3Chttp%3A%2F%2Fqudt.org%2Fschema%2Fqudt%2F%3E%0D%0APREFIX+glosis_lh%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Flayerhorizon%2F%3E%0D%0APREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0D%0APREFIX+geof%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Fdef%2Ffunction%2Fgeosparql%2F%3E%0D%0APREFIX+iso28258%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fiso28258%2F2013%2F%3E%0D%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+glosis_proc%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fprocedure%2F%3E%0D%0APREFIX+ramon%3A+%3Chttp%3A%2F%2Frdfdata.eionet.europa.eu%2Framon%2Fontology%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+glosis_sp%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fsiteplot%2F%3E%0D%0A%0D%0ASELECT+AVG%28%3Fvalue%29%0D%0AWHERE+%7B%0D%0A++++%3Fobs+a+glosis_lh%3ANitrogenTotal+%3B%0D%0A+++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A+++++++++sosa%3AhasFeatureOfInterest+%3Flay+.%0D%0A++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A++++%3Fsite+iso28258%3ASite.typicalProfile%2Fiso28258%3AProfile.element+%3Flay+%3B%0D%0A+++++++++geo%3AhasGeometry%2Fgeo%3AasWKT+%3Fgeom+.%0D%0A++++FILTER+%28geof%3AsfIntersects%28%3Fgeom%2C+%22POLYGON%28%2815.130859375+53.608839752333274%2C22.25+53.608839752333274%2C22.25+50.69823629030404%2C15.130859375+50.69823629030404%2C15.130859375+53.608839752333274%29%29%22%5E%5Egeo%3AwktLiteral%29%29%0D%0A%7D+&should-sponge=&format=text%2Fhtml&timeout=0&debug=on&run=+Run+Query+)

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

## Query 2

This query exemplifies the benefits of linked data, and the rich axiomatisation of the GloSIS ontology. The query retrieves the average value for the pH soil property, measured using a specific procedure in the top soil of a certain NUTS region. Similar to previous query, it starts by retrieving the values of PH observations (_glosis_lh:PH_), but it retrieves only those measured using specific procedure, namely in a soil/water solution (_glosis_proc:pHProcedure-pHH2O_). Then, the query retrieves the site location where the observations were measured, and filters the result to include only those taken in Poland. The last part requires to retrieve first, in a subquery, the geometry of Poland from the NUTS dataset.

Using the LUCAS dataset in FOODIE triplestore, we can try this query [here](https://www.foodie-cloud.org/sparql?default-graph-uri=&query=PREFIX+sosa%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsosa%2F%3E%0D%0APREFIX+qudt%3A+%3Chttp%3A%2F%2Fqudt.org%2Fschema%2Fqudt%2F%3E%0D%0APREFIX+glosis_lh%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Flayerhorizon%2F%3E%0D%0APREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0D%0APREFIX+geof%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Fdef%2Ffunction%2Fgeosparql%2F%3E%0D%0APREFIX+iso%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fiso28258%2F2013%2F%3E%0D%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+ramon%3A+%3Chttp%3A%2F%2Frdfdata.eionet.europa.eu%2Framon%2Fontology%2F%3E%0D%0APREFIX+glosis_proc%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fprocedure%2F%3E%0D%0A%0D%0ASELECT+%28AVG%28%3Fvalue%29+as+%3Favg_physioChemicalPropertytotal%29+%28REPLACE%28STR%28glosis_lh%3APH%29%2C+%22%5E.*%23%28%5B%5E%23%5D*%29%24%22%2C+%22%241%22%29+as+%3Fproperty%29%0D%0AWHERE+%7B%0D%0A++++%3Fobs+a+glosis_lh%3APH+%3B%0D%0A+++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A+++++++++sosa%3AhasFeatureOfInterest+%3Flay+%3B%0D%0A+++++++++sosa%3AusedProcedure+glosis_proc%3ApHProcedure-pHH2O.%0D%0A++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A++++%3Fsite+iso%3ASite.typicalProfile%2Fiso%3AProfile.element+%3Flay+%3B%0D%0A+++++++++geo%3AhasGeometry%2Fgeo%3AasWKT+%3Fgeom+.%0D%0A++++%7B%0D%0A++++++SELECT+%3Fg_nuts%0D%0A++++++WHERE+%7B%0D%0A++++++++%3Fn+a+ramon%3ANUTSRegion+.%0D%0A++++++++%3Fn+rdfs%3Alabel+%3Fl+.%0D%0A++++++++%3Fn+geo%3AasWKT+%3Fg_nuts+.%0D%0A++++++++%3Fl+bif%3Acontains+%22PL%22+.%0D%0A++++++%7D+limit+1%0D%0A++++%7D%0D%0A++++FILTER+%28geof%3AsfIntersects%28%3Fgeom%2C+%3Fg_nuts%29%29%0D%0A%7D&should-sponge=&format=text%2Fhtml&timeout=0&debug=on&run=+Run+Query+)

```
PREFIX sosa: <http://www.w3.org/ns/sosa/>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX glosis_lh: <http://w3id.org/glosis/model/layerhorizon/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX iso: <http://w3id.org/glosis/model/iso28258/2013/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ramon: <http://rdfdata.eionet.europa.eu/ramon/ontology/>
PREFIX glosis_proc: <http://w3id.org/glosis/model/procedure/>

SELECT (AVG(?value) as ?avg_physioChemicalPropertytotal) (REPLACE(STR(glosis_lh:PH), "^.*#([^#]*)$", "$1") as ?property)
WHERE {
    ?obs a glosis_lh:PH ;
         sosa:hasResult ?res ;
         sosa:hasFeatureOfInterest ?lay ;
         sosa:usedProcedure glosis_proc:pHProcedure-pHH2O.
    ?res qudt:numericValue ?value .
    ?site iso:Site.typicalProfile/iso:Profile.element ?lay ;
         geo:hasGeometry/geo:asWKT ?geom .
    {
      SELECT ?g_nuts
      WHERE {
        ?n a ramon:NUTSRegion .
        ?n rdfs:label ?l .
        ?n geo:asWKT ?g_nuts .
        ?l bif:contains "PL" .
      } limit 1
    }
    FILTER (geof:sfIntersects(?geom, ?g_nuts))
}
```

## Query 3

This query exemplifies the benefits of code lists and semantic inferencing. The query retrieves the total number of survey points (from LUCAS) over land use with specific type/supertype (e.g., PRIMARY SECTOR) that have nitrogen total higher than certain threshold (e.g, 2). The query leverages the taxonomic relationships in the code list for land use (used in LUCAS) to retrieve observations with land use type in any level under the one specified by the user.

Using the LUCAS dataset in FOODIE triplestore, we can try this query [here](https://www.foodie-cloud.org/sparql?default-graph-uri=&query=PREFIX+sosa%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsosa%2F%3E%0D%0APREFIX+qudt%3A+%3Chttp%3A%2F%2Fqudt.org%2Fschema%2Fqudt%2F%3E%0D%0APREFIX+glosis_lh%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Flayerhorizon%2F%3E%0D%0APREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0D%0APREFIX+geof%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Fdef%2Ffunction%2Fgeosparql%2F%3E%0D%0APREFIX+iso%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fiso28258%2F2013%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0A%0D%0ASELECT+%28COUNT%28DISTINCT+%3Fsite%29+as+%3Ftotal_survey_points%29+%28REPLACE%28STR%28glosis_lh%3ANitrogenTotal%29%2C+%22%5E.*%23%28%5B%5E%23%5D*%29%24%22%2C+%22%241%22%29+as+%3Fproperty%29+%0D%0AWHERE+%7B%0D%0A++++%3Fobs+a+glosis_lh%3ANitrogenTotal%3B%0D%0A+++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A+++++++++sosa%3AhasFeatureOfInterest+%3Flay+.%0D%0A++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A++++FILTER+%28%3Fvalue+%3E+2%29%0D%0A++++%3Fsite+iso%3ASite.typicalProfile%2Fiso%3AProfile.element+%3Flay+.%0D%0A++++%3Flu+sosa%3AhasFeatureOfInterest+%3Fsite+%3B%0D%0A++++++++sosa%3AobservedProperty+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fsiteplot%2FlandUseClassProperty%3E+%3B%0D%0A++++++++sosa%3AhasResult+%3Flu_res+.%0D%0A++++%3Flu_res+rdf%3Atype%7Cskos%3Abroader*+%3Flu_code+.%0D%0A++++%3Flu_code+skos%3AprefLabel+%3Flabel+.%0D%0A++++%3Flabel+bif%3Acontains+%22PRIMARY%22.%0D%0A%7D&should-sponge=&format=text%2Fhtml&timeout=0&debug=on&run=+Run+Query+)

```
PREFIX sosa: <http://www.w3.org/ns/sosa/>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX glosis_lh: <http://w3id.org/glosis/model/layerhorizon/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX iso: <http://w3id.org/glosis/model/iso28258/2013/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT (COUNT(DISTINCT ?site) as ?total_survey_points) (REPLACE(STR(glosis_lh:NitrogenTotal), "^.*#([^#]*)$", "$1") as ?property) 
WHERE {
    ?obs a glosis_lh:NitrogenTotal;
         sosa:hasResult ?res ;
         sosa:hasFeatureOfInterest ?lay .
    ?res qudt:numericValue ?value .
    FILTER (?value > 2)
    ?site iso:Site.typicalProfile/iso:Profile.element ?lay .
    ?lu sosa:hasFeatureOfInterest ?site ;
        sosa:observedProperty <http://w3id.org/glosis/model/siteplot/landUseClassProperty> ;
        sosa:hasResult ?lu_res .
    ?lu_res rdf:type|skos:broader* ?lu_code .
    ?lu_code skos:prefLabel ?label .
    ?label bif:contains "PRIMARY".
}
```

## Query 4

This query exemplifies even further the benefits of linked data, and particularly how the GloSIS ontology provides the basis to enable an integrated access to multiple soil data sources available in different triplestores. The federated query retrieves NitrogenTotal observations, which have value over the specified threshold, from two different endpoints (FOODIE and ISRIC), and return them in an integrated result set. 

Using the LUCAS dataset in FOODIE triplestore and the WOSIS dataset in ISRIC triplestore, we can try this query [here](https://www.foodie-cloud.org/sparql?default-graph-uri=&query=PREFIX+sosa%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsosa%2F%3E%0D%0APREFIX+qudt%3A+%3Chttp%3A%2F%2Fqudt.org%2Fschema%2Fqudt%2F%3E%0D%0APREFIX+glosis_lh%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Flayerhorizon%2F%3E%0D%0APREFIX+geo%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Font%2Fgeosparql%23%3E%0D%0APREFIX+geof%3A+%3Chttp%3A%2F%2Fwww.opengis.net%2Fdef%2Ffunction%2Fgeosparql%2F%3E%0D%0APREFIX+iso%3A+%3Chttp%3A%2F%2Fw3id.org%2Fglosis%2Fmodel%2Fiso28258%2F2013%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+xsd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0A%0D%0ASELECT+%3Fobs+%3Fvalue+%28REPLACE%28STR%28glosis_lh%3ANitrogenTotal%29%2C+%22%5E.*%23%28%5B%5E%23%5D*%29%24%22%2C+%22%241%22%29+as+%3Fproperty%29%0D%0AWHERE+%0D%0A%7B%0D%0A++%7B%0D%0A++++SELECT+distinct+%3Fobs+%3Fvalue%0D%0A++++WHERE+%0D%0A++++%7B%0D%0A+++++++%3Fobs+a+glosis_lh%3ANitrogenTotal%3B%0D%0A+++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A+++++++++sosa%3AhasFeatureOfInterest+%3Flay+.%0D%0A+++++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A+++++++FILTER+%28%3Fvalue+%3E+2%29+.%0D%0A++++%7D%0D%0A++%7D%0D%0A++UNION%0D%0A++%7B%0D%0A++++SELECT+%3Fobs+%3Fvalue+%0D%0A++++WHERE%0D%0A++++%7B%0D%0A+++++++SERVICE+%3Chttps%3A%2F%2Fvirtuoso.isric.org%2Fsparql%2F%3E+%7B+%0D%0A+++++++++%3Fobs+a+glosis_lh%3ANitrogenTotal%3B%0D%0A++++++++++++sosa%3AhasResult+%3Fres+%3B%0D%0A++++++++++++sosa%3AhasFeatureOfInterest+%3Flay+.%0D%0A+++++++++%3Fres+qudt%3AnumericValue+%3Fvalue+.%0D%0A+++++++++FILTER+%28%3Fvalue+%3E+2%29+.%0D%0A+++++++%7D%0D%0A++++%7D%0D%0A++%7D+%0D%0A%7D+ORDER+BY+DESC+%28%3Fobs%29&should-sponge=&format=text%2Fhtml&timeout=0&debug=on&run=+Run+Query+)

```
PREFIX sosa: <http://www.w3.org/ns/sosa/>
PREFIX qudt: <http://qudt.org/schema/qudt/>
PREFIX glosis_lh: <http://w3id.org/glosis/model/layerhorizon/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX iso: <http://w3id.org/glosis/model/iso28258/2013/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?obs ?value (REPLACE(STR(glosis_lh:NitrogenTotal), "^.*#([^#]*)$", "$1") as ?property)
WHERE 
{
  {
    SELECT distinct ?obs ?value
    WHERE 
    {
       ?obs a glosis_lh:NitrogenTotal;
         sosa:hasResult ?res ;
         sosa:hasFeatureOfInterest ?lay .
       ?res qudt:numericValue ?value .
       FILTER (?value > 2) .
    }
  }
  UNION
  {
    SELECT ?obs ?value 
    WHERE
    {
       SERVICE <https://virtuoso.isric.org/sparql/> { 
         ?obs a glosis_lh:NitrogenTotal;
            sosa:hasResult ?res ;
            sosa:hasFeatureOfInterest ?lay .
         ?res qudt:numericValue ?value .
         FILTER (?value > 2) .
       }
    }
  } 
} ORDER BY DESC (?obs)
```