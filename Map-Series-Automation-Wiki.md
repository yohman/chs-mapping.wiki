Welcome to the CHS Mapping Automation wiki!

# Map Series Documentation

 ## Steps
1. Upload all spreadsheets, shapefiles, and basemaps into ArcPro
1. Join, filter, and analyze data based on project’s needs
1. Create layout template
   1. Sample Layout Templates [here](https://drive.google.com/drive/folders/1NZBLc_TS4bfiNILeDy6XJVIVCrrlWn6x?usp=sharing)
1. Create Spatial Map Series 
   1. Layout Tab > Layout Pane > Map Series Block
   1. See [here](https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series-tutorial.htm) for more detailed instructions on managing layout elements

![Creating Spatial Map Series](https://drive.google.com/uc?id=1nQoJZzpgmEhRaTUuOaEeIJjul0I4XR0P)

1. Enable “Page Query” to filter-out features that are not selected by the Map Series function
   1. Right-click layer being used
   1. Click “Properties” > “Page Query”
   1. Click the drop-down menu and select field to match the Spatial Map Series field
   1. Select “Match”
   1. Click “OK”
   1. Repeat steps i-ii and check if the selected options were saved
   1. Sometimes the setting doesn’t get saved. In these cases just repeat steps i-iv until the settings are saved.

![](https://drive.google.com/uc?id=1TXWDjDaxFuvUT8duZLHZdOw2sSGpvxha)

1. If Map Series is using more than 1 layer (i.e. block code and CSA)
   1. Follow step 5 for the bigger layer (CSA)
   1. Follow step 5 for the smaller layer (block code) but for step 5iii use the bigger layer’s field (CSA)

![](https://drive.google.com/uc?id=1Cku0elCM8O2kO8AjdQrP7rz8aL8uVYZK)

1. Go back to layout tab and perform random checks on individual maps to ensure that page queries are properly in effect 
2. Export maps in Map Series
   1. Layout tab > Share Pane > “Export Layout”
   1. Change file type to PDF
   1. Select output location
   1. Type in the beginning of the file name (i.e. “Block_Code_”)
   1. Navigate to Map Series tab and select Multiple PDF Files (Page name as suffix) 
   1. Click “Export”
   1. This exports all maps I the map series and titles them “Block_Code_” + “Block Code #” 
   1. See [here](https://pro.arcgis.com/en/pro-app/2.7/help/layouts/export-options.htm) for more detailed information

![](https://drive.google.com/uc?id=1LOBFXCuPUpQ9K5sUmcOaW8gESZ8Lcea1)
![](https://drive.google.com/uc?id=1bNx43Cze_1f4sXjWbd8RlS5-zo08O1pv)

 ## Troubleshooting

* If you run into issues with maps not querying or no layers showing up it can often result from 2 issues that I’ve isolated so far:
  * Null values being present in the layer fields
  * Too many joins currently active
* Potential solutions
  * You can filter using that specific column then unjoin/delete that specific column after

## Useful Links
Creating Map Series on ArcPro:
* https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series-tutorial.htm
* https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series.htm
* https://pro.arcgis.com/en/pro-app/2.7/help/layouts/export-options.htm

Online map version: 
* https://yohman.github.io/chs-mapping/web/



