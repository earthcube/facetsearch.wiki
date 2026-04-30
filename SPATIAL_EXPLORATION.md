# Summary

* We should avoid retrieving the geocoordinates in a UI query. there can be [thousands of rows](#how many points per object).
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
