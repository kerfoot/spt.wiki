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