# A/B Test Analysis: Product Page Conversion (Looker Studio + BigQuery)

This project is an end-to-end BI analysis simulating a core function of an Online Travel Agent (OTA) like tiket.com: analyzing the business impact of a product A/B test.

This analysis connects directly to a **Google BigQuery** data warehouse and visualizes the results in **Looker Studio** to provide a clear "GO / NO-GO" recommendation to the product team.

---

## 🚀 Live Interactive Dashboard

**[➡️ Click here to view the live Looker Studio Dashboard](https://lookerstudio.google.com/s/nKYjNYrztMs)**

---

## 🎯 Final Recommendation & Key Insights

### Recommendation: GO (Launch New Design)

The new "B" design is a clear and unqualified winner. I recommend a full rollout.

* **160.5% Conversion Rate Uplift:** The "B" design (14.07% CR) was 160.5% more effective at converting users than the "A" design (5.40% CR).
* **Projected Revenue Impact:** Based on an AOV assumption of Rp 750.000, the new design generated a **Projected Revenue Uplift of Rp 159.75 Million** during the 7-day test period.
* **The "Why" (The Core Insight):** The new design won due to **conversion efficiency**, not engagement. Key engagement metrics (`Avg. Time Spent` and `Avg. Page Views`) were nearly identical. This proves the new design has a superior, more frictionless user journey for completing a booking.
* **Universal Win:** The "B" design outperformed the "A" design consistently across **both Desktop and Mobile segments**, validating the strength of the new UI.

---

## 📸 Dashboard Preview

Here is a static preview of the final dashboard.

**Final Looker Studio Dashboard**
<img width="1923" height="1424" alt="image" src="https://github.com/user-attachments/assets/ec7caf38-ca8f-49e4-a684-4285914d8950" />

---

## 🛠️ Technical Stack & Methodology

This project was built to simulate a modern, cloud-based BI stack, mirroring the environment at leading tech companies like tiket.com.

* **Data Warehouse (Backend):** **Google BigQuery**
* **BI & Visualization (Frontend):** **Looker Studio (Google Data Studio)**
* **Core Language:** **SQL** (for data transformation)

### 1. Data Transformation (SQL View)

The raw CSV data [(from Kaggle)](https://www.kaggle.com/datasets/adarsh0806/ab-testing-practice) was uploaded to BigQuery. A **VIEW** (virtual table) was created using SQL to clean the data, rename columns with spaces (e.g., `User ID` -> `UserID`), and create a clean consumption layer for BI. This simulates creating a "data mart" as seen in a real BI role.

```sql
-- SQL used to create the v_test_results VIEW in BigQuery
CREATE VIEW `YOUR_PROJECT.ota_ab_testing.v_test_results` AS
SELECT
  `User ID` AS UserID,
  `Group`,
  `Page Views` AS PageViews,
  `Time Spent` AS TimeSpent,
  `Conversion`,
  `Device`
FROM
  `YOUR_PROJECT.ota_ab_testing.test_results`;
````

### 2\. BI Analysis (Looker Studio)

All business logic and KPIs were built in Looker Studio using **Calculated Fields**:

  * **`Users (A)` & `Users (B)`:** `COUNT_DISTINCT(CASE WHEN Group = 'A' THEN UserID ELSE NULL END)`
  * **`Conversions (A)` & `Conversions (B)`:** `SUM(CASE WHEN Group = 'A' AND Conversion = true THEN 1 ELSE 0 END)`
  * **`% Uplift`:** `( (Conversions (B) / Users (B)) / (Conversions (A) / Users (A)) ) - 1`
  * **`Projected Revenue Uplift`:** `(Conversions (B) - Conversions (A)) * 750000`



