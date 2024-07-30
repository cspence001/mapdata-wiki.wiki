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
   * Job Ranges: column based on 8 Ranges of Jobs Reported. Ranges determined by [U.S. Bureau of Labor Statistics](https://www.bls.gov/) standardization maxed at 500 (max limit of company size to qualify). 

4. **Column Additions**: Create new columns to provide deeper insight and contribute to meaningful analysis based on information contained in the raw dataset.
   * Address Concatenation: (Borrower, Servicing Lender) Full Address = Address + City + State
   * Loan Calculations: 
     * Estimated Lender Percent column values (.01, .03, .05) based on 3 ranges of Current Approval Amount. <br>
     * Estimated Lender Profit = Current Approval *  Lender Percent
   * SBA Labeling: Labeling of SBA Office Codes with associated District Office Name.


## NAICS Code Merging
**Purpose:** This step in the data process pipeline uses NAICS codes provided in the raw PPP Loan Dataset and to label associated industry values for each business.

**Use Case:** Enables user-friendly selection by label for filtering by Industry and sub-sector in GUI. 

**Transformations:**
1. **Integration:** Retrieve NAICS datasets from [U.S. Census Bureau](https://www.census.gov/naics/?48967) to provide Industry Name, Subsector and LongName pairings determined by 6-digit NAICS code.
2. **Merge:** Merge combined datasets with main DataFrame based on 6-digit NAICS codes.
3. **Null Check:** Locate NAICSCodes without Industry matches and determine updates for Null values.


## Hashing Conditions
**Purpose:** The purpose of this step is to create a code reference that is representative of multiple categorical attributes associated with each business loan. 

**Use Case:** Simplification of these parameters reduces storage size and enables quick feature filtering in application.

**Transformations:**
1. **Groupby Evaluation:** Through process of aggregate group structures and evaluation of unique values, determine attributes and structure of Hash parameter.
2. **NAICS Formatting:** Format missing NAICSCode values to be represented with 000000 field attributes for Industry and Industry Subsector.
3. **Condition Range Encoding:**  Use conditional range encoding to represent unique values of each qualified attribute.
    * e.g. Job Ranges - labeled in previous pipeline process as "Fewer than 5", "5 to 9", "10 to 19", etc. become JR1, JR2, JR3 respectively.
4. **Hashing:** create a single parameter representative of multiple attribute ranges for each business. This serves as a single field query for parsing loan attributes in the application. 
    * Determine and relevant pair structures based on most dominant attributes. Industry > Subsector IND00SS00
    * Sort by feature values in ascending order.
    * Pipe results to Main DataFrame and drop columns of covered values.
