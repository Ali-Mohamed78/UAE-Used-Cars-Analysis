# UAE Used Cars Market Analysis: 10K Messy Listings to Pricing Insights with Python & Power BI

<p align="center">
  <img src="images/project_dashboard_page_one.png" alt="Dashboard overview page" width="85%" />
</p>
<p align="center">
  <img src="images/project_dashboard_page_two.png" alt="Dashboard pricing page" width="85%" />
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
    <td><a href="uae_used_cars_10k_uncleaned.csv">uae_used_cars_10k_uncleaned.csv</a></td>
  </tr>
  <tr>
    <td><b>Cleaned Data</b></td>
    <td><a href="uae_used_cars_cleaned.csv">uae_used_cars_cleaned.csv</a></td>
  </tr>
  <tr>
    <td><b>Dashboard</b></td>
    <td><a href="dashboard/uae_used_cars_project_dashboard.pbix">Download the Power BI file (.pbix)</a></td>
  </tr>
  <tr>
    <td><b>Source</b></td>
    <td><a href="https://www.kaggle.com/datasets/mohamedsaad254/uae-used-cars-analysis-full-project-v1-0?select=uae_used_cars_10k.csv">Kaggle UAE Used Cars dataset</a>, deliberately altered with missing values and mixed formats to simulate real-world cleaning challenges</td>
  </tr>
</table>

---

## Business Problem

A used-car showroom needs to make inventory and pricing decisions, but its listings contain mixed price formats, invalid years, and missing values. This project cleans and explores the data to understand market composition, pricing patterns across segments, and listings priced unusually far from their model's typical price.

---

## Key Findings

* **Market:** A few popular brands lead, and SUVs are by far the most common body type.
* **Pricing:** Engine size is the only attribute clearly linked to price; year and mileage show no clear pattern.
* **Opportunity:** Some listings sit far below their model's median price and are worth investigating.

---

## Data: Profiling and Cleaning

<table>
  <tr>
    <td><b>Raw data</b></td>
    <td>10,300 rows × 12 columns</td>
  </tr>
  <tr>
    <td><b>Final cleaned data</b></td>
    <td>9,784 rows</td>
  </tr>
</table>

<details>
<summary><b>View all 8 cleaning issues and fixes</b></summary>

<br>

<table>
  <tr>
    <th align="left">Issue Found in Profiling</th>
    <th align="left">Cleaning Action Taken</th>
  </tr>
  <tr>
    <td><b>300 duplicate rows</b></td>
    <td>Dropped duplicates</td>
  </tr>
  <tr>
    <td><b>Year:</b> 727 invalid values (1890, 2035, two-digit years)</td>
    <td>Recovered valid years from the first 4 digits of the description</td>
  </tr>
  <tr>
    <td><b>Price:</b> Mixed formats (AED, $, commas, K), 206 negatives, 226 zeros</td>
    <td>Symbols stripped, "K" expanded; negatives made positive; zeros dropped</td>
  </tr>
  <tr>
    <td><b>Mileage:</b> Mixed units, "Unknown", blanks</td>
    <td>Units stripped, converted to numeric; unknowns left null</td>
  </tr>
  <tr>
    <td><b>Cylinders:</b> 7% null plus "Unknown" text</td>
    <td>Set to null; kept un-imputed for transparency</td>
  </tr>
  <tr>
    <td><b>Transmission:</b> 6 distinct labels for 2 categories</td>
    <td>Mapped cleanly to automatic / manual</td>
  </tr>
  <tr>
    <td><b>Make (4.1%), Color (2.7%), Location (550) missing</b></td>
    <td>Make filled from description; others labeled as "unknown"</td>
  </tr>
  <tr>
    <td><b>Inconsistent text case &amp; column names</b></td>
    <td>Lowercased text entries and converted column names to <code>snake_case</code></td>
  </tr>
</table>

</details>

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
> **Recommendation:** Focus inventory acquisition on SUVs and popular brands (Mercedes, Nissan, Toyota).

### 2. Which vehicle attributes are associated with asking prices?

<p align="center">
  <img src="images/cylinders_vs_price.png" alt="Cylinders vs Price" width="85%" />
</p>

<details>
<summary><b>View year and mileage charts</b></summary>

<p align="center">
  <img src="images/year_vs_price.png" alt="Year vs Price" width="85%" />
</p>
<p align="center">
  <img src="images/mileage_vs_price.png" alt="Mileage vs Price" width="85%" />
</p>

</details>

> **Insight:** Engine size is the only attribute with a visible link to price: cars with more cylinders tend to be priced higher, while year and mileage show no clear pattern.
>
> **Recommendation:** Price cars by engine size rather than by age or mileage alone.

### 3. Which vehicle segments have the highest median asking prices?

<p align="center">
  <img src="images/median_price_make.png" alt="Median Price by Make" width="85%" />
</p>

<details>
<summary><b>View body type and fuel type charts</b></summary>

<p align="center">
  <img src="images/median_price_body_type.png" alt="Median Price by Body Type" width="85%" />
</p>
<p align="center">
  <img src="images/median_price_fuel_type.png" alt="Median Price by Fuel Type" width="85%" />
</p>

</details>

> **Insight:** Luxury brands and sports-style bodies have the highest median prices, and electric and hybrid cars are priced above gasoline cars.
>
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

<details>
<summary><b>View all 6 limitations</b></summary>

<br>

<table>
  <tr>
    <th align="left">Limitation</th>
    <th align="left">Detail</th>
    <th align="left">Impact</th>
  </tr>
  <tr>
    <td><b>Price outliers kept</b></td>
    <td>Max price AED 14.7M; 520 listings above AED 1M</td>
    <td>Means are inflated, so the analysis uses medians</td>
  </tr>
  <tr>
    <td><b>No clear price-mileage link</b></td>
    <td>Price shows no clear relationship with year or mileage</td>
    <td>Prices may be synthetic or scraped incorrectly, limiting predictive modeling</td>
  </tr>
  <tr>
    <td><b>Currency assumption</b></td>
    <td>433 listings priced in <code>$</code> treated 1:1 as AED</td>
    <td>Some prices may be understated</td>
  </tr>
  <tr>
    <td><b>Negative prices converted</b></td>
    <td>206 negative prices assumed to be sign errors</td>
    <td>Any genuine errors would remain as wrong prices</td>
  </tr>
  <tr>
    <td><b>Zeros dropped, gaps left null</b></td>
    <td>226 zero prices dropped; missing mileage and cylinders not imputed</td>
    <td>Some analyses use smaller subsets</td>
  </tr>
  <tr>
    <td><b>Asking prices only</b></td>
    <td>No sale dates, final prices, or condition reports</td>
    <td>Reflects advertised prices, not closed deals</td>
  </tr>
</table>

</details>
