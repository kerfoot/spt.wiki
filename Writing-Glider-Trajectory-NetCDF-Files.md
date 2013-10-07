> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Trajectory NetCDF Files**

Discussion and examples for preparing and writing glider NetCDF trajectory files for submission to the United States National Glider Data Assembly Center using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

###Background###
The __Dbd__ and __DbdGroup__ classes are the base classes used for loading and preparing glider datasets for export to [Trajectory NetCDF](https://github.com/IOOSProfilingGliders/Real-Time-File-Format?source=cr) files.  Routines for performing the export to __NetCDF__ are located here:

    ./slocum/matlab/spt/export/nc/IOOS/trajectory

This process involves the following steps, details of which will be discussed in below:

1. Create and instance of the __Dbd__ class for each new native Slocum glider data file (merged sbd/tbd files).
2. Perform sensor QA/QC checks on the raw data and, optionally, adding QC'd sensors to the __Dbd__ instance.
3. Add the __Dbd__ instance to an existing (or new) __DbdGroup__ instance.
4. Map the NetCDF [variables](https://github.com/IOOSProfilingGliders/Real-Time-File-Format/blob/master/examples/proposed_templates/glider_trajectory_uv_template_v.0.0.cdl) to the native __Dbd__ instance sensors.
5. Create an instance of the [GTrajectoryNc.m] class (__./slocum/matlab/spt/classes/GTrajectoryNc.m__).
6. Write the NetCDF file(s) using the __GTrajectoryNc.toNc__ method.
