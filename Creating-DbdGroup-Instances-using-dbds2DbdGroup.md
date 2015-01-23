> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating DbdGroup Instances Using dbds2DbdGroup**

I typically create the __DbdGroup__ instance using __dbds2DbdGroup.m__ .  This function is a wrapper around the __DbdGroup__ class and allows me to pass a number of options to be applied to each __Dbd__ instance as well as the resulting __DbdGroup__ instance.  The function also derives and adds the following CTD sensors to the <b>DbdGroup</b>:

+ __drv_sea_water_temperature__
+ __drv_sea_water_salinity__
+ __drv_sea_water_density__

Here's the documentation on the function:

    >> help dbds2DbdGroup
       dgroup = dbds2DbdGroup(dbd_list[,DbdGroup, varargin])
 
       Creates a new DbdGroup instance containing the Dbd instances created from
       the files contained in dbd_list.  Default timestamp and depth sensors are
       used.  The following measured/derived CTD sensors are added to the instance:
 
       'drv_sea_water_temperature'
       'drv_sea_water_electrical_conductivity'
       'drv_sea_water_salinity'
       'drv_sea_water_density'
       'drv_sea_water_potential_temperature'
       'drv_speed_of_sound_in_sea_water'
 
       If a valid DbdGroup instance is specified as an optional second argument,
       the Dbd instances are added to this DbdGroup.
 
       Options must be specified as name, value pairs:
 
       'includesensors', [CELL ARRAY]
           List of sensor names to include in each Dbd instance.

       'excludesensors', [CELL ARRAY]
           List of sensors names to exclude from each Dbd instance.
 
       'timestampsensor', [STRING or CELL ARRAY]
           Sensor name to be used as the timestamp sensor, Dbd.timestampSensor, 
           for each Dbd instance, if available.  If not available, a default
           sensor is chosen automatically.
 
       'depthsensor', [STRING or CELL ARRAY]
           Sensor name to be used as the depth sensor, Dbd.depthSensor, for each 
           Dbd instance, if available.  If not available, a default sensor is 
           chosen automatically.
 
       'convertgps', [LOGICAL]
           Set to true to convert m_gps_lat and m_gps_lon to decimal degrees and
           add as new sensors drv_m_gps_lat and drv_m_gps_lon.  Default is true.
 
       'replace', [LOGICAL]
           Set to true to replace existing Dbd instances for which the size of 
           the source data file has changed.  Default is true.
    
       'processgps', [LOGICAL]
           Set to true to linearly interpolate measured gps fixes and store the
           values ('drv_longitude' and 'drv_latitude').  Interpolation is 
           only performed on segments in which the segment is bound by a pre-dive
           and post-dive gps fix, which is specified by the 'hasBoundingGps' 
           property of the Dbd instance.  Default is true.
    
       'deletesource', [LOGICAL]
           Set to true to delete the source data file after processing, 
           regardless of whether a Dbd instance was added to the DbdGroup 
           instance.  Default is false.
    
       'addctdsensors', [LOGICAL]
           Set to false to prevent the addition of derived CTD parameters.
    
       'promintimespan', [NUMBER]
           Number of seconds an indexed profile must span to be considered a
           profile.  The default value is set when an instance of the Dbd
           class is created.
 
       'promindepthspan', [NUMBER]
           Number of meters an indexed profile must span to be considered a
           profile.  The default value is set when an instance of the Dbd class 
           is created.
 
       'promindepth', [NUMBER]
           The minumum depth, in meters, that may be used when indexing profiles.
           The default value is set when an instance of the Dbd class 
           is created.
 
       'prominnumpoints', [NUMBER]
           Minimum number of points that an indexed profile must contain to be
           considered a profile.  The default value is set when an instance of 
           the Dbd class is created.

Here's how I normally call it:

    >> dbds2DbdGroup(dbds,...
            'timestampsensor', {'drv_sci_m_present_time', 'drv_m_present_time_datenum'},...
            'depthsensor', {'drv_sci_water_pressure', 'm_depth'});
    
    >> dgroup
    
        dgroup = 
        
            Properties:
                segments: {9x1 cell}
             sourceFiles: {9x1 cell}
                   bytes: [9x1 double]
                    rows: [9x1 double]
        timestampSensors: {9x1 cell}
            depthSensors: {9x1 cell}
              startTimes: {9x1 cell}
                endTimes: {9x1 cell}
           startDatenums: [9x1 double]
             endDatenums: [9x1 double]
                 sensors: {85x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [9x1 double]
                    dbds: [1x9 Dbd]
          hasBoundingGps: [9x1 logical]
             newSegments: {9x1 cell}
                 scratch: []

This results in the creation of a <b>DbdGroup</b> instance containing the derived CTD sensors listed above.
