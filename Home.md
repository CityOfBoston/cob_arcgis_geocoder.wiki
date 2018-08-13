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

Returns the original dataframe with the following new columns appended to it:
* **matched_address** - The address where the matched location actually resides based on the information of the matched candidate. For example, an input address of 123 Main St N is matched to a candidate with the suffix direction NW, and all other components matched correctly. The **matched_address** field contains 123 Main St NW as the actual address that was matched.
* **matched_address_score** - The match score of the candidate to which the address was matched. The score can be in a range of 0 to 100, where 100 indicates the candidate is a perfect match.
* **SAM_ID** - Street Address Management ID. The SAM_ID is a unique id for Boston locations used for internal procedures.
* **location_x** - The primary x-coordinate of the matched address in the spatial reference of the locator. The x-coordinate is returned in spatial reference WGS84 (WKID 4326) by the World Geocoding Service.
* **location_y** - The primary y-coordinate of the matched address in the spatial reference of the locator. The y-coordinate is returned in spatial reference WGS84 (WKID 4326) by the World Geocoding Service.
* **flag** - Indicates the status of the geocode operation on an address. E.g. "Able to geocode to a SAM address", "Able to geocode to a non-SAM address.", "Unable to geocode to any address."
* **locator_name** - The name of the locator used to return a particular match result. This field is available only if the locator used for matching the table is a composite locator.

**_Note:_**
> The Loc_name field is used internally by ArcGIS software and is not intended for use by client applications.

[**Data Dictionary Source**](http://pro.arcgis.com/en/pro-app/help/data/geocoding/about-geocoding-a-table-of-addresses.htm)

## Running the script:
`python geocode.py <path_to_csv> <address_column>`

**Example:**

```
python geocode.py C:\Users\UserName\Desktop\address_list.csv address_column
```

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
