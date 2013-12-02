> Wiki

**SPT** ( **Slocum Power Tools** ) is a [Matlab](http://www.mathworks.com/matlab) toolbox that makes loading, manipulating, visualizing and exporting native [Slocum](http://www.webbresearch.com/slocumglider.aspx) glider data sets quicker and easier.  It achieves these 2 goals by hiding some of the nuances of the native file format and organization for less skilled users while maintaining low level data access for power users.

Resources
---------
+ [Background](https://github.com/kerfoot/spt/wiki/#background)
+ [Installation](https://github.com/kerfoot/spt/wiki/#installation)
+ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference)
+ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook)

Background
----------

Installation
------------
Clone the toolbox or [download](https://github.com/kerfoot/spt/archive/master.zip) the current version as a zip file.  The toolbox has the following directory structure, located under 
**./slocum/matlab/spt** :

    bin/
        General purpose routines for date conversions, file operations, etc.
    classes/
        Class definitions
    constants/
        Routines for returning constants (ie: regular expressions) used by the toolbox
    export/
        Routines for exporting glider data to various file formats
    navigation/
        Routines for calculating GPS units conversion, great circle distance calculations, etc.
    README.md
    proc/
        Routines for loading individual data files into Dbd and DbdGroup instances
    util/
        Routines for manipulating glider data
    vis/
        Plotting routines