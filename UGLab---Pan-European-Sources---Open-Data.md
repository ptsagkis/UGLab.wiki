In order to run UGLab for any geographic area you need to follow the next steps:

1. Download _**the 100m raster resolution dataset**_ [CORINE dataset](https://land.copernicus.eu/pan-european/corine-land-cover) for the years 2000 - 2006 - 2012 - 2018.
To do so, you need to have an account. If not just register ([https://land.copernicus.eu/@@register](https://land.copernicus.eu/@@register) and you should get access. 
These should be 4 different geotif files 
 >##### U2018_CLC2000_V2020_20u1.TIF
 >##### U2018_CLC2006_V2020_20u1.TIF 
 >##### U2018_CLC2012_V2020_20u1.TIF
 >##### U2018_CLC2018_V2020_20u1.TIF

Place these files within `_uglab_source_demo_data` or any other directory within your disk. Choosing a directory other than `_uglab_source_demo_data` requires you to change the `SOURCE_DATA_PATH` constant exist within Config/Constants.py 
