> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating Dbd Class Instances**

Discussion and examples for creating and working with [Dbd](https://github.com/kerfoot/spt/wiki/API-Reference#classes) instances using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

###Background###
The Slocum underwater glider is a versatile __autonomous underwater vehicle (AUV)__ that has become a key component of ocean observing systems.  This versatility, however, presents significant challenges for data management as the content of the gathered data sets can vary widely from deployment to deployment and depend upon the glider's configuration, sensor payload and software configuration. 

Two common issues that often arise are the selection of appropriate timestamp and depth/pressure sensors in the real-time data sets and how these choices affect the consistency of the resulting data set.  I've already addressed these 2 [issues](http://rucool.marine.rutgers.edu/manuals/glider/slocum-glider-data-management-timestamp-depth-sensor-selection) here and recommend a quick review before proceeding.  I've also discussed on understanding and working with the native file formats [here](http://rucool.marine.rutgers.edu/manuals/glider/slocum-glider-data-files-primer/") and [here](http://rucool.marine.rutgers.edu/manuals/glider/working-with-matlab-and-slocum-glider-dbd-files).

###Overview###
The [Dbd](https://github.com/kerfoot/spt/wiki/classes) class provides a representation of a native slocum glider data file.  The class provides the following functionality:

+ Include only the sensors of interest or exclude non-essential sensors.
+ Access to file metadata through properties and methods to operate on the instance.
+ Ability to add new, derived sensor data while preserving the original data content.  
+ Protected lists of available timestamp and depth/pressure sensors with the ability to easily switch between sensor pair combinations when defining the yo time-series.
+ Indexes the yo (time-depth time series) and identifies individual downcasts and upcasts.
+ Provides methods for visualizing sensor data and file sampling frequency.
+ Provides a base class for building more complex classes and data structures.

###Examples & Discussion###

Let's create and instance of the [Dbd](https://github.com/kerfoot/spt/wiki/classes) class to represent a single glider data file.  First, we need a listing of the files we'll be working with, which we can get using the toolbox's __listDbds.m__ function:

    >> pwd
    
    ans =
    
    /tmp/deployments/2013/ru29-374/ascii/sbd
    
    >> dbds = listDbds('ext', 'dat')
    
    dbds = 
    
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_0_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_1_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_4_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_5_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_6_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_7_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_8_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_9_sbd.dat'
    
    >> 

Now, create an instance:

    >> dbd = Dbd(dbds{1})
    
    dbd = 
    
      Properties:
                      glider: 'ru29'
                    segment: 'ru29_2013_270_3_0'
                 sourceFile: '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_0_sbd.dat'
             the8x3filename: '01210000'
                   filetype: 'sbd'
                      bytes: 440221
                       rows: 1408
                    sensors: {76x1 cell}
                sensorUnits: [1x1 struct]
               startDatenum: 735505.38911296
                 endDatenum: 735505.545664734
                  startTime: '2013-09-28 09:20:19'
                    endTime: '2013-09-28 13:05:45'
            timestampSensor: 'drv_m_present_time_datenum'
                depthSensor: 'drv_m_pressure'
        dbdTimestampSensors: {4x1 cell}
            dbdDepthSensors: {4x1 cell}
                profileInds: [2x2 double]
                numProfiles: 2
                  fillTimes: 'none'
             proMinTimeSpan: 8
            proMinNumPoints: 2
                 fillDepths: 'none'
                proMinDepth: 1
            proMinDepthSpan: 2
                    fillGps: 'none'
             hasBoundingGps: 1
                    scratch: []
    
    >> 

####Dbd Class Properties####

Instances of the __Dbd__ class have the following properties (properties in bold face may be changed by the user):

+ glider : glider name
+ segment : segment name of the source file
+ sourceFile : fully-qualified path the source file
+ filetype : file type
+ bytes : size of the file in bytes
+ rows : number of rows in the segment data set
+ sensors : cell array containing the names of the sensors in the file.  Sensors with the __drv__ prefix are derived sensors, meaning that they were created from the raw sensor data with some conversion applied.
+ sensorUnits : structured array mapping sensor names to the default sensor units, taken from [masterdata](http://marine.rutgers.edu/~kerfoot/slocum/masterdata/).  These units are only available if the source file created without using __dba2_orig_matlab__ to create an m-file.
+ startDatenum : first valid timestamp for the currently selected timestamp sensor ( __Dbd.timestampSensor__ ).
+ endDatenum : last valid timestamp for the currently select timestamp sensor ( __Dbd.timestampSensor__ ).
+ __timestampSensor__ : currently selected timestamp sensor.  This value is selected from the list of available sensors ( __Dbd.dbdTimestampSensors__ ).  All native glider timestamp sensors are in unix time units (seconds since 1970-01-01 00:00:00 UTC).  Any timestamp sensor with a __drv__ prefix has been converted to Matlab datenum units.
+ __depthSensor__ : currently selected depth sensor.  This value is selected from the list of available sensors ( __Dbd.dbdDepthSensors__ ).  All native pressure sensors are specified in [bars](http://en.wikipedia.org/wiki/Bar_(unit)).  Any sensor with a __drv__ prefix has been converted to [decibars](http://en.wikipedia.org/wiki/Bar_(unit)).
+ profileInds : 2 column array containing the start and stop row indices for each indexed profile.
+ numProfiles : number of indexed profiles.  The indexed yo (time-depth) is constructed from the __Dbd.timestampSensor__ and __Dbd.depthSensor__ . 
+ __fillTimes__ : string specifying the interpolation method to be used when dumping time-series data.  Default is __none__, meaning that no interpolation is performed on missing timestamps.  Method must be a valid [interp1.m](http://www.mathworks.com/help/matlab/ref/interp1.html) method.
+ __proMinTimeSpan__ : minimum number of seconds a profile must span to be considered valid.  Default is 8 seconds.
+ __proMinNumPoints__ : minimum number of points a profile must contain to be considered valid.  Default is 2.
+ __fillDepths__ : string specifying the interpolation method to be used when dumping time-series data.  Default is __none__, meaning that no interpolation is performed on missing pressures/depths.  Method must be a valid [interp1.m](http://www.mathworks.com/help/matlab/ref/interp1.html) method.
+ __proMinDepth__ : number specifying the depths to exclude when indexing profiles.  Default is to exclude depths shallower than 1 meter.
+ __proMinDepthSpan__ : minimum depth range a profile must span to be considered value.  Default is 2 meters.
+ __fillGps__ : string specifying the interpolation method to be used when interpolating measured GPS positions.  Default is __none__, meaning that no interpolation is performed on missing pressures/depths.  Method must be a valid [interp1.m](http://www.mathworks.com/help/matlab/ref/interp1.html) method.  The data set must contain at least one indexed profile bounded by measured GPS positions in order to perform the interpolation.
+ hasBoundingGps : logical scalar specifying whether the data set contains at least one indexed profile bounded by measured GPS positions.  If this value is false, GPS positions will not be interpolated.
+ __scratch__ : empty array that can be used to store external data, state, etc,.
