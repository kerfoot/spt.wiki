> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating DbdGroup Instances Using dbds2DbdGroup**

I typically create the __DbdGroup__ instance using __dbds2DbdGroup.m__ .  This function is a wrapper around the __DbdGroup__ class and allows me to pass a number of options to be applied to each __Dbd__ instance as well as the resulting __DbdGroup__ instance.  

Here's how I normally call it:

    >> % Create an empty instance of the DbdGroup class
    >> dgroup = DbdGroup()

    dgroup = 
    
      Properties:
                segments: {}
             sourceFiles: {}
                   bytes: []
                    rows: []
        timestampSensors: {}
            depthSensors: {}
              startTimes: {}
                endTimes: {}
           startDatenums: []
             endDatenums: []
                 sensors: {}
             sensorUnits: [0x0 struct]
             numProfiles: []
                    dbds: []
          hasBoundingGps: []
             newSegments: {}
                 scratch: []

    >> dbds2DbdGroup(dbds,...
            dgroup,...
            'deletesource', false,...
            'timestampsensor', {'drv_sci_m_present_time', 'drv_m_present_time_datenum'},...
            'depthsensor', {'drv_sci_water_pressure', 'm_depth'},...
            'dbddir', '/tmp/deployments/2013/ru28-391/Dbd');
    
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

A complete write up on creating __DbdGroup__ instances using the dbds2DbdGroup function is available [here](https://github.com/kerfoot/spt/wiki/Creating-DbdGroup-Instances-using-dbds2DbdGroup), but I'll briefly explain the function arguments and options:

+ __dbds__ : cell array of native glider data files to process.
+ __dgroup__ : empty instance of the __DbdGroup__ to which the __Dbd__ instances will be added.
+ __'deletesource', false__ : set this option to false to prevent deletion of the original data files once each instance has been created.  Default is false.  Set to true to delete the files.
+ __'timestampsensor', {'drv_sci_m_present_time', 'drv_m_present_time_datenum'}__ : specify a cell array, in priority order, of the sensors to choose as the __Dbd.timestampSensor__ .  If the instance contains none of these sensors, a default is chosen.
+ __'depthsensor', {'drv_sci_water_pressure', 'm_depth'}__ : specify a cell array, in priority order, of the sensors to choose as the __Dbd.depthSensor__ .  If the instance contains none of these sensors, a default is chosen.
+ __'dbddir', '/tmp/deployments/2013/ru28-391/Dbd'__ : specifies an existing directory to save each __Dbd__ instance to.