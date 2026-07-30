# Power BI Course Notes 📊

A comprehensive guide and set of notes based on my learning journey through the **Pragmatic Works** Power BI course. This repository documents the end-to-end Power BI workflow, from data ingestion to AI integration.

## 🚀 The Power BI Lifecycle

### Phase 1: Data Discovery & Ingestion
*Also known as: Data Cleansing / Data Connectivity*
- **Connect:** Access data from various sources (Excel, SQL, Web, etc.).
- **Transform:** Perform data cleansing using **Power Query**.
- **Example (Web Ingestion):** 
  - Source: [fdic.gov](https://www.fdic.gov) (Failed Bank List).
  - Method: Copy CSV link -> Power BI Desktop -> Get Data -> Web -> Paste URL.

### Phase 2: Data Modeling
Located on the left sidebar under the ribbon (Table View, Model View, DAX Query View).
- **Tasks:** Create relationships, manage hierarchies, and write calculations.
- **DAX:** Use *Data Analysis Expressions* for advanced business logic and calculations.

### Phase 3: Data Visualization
- **Report View:** Build interactive pages using various visuals and charts.
- **Note:** Reports typically consist of multiple pages to tell a full story.

### Phase 4: Publishing & Sharing
- **Power BI Service:** Publish reports to the cloud for collaboration.
- **Security & Refresh:** Implement Row-Level Security (RLS) and set up Scheduled Refreshes.

### Phase 5: AI & Copilot
- Explore the latest AI features and Copilot integration within Power BI to gain automated insights.

---

## 🛠 Power Query Tips
- **Load vs. Transform:** 
  - `Load`: Imports data directly into the model.
  - `Transform`: Opens the Power Query Editor for cleansing.
- **Column Management:** 
  - Remove columns via `Home > Choose Columns`. 
  - **Undo:** Remove the step from the *Applied Steps* pane on the right.
- **Custom Columns:** Use `Add Column > Column from Examples` to quickly create new data points.
- **Finalizing:** Always use `Home > Close & Apply` to save your transformations.

---
*Notes based on the Power BI course by Pragmatic Works.*
