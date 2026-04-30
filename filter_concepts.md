# Text (QLEVER)

```
    ?text ql:contains-entity ?item .
    ?text ql:contains-word "${q}"
```

# KEYWORD
```
    ?subj schema:keywords|sschema:keywords ${KW} .
```

# TEMPORAL
```
?subj ?property ?date .
  VALUES ?property { sschema:dateCreated sschema:dateModified sschema:datePublished }

  FILTER (
          ?date > ${MINDATE}
          &&
          ?date <= ${MAXDATE}
  )
```

# RANGE
```
?subj sschema:variableMeasured ?vm .
  ?vm a sschema:PropertyValue .
  ?vm sschema:name ?propertyName .
  FILTER(CONTAINS(LCASE(?propertyName), "depth"))
  ?vm sschema:maxValue ?maxdepth_d .
  ?vm sschema:minValue ?minDepth_d
  BIND (23 AS ?search_value)
  # Filter so ?search_value is within min/max (inclusive)
  FILTER (?search_value >= ?minDepth_d && ?search_value <= ?maxdepth_d)
```

# [SPATIAL own page](spatial)