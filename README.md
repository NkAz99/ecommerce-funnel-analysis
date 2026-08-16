# E-Commerce Funnel Analysis: View to Purchase

## Project Overview
This project builds an end-to-end user behavior funnel analysis using raw event-level e-commerce data from a cosmetics online shop. By aggregating millions of user events, we measure conversion rates at each stage of the customer journey, identify major drop-off points, perform category/brand-level segmentations, and detect price anomalies to deliver actionable growth strategies.

---

## Methodology

### 1. Data Integration & Cleaning
* **Dataset Combination:** Raw event logs from January 2020 and February 2020 are loaded and concatenated into a single unified DataFrame using `pandas` for consolidated multi-month analysis.
* **Timestamp Extraction:** Event timestamps (`event_time`) are parsed dynamically to extract month labels (`January` and `February`) to perform accurate temporal comparison.

### 2. Funnel Construction (Unique User Approach)
Rather than counting raw events (which can inflate metrics due to repetitive user actions), the funnel is constructed using the **Unique User** method at each stage:
* **Stage 1 (View):** Count of unique `user_id`s who performed at least one `view` event.
* **Stage 2 (Cart):** Count of unique `user_id`s who performed at least one `cart` event.
* **Stage 3 (Purchase):** Count of unique `user_id`s who completed at least one `purchase` event.

### 3. Conversion Metric Formulations
We calculate three critical conversion metrics to pinpoint drop-offs:
* **View-to-Cart Rate:** $\left( \frac{\text{Unique Cart Users}}{\text{Unique View Users}} \right) \times 100$
* **Cart-to-Purchase Rate:** $\left( \frac{\text{Unique Purchase Users}}{\text{Unique Cart Users}} \right) \times 100$
* **Overall Conversion Rate:** $\left( \frac{\text{Unique Purchase Users}}{\text{Unique View Users}} \right) \times 100$

### 4. Segmentations
* **Category Segmentation:** The funnel is broken down for the top 8 product categories (determined by total view events) using the `category_code` attribute to analyze behavioral differences across product lines.
* **Brand Segmentation:** Performance metrics are calculated for the top 10 brands (ranked by purchase event volume) to understand brand affinity and conversion capability.

### 5. Outlier Detection (IQR Method)
To analyze price distributions and identify price anomalies in transactions, the **Interquartile Range (IQR)** method is applied to transaction prices:
* $IQR = Q3 (75\text{th percentile}) - Q1 (25\text{th percentile})$
* $\text{Upper Bound} = Q3 + (1.5 \times IQR)$
* Any transaction with a product price above the $\text{Upper Bound}$ is classified as a price outlier.
* Seperate analysis is conducted on the session-level Average Order Value (AOV) by grouping purchase prices by `user_session`.

---

## Growth Insights

### 1. The Median Decision Window is Highly Compressed
* **Insight:** While the average (mean) time between a user’s first view and their first purchase is **~5.5 days**, the median time is only **4.5 hours**. The majority of converting users make purchase decisions very rapidly.
* **Growth Action:** Implement aggressive cart recovery campaigns (such as push notifications, SMS alerts, or limited-time checkout discounts) within the **first 4 to 12 hours** of cart abandonment. Waiting days to send recovery emails misses the primary decision window of most buyers.

### 2. High-Interest, Low-Conversion Product Anomalies
* **Insight:** Specific products generate massive attention but fail to convert. For instance, Product ID `5808664` has **17,194 unique views** but only **23 purchases** (a 0.13% conversion rate). Similarly, Product ID `27759` has over **1,000 views** with **0 purchases**.
* **Growth Action:** Establish an automated internal trigger system to flag high-traffic products with conversion rates below a set threshold. These pages should be immediately audited for technical issues (e.g., broken "Add to Cart" buttons), stockouts, inaccurate pricing, or missing product images.

### 3. Low-Barrier vs. High-Consideration Category Dynamics
* **Insight:** Conversion dynamics vary greatly by category. Low-ticket, immediate-need items like `apparel.glove` achieve a high conversion rate of **38.91%**. Conversely, high-consideration items like `accessories.bag` show a low overall conversion of **1.43%**.
* **Growth Action:** For low-barrier items, leverage cross-selling during checkout (e.g., "Add gloves to your order for $1.99"). For high-consideration categories like bags, introduce decision-support features such as high-quality video demonstrations, virtual try-ons, and prominent customer review sections.

### 4. Leveraging Brand Conversion Champions
* **Insight:** Brand popularity does not always equal conversion efficiency. While `runail` and `irisk` dominate sales volume, the brand `bpw.style` is the absolute conversion champion at **22.95%**. Conversely, the highly-viewed brand `kapous` converts at only **7.14%**.
* **Growth Action:** Re-evaluate page layout and pricing for `kapous` to understand why browsing traffic is lost. Simultaneously, actively promote and bundle `bpw.style` products on the homepage and in promotional packages, as its high natural conversion rate will maximize return on ad spend (ROAS).

### 5. Managing Post-Holiday Seasonal Slump
* **Insight:** The overall conversion rate dropped slightly from **7.09% in January** to **6.79% in February** (-0.30 percentage points). 
* **Growth Action:** The natural shopping momentum from post-New Year sales in January slows down in February. To counteract this seasonal dip, the marketing team should design targeted events in mid-February (e.g., Valentine's Day specific beauty boxes, gift guides, and personalized bundles) to stimulate buying urgency.