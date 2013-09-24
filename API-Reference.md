> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ **API Reference**

2 classes, **[Dbd]()** and **[DbdGroup]()** form the core of the toolbox.  These 2 classes implement data structures with properties and methods for maniuplating, exporting and visualizing raw data file contents.  These classes also serve as inputs to additional functions for processing and visualizing the datasets.

**bin/**
------------
+ [binner]() - bin data columns into equally spaced intervals.
+ [datenum2epoch]() - convert Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values to unix timestamps.
+ [dir2cell]() - create a list of fully-qualified pathnames from a [dir.m] structured array.
+ [epoch2datenum]() - convert unix timestamps to Matlab [datenum.m](http://www.mathworks.com/help/matlab/ref/datenum.html) values.
+ [fillMissingValues]() - fill missing values in an array using interpolation.
+ [interpTimeSeries]() - interpolate missing values of a time-series.
+ [pmsmooth]() - home-brewed version of Matlab's [smooth.m](http://www.mathworks.com/help/curvefit/smooth.html) function, which is part of the [Curve Fitting](http://www.mathworks.com/help/curvefit/index.html) toolbox.
+ [shiftTimeSeries]() - shift a values of a time-series forward or backward in time.
+ [split]() - split a string on whitespace or other delimiter.

**classes/**
----------------
+ [Dbd]() - class to represent a single [Slocum](http://www.webbresearch.com/slocumglider.aspx) glider native data file. 
+ [DbdGroup]() - class for aggregating individual **Dbd** instances into deployment data sets.
+ [GTrajectoryNc]()

**export/**
---------------

**navigation/**
-------------------

**proc/**
-------------

**util/**
-------------

**vis/**
------------