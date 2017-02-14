### SUMO traffic simulation
[How to download map data from Open Street Map (SUMO Wiki)](http://sumo.dlr.de/wiki/Networks/Import/OpenStreetMapDownload)  

Direct download of our Herrenberg junction map data: [Herrenberg junction via OSM API](http://api.openstreetmap.org/api/0.6/map?bbox=8.8682500,48.5940500,8.8709800,48.5954700)  

Converting the OSM map data file to a SUMO network file with Gauss-Krueger-Projection:  
`netconvert --osm-files osmJOSM.osm.xml --roundabouts.guess --ramps.guess --junctions.join --tls.guess-signals --tls.discard-simple --tls.join --proj.dhdn -o osmJOSM.net.xml`
