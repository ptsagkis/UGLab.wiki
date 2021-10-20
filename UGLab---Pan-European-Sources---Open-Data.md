In order to run UGLab for any geographic area you need to follow the next steps:

1. Download _**the 100m raster resolution dataset**_ [CORINE dataset](https://land.copernicus.eu/pan-european/corine-land-cover) for the years 2000 - 2006 - 2012 - 2018.
To do so, you need to have an account. If not just register ([https://land.copernicus.eu/@@register](https://land.copernicus.eu/@@register) and you should get access. This account will be used for step2 and 3.
These should be 4 different geotif files 
 - U2018_CLC2000_V2020_20u1.TIF
 - U2018_CLC2006_V2020_20u1.TIF 
 - U2018_CLC2012_V2020_20u1.TIF
 - U2018_CLC2018_V2020_20u1.TIF


![Downlaod Corine Dataset](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_corine.png)


2. Download the DEM file corresponding to the geographic area you are interested from [https://land.copernicus.eu/imagery-in-situ/eu-dem/eu-dem-v1.1](https://land.copernicus.eu/imagery-in-situ/eu-dem/eu-dem-v1.1)
Use the same account you use to complete step1.

![DEM download](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_dem.png)


3. Download the coastline shapefile from [download coastline](https://land.copernicus.eu/imagery-in-situ/eu-hydro/eu-hydro-coastline?tab=download)
Use the same account you use to complete step1 and step2.

![Coastline Download](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_coastline.png)

You may place these files within `_uglab_source_demo_data` or any other directory within your disk. Choosing a directory other than `_uglab_source_demo_data` requires you to change the `SOURCE_DATA_PATH` constant exist within Config/Constants.py 

