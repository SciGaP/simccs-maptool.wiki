# Data Query in Maptool
Data query in Maptool is done by using [Filtering in GeoServer](https://docs.geoserver.org/2.7.0/user/filter/index.html). Due to the size of the data, the query on sources and sinks are done differently.  
* Sources: WFS requests, to specify the features to be returned in geojson.  
* Sinks: WMS requests, to select which features should be displayed on a map. 
## Query Sources
Source query in done by `function apply_filters` in [index.html](https://github.com/SciGaP/simccs-maptool/blob/403945e611c3edbad6c32e9f87708d58bfcbdbb3/simccs_maptool/templates/simccs_maptool/index.html)

![maptool-source-query](https://user-images.githubusercontent.com/6643873/161770474-b46f23e2-e746-404d-aebf-56f65e470af9.png)
