> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ **API Reference**

2 classes, **[Dbd]()** and **[DbdGroup]()** form the core of the toolbox.  These 2 classes implement data structures with properties and methods for maniuplating, exporting and visualizing raw data file contents.  These classes also serve as inputs to additional functions for processing and visualizing the datasets.

###[bin/](https://github.com/kerfoot/spt/wiki/bin)###

+ [binner]() - bin data columns into equally spaced intervals.
+ [datenum2epoch]() - convert Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values to unix timestamps.
+ [dir2cell]() - create a list of fully-qualified pathnames from a [dir.m](http://www.mathworks.com/help/matlab/ref/dir.html) structured array.
+ [epoch2datenum]() - convert unix timestamps to Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values.
+ [fillMissingValues]() - fill missing values in an array using interpolation.
+ [interpTimeSeries]() - interpolate missing values of a time-series.
+ [pmsmooth]() - home-brewed version of Matlab's [smooth.m](http://www.mathworks.com/help/curvefit/smooth.html) function, which is part of the [Curve Fitting](http://www.mathworks.com/help/curvefit/index.html) toolbox.
+ [shiftTimeSeries]() - shift a values of a time-series forward or backward in time.
+ [split]() - split a string on whitespace or other delimiter.

###[classes/](https://github.com/kerfoot/spt/wiki/classes)###

+ [Dbd]() - class to represent a single [Slocum](http://www.webbresearch.com/slocumglider.aspx) glider native data file. 
+ [DbdGroup]() - class for aggregating individual **Dbd** instances into deployment data sets.
+ [GTrajectoryNc]()

###[export/](https://github.com/kerfoot/spt/wiki/export)###

###[navigation/](https://github.com/kerfoot/spt/wiki/navigation)###

+ [course2ll]()
+ [dd2dm]() - convert a gps coordinate from decimal degrees to decimal minutes.
+ [deg2rad]() - convert an angular measurement from degrees to radians.
+ [dm2dd]() - convert a gps coordinate from decimal minutes to decimal degrees.
+ [gcdist]() - calculate the greate circle distance between 2 gps positions.
+ [km2nm]() - convert a distance, measured in kilometers, to nautical miles.
+ [ll2course]()
+ [nm2km]() - convert a distance, measured in nautical miles, to kilometers.
+ [nm2rad]() - convert a distance, measured in nautical miles, to radians.
+ [rad2deg]() - convert an angular measurement from radians to degrees.
+ [rad2nm]() - convert a distance, measured in radians, to nautical miles.

###[proc/](https://github.com/kerfoot/spt/wiki/proc)###

+ [dbds2DbdGroup]() - create [Dbd]() instances from a list of native glider data files and aggregate them into a [DbdGroup]() instance.

###[util/](https://github.com/kerfoot/spt/wiki/util)###

+ [addDbdCtdSensors]() - calculate and add derived sensors from raw glider CTD sensors.
+ [calculate_glider_salinity]()
+ [convertDbdGps]()
+ [filterYoExtrema]()
+ [findYoExtrema]()
+ [listDbds]()
+ [prioritizeDbds]()
+ [sortDbds]()

###[vis/](https://github.com/kerfoot/spt/wiki/vis)###

+ [plotDbdGroupCrossSection]()