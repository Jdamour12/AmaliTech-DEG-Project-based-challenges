# Submission: The "Last Mile" Logistics Auditor

## A. Executive Summary

Veridi's delivery problem is **regional, not nationwide**: only 6.8% of delivered orders arrived late, but remote regions (North and Northeast) are late twice as often as the rest of the country (12.0% vs 6.1%), with Alagoas reaching 21.4%, almost 5× São Paulo (4.5%). Late deliveries clearly drive negative sentiment: on-time orders average **4.29★**, late orders **2.99★** and super-late orders (more than 5 days) **1.74★**, and 76% of super-late orders get a 1–2 star review. The CEO's suspicion about inaccurate estimates is correct, but in an unexpected way: we promise about 24 days and deliver in about 12, yet the safety buffer is uneven, roughly 20 days for far-North states but only about 9 days for the worst Northeast states. **Recommendation:** calibrate delivery estimates per region using actual delivery times, adding buffer in the Northeast and Rio de Janeiro and shortening over-padded promises elsewhere.

## B. Project Links

- **Notebook (Google Colab):** [Open in Colab](https://colab.research.google.com/drive/1gYkuS2exYbJl-BgGO7NvlL7HawvyNept?usp=sharing)
- **Notebook files in this repo:** [`Logistics_Auditor.ipynb`](Logistics_Auditor.ipynb) · [HTML export](Logistics_Auditor.html)
- **Dashboard (Data Studio / Looker Studio):** [Open the dashboard](https://datastudio.google.com/u/0/reporting/68213e64-6dc8-4d83-8567-34f2463ed31e/page/DjDFG)
- **Presentation:** [Slides (PDF)](Logistics_Auditor_Presentation.pdf) · [Editable PowerPoint](Logistics_Auditor_Presentation.pptx)
- **Video walkthrough (2 min):** [Watch on YouTube](https://youtu.be/USFl2P2l7E8)

## C. Technical Explanation

### Data cleaning

- **Joins without duplication:** `orders` was joined to `customers` on `customer_id` and to `reviews` on `order_id`, both as **left joins** so that no order is lost. The reviews table contains 547 orders with more than one review (551 extra rows), so I kept only the **most recent review per order** before joining. Each merge uses `validate="one_to_one"`, and an `assert` confirms that the master table has exactly 99,441 rows, one per order.
- **Undelivered orders:** an order counts as delivered only if `order_status == "delivered"` **and** it has a delivery date. The 2,971 other orders (canceled, unavailable, shipped, invoiced, etc., plus 8 "delivered" orders with no date) are flagged as **"Not Delivered"** and excluded from the delay analysis rather than deleted.
- **Delay calculation:** `Days_Difference = estimated date − delivered date`, comparing **calendar days only** (`.dt.normalize()`). The estimate is always set at midnight, so comparing full timestamps would wrongly label about 1,300 same-day deliveries as late. Positive values mean early; **On Time** ≥ 0, **Late** −1 to −5, **Super Late** < −5.
- **Categories (bonus):** products link to orders through `order_items` (one-to-many), so category analysis uses a **separate table** (one row per order and category) to keep the master table at one row per order. Categories were translated with `product_category_name_translation.csv`; the two untranslated categories keep their Portuguese name. Only categories with at least 500 orders are compared.

### Dashboard data

The notebook exports two small, clean files for the dashboard: one row per delivered order (`dashboard_orders.csv`) and one row per product category (`dashboard_categories.csv`). The dashboard first used Data Studio's CSV upload, but charts failed with a "System error" for viewers who were not signed in, so I loaded the same files into Google Sheets and switched every chart to the Sheets data sources, which made the dashboard publicly viewable.

### Candidate's Choice: the "Promise Accuracy" audit

I compared the **promised** delivery time (purchase → estimated date) with the **actual** delivery time (purchase → delivery) for each state. This tests the CEO's hypothesis directly: the estimated date is the promise customers judge us on. The analysis shows that estimates are padded by about 12 days on average, but **unevenly**: far-North states (AM, AP, AC, RO) get about 20 days of buffer and are rarely late despite being remote, while Northeast states get only 9–11 days and have the highest late rates. This matters because it points to a concrete, low-cost fix, **recalibrating the estimate model per region**, which would reduce bad reviews where buffers are too short and make delivery dates more attractive (more conversions) where they are over-padded.

---

# Project Brief: The "Last Mile" Logistics Auditor

**Client:** Veridi Logistics (Global E-Commerce Aggregator)
**Deliverable:** Public Dashboard, Code Notebook & Insight Presentation

---

## 1. Business Context

**Veridi Logistics** manages shipping for thousands of online sellers. Recently, the CEO has noticed a spike in negative customer reviews. She has a "gut feeling" that the problem isn't just that packages are late, but that the estimated delivery dates provided to customers are wildly inaccurate (i.e., we are over-promising and under-delivering).

She needs you to audit the delivery data to find the root cause. She specifically wants to know: **"Are we failing specific regions, or is this a nationwide problem?"**

Your job is to build a "Delivery Performance" audit tool that connects the dots between **Logistics Data** (when a package arrived) and **Customer Sentiment** (how they rated the experience).

## 2. The Data

You will use the **Olist E-Commerce Dataset**, a real commercial dataset from a Brazilian marketplace. This is a relational database dump, meaning the data is split across multiple CSV files.

- **Source:** [Kaggle - Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Key Files to Use:**
  - `olist_orders_dataset.csv` (The central table)
  - `olist_order_reviews_dataset.csv` (Sentiment)
  - `olist_customers_dataset.csv` (Location)
  - `olist_products_dataset.csv` (Categories)

## 3. Tooling Requirements

You have the flexibility to choose your development environment:

- **Option A (Recommended):** Use a cloud-hosted notebook like **Google Colab**, or **Deepnote**, etc.
- **Option B:** Use a local **Jupyter Notebook** or **VS Code**.
  - _Condition:_ If you choose this, you must ensure your code is reproducible. Do not reference local file paths (e.g., `C:/Downloads/...`). Assume the dataset is in the same folder as your notebook.
- **Dashboarding:** The final output must be a **publicly accessible link** (e.g., Tableau Public, Google Looker Studio, Streamlit Cloud, or PowerBI Web, etc.).

---

## 4. User Stories & Acceptance Criteria

### Story 1: The Schema Builder

**As a** Data Engineer,
**I want** to join the Orders, Reviews, and Customers tables into a single master dataset,
**So that** I can analyze a customer's location and their review score in the same row.

- **Acceptance Criteria:**
  - Load the raw CSVs into your notebook.
  - Perform the correct joins (e.g., join Reviews to Orders on `order_id`, join Customers to Orders on `customer_id`).
  - **Check:** Ensure you don't accidentally duplicate rows (a common error with 1-to-many joins).

### Story 2: The "Real" Delay Calculator

**As a** Logistics Manager,
**I want** to know the difference between the "Estimated Delivery Date" and the "Actual Delivery Date,"
**So that** I can see how often we are lying to customers.

- **Acceptance Criteria:**
  - Create a new calculated column: `Days_Difference` = `order_estimated_delivery_date` - `order_delivered_customer_date`.
  - Classify orders into statuses: "On Time", "Late", and "Super Late" (> 5 days late).
  - Handle missing values: Some orders were never delivered (`order_status` = 'canceled' or 'unavailable'). These should be excluded or flagged separately.

### Story 3: The Geographic Heatmap

**As a** Regional Director,
**I want** to see which specific States (`customer_state`) have the highest percentage of late deliveries,
**So that** I can focus my repair efforts on the worst regions.

- **Acceptance Criteria:**
  - Calculate the % of late orders per State.
  - Visualize this on a map or a bar chart.
  - **Insight:** Identify if "Remote" states (far from the distribution center) are disproportionately affected.

### Story 4: The Sentiment Correlation

**As a** Customer Success Lead,
**I want** to see if late deliveries actually cause bad reviews,
**So that** I can prove to the CEO that logistics is the problem.

- **Acceptance Criteria:**
  - Create a visualization comparing "Delivery Delay (Days)" vs "Average Review Score (1-5)".
  - Show the average review score for "On Time" orders vs. "Late" orders.

---

## 5. Bonus User Story: The "Translation" Challenge

**As a** Global Analyst,
**I want** to see product categories in **English**, not Portuguese,
**So that** I can understand if "Furniture" is harder to ship than "Electronics".

- **Acceptance Criteria:**
  - The `product_category_name` is in Portuguese (e.g., `cama_mesa_banho`).
  - Use the `product_category_name_translation.csv` file included in the dataset (or create your own mapping) to translate these into English for your final dashboard.

---

## 6. The "Candidate's Choice" Challenge

**As a** Creative Problem Solver,
**I want** to include one extra feature or analysis that adds specific business value,
**So that** I can demonstrate my ability to think beyond the basic requirements.

- **Instructions:**
  - Add one more metric, chart, or drill-down.
  - **Requirement:** You must justify _why_ this feature matters to the business in your README.

---

## 7. Submission Guidelines

Please edit this `README.md` file in your forked repository to include the following three sections at the top:

### A. The Executive Summary

- A 3-5 sentence summary of your findings.

### B. Project Links

- **Link to Notebook:** (e.g., Google Colab, etc.). _Ensure sharing permissions are set to "Anyone with the link can view"._
- **Link to Dashboard:** (e.g., Tableau Public, etc.).
- **Link to Presentation:** A link to a short slide deck (PDF/PPT) AND (Optional) a 2-minute video walkthrough (YouTube) explaining your results.

### C. Technical Explanation

- Briefly explain how you handled the "Data Cleaning".
- Explain your "Candidate's Choice" addition.

**Important Note on Code Submission:**

- Upload your `.ipynb` notebook file to the repo.
- **Crucial:** Also upload an **HTML or PDF export** of your notebook so we can see your charts even if GitHub fails to render the notebook code.
- Once you are ready, please fill out the [Official Submission Form Here](https://forms.cloud.microsoft/e/CeQN2mCyUr) with your links

---

## 🛑 CRITICAL: Pre-Submission Checklist

**Before you submit your form, you MUST complete this checklist.**

> ⚠️ **WARNING:** If you miss any of these items, your submission will be flagged as "Incomplete" and you will **NOT** be invited to an interview.
>
> **We do not accept "permission error" excuses. Test your links in Incognito Mode.**

### 1. Repository & Code Checks

- [ ] **My GitHub Repo is Public.** (Open the link in a Private/Incognito window to verify).
- [ ] **I have uploaded the `.ipynb` notebook file.**
- [ ] **I have ALSO uploaded an HTML or PDF export** of the notebook.
- [ ] **I have NOT uploaded the massive raw dataset.** (Use `.gitignore` or just don't commit the CSV).
- [ ] **My code uses Relative Paths.**

### 2. Deliverable Checks

- [ ] **My Dashboard link is publicly accessible.** (No login required).
- [ ] **My Presentation link is publicly accessible.** (Permissions set to "Anyone with the link can view").
- [ ] **I have updated this `README.md` file** with my Executive Summary and technical notes.

### 3. Completeness

- [ ] I have completed **User Stories 1-4**.
- [ ] I have completed the **"Candidate's Choice"** challenge and explained it in the README.

**✅ Only when you have checked every box above, proceed to the submission form.**

---
