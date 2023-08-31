**Purpose:** The purpose of this step is to convert business addresses from the PPP Loan data into precise geographic coordinates (latitude and longitude). Geospatial enrichment enables accurate visualization of businesses on a map and facilitates subsequent geospatial analysis.

**Transformations:**
1. **Data Collection:** Retrieve the PPP Loan data containing business addresses.

2. **Geocoding:** Utilize a geocoding service (e.g., Google Maps API, Census Geocoder) to convert addresses into latitude and longitude coordinates.
   * Script Process using Google Geocode API

3. **Data Enrichment:** Create new columns in the dataset to store the geospatial coordinates (latitude and longitude) for each business.

4. **Quality Check:** Handle cases where geocoding may fail due to incomplete or ambiguous addresses. Implement fallback strategies to ensure accurate coordinates.
   * Script Process integrates if/else scheme for Not Found.

5. **Error Handling:** Identify and log any geocoding errors for further investigation or manual correction.<br>
[[db link/img]]

[[associated repo/notebook]]
