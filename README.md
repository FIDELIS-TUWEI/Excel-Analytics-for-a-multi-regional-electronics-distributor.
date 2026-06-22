# Excel-Analytics-for-a-multi-regional-electronics-distributor.
An analytics project for a multi-regional electronics distributor. Includes data cleaning, KPI development, cohort analysis, ABC SKU classification, sales productivity evaluation, service-level tracking, what-if scenario modeling, and an interactive dashboard with dynamic slicers, charts, and business insights.
Data Cleaning and Preparation Log:

To remove duplicates the following was done;

- Conditional formatting highlight cell rules to highlight any duplicate rows.

- Duplicate removal criteria: A row was flagged for removal only if the values in all 15 columns matched another row identically.

Action Taken: Using Excel's built-in "Remove Duplicates" tool with all columns selected any duplicates were removed and only the first occurrence of each unique row retained.

Since there were no duplicate rows, none were removed.

However, 2 OrderIDs were found to be similar. Since all values in this column are supposed to be unique, It was resolved that one of them be given the next order ID after the column had been sorted from smallest to largest value.

Formatting data types

In some columns, the entries were not in the correct types, all the columns were formatted to the correct data type.
Missing Values

Using the filter feature on the City, Salesperson and Channel columns, 8 missing values were found in each.

City column: To fill missing Cities we inferred missing values in the City column by cross-referencing with other columns i.e. Channel and Salesperson

Salesperson column: Missing values were filled with "Unassigned". Since Salepersons are mainly renumerated by commission, we were convinced assigning the

wrong individual to an order would distort commission metrics.

Channel column: Blank entries were categorized as "Other Channel" after being unable to confirm any meaningful match with other channels in other columns.
Correcting suspicious values in some columns

Three values were Negative in the UnitPrice column.

Since the price of an item can not be negative, we assumed it was an entry typing error and made all 3 negative values in the UnitPrice column positive

In the DiscountPct column, some discount % were so high and didn't make sense from a business perspective.

We set the Discount % threshold at 29% and replaced all values with greater than the threshold with 29%

In 32 rows, the RequiredDate was earlier than the Orderdate.

Since it's impossible want an item delivered to you even before you make an order, We assume the worst case scenario would be same day delivery and matched the RequireDate to the OrderDate
