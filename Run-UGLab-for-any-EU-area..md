In order to run UGLab for any EU geographic area you need to set up your primary data sources:

## Download Pan - European Data

1. Download _**the 100m raster resolution dataset**_ [CORINE dataset](https://land.copernicus.eu/pan-european/corine-land-cover) for the years 2000 - 2006 - 2012 - 2018.
To do so, you need to have a copernicus account. To get one just register to [https://land.copernicus.eu/@@register](https://land.copernicus.eu/@@register) and you should get access (this account will be used for step2 and 3 as well)
These should be 4 different geotif files 
 - U2018_CLC2000_V2020_20u1.TIF
 - U2018_CLC2006_V2020_20u1.TIF 
 - U2018_CLC2012_V2020_20u1.TIF
 - U2018_CLC2018_V2020_20u1.TIF

Download and extract within `_uglab_source_demo_data` folder

![Downlaod Corine Dataset](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_corine.png)


2. Download the DEM file corresponding to the geographic area you are interested from [https://land.copernicus.eu/imagery-in-situ/eu-dem/eu-dem-v1.1](https://land.copernicus.eu/imagery-in-situ/eu-dem/eu-dem-v1.1)
Use the same account you used to complete step1. Extract dem file inside `_uglab_source_demo_data` folder.
You also need to adjust the dem file name in `INPUT_DEM_FILE` variable within [uglab_demo.py](https://github.com/ptsagkis/UGLab/blob/master/uglab_demo.py) script.

![DEM download](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_dem.png)


3. Download the coastline shapefile from [https://land.copernicus.eu/imagery-in-situ/eu-hydro/eu-hydro-coastline?tab=download](https://land.copernicus.eu/imagery-in-situ/eu-hydro/eu-hydro-coastline?tab=download)
Use the same account you use to complete step1 and step2. Extract coastline shapefile inside `_uglab_source_demo_data` folder.


![Coastline Download](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_coastline.png)

4. Download GEOSTAT dataset from [https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/population-distribution-demography/geostat](https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/population-distribution-demography/geostat). Download all the 3 shp files listed and extract the contents inside `_uglab_source_demo_data` folder.


![Geostat download](https://raw.githubusercontent.com/ptsagkis/UGLab/master/Docs/download_geostat.png)


For all the above cases, you may unzip and place file contents within `_uglab_source_demo_data` or any other directory within your disk. Choosing a directory other than `_uglab_source_demo_data` requires you to change the `SOURCE_DATA_PATH` constant exist within [Config/Constants.py](https://github.com/ptsagkis/UGLab/blob/master/Config/Constants.py)  class.
```
class Constants:


    # generic app config
    # this is where source data exist
    SOURCE_DATA_PATH = '_uglab_source_demo_data/'
    SOURCE_CORINE_FILES = [
......................
```

Until now you have all the necessary data manually downloaded and extracted within the `SOURCE_DATA_PATH` of UGLab.


5. Create a `shapefile` with `EPSG:3857` holding a single rectangle geometry representing your study area. For the demo project this the  `MUNICH_MBR.shp` file placed within `_uglab_demo_project` folder. So place your own "study_area.shp" file within the `_uglab_demo_project` folder.
Choosing a directory other than `_uglab_demo_project` requires you to change the `PROJECT_PATH` variable exist within `uglab_demo.py` script.
You also need to set the proper file name of your study area in  `PROJECT_SHAPE_MBR' variable. eg: Athens_mbr.shp etc

```
# this is where all produced data will be placed
PROJECT_PATH = '_uglab_demo_project/'
# this is mandatory to start. It is the MBR of your study area. Munich MBR is for demo.
PROJECT_SHAPE_MBR = PROJECT_PATH + 'MUNICH_MBR.shp'
# this is the DEM containing the study area.
# Depending on your area choose and download DEM from --> 
# https://land.copernicus.eu/imagery-in-situ/eu-dem/eu-dem-v1.1
INPUT_DEM_FILE = Constants.SOURCE_DATA_PATH + 'eu_dem_v11_E40N20.TIF'
```

6. **Thats it!!!!!** By now, you should be able to run the [uglab_demo.py](https://github.com/ptsagkis/UGLab/blob/master/uglab_demo.py) script for your own study area. 


## Modify Model Parameters

One of the things that you may need to adjust, as a machine learning modeler, is the `number of epochs` as well as the `batch_size` of the sample.

This can be easily achieved by editing the [uglab_demo.py](https://github.com/ptsagkis/UGLab/blob/master/uglab_demo.py) script as follows:


```
    print('start running model job')
    # 200 is the number of epochs
    # 500 is the batch_size
    ModelJob(PROJECT_PATH, 200, 500).execute()
    print('\n finish running model job')
```



