## Raw Data Sources<br>

> [[U.S. PPP Loan Data|https://data.sba.gov/dataset/ppp-foia]]
> > <p>The pipeline uses the latest dataset as provided by the SBA as of June 30, 2023 for all loans >150K. The original pipeline process uses the dataset as provided by the SBA on June 21, 2021. Both datasets are processed within the data repositories and are referenced with associated labels in the notebook script nomenclature. As updated datasets became available, comparative analysis between the versions was performed.</p>
> > [[insert dictionary doc]]
> [[NAICS Files|https://www.census.gov/naics/?48967]]
> > <p> The pipeline integrates the latest publicly available datasets for NAICS Codes as of 2022 for component pairing Industry, Industry Sub-sector, and Long Name for each Loan.</p>
> > [[insert 2 DataFrames]]
> [[SBA Office Labels|https://caweb.sba.gov/cls/cfincludes/dsp_lookup_ofccd.cfm?ffield=AssignedOfficeCode]]
> > <p>The pipeline uses the portal to obtain SBA District Office Names to create Label references for the provided SBA Office Codes contained within the raw data source. </p>

## Data Resources <br>
> [U.S. BUREAU OF LABOR STATISTICS](https://www.bls.gov/) 
> > <p> Used to reference standard ranges of company size (number of employees).

## Geospatial Data Sources <br>
> [[Google Maps Geocoder|https://developers.google.com/maps/documentation/javascript/reference/geocoder]] <br>
> > <p> States are processed at 40k limit intervals using Google API geocoder to obtain coordinates for each business address. </p>

> [[U.S. Census Geocoder Coordinates|https://geocoding.geo.census.gov/geocoder/geographies/coordinates?form ]] <br>
> > <p> Used to obtain FIPS codes for previously obtained Latitude and Longitude coordinates. </p>

> [[U.S. Census Geocoder Addresss|https://geocoding.geo.census.gov/geocoder/geographies/onelineaddress?form]] <br>
> > <p> Used to obtain FIPS codes as well as Latitude and Longitude coordinates when Google API limits are reached using one line address. </p>

> [[TIGERLINE_Shapefiles|https://www2.census.gov/geo/tiger/TIGER_RD18/LAYER/]] <br>
> > <p> Used for pairing ShapeFiles (State, County, Block Group, and Block) with FIPS Codes for geospatial map bounds.  </p>

## Geospatial Resources <br>
> [[Mapshaper|https://mapshaper.org/]] <br>
> > <p> Used for reducing file size of TIGERLINE_Shapefiles </p>
