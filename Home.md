# Welcome to the City of Boston's Arcgis Geocoder wiki!
This repository contains a python package for use in python programs as well as a script which can be run via a command line interface. Both are python wrappers around the arcgis geocoder built for Boston. 

More information about the City of Boston Arcgis Geocoder can be found [here](https://awsgeo.boston.gov/arcgis/rest/services/Locators/Boston_Composite_Prod/GeocodeServer).

## Using the module:
The cob_arcgis_geocoder module takes as parameters a Pandas dataframe containing an address column and the name of the column you want to geocode. The address column should contain the entire address you wish to geocode, not just the street name.

**Example:**

```python
# import custom geocoder module for COB
from cob_arcgis_geocoder.geocode import CobArcGISGeocoder

geocoder = CobArcGISGeocoder(dataframe, "address_column")

geocoded_dataframe = geocoder.geocode_df()
```

## Running the script:
> python geocode.py <path_to_csv> <address_column>

**Example:**

```python
python geocode.py "C:\Users\UserName\Desktop\address_list.csv" "address_column"
```

***

### [Data Dictionary](http://pro.arcgis.com/en/pro-app/help/data/geocoding/about-geocoding-a-table-of-addresses.htm)

***

### Locators available in Boston Composite Prod:
1. SAM_Sub_Unit_A
2. SAM_Alternate
3. Intersection
4. Seg_Alternate
5. Landmark_Alter
6. Route_Neighbor

[Source](https://awsgeo.boston.gov/arcgis/rest/services/Locators/Boston_Composite_Prod/GeocodeServer/info/metadata)

***
