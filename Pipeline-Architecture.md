## Overview

***

![](https://github.com/cspence001/mapdata-wiki/blob/23b24ef19c7655eeb9c271380f3f57d0c912b442/pipeline_basemodel5_wiki.png)

***

<b>Data Ingestion</b>
<p>The pipeline begins with data ingestion, where raw PPP Loan Program data is collected from official sources or relevant datasets. This data is provided in various formats such as CSV, Excel, or JSON. An ingestion component retrieves the data and prepares it for further processing.</p>
<b>Data Transformation</b>
<p>In this stage, the raw data undergoes transformation and cleaning processes. Data quality is ensured by handling missing values, correcting errors, and standardizing formats. This step ensures that the data is accurate and consistent for downstream analysis.</p>
<b>Geospatial Enrichment</b>
<p>The pipeline incorporates geocoding techniques to convert business addresses from the PPP Loan data into geographic coordinates (latitude and longitude). This enrichment allows businesses to be accurately positioned on a map for geospatial analysis.</p>
<b>Geospatial Processing</b>
<p>Geospatial processing is a critical link process where enriched data is FIPS encoded based on its coordinates to identify geographic areas to which it belongs. These standardized codes are assigned to various administrative and statistical divisions to facilitate consistent identification of geographic data, and in turn enables streamlined merging of sources with reference to geographic regions.</p>
<b>Geospatial Aggregation</b>
<p>Geospatial aggregation is a critical component of the end-stage pipeline that prepares enriched data to be analyzed spatially. Techniques such as coordinate transformations, spatial joins, and spatial aggregations are applied using Shapefiles and GeoPandas library. This step creates relationships to identify geographical patterns and trends within the data.</p>
<b>Database Creation</b>
<p>A geospatially enabled database is created using a database management systems AWS S3 and CloudFront CDN. This database structure optimizes storage and retrieval of geospatial data. The cleaned and enriched data is stored here for efficient querying and analysis.</p>



## Notebook Process

***
### Pipeline Process Repositories Overview 
![](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/img/Pipeline_full.png)

Note: Full notebook process scripts are not public. 
***
### Logging Status and Tracking Changes 
#### The following links contain example templates used for tracking changes, updates, and other data processes within the pipeline:

> Raw Data - Columns, Descriptions, Data Type, Null Counts [2023](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/23raw.pdf)

> Transformations - Added/Removed Columns, Data Type Changes, Null Updates, Hash Field Inclusions [2023](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/dtypenulls23.pdf)

> File Size Tracking by State - Shapefiles, Aggregations, Points [2021](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/State_Shapefile_Processing_2021.pdf) [2023](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/State_Shapefile_Processing_2023.pdf)

> Full Processing by State - Geocoordinates Null, FIPS encoded Null, Hashed, Shapefile, Aggregations, S3 Upload, Parameter Stored [2021](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/State_Processing_Chart%202021.pdf) [2023](https://github.com/cspence001/mapdata-wiki/blob/c0785720f64322631274014e999b6ebc5655c6b9/charts/State_Shapefile_Processing_2023.pdf)