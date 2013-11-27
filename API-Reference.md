> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ **API Reference**

2 classes, **[Dbd]()** and **[DbdGroup]()** form the core of the toolbox.  These 2 classes implement data structures with properties and methods for maniuplating, exporting and visualizing raw data file contents.  These classes also serve as inputs to additional functions for processing and visualizing the datasets.

###[bin/](https://github.com/kerfoot/spt/wiki/bin)###

+ __binner__ - bin data columns into equally spaced intervals.
+ __datenum2epoch__ - convert Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values to unix timestamps.
+ __dir2cell__ - create a list of fully-qualified pathnames from a [dir.m](http://www.mathworks.com/help/matlab/ref/dir.html) structured array.
+ __epoch2datenum__ - convert unix timestamps to Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values.
+ __fillMissingValues__ - fill missing values in an array using interpolation.
+ __filterYoExtrema__ - filter the indexed profiles returned by __findYoExtrema__ based on a depth, number of points and timespan.
+ __gliderCTP2Salinity__ - calculate salinity from conductivity, temperature and pressure.
+ __interpTimeSeries__ - interpolate missing values of a time-series.
+ __listDbds__ - return a list of fully qualified paths of all glider segment .m files in the current direcotry.
+ __pmsmooth__ - home-brewed version of Matlab's [smooth.m](http://www.mathworks.com/help/curvefit/smooth.html) function, which is part of the [Curve Fitting](http://www.mathworks.com/help/curvefit/index.html) toolbox.
+ __prioritizeDbds__ - sort a list of glider segment data files by segment, then by file type.
+ __shiftTimeSeries__ - shift a values of a time-series forward or backward in time.
+ __split__ - split a string on whitespace or other delimiter.
+ __sortDbds__ - sort a list of glider segment data files in ascending chronological order.

###[constants/](https://github.com/kerfoot/spt/wiki/constants)###

+ __flightControllerSensorRegexps__ - returns a cell array of regular expressions for removing sensors not directly related to scientific data analysis from a __Dbd__ or __DbdGroup__ instance using the __.deleteSensor('regexp', CELL_ARRAY)__ method.

###[classes/](https://github.com/kerfoot/spt/wiki/classes)###

+ __Dbd__ - class to represent a single [Slocum](http://www.webbresearch.com/slocumglider.aspx) glider native data file. 
+ __DbdGroup__ - class for aggregating individual **Dbd** instances into deployment data sets.
+ __GTrajectoryNc__ - generic class for writing [IOOS trajectory NetCDF](https://github.com/IOOSProfilingGliders/Real-Time-File-Format?source=cr) files.

###[export/](https://github.com/kerfoot/spt/wiki/export)###

###[navigation/](https://github.com/kerfoot/spt/wiki/navigation)###

+ __course2ll__ - calculate a waypoint a specified distance and heading away from a start fix
+ __dd2dm__ - convert a gps coordinate from decimal degrees to decimal minutes.
+ __deg2rad__ - convert an angular measurement from degrees to radians.
+ __dm2dd__ - convert a gps coordinate from decimal minutes to decimal degrees.
+ __gcdist__ - calculate the greate circle distance between 2 gps positions.
+ __km2nm__ - convert a distance, measured in kilometers, to nautical miles.
+ __ll2course__ - calculate the compass direction between consecutive points contained in the
  input array (along the great circle), measured in degrees true north.
+ __nm2km__ - convert a distance, measured in nautical miles, to kilometers.
+ __nm2rad__ - convert a distance, measured in nautical miles, to radians.
+ __rad2deg__ - convert an angular measurement from radians to degrees.
+ __rad2nm__ - convert a distance, measured in radians, to nautical miles.

###[proc/](https://github.com/kerfoot/spt/wiki/proc)###

+ __dbds2DbdGroup__ - create [Dbd]() instances from a list of native glider data files and aggregate them into a [DbdGroup]() instance.

###[util/](https://github.com/kerfoot/spt/wiki/util)###

+ __addTrackDistance__ - calculate and add the distance along track to the __Dbd__ or __DbdGroup__ instance
+ __addCtdSensors__ - calculate and add derived sensors from raw glider CTD sensors.
+ __convertGps__ - convert __m_gps_lat__ and __m_gps_lon__ to decimal degrees and add to the __Dbd__ or __DbdGroup__ instance as new sensors.

###[vis/](https://github.com/kerfoot/spt/wiki/vis)###

+ __plotDbdGroupCrossSection__ - plot a time-series scatter cross-section plot of sensor versus depth.