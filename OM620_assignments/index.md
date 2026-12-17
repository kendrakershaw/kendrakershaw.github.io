# Safety Stock Analysis
## OM 620 Assignments

[Click to view the project notebooks and data](https://github.com/kendrakershaw/OM-620-Assignments)


## Step 1
This focuses on the data cleaning and preparation of the transaction data. In Python we corrected column names, data types, and missing values. We also engineered a country feature by extracting the country code from manufacturing site codes. 

The data preparation is extremely important when calculating safety stock. Having accurate lead time and order quantity values is very important if we want an accurate safety stock estimation. We changed missing values to "missing" so the other features could be preserved. A country column, sites, and divisions help give context to the items we are analyzing. All of these steps set up the data for an accurate safety stock calculation of the make-to-stock items. 

**Important Findings:**

- Performed data cleaning and data preprocessing, corrected data types.
![screenshot](/assets/img/data_type.png)
- Found 10 transactions with 2,800 day lead time and corrected it to 28 days, assuming it was a data-entry error.
- Corrected about 40,000 negative order quantities to positive values.
- Changed the remaining NA values to "Missing" using the lines of code below:\
`Transaction_ValuesMissing = ['sku_number','inventory_type', 'stocking_type', 'manufacturing_site', 'division_code'] 
transaction[Transaction_ValuesMissing] = transaction[Transaction_ValuesMissing].fillna("missing")`
- Created a column that tells us if the item is manufactured in the United States, Poland, Canada, or Japan.
- Identified we are working with 368 SKU's, 19 different manufacturing sites, 54 known divisions, and item BB9C0690 has the greatest demand.

## Step 2
These calculations give an estimate for safety stock for each of the make-to-stock items. With this, the company can better plan for demand variability. By comparing the safety stock quantities across three different service levels, we can give the company a better understanding of how much extra inventory they should plan to have, depending on the importance of the item. A higher service level requires more safety stock which reduces the risk of stockouts but raises a concern of too much inventory. 

We filtered for make-to-stock items and finished goods, then grouped the data by SKU. For each we calculated the standard deviation of order quantity and average lead time and used that in the safety stock equation.  

This is the safety stock equation that was used:\
  **Safety Stock = Service Level Coefficients x Standard Deviation of Order Quantity x Square Root of Average Lead Time**

**Important Findings:**
- Calculated the service level coefficients for 75%, 90% and 95% with a standard normal distribution.\
`mts_z75 = stats.norm.ppf(.75)
mts_z90 = stats.norm.ppf(.90)
mts_z95 = stats.norm.ppf(.95)`
- Calculated the safety stock for each SKU at all 3 service levels. This is the code for 95% service level:
`mts_df["safety_stock_95"] = (
    mts_z95
    *mts_df["std_qty"]
    *mts_df["avg_lead_time"]** 0.5 
)`
![screenshot](/assets/img/ss_calculation.png)
- Identified which SKU's have highest and lowest safety stock, as well as the average.
- At a 95% service level:
   - SKU `F39BBC11` has the highest safety stock estimation at about 370 units.
   - SKU `2462CBBC` has the lowst at about 31 units
   - The average estimated  safety stock across all SKU's was 124.2 units. 



This project is in progress and will be updated with final analysis. 

