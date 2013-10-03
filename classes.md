> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference) ▸ **classes**

Core classes for representing single and collections of native Slocum glider data files.

[__Dbd__](classes#dbd)(dbd_file[, 'dupsensors', LOGICAL, 'includesensors', SENSOR_LIST, 'excludesensors', SENSOR_LIST])

Create an instance of the __Dbd__ class for the specified file, which can be either a pair of Matlab files ( __.m__ & __.dat__ ) from [dbd2_orig_matlab](http://rucool.marine.rutgers.edu/manuals/glider/slocum-glider-data-files-primer/#mfile) or an ascii file from [dbd2asc](http://rucool.marine.rutgers.edu/manuals/glider/slocum-glider-data-files-primer/#binary2ascii).  Duplicate sensors ( __gld*__ ) are not included by default.  The following options may be used to change the default instance creation behavior:
+ __'dupsensors'__ : logical value specifying whether to include (true) or exclude (false) duplicate sensors.
+ __'includesensors'__ : cell array of sensor names to include in the instance.
+ __'excludesensors'__ : cell array of sensor names __or__ regular expressions patterns for excluding sensors from the instance.

[__DbdGroup__](classes#dbdgroup)(dbd_file_list[, 'dupsensors', LOGICAL, 'sensors', SENSOR_LIST, 'excludesensors', SENSOR_LIST])

Examples
--------

###Dbd###
 
###DbdGroup###