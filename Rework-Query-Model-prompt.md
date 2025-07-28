Let see if we can't do this with a prompt

---
You are refactoring an app that submits a sparql query to a server.

Present State:
You presently use this query to get results client/src/sparql_qlever/sparql_query.rq
This just takes on text term and does a single full text search. 

Users then filter the results using facet components. 

You presently have components that are facets:
* FacetText.vue
* RangeSlider.vue
* RangeSliderDepth.vue
* RangeSliderYear.vue
* GeoBoundingBoxPicker.vue

The present pattern is the the logic for filtering in in a component called Search.vue
The list of facets for an application is in FacetsConfig/facets.
Example is here:

Future:
You can to change the pattern to allow for multiple filter.

You would like to have a base query like:
* client/src/sparql_qlever/sparql_query.rq

You would like each filter to provide a filter, and optional fields to return.


you would like the application to start and return results with no filters. The number should be based on the 
setResultLimit 
When a user set parameters in a facet, you would like to get a new set of results using filters
I expect that filter method is search.vue will got through the list of facets, and get the filter and the fields for the  search.

The search should always return the fields listed in each facet.
It should only apply a filter if an item like a keyword is selected, or if the range of a range filter is not the full extent of the slider.

because there will be different queries needed for different triple stores, in facetsConfig there will be a server parameter.