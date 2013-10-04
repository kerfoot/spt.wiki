> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference) ▸ **util**

Slocum glider data utility functions.

[__addCtdSensors__](util#addDbdCtdSensors)(Dbd | DbdGroup[,])

__Options:__
+ __'dupsensors'__ : logical value specifying whether to include (true) or exclude (false) duplicate sensors.
+ __'includesensors'__ : cell array of sensor names to include in the instance.
+ __'excludesensors'__ : cell array of sensor names __or__ regular expressions patterns for excluding sensors from the instance.

[__addTrackDistance__](util#addTrackDistance)(Dbd | DbdGroup[, 'lat_sensor', STRING, 'lonsensor', STRING])

[__calculate_glider_salinity__](util#calculate_glider_salinity)(conductivity, temperature, depth)

[__convertGps__](util#convertDbdGps)([,])

[__filterYoExtrema__](util#filterYoExtrema)([,])

[__findYoExtrema__](util#findYoExtrema)([,])

[__listDbds__](util#listDbds)([,'dir', STRING, 'ext', STRING])

Returns a cell array of fully-qualified renamed ( __glider_yyyy_ddd_mmm_sss__ ) Slocum glider data files (*dbd.m, *ebd.m, *mbd.m, *nbd.m, *sbd.m, *tbd.m) in the current working directory.  File are sorted in chronological order.

__Options:__
+ __'dir'__ : string specifying an alternate location to search.
+ __'ext'__ : string specifying an altername file type extension (ie:, .dat).

[__sortDbds__](util#sortDbds)([,])

Examples
--------

###listDbds###

    >> pwd
    
    ans =
    
    /Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd
    
    >> dbds = listDbds('ext', 'dat')
    
    dbds = 
    
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_6_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_7_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_10_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_11_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_12_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_13_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_14_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_268_3_15_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_269_0_2_sbd.dat'
        '/Users/kerfoot/datasets/slocum/deployments/2013/ru23-386/ascii/sbd/ru23_2013_269_0_3_sbd.dat'
