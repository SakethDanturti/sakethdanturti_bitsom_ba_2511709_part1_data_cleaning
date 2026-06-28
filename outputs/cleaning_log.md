# Data Cleaning Report

## List of issues found
Presence of 20 exact duplicate records across the dataset.
Incomplete data including missing region names and missing ship modes.
Significant noise in data formatting especially across date columns and discount percentages.
Calculation mismatches between reported sales and profits compared to underlying values.
Sequence errors where shipping dates occurred before order dates.

## Cleaning actions performed
Removed 20 exact duplicate records to restore dataset integrity.
Sanitized text columns using trim, proper, and clean functions to remove trailing spaces and non-printable characters.
Transformed mixed date formats into a unified YYYY-MM-DD standard structure.
Normalized discount values by converting text percentages and numeric representations into a standardized decimal format.
Allotted appropriate units and verified structural consistency across all metric fields.

## Business rules applied
Preserved raw data by creating a separate cleaned file instead of overwriting the original source.
Handled missing regions and ship modes by filling them as Unknown and flagging the rows.
Evaluated missing discounts as zero when financial metrics matched, or flagged them otherwise.
Excluded cancelled, failed, or refunded transactions from completed sales summaries.
Validated chronological sequence to flag incorrect shipping timelines.
Derived critical analytical fields including calculated sales, calculated profit, profit margin, shipping delay days, order month, and order year.

## Assumptions made
Flagged and invalid records are completely excluded from final financial and summary calculations.
Derived metrics are more accurate than original reported fields, hence calculated sales and calculated profits are preferred where mismatches occur.
Missing values that could not be verified logically are treated as invalid for safety.

## Records removed, if any
Exactly 20 duplicate records were identified and completely removed from the dataset.

## Records flagged, if any
A total of 76 records have been flagged with a warning status due to minor anomalies like missing values filled with Unknown.
A total of 121 records have been categorized as invalid due to critical errors such as chronological sequence issues or severe text mismatches, meaning they are excluded from calculations.

## Limitations of your cleaning process
Standardized rules might misclassify edge cases that possess valid non-standard explanations.
Automated parsing of heavily distorted text formats could lead to manual review bottlenecks.
Imputation of missing fields as Unknown prevents complete granular analysis for those specific regions or shipping channels.