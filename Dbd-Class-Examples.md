> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating Dbd Class Instances**

Discussion and examples for creating and working with [Dbd](https://github.com/kerfoot/spt/wiki/API-Reference#classes) instances using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

###Contents###
+ [Background](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#background)
+ [Overview](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#overview)
+ [Examples & Discussion](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#examples--discussion)
+ [Dbd Class Properties](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-properties)
+ [Dbd Class Methods for Modifying the Instance](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-methods-for-modifying-the-instance)
+ [Dbd Class Methods for Exporting Sensor Data](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-methods-for-exporting-sensor-data)
+ [Dbd Class Methods for Exporting Sensor Data](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-methods-for-visualizing-the-underlying-dataset)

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

####Dbd Class Methods for Modifying the Instance####

Instances of the __Dbd__ class have the following methods that may be used to modify the properties of the instance or the underlying dataset:

+ __addSensor__ : add new sensor data, under the specified sensor name and specify (optional) the units.
+ __deleteSensor__ : remove the sensor(s) contained the specified sensor_list from the Dbd instance.  Optionally, you may replace the sensor_list with the 'regexp' option and a cell array of regular expressions to match against.

Type 'help Dbd.method' to get a detailed description of the arguments passed to each method and the resulting behavior.

####Dbd Class Methods for Exporting Sensor Data####

Instances of the __Dbd__ class have the following methods that may be used to export sensor data:

+ __averageProfiles__ : Calculate the downcast, upcast and total means and standard deviations for 
  the specified sensor.  The profiles are binned to 1 meter depth prior to
  performing the statistical analysis.
+ __toArray__ : export sensor data to an MxN array.
+ __toDbdStruct__ : export the dataset to a structured array with associated metadata.
+ __toGrid2d__ : export sensor data to a 2-D array suitable for contour or surface plotting.
+ __toGrid3d__ : export sensor data to a 3-D array suitable for contour or surface plotting.
+ __toProfiles__ : export the dataset to a structured array containing individual profiles.
+ __toStruct__ : export the dataset to a structured array mapping sensor names to sensor data.

Type 'help Dbd.method' to get a detailed description of the arguments passed to each method, options and return values.

####Dbd Class Methods for Visualizing the Underlying Dataset####

Instances of the __Dbd__ class have the following methods that may be used to visualize the underlying dataset:

+ __plotProfiles__ : display a clickable image of indexed sensor profile data.
+ __plotSampleMap__ : display a map of the raw glider sensor sampling frequency independent of the selected timestamp.
+ __plotSensorMap__ : display a map of the raw glider sensor sampling frequency that has been timestamped with the __Dbd.timestampSensor__ .  This routine is handy for visualizing the time dependence/sensor alignment.
+ __plotXY__ : display a plot of sensor X vs sensor Y.
+ __plotYo__ : display a plot of the yo (time-depth series) using __Dbd.timestampSensor__ and __Dbd.depthSensor__ .

Type 'help Dbd.method' to get a detailed description of the arguments passed to each method, options and return values.