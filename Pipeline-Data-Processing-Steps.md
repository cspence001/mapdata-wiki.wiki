## Processing Step: Data Transformation and Cleaning

**Purpose:** This initial step in the pipeline data processing takes in the raw PPP Loan Data for transformation and cleaning to validate data quality and establish standardization of formats for accurate and consistent downstream analysis.

**Transformations:**
1. **Evaluation:** Evaluate column attributes in raw PPP Loan Data to determine counts, nulls, datatypes, and range of values.

2. **Formatting:** Identify columns with Null Values, inconsistent datatypes, naming inconsistencies, and/or other erroneous attributes. Determine resolutions to correct and standardize column value formats.
   * Identify Columns with Null values (NaN, NaT) and determine fill resolution ("Not Available", "N", 0). 
   * Identify and correct columns with erroneous row values ensuring naming consistency.
   * Determine timestamp conversions and format for datetime columns.
   * Apply necessary datatype transformations to standardize column formats.

3. **Value Range Labeling:** Identify Columns with classifiable value ranges to create columns with associated values for incremental query filtering.
   * Loan Ranges: column based on 5 ranges of Current Approval Amount.
   * Job Ranges: column based on 8 Ranges of Job Reported. Ranges determined by [U.S. Bureau of Labor Statistics](https://www.bls.gov/) standardization maxed at 500 (max limit of company size to qualify). 

4. **Column Additions**: Create new columns to provide deeper insight and contribute to meaningful analysis based on information contained in the raw dataset.
   * Value Range Labeling: Identify Columns with classifiable value ranges to create columns with associated values for incremental query filtering.
    * Loan Ranges: column based on 5 ranges of Current Approval Amount.
    * Job Ranges: column based on 8 Ranges of Job Reported. Ranges determined by [U.S. Bureau of Labor Statistics](https://www.bls.gov/) standardization maxed at 500 (max limit of company size to qualify). 
   * Address Concatenation:
   * Loan Calculations: 
   * Other Labels:


## NAICS Code Merging
**Purpose:** This step in the data process pipeline uses NAICS codes provided in the raw PPP Loan Dataset and merges associated industry values for each business.

**Transformations:**
1. **Integration:** Retrieve NAICS datasets from [U.S. Census Bureau](https://www.census.gov/naics/?48967) to provide Industry Name, Subsector and LongName pairings determined by 6-digit NAICS code.
2. **Merge:** Merge combined datasets with main DataFrame based on 6-digit NAICS codes.
3. **Null Check:** Locate NAICSCodes without Industry matches and determine updates for Null values.


## Hashing Conditions