### GeoServer
Sources and sinks data are served through GeoServer with the reverse https proxy to https://simccs.org/geoserver/, layers are defined in simccs_maptool/static/js/leafletMap.js, and displayed in leaflet with [Leaflet WMS + GetFeatureInfo](https://gist.github.com/rclark/6908938).

### Layer Styling
Layer styling is defined in GeoServer with SLD file.

### Popup Contents
Popup contents is also defined in GeoServer with [HTML output format](https://docs.geoserver.org/latest/en/user/tutorials/GetFeatureInfo/html.html).

