
**Purpose:** The purpose of this step is to obtain FIPS Codes using geographic coordinates (latitude and longitude) in order to link data within geographic boundaries (e.g. states, counties, block group, blocks). Association of data with FIPS codes enables generation of choropleth map aggregations for display of data variations across regions.

**Transformations:**

1. **Data Collection:** Retrieve the enriched PPP Loan data containing geographic coordinates (latitude and longitude).

2. **FIPS Codes:** Utilize U.S. Census Geocoder to obtain full 15-digit FIPS Code for each business location.
   * Script Process using Selenium Chrome Webdriver, Splinter Browser Parsing, Beautiful Soup 4 to input query parameters (coordinates) and scrape FIPS Codes from U.S. Census Geocoder.

3. **Data Enrichment:** Create new column in the dataset to store the FIPS (FIPScode) for each business.

4. **Quality Check:** Handle cases where FIPS coding may fail due to incomplete or ambiguous addresses. Implement fallback strategies to ensure accurate coordinates.
   * Check to ensure State Field matches State FIPS code (2-digit)
   * Check to ensure FIPS Codes are 15 digits in string (type) length.

5. **Error Handling:** Identify and log any FIPS coding errors for further investigation or manual correction.<br>
[[db link/img]]

[[associated repo/notebook]]