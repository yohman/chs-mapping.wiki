Welcome to the CHS Mapping Automation wiki!

 ## Steps
1. Upload all spreadsheets, shapefiles, and basemaps into ArcPro
2. Join, filter, and analyze data based on project’s needs
3. Create layout template
   1. Sample layout templates [here](https://drive.google.com/drive/folders/1NZBLc_TS4bfiNILeDy6XJVIVCrrlWn6x?usp=sharing)
4. Create Spatial Map Series 
   1. Layout Tab > Layout Pane > Map Series Block
   2. See [here](https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series-tutorial.htm) for more detailed instructions on managing layout elements

![Creating Spatial Map Series](https://drive.google.com/uc?id=1nQoJZzpgmEhRaTUuOaEeIJjul0I4XR0P)

5. Enable “Page Query” to filter-out features that are not selected by the Map Series function
   1. Right-click layer being used
   2. Click “Properties” > “Page Query”
   3. Click the drop-down menu and select field to match the Spatial Map Series field
   4. Select “Match”
   5. Click “OK”
   6. Repeat steps i-ii and check if the selected options were saved
   7. Sometimes the setting doesn’t get saved. In these cases just repeat steps i-iv until the settings are saved.

![](https://drive.google.com/uc?id=1TXWDjDaxFuvUT8duZLHZdOw2sSGpvxha)

6. If Map Series is using more than 1 layer (i.e. block code and CSA)
   1. Follow step 5 for the bigger layer (CSA)
   2. Follow step 5 for the smaller layer (block code) but for step 5iii use the bigger layer’s field (CSA)

![](https://drive.google.com/uc?id=1Cku0elCM8O2kO8AjdQrP7rz8aL8uVYZK)

7. Go back to layout tab and perform random checks on individual maps to ensure that page queries are properly in effect 
8. Export maps in Map Series
   1. Layout tab > Share Pane > “Export Layout”
   2. Change file type to PDF
   3. Select output location
   4. Type in the beginning of the file name (i.e. “Block_Code_”)
   5. Navigate to Map Series tab and select Multiple PDF Files (Page name as suffix) 
   6. Click “Export”
   7. This exports all maps I the map series and titles them “Block_Code_” + “Block Code #” 
   8. See [here](https://pro.arcgis.com/en/pro-app/2.7/help/layouts/export-options.htm) for more detailed information

![](https://drive.google.com/uc?id=1LOBFXCuPUpQ9K5sUmcOaW8gESZ8Lcea1)
![](https://drive.google.com/uc?id=1bNx43Cze_1f4sXjWbd8RlS5-zo08O1pv)

 ## Troubleshooting

* If you run into issues with maps not querying or no layers showing up it can often result from 2 issues that I’ve isolated so far:
  * Null values being present in the layer fields
  * Too many joins currently active
* Potential solutions
  * You can filter using that specific column then unjoin/delete that specific column after

 ## Useful Links
* Data mastersheet: 
  * https://docs.google.com/spreadsheets/d/1A1TJRyiQTEN4eM5V9BLgXwrpNSCkKjue64TyYgJtxxM/edit#gid=1680290540

* Master shapefile:
  * https://drive.google.com/file/d/18wUTs4e16D0qIC6wR7TOixzKaOM01tOe/view?usp=sharing

* Online map version:
  * https://yohman.github.io/chs-mapping/web/

* Creating Map Series on ArcPro:
  * https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series-tutorial.htm
  * https://pro.arcgis.com/en/pro-app/2.7/help/layouts/map-series.htm
  * https://pro.arcgis.com/en/pro-app/2.7/help/layouts/export-options.htm


[Go to Top](#steps)