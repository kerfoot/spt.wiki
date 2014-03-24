Contents
========
1. [Introduction](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#introduction)
2. [Background](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#background)
3. [File Types](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#file-types)
4. [File Structure](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#file-structure)
5. [Processing](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#processing)

Introduction
============

The core classes of the [SPT](https://github.com/kerfoot/spt) toolbox, __Dbd__ and __DbdGroup__, create instances of native Slocum glider data files from one of 2 types of files:
+ __dba__: __dba__ data files are ascii data files decoded from the original binary data file and contain a header with file metadata.
+ __.m & .dat__: Pairs of segment data files used to facilitate the loading of the segment data using [Matlab](http://www.mathworks.com/products/matlab/).  The __.m__ file is a script file used to load the data stored in the __.dat__ sibling.  These file pairs are missing much of the metadata found in the __dbd__ header.

This document presents a thorough discussion of the Slocum glider native files formats and presents examples of the typical steps for renaming, decoding and merging them in preparation of downstream processing.  While either of the above formats may be used to create instances of the __Dbd__ and __DbdGroup__ classes, I recommend the single file __dba__ format as these files contain more extensive metadata records.

Background
==========

The Slocum glider is built with 2 processors.  The first processor, referred to as the __flight__ processor, is used for flight navigation and logging of all engineering sensor data..  The second processor, referred to as the __science__ processor, is used to control the science package instruments and log all scientific data sets.

The glider stores all sensor data in a set of [6]() files encoded using the dinkum binary data format.  This format consists of an ascii header followed by binary encoded data.  The official, detailed documentation on this format can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_doco/dbd_file_format.txt).  The six files can be further divided into 3 file pairs, listed [below]().  Each pair consists of a file used to store the glider's __flight__ data and a file used to store the __science__ datasets.  If you're interested in the detailed background on this, it can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_doco/science-datarate-cookbook.txt).

During a deployment, the __sbd__ or __tbd__ files are transferred to shore, where they are renamed, decoded and merged into a single file used for real-time data processing.  These file types typically contain a subset of the glider sensor data to allow for transfer of the files while minimizing the time the glider spends on the surface.  Once the glider is recovered, the remaining (__dbd__, __ebd__ and, optionally, the __mbd__ and __nbd__) files are transferred from the glider and provide a full record of the data set.

File Types
==========

The following is brief description of each of the __6__ file types created by a slocum glider during each __segment__ of a mission.  Glider __missions__ are composed of __segments__.  The glider uses an [8.3](http://en.wikipedia.org/wiki/8.3_filename) file naming scheme to store data files.  Individual data __segments__ are named according to the __mission__ number (first 4 digits) and __segment__ number (last 4 digits) of the __mission__, and are zero-based.  For example, the following file:

    04940000.sbd

is the first segment (0000) of the 495th mission.  The mission number ranges from 0000 – 9999 and is sequentially assigned on the day that the mission begins. This number is not incremented until a new mission is started. The segment numbers also range from 0000 – 9999 and is incremented each time a new segment begins.  These 8.3-named files are typically renamed once they are transferred to shore.  The renamed file using a significantly more useful format, described below.

+ __dbd__: __dbd__ files contain the full-resolution sensor data gathered by the __flight__ controller.  The size of these files prohibits them from being transferred during a deployment, particuallarly if done over the Iridium satellite link.
+ __ebd__: __ebd__ files contain the full-resolution sensor data gathered by the __science__ controller.  As with the __dbd__ files, the size of these files prohibits real-time transfer to shore.
+ __sbd__: __sbd__ files contain a subset of the __dbd__ file contents, as configured by the sbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/sbdlist.dat).  These files are configured to enable transfer of the files during the deployment regardless of the communication link.
+ __tbd__: __tbd__ files contains a subset of the __ebd__ file contents, as configured by the tbdlist.dat.  An exampel of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/tbdlist.dat).
+ __mbd__: __mbd__ files contain a subset of the __dbd__ file contents, as configured by the mbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/mbdlist.dat).  These files are typically used to provide an adequate sampling of the flight data in the event that diagnosis of glider behavior is warranted during a deployment.  The files, while larger than the __sbd__ file, can be transferred from a deployed glider
+ __nbd__: __nbd__ files contain a subset of the __ebd__ file contents, as configured by the nbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/nbdlist.dat).

File Structure
==============

Processing
==========