# UAE Used Cars Market Analysis: 10K Messy Listings to Pricing Insights with Python & Power BI

<p align="center">
  <img src="images/project_dashboard_page_one.png" alt="Dashboard Page 1" width="85%" />
</p>
<p align="center">
  <img src="images/project_dashboard_page_two.png" alt="Dashboard Page 2" width="85%" />
</p>

<table>
  <tr>
    <td><b>Tools</b></td>
    <td>Python · pandas · matplotlib · Power BI · Google Colab</td>
  </tr>
  <tr>
    <td><b>Notebook</b></td>
    <td><a href="uae_used_car_python_project.ipynb">uae_used_car_python_project.ipynb</a> (full workflow)</td>
  </tr>
  <tr>
    <td><b>Raw Data</b></td>
    <td><a href="uae_used_cars_10k_uncleaned.csv">uae_used_cars_10k_uncleaned.csv</a> (10,300 rows)</td>
  </tr>
  <tr>
    <td><b>Cleaned Data</b></td>
    <td><a href="uae_used_cars_cleaned.csv">uae_used_cars_cleaned.csv</a> (9,784 rows)</td>
  </tr>
  <tr>
    <td><b>Dashboard</b></td>
    <td><a href="uae_used_cars_dashboard.pbix">Download the Power BI file (.pbix)</a></td>
  </tr>
  <tr>
    <td><b>Source</b></td>
    <td><a href="https://www.kaggle.com/datasets/mohamedsaad254/uae-used-cars-analysis-full-project-v1-0?select=uae_used_cars_10k.csv">Kaggle UAE Used Cars dataset</a>, deliberately altered with missing values and mixed formats to simulate real-world cleaning challenges</td>
  </tr>
</table>
---

## Business Problem
A used-car showroom needs to understand the UAE used-car market to make better-informed inventory and pricing decisions. However, the available listings contain inconsistent data, including mixed price formats, invalid vehicle years, and missing or inconsistent values.

This project cleans and explores the listings to understand market composition, examine pricing patterns across vehicle segments, and identify unusually priced listings that may require further review.

---

## Data: Profiling and Cleaning
* **Raw data:** 10,300 rows × 12 columns
* **Final cleaned data:** 9,784 rows

| Issue Found in Profiling | Cleaning Action Taken |
| :--- | :--- |
| **300 duplicate rows** | Dropped duplicates |
| **Year:** 727 invalid values (1890, 2035, two-digit years) | Recovered valid years from the first 4 digits of the description |
| **Price:** Mixed formats (AED, $, commas, K), 206 negatives, 226 zeros | Symbols stripped, "K" expanded; negatives made positive; zeros dropped |
| **Mileage:** Mixed units, "Unknown", blanks | Units stripped, converted to numeric; unknowns left null |
| **Cylinders:** 7% null plus "Unknown" text | Set to null; kept un-imputed for transparency |
| **Transmission:** 6 distinct labels for 2 categories | Mapped cleanly to automatic / manual |
| **Make (4.1%), Color (2.7%), Location (550) missing** | Make filled from description; others labeled as "unknown" |
| **Inconsistent text case & column names** | Lowercased text entries and converted column names to `snake_case` |

---

## Analysis Results (EDA)

### 1. What vehicle types and brands dominate the UAE used-car market?

<p align="center">
  <img src="images/top_10_make.png" alt="Top 10 Makes" width="85%" />
</p>
<p align="center">
  <img src="images/top_10_body_type.png" alt="Top 10 Body Types" width="85%" />
</p> 

> **Insight:** A few popular brands lead the market, and SUVs are by far the most common body type.
> 
> **Recommendation:** Focus inventory acquisition on SUVs and popular brands (mercedes , nissan , toyota).

### 2. Which vehicle attributes are associated with asking prices?

<p align="center">
  <img src="images/cylinders_vs_price.png" alt="Cylinders vs Price" width="85%" />
</p>
<p align="center">
  <img src="images/year_vs_price.png" alt="Year vs Price" width="85%" />
</p>
<p align="center">
  <img src="images/mileage_vs_price.png" alt="Mileage vs Price" width="85%" />
</p>

> **Insight:** Engine size is the only attribute with a visible link to price: cars with more cylinders tend to be priced higher, while year and mileage show no clear pattern.
> 
> **Recommendation:** Price cars by engine size rather than by age or mileage alone.

### 3. Which vehicle segments have the highest median asking prices?

<p align="center">
  <img src="images/median_price_make.png" alt="Median Price by Make" width="85%" />
</p>
<p align="center">
  <img src="images/median_price_body_type.png" alt="Median Price by Body Type" width="85%" />
</p>
<p align="center">
  <img src="images/median_price_fuel_type.png" alt="Median Price by Fuel Type" width="85%" />
</p>

> **Insight:** Luxury brands and sports-style bodies have the highest median prices, and electric and hybrid cars are priced above gasoline cars.
> >
> **Recommendation:** Treat luxury and sports cars as a separate pricing tier, and use medians as the benchmark.

### 4. Which listings have unusually high or low asking prices compared with similar models?

<p align="center">
  <img src="images/flagged_outliers_table.png" alt="Flagged Outliers Table" width="85%" />
</p>

> **Insight:** The results show that some vehicle listings are priced at nearly twice their model's median price, while others are listed significantly below it. Grouping vehicles by make and model and calculating the median price helps identify significant differences between individual listing prices and the model's typical price.
>   
> **Recommendation:** Investigate vehicles listed below their model's median price by checking their condition, mileage, and type, as these factors affect purchasing decisions and may offer opportunities for higher resale margins.
---

## Limitations
* **Price Outliers Kept:** Max price reached AED 14.7M, with 520 listings exceeding AED 1M. *Impact: Means are heavily inflated; medians must be prioritized.*
* **Zero Price/Mileage Correlation:** Unusual for real-world automotive markets. *Impact: Suggests prices may be synthetic, scraped incorrectly, or unreliable for deep predictive modeling.*
* **Currency Conversion Assumption:** 433 listings with `$` symbols were treated 1:1 as AED without FX conversion. *Impact: Some foreign-priced listings may be understated.*
* **Missing Data Imputations Omitted:** Negatives made positive, zeros dropped, and missing mileage/cylinders left null. *Impact: Assumed sign errors; downstream analyses use reduced subsets of data.*
* **Asking Prices Only:** No actual sale dates, final transaction prices, or vehicle condition reports are included. *Impact: Results reflect advertised market aspirations rather than closed transaction values.*
