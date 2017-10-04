Welcome to the Marsh-shorelines wiki!

# Later I'll add info about the first steps in Arc:
load las data
grid data
extract MTL contour
clean up contour
export contour as csv file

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