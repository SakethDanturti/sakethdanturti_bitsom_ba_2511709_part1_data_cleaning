# Problem summary
This project focuses on resolving critical data integrity issues within a retail sales dataset. The raw data was extracted from multiple disparate internal IT systems, introducing significant structural errors, typographical anomalies, chronological inconsistencies, and mathematical discrepancies. The overarching objective was to implement an automated and repeatable validation framework to produce a single source of truth, enabling leadership to conduct strategic business reviews using dependable metrics.


## Dataset description
The dataset contains transactional tracking records across the lifecycle of individual customer orders. 
Starting dataset volume: 932 total records.
Ending dataset volume: 912 unique records preserved post-deduplication.
Attributes analyzed: Unique order identifiers, chronological order and shipment timelines, geographic regions, product categorical hierarchies, transactional quantities, unit prices, applied discount structures, gross sales value, net profit margins, and operational order fulfillment statuses.


## Tools used
Microsoft Excel: Primary data manipulation workbench utilized for execution of data cleaning protocols, discrepancy audit trails, and aggregate visualization.
Advanced Text Functions: Application of TRIM, PROPER, and CLEAN text transformations to eliminate non-printable characters, redundant trailing whitespaces, and structural formatting variations.
Logical Evaluation Functions: Deployment of conditional logic and lookup arrays to validate math consistency across records.
Conditional Formatting Engines: Configuration of formulaic highlight layers to instantaneously isolate extreme outliers, out-of-bounds discount rates, and operational duplicates.


## Cleaning steps performed
Execution of full-row deduplication to remove exactly 20 identical record entries, preventing artificial inflation of aggregate revenue metrics.
Standardization of text vectors through formulaic sanitation pipelines, correcting region spelling errors and establishing unified product subcategory strings.
Reconstruction of heterogeneous date criteria into a uniform international ISO standard format.
Normalization of values within the discount column, translating string percentages and float data types into standardized decimal points.
Volumetric audits on product unit counts to confirm structural data alignment.


## Business rules applied
Data Preservation: Retained raw transaction records intact by generating a distinct cleaned destination file instead of modifying the source document.
Missing Region Remediation: Imputed empty geographic values with an Unknown label and designated a quality warning indicator.
Missing Ship Mode Remediation: Imputed absent logistics information with an Unknown label and designated a quality warning indicator.
Missing Discount Evaluation: Assigned a value of zero exclusively when surrounding financial matrices remained perfectly congruent.
Negative Discount Exception: Isolated and disqualified records displaying negative percentage structures.
Excess Discount Cap: Outlawed transactions showing outlying discount terms, marking them as invalid.
Order Status Partitioning: Excluded cancelled or failed financial streams from core completed performance reporting, isolating refunds into dedicated capital return arrays.
Chronological Timeline Check: Disqualified entries where shipping metrics predated initial order confirmation.
Quantitative Verification: Recomputed all financial metrics utilizing standard baseline accounting logic to establish internal reliability:

Discount Amount = Original * Price Discount

Final Price = Original Price - Discount Amount

Profit Margin = Profit / Sales


## Summary of data quality issues found
A granular diagnostic evaluation of the file cleaned_orders.xlsx revealed the following data profile:
Global records audited: 932 rows
Identical rows purged: 20 rows
Quality warning flags assigned: 76 rows due to localized data omissions
Critical invalid records isolated: 121 rows due to broken chronologies or math failures
Verified clean records retained: 715 rows accepted for downstream strategic reporting


## Summary of final pivot reports
Using only the 715 fully verified and pristine records, core analytical models were built to summarize performance:
Revenue and Profitability by Geographic Domain: Isolates true territorial performance without double-counting biases.
Product Category Performance Analysis: Measures underlying margin contributions across product classes following discount normalization.
Order Lifecycle Status Matrix: Provides true conversion performance by separating successfully completed sales volume from cancelled, failed, and refunded transactional pipelines.


## Key business insights
Data Discrepancies Distort Revenue Realities: Prior to cleaning, the inclusion of 121 invalid entries introduced severe volatility into profit tracking, which could skew corporate budgeting.
Hidden Margin Erosion Exposed: Normalizing the discount data identified unauthorized margin leaks where manual or system errors applied excessive promotional rates.
Fragmentation of Categorical Entities: Redundant spacing characters caused data tools to segment single geographic regions into multiple distinct entities. Standardizing these strings restored proper grouping, altering regional leadership rankings.


## Assumptions and limitations

### Assumptions made
Financial Calculation Hierarchy: In instances where stated total sales deviated from the product of quantity and unit price, it was assumed that the baseline price and volumetric quantities were correct, triggering automatic programmatic recalculation of downstream values.
Diagnostic Separation: Assumed that rows containing warning flags or invalid designations are structurally compromised for basic reporting, dictating their complete exclusion from core revenue matrices.

### Limitations of your cleaning process
Downstream Remediation Boundary: Cleaning actions modify only the exported reporting file, meaning internal transactional systems will continue to generate errors until structural system debugging occurs at the root entry point.
Logic Inelasticity: The processing rules applied are configured strictly for the current error architecture of this dataset, requiring active adjustment if upstream data extraction parameters change.


## Screenshots included
![alt text](cleaned_data_preview.png) ![alt text](pivot_summary_1.png) ![alt text](pivot_summary_2.png) ![alt text](raw_data_preview.png)
