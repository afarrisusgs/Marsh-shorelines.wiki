Welcome to the Marsh-shorelines wiki!

# First steps in Arc:
### 1. Download data from NOAA
### 2. Make geodatabase
### 3. Create LAS dataset 
Data management:  LAS Datset:  Create LAS Dataset:
### 4. LAS to raster 
Conversion Tools:  To Raster:  LAS dataset to raster  (Keep defaults except Cellsize = 1)
### 5.  Contour MTL
3D Analyst:  Raster Surface:  Contour
### 6.  Smooth line 
Cartography Tools:  Generalization:  Smooth Line  (Keep defaults: smoothing algorithm  “PAEK”) except smoothing tolerance = 50)
### 7.  Clean up line 
“editor” drop down; “selection” drop down, shape length < 50
### 8.  Convert Feature to points 
XToolsPro:  Feature Conversions:  Convert Features to Points (Keep defaults except ID field, add “amy”)
### 9. Add XY coordinates 
Data Management Tools:  Features:  Add XY Coordinates
### 10. Output data 
Open attribute table, 
Click on arrow next to leftmost icon, select export
Click on folder browsing icon
Click on ‘save as type’ pulldown, select “text file”
Navigate to correct directory
Type in name and include extension “.csv
Click OK

# Now I want to explain the Matlab processing.
The work is done region by region.  For each region create a directory you want to store output in.  Navigate to this directory in Matlab. Now for each file/area in the region you need to:
* Run `prepareDataGeneral.m`
This will ask you where the las data is stored and to select the contour you created in Arc.
It will calculate the marsh shoreline and save it in the current directory.  It also creates many kml files.
* Next, `run marsh_cleanup_gui.m` 
This will ask you to select the marsh shoreline that was just created and the location of the las data. It will also ask you the data of the data.  This can be found with `getDateRangeFromLasFiles.m` It will create a gui in whihc you can delete bad points.  It is best to open GoogleEarth at the same time and load the marsh 'smooth' file so you can see where the marsh shoreline lies on the imagry. Delete all the bad points and save result.  There is a way to delete a lot of continuous points later, by loading the cleanup file in matlab and adding to it.  (ADD this info_**********)
Do these two steps for each file in a region.
* Then create a file called **fileName.txt** that is a list of all the files in the region. There are two columns.  The first column is the names of the marsh shoreline files, the second column is the name of the cleanup files.
* Then, for each region, run `create_file_for_DSAS_marsh.m`.  This will load all the files for this region (that were listed in **fileName.txt**) and create a file that can be loaded into Arc