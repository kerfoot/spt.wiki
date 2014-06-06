> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Writing Single Profile NetCDF Files**

#Contents#
+ [Loading Glider Data Sets](https://github.com/kerfoot/spt/wiki/Writing-Single-Profile-NetCDF-Files#loading-glider-data-sets)
+ [Mapping Glider Sensors to NetCDF Variables](https://github.com/kerfoot/spt/wiki/Writing-Single-Profile-NetCDF-Files#mapping-dbdgroup-sensors-to-netcdf-variables)
+ [Writing Profile NetCDF Files](https://github.com/kerfoot/spt/wiki/Writing-Single-Profile-NetCDF-Files#writing-profile-netcdf-files)
+ [ERDDAP Catalog Configuration](https://github.com/kerfoot/spt/wiki/Writing-Single-Profile-NetCDF-Files#erddap-catalog-configuration)

##Loading Glider Data Sets##

Real-time and delayed mode Slocum glider data sets are processed using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox and the [DbdGroup](https://github.com/kerfoot/spt/wiki/DbdGroup-Class-Examples) instances are saved to disk.  This class defines methods for exporting the resulting data sets to a number of data structures.  We'll be using the __DbdGroup.toProfiles__ method to create a structured array in which each element of the array contains an individual profile from the data set.

Let's load a dataset and get started:

    >> load ./deployments-test/2013/ru29-401/ru29-401_DbdGroup_sci-qc0.mat
    >> dgroup

    dgroup = 
    
      DbdGroup with properties:
    
                segments: {695x1 cell}
             sourceFiles: {695x1 cell}
                   bytes: [695x1 double]
                    rows: [695x1 double]
        timestampSensors: {695x1 cell}
            depthSensors: {695x1 cell}
              startTimes: {695x1 cell}
                endTimes: {695x1 cell}
           startDatenums: [695x1 double]
             endDatenums: [695x1 double]
                 sensors: {45x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [695x1 double]
                    dbds: [1x695 Dbd]
          hasBoundingGps: [695x1 logical]
             newSegments: {}
                 scratch: [1x1 struct]
 
Once we've got the data set loaded, we need to export it to a structured array using the __DbdGroup.toProfiles__ method:

    >> pStruct = dgroup.toProfiles

    pStruct = 
    
    1x474 struct array with fields:
    
        meta
        timestamp
        depth
        drv_distance_along_track
        drv_latitude
        drv_longitude
        drv_m_gps_lat
        drv_m_gps_lon
        drv_m_present_time_datenum
        drv_m_pressure
        drv_proDir
        drv_proInds
        drv_sci_m_present_time_datenum
        drv_sci_water_pressure
        drv_sea_water_density
        drv_sea_water_electrical_conductivity
        drv_sea_water_potential_temperature
        drv_sea_water_salinity
        drv_sea_water_temperature
        drv_speed_of_sound_in_seawater
        m_altitude
        m_avg_speed
        m_battery_inst
        m_coulomb_amphr
        m_de_oil_vol
        m_final_water_vx
        m_final_water_vy
        m_gps_lat
        m_gps_lon
        m_hdg_derror
        m_hdg_ierror
        m_lat
        m_lon
        m_pitch
        m_present_time
        m_pressure
        m_roll
        m_science_on
        m_tot_num_inflections
        m_vacuum
        m_water_depth
        m_water_vx
        m_water_vy
        sci_m_disk_free
        sci_m_present_time
        sci_water_cond
        sci_water_pressure
        sci_water_temp
    
The return value is a structured array in which each element of the array is a single profile from the deployment.  Each profile contains a metadata field:

    >> pStruct(1).meta
    
    ans = 
    
                 glider: 'ru29'
                segment: 'ru29_2013_313_2_0'
             sourceFile: '/home/kerfoot/sandbox/glider/deployments-test/2013/ru29-401/ascii/queue/ru29_2013_313_2_0_sbd.dat'
         the8x3filename: '01260000'
        timestampSensor: 'drv_sci_m_present_time_datenum'
            depthSensor: 'drv_sci_water_pressure'
           startDatenum: 735548.595819052
             endDatenum: 735548.59918617
              startTime: '2013-11-10 14:17:58'
                endTime: '2013-11-10 14:22:49'
               minDepth: 9
               maxDepth: 69.75
                 lonLat: [-14.4442897142857 -7.86986685714286]
              direction: 'd'

The remaining fields are 1-D arrays containing all of the available sensors.  These fields will vary depending on the glider's science payload configuration.  Two fields (__time__ and __depth__) are always present and contain the values from the sensors specified in each __Dbd__ instance of the __DbdGroup.dbds__ array via the __Dbd.timestampSensor__ and __Dbd.depthSensor__, respectively.

This data structure will be used to map native glider or __DbdGroup__ sensor names to their NetCDF file equivalents.

##Mapping Glider Sensors to NetCDF Variables##

We're going to create a very simple NetCDF File to represent a single profile from the glider dataset.  The [CDL](http://www.unidata.ucar.edu/software/netcdf/docs/netcdf/CDL-Syntax.html) description of this format is [here](https://github.com/kerfoot/spt/blob/master/export/nc/IOOS/DAC/nc-template/IOOS_Glider_NetCDF_Flat_v1.0.cdl).

The toolbox contains a routine, [getIoosGliderFlatNcSensorMappings](https://github.com/kerfoot/spt/blob/master/export/nc/IOOS/DAC/bin/getIoosGliderFlatNcSensorMappings.m), that returns a structured array mapping the NetCDF variables in our schema to the sensors available in the __pStruct__ structured array we created in the previous step.  This routine currently contains the default list of sensors that may be selected for mapping to each NetCDF variable and may be modified in the event that new sensors resulting from some level of QA/QC, for example.  Here's an example of it's use:

    >> trajectoryTs = datenum(2013,11,10,14,0,0)
    
    trajectoryTs =
    
              735548.583333333
    
    >> ncStruct = selectIoosGliderFlatNcSensors(pStruct, trajectoryTs)
    
    ncStruct = 
    
    1x527 struct array with fields:
    
        profile_id
        meta
        vars

The input arguments to [selectIoosGliderFlatNcSensors](https://github.com/kerfoot/spt/blob/master/export/nc/IOOS/DAC/bin/getIoosGliderFlatNcSensorMappings.m) are the profiles structure array we created using the __DbdGroup.toProfiles__ method and a Matlab [datenum](http://www.mathworks.com/help/matlab/ref/datenum.html) number specifying the deployment start date.  The return value, __ncStruct__, is a structured array containing 3 fields:

+ __profile_id__: Sequential profile number corresponding to the element index
+ __meta__: a structured array containing metadata about the profile
+ __vars__: a structured array in which each element describe a NetCDF variable, it's corresponding native glider sensor and the 1-D data array

Here's what the structure of the __meta__ and __vars__ fields look like, respectively:

    >> ncStruct(1).meta
    
    ans = 
    
                 glider: 'ru29'
                segment: 'ru29_2013_313_2_0'
             sourceFile: '/home/kerfoot/sandbox/glider/deployments-test/2013/ru29-401/ascii/queue/ru29_2013_313_2_0_sbd.dat'
         the8x3filename: '01260000'
        timestampSensor: 'drv_sci_m_present_time_datenum'
            depthSensor: 'drv_sci_water_pressure'
           startDatenum: 735548.595819052
             endDatenum: 735548.59918617
              startTime: '2013-11-10 14:17:58'
                endTime: '2013-11-10 14:22:49'
               minDepth: 9
               maxDepth: 69.75
                 lonLat: [-14.4442897142857 -7.86986685714286]
              direction: 'd'
    
    >> ncStruct(1).vars
    
    ans = 
    
    1x19 struct array with fields:
    
        ncVarName
        sensor
        data

Now that we've got the glider data appropriately mapped to the NetCDF file schema, it's time to write some NetCDF files.

##Writing Profile NetCDF Files [top](https://github.com/kerfoot/spt/wiki/Writing-Single-Profile-NetCDF-Files#contents)##

##ERDDAP Catalog Configuration##
