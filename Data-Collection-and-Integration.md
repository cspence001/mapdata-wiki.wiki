### Data Sources:

> [[U.S. PPP Loan Data|https://data.sba.gov/dataset/ppp-foia]]
> > <p>The pipeline uses the latest dataset as provided by the SBA as of June 30, 2023. The original pipeline process uses the dataset as provided by the SBA on June 21, 2021. Both datasets are processed within the data repositories and are referenced with associated labels in the notebook script nomenclature. As updated datasets became available, comparative analysis between the versions was performed.</p>
> [[NAICS Files|https://www.census.gov/naics/?48967]]
> > <p> The pipeline integrates the latest publicly available datasets for NAICS Codes as of 2022 for component pairing Industry, Industry Sub-sector, and Long Name for each Loan.</p>
> [[SBA Office Labels|https://caweb.sba.gov/cls/cfincludes/dsp_lookup_ofccd.cfm?ffield=AssignedOfficeCode]]
> > <p>The pipeline uses the provided SBA Office Codes contained within the raw data source and a script process is used to create label references for the associated District Office Name from the portal to be paired with each Loan. </p>