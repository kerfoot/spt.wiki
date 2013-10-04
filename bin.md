> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference) ▸ **bin**

Miscellaneous functions providing directory, file and calculation routines.

[__calculate_glider_salinity__](util#calculate_glider_salinity)(conductivity, temperature, depth)

[__filterYoExtrema__](util#filteryoextrema)([,])

[__findYoExtrema__](util#findyoextrema)([,])

[__listDbds__](util#listdbds)([,'dir', STRING, 'ext', STRING])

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