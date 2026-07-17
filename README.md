# Abbott Enterprise Data Analytics Architecture

## I. Project Overview
This repository contains the data architecture design and automated mock data generation pipeline modeled after the real-world ecosystem of **Abbott Laboratories**—a global healthcare and FMCG leader. 

The architecture is engineered to bridge the gap between commercial operations, sales force performance, supply chain management, and external market intelligence. The design dynamically spans across Abbott’s 4 core business divisions:
1. **Nutrition:** Core consumer brands and medical nutrition products (*Ensure, Similac, PediaSure, Glucerna*).
2. **Established Pharmaceuticals:** High-quality branded generic medicines (*Klacid, Lipanthyl, Betaserc*).
3. **Diagnostics:** Laboratory diagnostic systems, assays, and strip-testing hardware (*Alinity, Architect, FreeStyle*).
4. **Cardiovascular:** Next-generation vascular intervention devices (*XIENCE Stents, MitraClip*).

---

## II. Database Schema & Data Categorization
The relational structure is categorized into three logical data layers optimized for Enterprise Data Warehousing (EDW) and downstream Business Intelligence (BI) modeling.

### 1. Basic Info Layer (Master Data / Dimensions)
Maintains the core, slow-changing entities of the enterprise which serve as the foundation for transaction joins:
*   `Products`: Master catalog of all Abbott items mapped to specific divisions, standard base pricing, and individual SKUs.
*   `Employees`: Corporate directory capturing names, specific role types (*Medical Sales Representatives, Key Account Managers, Sales Administrators*), and their designated divisions/territories.
*   `Customers_B2B`: Business entities (*Hospitals, Medical Centers, Pharmacy Chains, Milk Distributors*) mapped to their geographic region and assigned to an `Account_Owner_ID` (Sales Rep).
*   `Consumers_B2C`: Anonymous end-consumer segmentation data (*Pregnant Mothers, Diabetic Patients, Recovering Elderly*) interacting with Abbott's personal care products.

### 2. Operation Layer (Transactional Data / Facts)
Captures fast-moving, real-time business activities and system states:
*   `Sales_Orders`: Header-level B2B purchase records tracking transaction dates, total status, and crucially, the `Created_By_Employee_ID` to calculate direct sales force commissions and KPIs.
*   `Sales_Order_Details`: Line-item transactional details mapping exact quantity quantities and contract-specific unit prices.
*   `Inventory_Levels`: System-wide inventory snapshot tracking warehouse locations, stock on hand, and regulatory-mandated `Batch_Number` and `Expiry_Date` metrics.

### 3. Evaluate Layer (Market Intelligence & Analytics)
Stores qualitative, feedback-driven, and external telemetry data for strategic evaluations:
*   `Customer_Feedback`: Internal ticket log capturing complaints and product reviews mapped back to both B2B clients and B2C consumers.
*   `Competitor_Pricing_Market`: Publicly scraped retail price indices tracking market competitors (*Nestlé, Mead Johnson, Roche, Sanofi*) relative to comparable Abbott product references.
*   `Medical_Publications_Patents`: Curated metadata ingestion from global scientific networks (*PubMed, WHO, ESC*) tracking clinical trial outcomes and emerging therapeutic technologies to inform R&D.

---

## III. Strict Business Rules & Data Integrity Constraints
To ensure generated mock datasets remain syntactically sound and valid for analytical testing, the generation pipeline enforces the following cross-table relational constraints:

*   **Sales Force Division Isolation:** A B2B transaction (`Sales_Orders`) created by an employee (`Created_By_Employee_ID`) must reference a customer account where that specific employee is the `Account_Owner_ID`. Furthermore, line-item products in `Sales_Order_Details` must belong strictly to the `Division` assigned to that employee. *(e.g., A Nutrition Representative can only process orders containing nutrition brands like Ensure or Similac).*
*   **Financial Integrity Rule:** The `Total_Amount` within any `Sales_Orders` record must perfectly equal the mathematical sum of (`Quantity` * `Unit_Price`) extracted from its corresponding `Sales_Order_Details` entries. Unit pricing must fluctuate within a $\pm10\%$ threshold of the product's `Base_Price` to mimic actual commercial tier discounts.
*   **Batch & Expiry Controls:** Expiry dates (`Expiry_Date`) within the `Inventory_Levels` matrix—particularly for Nutrition and Pharmaceutical divisions—must reside chronologically in the future and respect standard FEFO (First Expired, First Out) parameters.

---

## IV. Technical Stack & Deployment Guide
*(Documentation for Data Warehousing deployment, ETL pipelines, and Power BI semantic modeling steps will be detailed in upcoming releases).*
