# Summary

* We should avoid retrieving the geocoordinates in a UI query. there can be thousands of rows(see how many points per object) 
* we can build the geometries for the geospaql wkt, and use geosparql. 

## how many geocoordinates
row| ?geotype | ?geocount | ?objectcount
--| -- | -- | --
1 | type | 40,977 | 3,598
2 | description | 37,859 | 480
3 | latitude | 40,915 | 3,536
4 | longitude | 40,915 | 3,536



## how many geoshapes

row | ?geotype | ?geocount | ?objectcount
--| -- | -- | --
1 | type | 38,830 | 37,278
2 | box | 20,585 | 20,236
3 | elevation | 2,592 | 2,592
4 | line | 10,938 | 10,938
5 | polygon | 11,960 | 10,408

## how many points per object

row| ?s | ?pointcount
--| -- | --
1 | ctd | 14,856
2 | ctd | 3,376
3 | bottle | 2,768
4 | ctd | 2,360
5 | bottle | 2,360
6 | ctd | 1,848
7 | bottle | 1,704

?s	 ?pointcount
1	[ ctd](https://cchdo.ucsd.edu/cruise/29AH20110128#ctd)	14,856
2	[ ctd](https://cchdo.ucsd.edu/cruise/316N20100804#ctd)	3,376
3	[ bottle](https://cchdo.ucsd.edu/cruise/90VE43_1#bottle)	2,768
4	[ ctd](https://cchdo.ucsd.edu/cruise/06MT32_4#ctd)	2,360
5	[ bottle](https://cchdo.ucsd.edu/cruise/06MT32_4#bottle)	2,360
6	[ ctd](https://cchdo.ucsd.edu/cruise/740H20130506#ctd)	1,848
7	[ bottle](https://cchdo.ucsd.edu/cruise/33RO20161119#bottle)	1,704
# SOME TOC HERE

---
## how many lat/lon in the db
```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
Select   ?geotype (count(distinct ?geo) as ?geocount) (count(distinct ?s) as ?objectcount) 
  WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates .
    ?geo ?geotype ?shapeproperty .
}
GROUP By ?geotype
```

## lat lon per object
```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>

Select   ?s (count(?geo) as ?pointcount) 
   WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates .
	?geo ?geotype ?shapeproperty .
    ?geo schema:latitude ?latitude
}
GROUP By  ?s  
order by desc(?pointcount )
```

## how many Geoshapes
```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
Select   ?geotype (count(distinct ?geo) as ?geocount) (count(distinct ?s) as ?objectcount) 
  WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoShape .
    ?geo ?geotype ?shapeproperty .
}
GROUP By ?geotype
```

# Constructing the lat/lon wkt
this will be converted to an insert...

```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>

CONSTRUCT {
    # repeat the old, for fun
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates .
    ?geo schema:latitude ?lat .
    ?geo schema:longitude ?long .
    
    ?geo geo:hasGeometry ?geometry .
    ?geometry a geo:Geometry .
    # or a <http://www.opengis.net/ont/sf#Point>    might be better
    ?geometry geo:asWKT ?wkt .
}
WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates .
    ?geo schema:latitude ?lat .
    ?geo schema:longitude ?long .
    
    BIND(IRI(CONCAT(STR(?geo), "/geometry")) AS ?geometry)
    BIND(STRDT(  CONCAT("POINT(", STR(?long), " ", STR(?lat), ")"),  geo:wktLiteral  ) AS ?wkt)
}
```

## building the box
### split the coords
```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
Select   ?s ?shapeproperty ?wkt ?box ?lat1 ?lat2 ?lon1 ?lon2
  WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoShape .
    ?geo schema:box ?box .
  # Parse "lat1 lon1 lat2 lon2"
  BIND(STRBEFORE(?box, " ")                              AS ?lat1) .
  BIND(STRAFTER(?box, " ")                               AS ?r1) .
  BIND(STRBEFORE(?r1, " ")                               AS ?lon1) .
  BIND(STRAFTER(?r1, " ")                                AS ?r2) .
  BIND(STRBEFORE(?r2, " ")                               AS ?lat2) .
  BIND(STRAFTER(?r2, " ")                                AS ?lon2) .

  # Build WKT (lon lat order, closed ring: SW, SE, NE, NW, SW)
  BIND(STRDT(CONCAT(
    "POLYGON((",
      ?lon1, " ", ?lat1, ", ",
      ?lon2, " ", ?lat1, ", ",
      ?lon2, " ", ?lat2, ", ",
      ?lon1, " ", ?lat2, ", ",
      ?lon1, " ", ?lat1,
    "))"
  ), geo:wktLiteral) AS ?wkt) .
}
limit 10
```

make a construct

```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>

CONSTRUCT {
    # repeat the old, for fun
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    
    ?geo geo:hasGeometry ?geometry .
    ?geometry a geo:Geometry .
    # or a <http://www.opengis.net/ont/sf#Point>    might be better
    ?geometry geo:asWKT ?wkt .
}
WHERE {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoShape .
    ?geo schema:box ?box .
    
  # Parse "lat1 lon1 lat2 lon2"
  BIND(STRBEFORE(?box, " ")                              AS ?lat1) .
  BIND(STRAFTER(?box, " ")                               AS ?r1) .
  BIND(STRBEFORE(?r1, " ")                               AS ?lon1) .
  BIND(STRAFTER(?r1, " ")                                AS ?r2) .
  BIND(STRBEFORE(?r2, " ")                               AS ?lat2) .
  BIND(STRAFTER(?r2, " ")                                AS ?lon2) .
    BIND(IRI(CONCAT(STR(?geo), "/geometry")) AS ?geometry)
  # Build WKT (lon lat order, closed ring: SW, SE, NE, NW, SW)
  BIND(STRDT(CONCAT(
    "POLYGON((",
      ?lon1, " ", ?lat1, ", ",
      ?lon2, " ", ?lat1, ", ",
      ?lon2, " ", ?lat2, ", ",
      ?lon1, " ", ?lat2, ", ",
      ?lon1, " ", ?lat1,
    "))"
  ), geo:wktLiteral) AS ?wkt) .
  }
```

## really need to be multipoints for lat/lon

Yes, this construct does a multi-point (count)

```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo:  <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX sf:   <http://www.opengis.net/ont/sf#>

CONSTRUCT {
    ?s a schema:Dataset .
    ?s schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates .
    ?geo schema:latitude  ?lat .
    ?geo schema:longitude ?long .

    ?s geo:hasGeometry ?geometry .
    ?geometry a sf:MultiPoint .
    ?geometry geo:asWKT ?wkt .
}
WHERE {
    ?s a schema:Dataset ;
       schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates ;
         schema:latitude  ?lat ;
         schema:longitude ?long .

    {
        SELECT ?s
               (IRI(CONCAT(STR(?s), "/geometry")) AS ?geometry)
               (STRDT(
                   CONCAT("MULTIPOINT(",
                          GROUP_CONCAT(?pt ; SEPARATOR=", "),
                          ")"),
                   geo:wktLiteral) AS ?wkt)
        WHERE {
            ?s a schema:Dataset ;
               schema:spatialCoverage/schema:geo ?g .
            ?g schema:latitude  ?la ;
               schema:longitude ?lo .
            BIND(CONCAT("(", STR(?lo), " ", STR(?la), ")") AS ?pt)
        }
        GROUP BY ?s
        HAVING (COUNT(DISTINCT ?pt) > 1)
    }
}
```
So use this one:
```sparql
PREFIX schema: <https://schema.org/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX geo:  <http://www.opengis.net/ont/geosparql#>
PREFIX geof: <http://www.opengis.net/def/function/geosparql/>
PREFIX sf:   <http://www.opengis.net/ont/sf#>

select ?s ?wkt
WHERE {
    ?s a schema:Dataset ;
       schema:spatialCoverage ?spatialcoverage .
    ?spatialcoverage schema:geo ?geo .
    ?geo a schema:GeoCoordinates ;
         schema:latitude  ?lat ;
         schema:longitude ?long .

    {
        SELECT ?s
               (IRI(CONCAT(STR(?s), "/geometry")) AS ?geometry)
               (STRDT(
                   CONCAT("MULTIPOINT(",
                          GROUP_CONCAT(?pt ; SEPARATOR=", "),
                          ")"),
                   geo:wktLiteral) AS ?wkt)
        WHERE {
            ?s a schema:Dataset ;
               schema:spatialCoverage/schema:geo ?g .
            ?g schema:latitude  ?la ;
               schema:longitude ?lo .
            BIND(CONCAT("(", STR(?lo), " ", STR(?la), ")") AS ?pt)
        }
        GROUP BY ?s
		having(?pt >2)
    }
}
```


