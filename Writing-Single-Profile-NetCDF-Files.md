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
    
The return value is a structured array in which each element of the array is a single profile from the deployment.

##Mapping Glider Sensors to NetCDF Variables##

##Writing Profile NetCDF Files##

##ERDDAP Catalog Configuration##
