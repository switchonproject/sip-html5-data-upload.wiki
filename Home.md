## Introduction

The Data Upload Tool is in fact an add-on to the ODR tool described in section 3.1. Once a newly produced open dataset is ready to be ‘shared with the world’ it needs to be uploaded. This step is facilitated in the ‘Data Description’ screen of the ODR tool (see figure 1).

Once the end-user provided a proper name for the dataset, the button “Upload New Dataset” is enabled. When clicked, the screen as in figure 4 appears. In here, the user can specify/select the file(s) which are about to be uploaded. The following options are available:  

    1.	Upload a normal dataset (e.g. *.CSV file)
    2.	Upload a normal dataset with a corresponding shapefile
    3.	Upload a netCDF file.
    4.	Upload a geo-referenced image (ex: GeoTiff)

If the user uploads a ‘normal’ shapefile for sharing with the world, the dataset will be stored on storage server at Deltares, the Netherlands (option 1). If – in option 2 - the corresponding (zipped) shapefile is provided as  well, automatically the WMS/WFS features will be extracted to be stored on a parallel GeoServer in order preview the spatial extent in the BYOD and to enable spatial search (D2.3). Option 3 and 4 concern netCDF files which are specifically stored on a THREDDS/OpenDAP data server (TDS) to make sure that searches within the spatial and temporal extent of these files and partial download is enabled as well.

## User Guide

An interactive demonstration of the Protocol tool can be found in the following link [video tutorial]:    
https://www.youtube.com/watch?v=j1viYopebvk

## Access

The protocol tool is part of the SWITCH-ON’s Virtual Water Science Laboratory (VWSL)    
http://www.switch-on-vwsl.eu   

The protocol tool can be accessed at the following link:    
http://dl-ng005.xtr.deltares.nl

## Architecture

The protocol tool application is based on Django which is a popular open-source web application framework. The tool benefits from the built-in user management system Django providing the following functionalities: 

    1 User registration
    2 User login and logout
    3 Protocol creation from scratch
    4 Edit an existing protocol
    5 Grant or remove editing rights on a given user/protocol pair.
    6 Change protocol state from participate to review.
    7 Generate PDFs and HTML previews of the protocols.


