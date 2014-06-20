> Wiki

**SPT** ( **Slocum Power Tools** ) is a [Matlab](http://www.mathworks.com/matlab) toolbox that makes loading, manipulating, visualizing and exporting native [Slocum](http://www.webbresearch.com/slocumglider.aspx) glider data sets quicker and easier.  It achieves these 2 goals by hiding some of the nuances of the native file format and organization for less skilled users while maintaining low level data access for power users.

Resources
---------
+ [Background](https://github.com/kerfoot/spt/wiki/#background)
+ [Dependencies](https://github.com/kerfoot/spt/wiki/#dependencies)
+ [Installation](https://github.com/kerfoot/spt/wiki/#installation)
+ [API Reference](https://github.com/kerfoot/spt/wiki/API-Reference)
+ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook)

Background
----------

Before diving into the toolbox, I __STRONGLY__ recommend you read the [Slocum Data File Primer](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer).  It contains an in-depth explanation of the native Slocum glider file types and examples on renaming, decoding, merging and filter the binary files to their ASCII equivalents.  This is the process you need to follow in order to create valid ASCII file types as inputs to the __Dbd__ and __DbdGroup__ classes.

Dependencies
------------
A couple of additional external toolboxes are also required:

+ __SPT__ currently uses the [CSIRO Matlab EOS-80 Seawater Toolbox](http://www.cmar.csiro.au/datacentre/ext_docs/seawater.htm) to calculate derived sea water properties from measured sensors.  This toolbox has been declared obsolete in favor of the [Gibbs SeaWater Oceanographic Toolbox](http://www.teos-10.org/software.htm), but I have yet to integrate this toolbox.  For now, install the [CSIRO Matlab EOS-80 Seawater Toolbox](http://www.cmar.csiro.au/datacentre/ext_docs/seawater.htm) toolbox.
+ __SPT__ contains routines for parsing JSON objects in order to specify NetCDF global and file attributes.  These routines require the [JSONLab](http://iso2mesh.sourceforge.net/cgi-bin/index.cgi?jsonlab) toolbox.

Installation
------------
Clone the toolbox or [download](https://github.com/kerfoot/spt/archive/master.zip) the current version as a zip file.  The toolbox has the following directory structure, located under 
**./spt** :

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

