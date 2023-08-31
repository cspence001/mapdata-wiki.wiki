## Processing Step: Data Transformation and Cleaning

**Purpose:** This initial step in the pipeline data processing takes in the raw PPP Loan Data for transformation and cleaning to validate data quality and establish standardization of formats for accurate and consistent downstream analysis.

**Transformations:**
1. **Evaluation:** Evaluate column attributes in raw PPP Loan Data to determine counts, nulls, datatypes, and range of values.


## NAICS Code Merging
**Purpose:** This step in the data process pipeline uses NAICS codes provided in the raw PPP Loan Dataset and merges associated industry values for each business.

**Transformations:**
1. **Integration:** Integration of two datasets as provided by [U.S. Census Bureau](https://github.com/cspence001/mapdata-wiki/wiki/Data-Sources#raw-data-sources). Combination of datasets to provide Industry Name, Industry Subsector and LongName pairings determined by 6-digit NAICS code.
2. **Merge:** Merging of combined datasets with main DataFrame based on 6-digit NAICS codes.
3. **Null Check:**  Locate NAICSCodes without Industry matches. Determine Updates for Null values.


## Hashing Conditions