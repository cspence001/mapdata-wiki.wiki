## Overview

***

![](https://github.com/cspence001/mapdata-wiki/blob/2feb3dd3d0f624f35f3688edb9eb09f3704163cf/image5.png)

***

<b>Data Ingestion</b>
<p>The pipeline begins with data ingestion, where raw PPP Loan Program data is collected from official sources or relevant datasets. This data is provided in various formats such as CSV, Excel, or JSON. An ingestion component retrieves the data and prepares it for further processing.</p>
> > <h4>Sources:</h4>
> > [[U.S. PPP Loan Data|https://data.sba.gov/dataset/ppp-foia]]<p>
> > The pipeline uses the latest dataset as provided by the SBA as of June 30, 2023. The original pipeline process uses the dataset as provided by the SBA on June 21, 2021. Both datasets are processed within the data repositories and are referenced with associated labels in the notebook script nomenclature. As updated datasets became available, comparative analysis between the versions was performed.</p>
> [NAICS Files](https://www.census.gov/naics/?48967)) The pipeline integrates the latest publicly available datasets for NAICS Codes as of 2022 for component pairing Industry, Industry Sub-sector, and Long Name for each Loan.<br>
> [SBA Office Labels](https://caweb.sba.gov/cls/cfincludes/dsp_lookup_ofccd.cfm?ffield=AssignedOfficeCode)) The pipeline uses the provided SBA Office Codes contained within the raw data source and a script process is used to create label references for the associated District Office Name from the portal to be paired with each Loan. <br>
<b>Transformation</b>
<p>In this stage, the raw data undergoes transformation and cleaning processes. Data quality is ensured by handling missing values, correcting errors, and standardizing formats. This step ensures that the data is accurate and consistent for downstream analysis.</p>
<b>Geospatial Enrichment</b>
<p>The pipeline incorporates geocoding techniques to convert business addresses from the PPP Loan data into geographic coordinates (latitude and longitude). This enrichment allows businesses to be accurately positioned on a map for geospatial analysis.</p>
<b>Geospatial Processing</b>
<p>Geospatial processing is a critical component where enriched data is analyzed spatially. Techniques such as spatial joins, buffering, and clustering are applied using Shapefiles and GeoPandas library. This step unveils geographical patterns, relationships, and trends within the data.</p>
<b>Database Creation</b>
<p>A geospatially enabled database is created using a database management systems AWS S3 and CloudFront CDN. This database structure optimizes storage and retrieval of geospatial data. The cleaned and enriched data is stored here for efficient querying and analysis.</p>