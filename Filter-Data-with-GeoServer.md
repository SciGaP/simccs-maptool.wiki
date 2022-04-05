# Filter Data in WMS/WFS Query in Maptool
Data query/filtering in Maptool is done by using [Filtering in GeoServer](https://docs.geoserver.org/2.7.0/user/filter/index.html). Due to the size of the data, the query on sources and sinks are done differently.  
* Sources: WFS requests, to specify the features to be returned in geojson.  
* Sinks: WMS requests, to select which features should be displayed on a map. 
## Filter Sources
Source query in done by `function apply_filters` in [index.html](https://github.com/SciGaP/simccs-maptool/blob/403945e611c3edbad6c32e9f87708d58bfcbdbb3/simccs_maptool/templates/simccs_maptool/index.html).  

A sample query generated in the function:   

`https://simccs.org/geoserver/SimCCS/ows?service=WFS&version=1.0.0&request=GetFeature&maxFeatures=10000&outputFormat=text/javascript&format_options=callback:loadsearchresult&typeName=Sources_082819_SimCCS_Format&cql_filter=((strToLowerCase(Name) like '%Indiana%') AND (Type IN ('Electricity (Coal)','Electricity (Gas)','Ethanol','Iron/steel')) AND (Capturable BETWEEN 2 AND 20) AND (costVar___ BETWEEN 25 AND 82.5) AND (Intersects(the_geom,Polygon((-100.06347656250001 39.842286020743394,-70.79589843750001 39.842286020743394,-70.79589843750001 23.42292845506526,-100.06347656250001 23.42292845506526,-100.06347656250001 39.842286020743394)))))&callback=jQuery341007380786870244527_1649167191733&_=1649167191734`  

Searchable fields in this query: Name, Type, Capturable and costVar___. The default query will be carried out in the current map extent, which is done by `Intersects(the_geom,Polygon(...))`.

A callback `function loadsearchresult` is used to display the returned GeoJSON in map.  

![maptool-source-query](https://user-images.githubusercontent.com/6643873/161770474-b46f23e2-e746-404d-aebf-56f65e470af9.png)
## Filter Sinks
