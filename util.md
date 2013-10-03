> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference) ▸ **util**

Slocum glider data utility functions.

[__addDbdCtdSensors__](bin#addDbdCtdSensors)(Dbd | DbdGroup[,])

The following options may be used to change the default instance creation behavior:
+ __'dupsensors'__ : logical value specifying whether to include (true) or exclude (false) duplicate sensors.
+ __'includesensors'__ : cell array of sensor names to include in the instance.
+ __'excludesensors'__ : cell array of sensor names __or__ regular expressions patterns for excluding sensors from the instance.

[__addTrackDistance__](bin#addTrackDistance)(Dbd | DbdGroup[, 'lat_sensor', STRING, 'lonsensor', STRING])

[__calculate_glider_salinity__](bin#calculate_glider_salinity)(conductivity, temperature, depth)

[__convertDbdGps__](bin#convertDbdGps)([,])

[__filterYoExtrema__](bin#filterYoExtrema)([,])

[__findYoExtrema__](bin#findYoExtrema)([,])

[__listDbds__](bin#listDbds)([,])

[__sortDbds__](bin#sortDbds)([,])
Examples
--------

###Dbd###
 
###DbdGroup###