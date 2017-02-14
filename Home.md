### Verkehrssimulationen mit SUMO
[Kartenmaterial von Open Street Map herunterladen (SUMO Wiki)](http://sumo.dlr.de/wiki/Networks/Import/OpenStreetMapDownload)  

Unsere Kreuzung in Herrenberg: [Direkter Download der Daten via OSM API](http://api.openstreetmap.org/api/0.6/map?bbox=8.8682500,48.5940500,8.8709800,48.5954700)  

OSM-Daten in ein SUMO-Netzwerk mit Gauss-Krüger-Projektion konvertieren:  
`netconvert --osm-files osmJOSM.osm.xml --roundabouts.guess --ramps.guess --junctions.join --tls.guess-signals --tls.discard-simple --tls.join --proj.dhdn -o osmJOSM.net.xml`
