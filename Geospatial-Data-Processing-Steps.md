## Processing Step: Geospatial Data Enrichment

**Purpose:** The purpose of this step is to convert business addresses from the PPP Loan data into precise geographic coordinates (latitude and longitude). Geospatial enrichment enables accurate visualization of businesses on a map and facilitates subsequent geospatial analysis.

**Transformations:**
1. **Data Collection:** Retrieve the PPP Loan data containing business addresses.

2. **Geocoding:** Utilize a geocoding service (e.g., Google Maps API, Census Geocoder) to convert addresses into latitude and longitude coordinates.
   * Python script process using Google Geocode API

3. **Data Enrichment:** Create new columns in the dataset to store the geospatial coordinates (latitude and longitude) for each business.

4. **Quality Check:** Handle cases where geocoding may fail due to incomplete or ambiguous addresses. Implement fallback strategies to ensure accurate coordinates.
   * Script Process integrates if/else scheme for Not Found.

5. **Error Handling:** Identify and log any geocoding errors for further investigation or manual correction.<br>
[[db link/img]]

[[associated repo/notebook]]

## Processing Step: Geospatial FIPS Processing 

**Purpose:** The purpose of this step is to obtain FIPS Codes for each business using their geographic point coordinates in order to identify associative geographic boundaries (e.g. states, counties, block group, blocks). 

**Use Case:** Association of data with FIPS codes enables generation of choropleth map aggregations for display of data variations across regions.

**Transformations:**

1. **Data Collection:** Retrieve the enriched PPP Loan data containing geographic coordinates (latitude and longitude).

2. **FIPS Codes:** Utilize U.S. Census Geocoder to obtain full 15-digit FIPS Code for each business location.
   * Python script process 

3. **Data Enrichment:** Create new column in the dataset to store the FIPS (FIPScode) for each business.

4. **Quality Check:** Handle cases where FIPS coding may fail due to incomplete or ambiguous addresses. Implement fallback strategies to ensure accurate coordinates.
   * Check to ensure State Field matches State FIPS code (2-digit)
   * Check to ensure FIPS Codes are 15 digits in string (type) length.

5. **Error Handling:** Identify and log any FIPS coding errors for further investigation or manual correction.<br>
[[db link/img]]

![](https://github.com/cspence001/mapdata-wiki/blob/4b096ea5963a82c63578d913bc0ecdaa63d03b86/process/Screenshot%202024-07-30%20at%2023.28.46.png)

## Processing Step: Geospatial Aggregation

**Purpose:** This step focuses on preparing enriched PPP Loan data for spatial analysis by converting our database into a GeoDataFrame to create POINT geometry for coordinate pairs and associate ShapeFiles to determine polygon geometry. 

**Use Case:** In determining the following, we ensure full capability of our database for analysis using geospatial techniques to uncover insights related to loan distribution, regional trends, and proximity relationships within a GUI application.

**Transformations:**

1. **Coordinate Transformations:** Convert data to GeoDataFrame and transform geographic coordinates (latitude and longitude) into POINT geometry coordinates.
   * geopandas to covert to GeoDataFrame
   * shapely.geometry to create POINT geometry for each coordinate pair 

2. **Spatial Joins:** Combine the enriched PPP Loan data with other geospatial datasets (e.g., geographic boundaries) to assign additional attributes to each business location.
   * TIGERLine ShapeFiles (polygon geometry)
   * simplify geometry of features using Mapshaper

![](https://github.com/cspence001/mapdata-wiki/blob/878843706fa35798949bbac2b5af111e50a2f921/process/Screenshot%202024-07-30%20at%2022.51.48.png)

3. **Spatial Relations:** Establish spatial relationships between the nested geographical polygons (e.g., counties contain block groups, block groups contain blocks).

4. **Buffering:** Create buffers around specific locality types (e.g., states, counties, block groups, blocks) to analyze loan distribution within certain distances. [[Not Integrated]]

5. **Clustering:**  Apply clustering algorithms (e.g., K-Means, DBSCAN) to identify business clusters, revealing areas with high loan concentration. [[Not Integrated]]

6. **Spatial Aggregation:** Aggregate loan amounts, counts, number of jobs retained within specific geographic regions (i.e., counties, block groups, blocks) to visualize disparities in loan distribution.
   * Aggregation of DataFrame based on:
     * Loan Number (count) 
     * Current Approval Amount (sum)
     * Jobs Reported (sum)
     * Servicing Lender Location ID (nunique)
     * Estimated Lender Profit (sum) 
     * Forgiveness Amount (sum) 

![](https://github.com/cspence001/mapdata-wiki/blob/878843706fa35798949bbac2b5af111e50a2f921/process/Screenshot%202024-07-30%20at%2022.48.34.png)

7. **Distance Calculations:** Measure distances between businesses to understand spatial relationships and identify potential competitive dynamics. [[Not Integrated]]

[[associated repo/notebook]]

