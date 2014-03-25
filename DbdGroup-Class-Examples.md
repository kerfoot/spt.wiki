> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating and Working with DbdGroup Class Instances**

Discussion of and examples for creating [DbdGroup](https://github.com/kerfoot/spt/wiki/API-Reference#classes) instances using the __DbdGroup__ contructor.  [Routines](https://github.com/kerfoot/spt/wiki/Creating-DbdGroup-Instances-using-dbds2DbdGroup) for simplifying the creation of DbdGroup instances are presented [here](https://github.com/kerfoot/spt/wiki/Creating-DbdGroup-Instances-using-dbds2DbdGroup), but I highly recommend starting here to gain an understanding of the __DbdGroup__ class first.

Please make sure you've read and understand the [Slocum Data Files Primer](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer) before continuing.

Contents
========

1. [Get]() the list of native glider data files.
2. [Create]() an instance of the [DbdGroup](https://github.com/kerfoot/spt/wiki/classes#dbdgroup) class.
3. __Optionally__, [change]() the instance timestamp and depth sensors used for exporting data.
4. __Optionally__, [fill]() missing GPS positions using interpolation.
5. __Optionally__, [derive and add]() CTD parameters.

###Get the List of Files to Include####
Let's get a list of [native Slocum glider files](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer):

    >> pwd

ans =

/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii

    >> dbds = listDbds('ext', '.dat')
    
    ans = 
    
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_210_2_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_0_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_1_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_2_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_3_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_4_0_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_4_1_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_4_2_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_4_3_dbd.dat'
        '/home/kerfoot/sandbox/glider/glos/unit_236-2013-211/ascii/unit_236_2013_211_4_4_dbd.dat'
    
We've got 10 files to process.

###Create the DbdGroup Instance###

Creating an instance of the __DbdGroup__ class manually is done by feeding the list of raw glider data files to the [DbdGroup](https://github.com/kerfoot/spt/blob/master/classes/%40DbdGroup/DbdGroup.m) constructor:

    >> dgroup = DbdGroup(dbds(1:10))
    
    dgroup = 
    
          DbdGroup with properties:
    
                segments: {10x1 cell}
             sourceFiles: {10x1 cell}
                   bytes: [10x1 double]
                    rows: [10x1 double]
        timestampSensors: {10x1 cell}
            depthSensors: {10x1 cell}
              startTimes: {10x1 cell}
                endTimes: {10x1 cell}
           startDatenums: [10x1 double]
             endDatenums: [10x1 double]
                 sensors: {59x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [10x1 double]
                    dbds: [1x10 Dbd]
          hasBoundingGps: [10x1 logical]
             newSegments: {10x1 cell}
                 scratch: []
    
    >> 
    
We've created an instance of the __DbdGroup__ class that contains 75 __Dbd__ instances, one for each of the specified input files.  Default timestamp and depth sensors were selected for each __Dbd__ instance:

    >> dgroup.timestampSensors
    
    ans = 
    
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
    
    >> 
    
    >> dgroup.depthSensors
    
    ans = 
    
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
        'm_depth'
    
    >> 

The selection of these default sensors is taken from the list of available sensors in __Dbd.dbdTimestampSensors__ and __Dbd.dbdDepthSensors__.  The depth time-series is searched for any available profiles and the number of profiles in each __Dbd__ instance is stored in __dgroup.numProfiles__:

    >> dgroup.numProfiles
    
    ans =
    
         0
         0
         0
         2
         0
         4
         4
         2
         4
         4

    >>

You can change the default values by setting the __DbdGroup.timestampSensors__ and __DbdGroup.depthSensors__ properties to the new sensor name.  Keep in mind that changing these sensors will often result in a change in the number of indexed profiles as displayed below:

    >> dgroup.timestampSensors = 'drv_sci_m_present_time_datenum';
    >> dgroup.depthSensors = 'drv_sci_water_pressure';
    
    >> dgroup.timestampSensors
    
    ans = 
    
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_m_present_time_datenum'
    
    >> dgroup.numProfiles
    
    ans =
    
         0
         0
         0
         2
         0
         1
         1
         1
         1
         1
    
    >> 

See the discussion on the importance of [selecting the appropriate timestamp and depth sensors](https://github.com/kerfoot/spt/wiki/Exploring-and-Visualizing-Slocum-Glider-Data:-Dbd-Class#timestamp-and-depth-sensor-selection) for more detail on how this will affect the contents of the scientific datasets.

###Filling GPS Positions###

Since the glider spends most of it's time underwater, the GPS positions contained in the __m_gps_lat__ and __m_gps_lon__ data arrays will be mostly empty.  The consequence of this is that it's unlikely that any of the scientific data records will have GPS fixes associated with them.  So we need to fill in the missing positions in order to geo-reference the dataset.  This is done in one of 2 ways:

1. Setting the __fillGps__ property of each __Dbd__ instance to a string specifying the interpolation method desired.  This requires looping through each of the __Dbd__ instances and manually setting the __fillGps__ property to a [valid interpolation method](http://www.mathworks.com/help/matlab/ref/interp1.html).
2. Using the [processGps](https://github.com/kerfoot/spt/blob/master/util/processGps.m) function to interpolate the entire GPS data array contained in the __DbdGroup__ using the specified [interpolation method](http://www.mathworks.com/help/matlab/ref/interp1.html).

Method 1 is accomplished with a simple loop:

    >> for d = 1:length(dgroup.dbds)
           dgroup.dbds(d).fillGps = 'linear';
       end
    >> 

I prefer to use method 2 as the individual __Dbd__ instance GPS data arrays are concatenated together and then interpolated as a single array, providing a more complete GPS record.  Since the DbdGroup instance is passed by reference, not value, you do not need to overwrite the __DbdGroup__ by providing an output argument to [processGps](https://github.com/kerfoot/spt/blob/master/util/processGps.m):

    >> processGps(dgroup, 'interp', 'linear');

###Deriving and Adding CTD Sensors###

All Slocum gliders come equipped with a CTD to measure temperature, conductivity and depth.  These values are stored in the native data files under the following sensor names:

+ __sci_water_pressure__ or __m_water_pressure__ (aliases of each other)
+ __sci_water_temp__ or __m_water_temp__ (aliases of each other)
+ __sci_water_cond__ or __m_water_cond__ (aliases of each other)

These sensors have high value for scientific analysis, so we'd like to provide a means for referring to them with a single sensor, regardless of the alias used, and deriving the salinity and density profiles.  This is done using the [addCtdSensors](https://github.com/kerfoot/spt/blob/master/util/addCtdSensors.m) function.  The function searches the __Dbd__ instances for either of the sensor aliases in the list above and creates a new sensor name to store the data, while leaving the original sensor data intact.  The derived sensor names are taken from [CF standard names](http://cf-pcmdi.llnl.gov/documents/cf-standard-names/) and have the string 'drv_' prepended to them.  Here are the mappings:

+ __drv_sea_water_temperature__ : maps to either __sci_water_temp__ or __m_water_temp__
+ __drv_sea_water_electrical_conductivity__ : maps to either  __sci_water_cond__ or __m_water_cond__

This mapping is not done for the pressure/depth data as the current sensor for this parameter is always set by __Dbd.depthSensor__ in order to allow for proper exporting of data array.

3 additional sensors are added and are derived from the temperature, salinity and depth/pressure data arrays:

+ __drv_sea_water_salinity__
+ __drv_sea_water_density__
+ __drv_speed_of_sound_in_sea_water__

The [calling syntax](https://github.com/kerfoot/spt/blob/master/util/addCtdSensors.m) is the same as for [processGps]():

    >> addCtdSensors(dgroup)
    Adding drv_sea_water_temperature: sci_water_temp
    Adding drv_sea_water_electrical_conductivity: sci_water_cond
    Deriving drv_sea_water_salinity
    Deriving drv_sea_water_density
    Deriving drv_speed_of_sound_in_seawater

The __DbdGroup.sensors__ property contains all of the sensors contained in the __DbdGroup__.  All sensors that begin with 'drv_' have been added to the instance using external the external methods describe above.

    >> dgroup.sensors
    
    ans = 
    
        'c_fin'
        'c_heading'
        'c_pitch'
        'c_roll'
        'c_wpt_lat'
        'c_wpt_lon'
        'drv_latitude'
        'drv_longitude'
        'drv_m_gps_lat'
        'drv_m_gps_lon'
        'drv_m_present_time_datenum'
        'drv_m_pressure'
        'drv_proDir'
        'drv_proInds'
        'drv_sci_ctd41cp_timestamp_datenum'
        'drv_sci_m_present_time_datenum'
        'drv_sci_water_pressure'
        'drv_sea_water_density'
        'drv_sea_water_electrical_conductivity'
        'drv_sea_water_potential_temperature'
        'drv_sea_water_salinity'
        'drv_sea_water_temperature'
        'drv_speed_of_sound_in_seawater'
        'm_altitude'
        'm_appear_to_be_at_surface'
        'm_battery'
        'm_coulomb_amphr'
        'm_depth'
        'm_depth_state'
        'm_fin'
        'm_final_water_vx'
        'm_final_water_vy'
        'm_gps_full_status'
        'm_gps_lat'
        'm_gps_lon'
        'm_gps_status'
        'm_heading'
        'm_iridium_call_num'
        'm_iridium_redials'
        'm_iridium_signal_strength'
        'm_lat'
        'm_lon'
        'm_pitch'
        'm_present_time'
        'm_pressure'
        'm_roll'
        'm_science_clothesline_lag'
        'm_vacuum'
        'm_water_depth'
        'm_water_vx'
        'm_water_vy'
        'sci_ctd41cp_timestamp'
        'sci_flbbcd_bb_ref'
        'sci_flbbcd_bb_sig'
        'sci_flbbcd_bb_units'
        'sci_flbbcd_cdom_ref'
        'sci_flbbcd_cdom_sig'
        'sci_flbbcd_cdom_units'
        'sci_flbbcd_chlor_ref'
        'sci_flbbcd_chlor_sig'
        'sci_flbbcd_chlor_units'
        'sci_flbbcd_therm'
        'sci_flbbcd_timestamp'
        'sci_m_present_time'
        'sci_water_cond'
        'sci_water_pressure'
        'sci_water_temp'
    
    >> 
####DbdGroup Class Properties####

Instances of the __DbdGroup__ class have many of the following [properties](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-properties) correspond to the properties of the [Dbd](https://github.com/kerfoot/spt/blob/master/classes/%40Dbd/Dbd.m) class, although many of them are plural (i.e.: DbdGroup.timestampSensors vs. Dbd.timestampSensor).  The following new properties are also available:

+ __dbds__ : array containing the individual __Dbd__ instances.  You may [access](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-properties) the individual __Dbd__ instances by specifying an element index corresponding to the __Dbd__ instance.
+ __newSegments__ : cell array containing the list of new segments added to the __DbdGroup__ :

####DbdGroup Class Methods####

Instances of the __DbdGroup__ class have many of the same methods that are available in the __Dbd__ class, but operate on the entire data set:

+ __addSensor__ : add a new sensor to __all__ of the __Dbd__ instances contained in the __DbdGroup.dbds__ .  The length of the sensor data array must be equal to the sum of __DbdGroup.rows__ .
+ __deleteSensor__ : remove the sensor, if it exists, from each of the __Dbd__ instances.  
+ __toArray__
+ __toDbdStruct__
+ __toGrid2d__ 
+ __toGrid3d__
+ __toProfiles__
+ __toStruct__

__DbdGroup__ class instances also contain 2 additional methods for removing and adding new __Dbd__ instances:

+ __addDbd__ : adds the specified __Dbd__ instance to the group.  The segment name of the __Dbd__ instance is added to the __DbdGroup.newSegments__ property.
+ __removeDbd__ : removes the __Dbd__ instance, identified by __Dbd.segment__, from the __DbdGroup__ instances.  The segment name of the __Dbd__ instance is removed from the __DbdGroup.newSegments__ property, if it is found.
