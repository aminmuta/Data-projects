Movie Data analysis with python :



Data Cleaning Methodology

The movie dataset contained missing values across numeric, categorical, and financial attributes.
Rather than applying a single imputation strategy, each column was treated according to its data type,
semantic meaning, and percentage of missing values to avoid introducing bias or misleading information.

Handling Categorical Attributes:

Categorical attributes such as company, writer, star, country, and rating contained a small number of missing values.
These fields represent descriptive information rather than measurable quantities.
Missing values in such attributes often indicate unavailable or undisclosed information rather than true absence.
Therefore, missing entries were replaced with the label “Unknown”.
This approach preserves all observations, avoids unnecessary data loss, and makes missingness explicit for downstream analysis or encoding.

Handling Date Attributes:

The released column had very few missing values.
Since release date is essential for temporal analysis and the number of missing records was negligible,
rows with missing release information were removed to maintain data consistency.

Handling Numeric Attributes

Numeric attributes were treated based on their statistical behavior:

Score and runtime had very few missing values and relatively stable distributions.
These values were imputed using the median, which is robust to outliers and better represents the central tendency than the mean.

Votes represent the count of user ratings.
Missing values typically indicate no recorded votes rather than an average level of popularity,
so missing values were replaced with zero.

Handling Financial Attributes:

The budget and gross columns required special consideration due to high missingness and strong real-world implications.

Budget had a large number of missing values, often corresponding to independent or undisclosed productions.
Imputing these values with a mean or median would distort financial relationships.
Instead, the original missing values were preserved,
and a missing indicator flag was added to capture the informational value of missingness.

Gross had fewer missing values and was filled with zero, indicating no recorded revenue, 
while also including a missing indicator to preserve interpretability.

Data Type Consistency:

After handling missing values, 
financial columns were converted to nullable integer types to maintain numerical integrity while still supporting missing values.

Conclusion:

This cleaning strategy ensures:

Minimal data loss

Preservation of real-world meaning

Reduced statistical bias

Compatibility with exploratory analysis and machine learning models

By treating missing values as meaningful signals rather than errors, the dataset remains both realistic and analytically robust.

