> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference) ▸ **util**

Slocum glider data utility functions.  Functions operate on either a [__Dbd__](https://github.com/kerfoot/spt/wiki/classes#dbd) or [__DbdGroup__](https://github.com/kerfoot/spt/wiki/classes#dbdgroup) instance.  All functions do not return an object since both the __Dbd__ and __DbdGroup__ class inherit from the [Matlab handle](http://www.mathworks.com/help/matlab/handle-classes.html) class.  Objects that inherit from this class are passed by reference.

[__addCtdSensors__](util#addctdsensors)(Dbd | DbdGroup[, 'temperaturesensor', STRING, 'conductivitysensor', STRING])

Derive or copy standard CTD products and add new sensors to the Dbd or DbdGroup instance.  Added sensor names are derived from CF-compliant standard names.  The following sensors are added:
+ __drv_sea_water_temperature__ : copy of the selected raw temperature sensor.  Units must be degrees Celsius
+ __drv_sea_water_electrical_conductivity__ : copy of the selected raw conductivity sensor.  Units must be S/m.
+ __drv_sea_water_salinity__ : calculated.
+ __drv_sea_water_density__ : calculated.
+ __drv_sea_water_potential_temperature__ : calculated.

'__drv__' is prepended to the original sensor names to denote that they are derived.  

Options:

+ __'temperaturesensor'__ : string specifying the raw temperature sensor to use.
+ __'conductivitysensor'__ : string specifying the raw conductivity sensor to use.

[__addTrackDistance__](util#addtrackdistance)(Dbd | DbdGroup[, 'lat_sensor', STRING, 'lonsensor', STRING])

Calculate the glider distance along track from __m_gps_lat__ and __m_gps_lon__ and add as the new sensor __drv_distance_along_track__.  The distances are calculated from interpolated gps fixes.  Units are kilometers.

Options:

+ __'latsensor'__ : string specifying the gps latitude sensor to use.
+ __'lonsensor'__ : string specifying the gps longitude sensor to use.

[__convertGps__](util#convertgps)(Dbd | DbdGroup[, 'lat_sensor', STRING, 'lonsensor', STRING])

Convert __m_gps_lat__ and __m_gps_lon__ from units of decimal minutes to decimal degrees and add the new sensors to the Dbd instance as __drv_m_gps_lat__ and __drv_m_gps_lon__.  '__drv__' is prepended to the original sensor names to denote that they are derived.  

Options:

+ __'latsensor'__ : string specifying the gps latitude sensor to use.
+ __'lonsensor'__ : string specifying the gps longitude sensor to use.

Examples
--------

##addCtdSensors##

##addTrackDistance##

##convertGps##
