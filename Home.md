**Welcome to the Wiki!**

The idea behind this project is to have a portable GPS logger with low power consumption.


***
**Power consumption:**

the GPS receivers draws about _20 mA_, and the MSP430 about _100 µA_ most of the time (LPM0 mode) so the overall estimate is 20.1 mA. I use generic 900 mA rechargeable batteries (AAA) to power the prototype board at the moment which means I could theoretically keep it running for 45 hours, 36 hours with a 20% underestimation. 

***
**Software toolkit**

python/tools.py and associated objets help you manipulate GPS receivers & GPS data.

The script helps me control the GPS receiver when connected to my host computer with an USB/serial connection:

```bash
./python/tools.py --port=/dev/ttyUSB0 --status
./python/tools.py --port=/dev/ttyUSB0 --start-logging
```

Two main objects are here to manipulate GPS data, a Waypoint which is made of Latitude/Longitude coordinates & optional timestamp:

```python
wp = Waypoint(lon=76.0123, lat=-6.42) # in decimal degrees
print(wp) # converted back to 'ddmm.ssss' format/GPS format
print(wp.toDMS()) # D°M'S" format for both Lat&Lon
print(wp.distance(Waypoint(lon=75.0123, lat=-5.02))) # distance between two waypoints

fd = open("raw.nmea","r")
wp = Waypoint(nmea=fd.realine()) # build from NMEA log
wp = Waypoint(kml=fd.readline()) # build from KML/CSV log
```

and a GPS track, which is a list of Waypoints:

```python
track = GPSTrack("raw.nmea")
print(track)
track.toKML("raw.kml") # write into KML file
track.toGPX("raw.gpx") # GPX file
print(track.totalDistance()) # total distance covert on track
track.drawOnMap() # displays GPS track on map using geoplotlib
```
![](https://github.com/gwbres/gps-logger/blob/master/tests/test1.png)

```python
track.drawOnMap(elevationProfile=True) # display elevation profile too
```

![](https://github.com/gwbres/gps-logger/blob/master/tests/profile1.png)

