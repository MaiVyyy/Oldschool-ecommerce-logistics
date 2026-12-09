# OldSchool | E-commerce Logistics & Inventory Decision Support

<p align="center">
  <strong>A practical e-commerce logistics project focused on order fulfillment, warehouse operations, inventory management, and demand-based replenishment.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-E--commerce%20Logistics-2563EB" />
  <img src="https://img.shields.io/badge/Platform-Haravan-16A34A" />
  <img src="https://img.shields.io/badge/Delivery-GHN-F97316" />
  <img src="https://img.shields.io/badge/Focus-Inventory%20Analytics-7C3AED" />
</p>

---

## 1. Project Overview

**OldSchool** is a practical e-commerce logistics project based on a simulated B2C online fashion store. The project focuses on organizing and managing outbound logistics operations, from receiving customer orders to warehouse processing, delivery coordination, returns, and inventory control.

The operational workflow was implemented using **Haravan** as the e-commerce management platform and **Giao Hàng Nhanh (GHN)** as the delivery partner.

In addition to operational implementation, the project develops an inventory decision-support model using demand forecasting, ABC-XYZ classification, Safety Stock, and Reorder Point to support inventory planning at the SKU level.

### Project Scope

- Set up an online fashion storefront and product catalog.
- Manage product variants, SKUs, and warehouse inventory.
- Execute order fulfillment and shipment processing.
- Configure and practice delivery operations with GHN.
- Handle order cancellations, returns, and exchanges.
- Analyze operational reports and inventory performance.
- Develop a demand-based inventory planning model.

> **Project nature:** This is an academic applied project. Operational activities were practiced on the Haravan platform, while the extended inventory-demand dataset used for forecasting and inventory analysis contains simulated data.

---

## 2. Business Context & Objectives

### Business Context

OldSchool is designed as an online women's fashion store selling products with different colors, sizes, and product variants.

In fashion e-commerce, inventory management is challenging because each product may contain multiple SKUs. Poor inventory allocation can lead to stockouts, excess inventory, delayed fulfillment, and additional costs from returns or exchanges.

The project addresses these challenges through two connected components:

| Component | Main focus |
|---|---|
| E-commerce Operations | Order processing, warehouse management, delivery coordination, and reverse logistics |
| Inventory Analytics | Demand forecasting, SKU classification, safety stock, and replenishment planning |

### Business Objectives

1. Establish a structured e-commerce order fulfillment process.
2. Improve inventory visibility across multiple warehouse locations.
3. Standardize order processing and shipment handoff.
4. Manage exceptions such as cancellations, failed deliveries, returns, and exchanges.
5. Use demand analysis to support inventory replenishment decisions.

---

## 3. Solution Architecture

The project consists of two connected layers:

- **Operational Layer:** Haravan manages storefront activities, products, customers, orders, and inventory. GHN supports shipment creation and delivery tracking.
- **Analytical Layer:** Historical and simulated SKU-level demand data are used to forecast demand, classify products, and calculate inventory control parameters.

```mermaid
flowchart TD
    A[Customer] --> B[OldSchool Online Store]
    B --> C[Haravan Platform]

    C --> D[Order Management]
    C --> E[Product & SKU Management]
    C --> F[Warehouse & Inventory Management]

    D --> G[Order Verification]
    G --> H[Inventory Allocation]
    H --> I[Picking & Packing]
    I --> J[GHN Delivery Service]

    J --> K[Shipment Tracking]
    K --> L[Order Completion]

    L --> M[Returns & Exchanges]
    M --> F

    E --> N[SKU-Level Data]
    F --> N

    N --> O[Demand Dataset]
    O --> P[Demand Forecasting]
    P --> Q[ABC-XYZ Classification]
    Q --> R[Safety Stock & Reorder Point]
    R --> S[Inventory Decision Support]
```

**Figure 1.** OldSchool operational and analytical architecture.

---

## 4. Technology & Tools

| Tool / Platform | Application |
|---|---|
| Haravan | E-commerce storefront, product, order, customer, and inventory management |
| GHN | Shipment creation, delivery coordination, and tracking |
| Python | Data processing and inventory analytics |
| Time Series Analysis | Monthly SKU demand forecasting |
| SARIMA | Seasonal demand forecasting |
| Seasonal Naive | Benchmark forecasting method |
| ABC-XYZ Analysis | SKU classification by revenue contribution and demand variability |
| Safety Stock & ROP | Inventory replenishment decision support |

---

## 5. E-commerce Order Fulfillment

### 5.1. End-to-End Fulfillment Workflow

The operational workflow follows the order fulfillment process from customer order placement to final delivery and post-delivery handling.

```mermaid
flowchart TD
    A[Customer Places Order] --> B[Receive Order in Haravan]
    B --> C[Verify Order Information]
    C --> D{Order Valid?}

    D -->|No| E[Contact Customer / Cancel Order]
    D -->|Yes| F[Check SKU Availability]

    F --> G{Stock Available?}
    G -->|No| H[Notify Customer / Backorder Handling]
    G -->|Yes| I[Allocate Inventory]

    I --> J[Picking]
    J --> K[Packing & Shipment Preparation]
    K --> L[Create Shipment with GHN]
    L --> M[Handover to Carrier]
    M --> N[Track Shipment Status]

    N --> O{Delivery Result}
    O -->|Successful| P[Complete Order]
    O -->|Failed| Q[Handle Delivery Exception]

    P --> R{Return / Exchange?}
    R -->|Yes| S[Reverse Logistics]
    R -->|No| T[Close Order]

    S --> U[Inspect Returned Items]
    U --> V[Update Inventory]
```

### 5.2. Fulfillment Activities

| Stage | Key activities | System / Responsible party |
|---|---|---|
| Order receiving | Receive website orders or create orders manually | Haravan / Customer Service |
| Order verification | Check customer details, products, quantities, address, and payment method | Order Processing |
| Inventory allocation | Verify SKU availability and select fulfillment warehouse | Haravan / Warehouse |
| Picking | Retrieve the correct SKU and quantity | Warehouse |
| Packing | Check products and prepare parcels | Warehouse |
| Shipment creation | Create delivery information and shipment documents | Haravan / GHN |
| Delivery tracking | Monitor shipment status and delivery progress | GHN |
| Order completion | Confirm delivery and reconcile shipment information | Operations |
| Reverse logistics | Process returns, exchanges, and inventory updates | Customer Service / Warehouse |

**Operational evidence to insert:**

![OldSchool order fulfillment workflow](docs/images/01-order-fulfillment-workflow.png)

*Figure 2. Order fulfillment workflow implemented for OldSchool.*

---

## 6. Storefront, Product & SKU Management

### 6.1. Storefront Setup

The OldSchool storefront was configured on Haravan to support online product display and customer ordering.

The setup included:

- Store information and storefront configuration.
- Homepage and product catalog presentation.
- Product information and product images.
- Customer information management.
- Online order reception.

![OldSchool storefront](docs/images/02-oldschool-storefront.png)

*Figure 3. OldSchool online storefront configured on Haravan.*

### 6.2. Product Catalog & SKU Management

The initial practice catalog consisted of:

| Metric | Result |
|---|---:|
| Products | 5 |
| SKUs / Variants | 17 |
| Initial inventory | 205 units |

Each product variant was assigned a SKU to support inventory tracking and order fulfillment at a more granular level.

Product attributes included:

- Product name and category.
- Color and size.
- SKU code.
- Selling price.
- Available inventory quantity.

![Haravan product and SKU management](docs/images/03-product-sku-management.png)

*Figure 4. Product variants and SKU-level inventory management in Haravan.*

---

## 7. Warehouse & Inventory Operations

### 7.1. Warehouse Configuration

The project configured multiple warehouse locations in Haravan to practice inventory allocation and internal stock transfers.

Warehouse operations included:

- Initial inventory setup.
- Inventory monitoring by SKU and warehouse.
- Purchase order creation and receiving.
- Stocktaking and inventory adjustments.
- Internal warehouse transfers.
- Inventory updates after cancellations and returns.

![Haravan warehouse configuration](docs/images/04-warehouse-configuration.png)

*Figure 5. Warehouse configuration and inventory management in Haravan.*

### 7.2. Internal Stock Transfer

An internal stock transfer was practiced using SKU `AK02-1-F`.

| Warehouse | Before transfer | After transfer |
|---|---:|---:|
| Main Warehouse | 15 | 10 |
| Secondary Warehouse | 0 | 5 |
| **Total** | **15** | **15** |

The transfer demonstrates how inventory can be redistributed between warehouse locations while maintaining the same total stock quantity.

![Inventory transfer evidence](docs/images/05-inventory-transfer.png)

*Figure 6. Internal transfer of SKU AK02-1-F between OldSchool warehouses.*

### 7.3. Inventory Control Activities

| Activity | Purpose |
|---|---|
| Stock monitoring | Track inventory availability by SKU |
| Stocktaking | Compare recorded inventory with actual quantities |
| Stock adjustment | Correct inventory discrepancies |
| Purchase order receiving | Update stock after supplier deliveries |
| Internal transfer | Reallocate inventory between warehouses |
| Cancellation handling | Release inventory reserved for cancelled orders |
| Return processing | Inspect returned products and update stock |

---

## 8. Delivery Coordination & Reverse Logistics

### 8.1. Haravan – GHN Delivery Workflow

The project practiced the connection and shipment workflow between Haravan and GHN.

The process included:

1. Configure delivery-related information.
2. Link the warehouse with the delivery service.
3. Select an appropriate shipping service.
4. Create a shipment for an order.
5. Reconcile shipment information, fees, and parcel details.
6. Track the shipment on the GHN system.
7. Record the delivery result.

![GHN shipment management](docs/images/06-ghn-shipment-tracking.png)

*Figure 7. Shipment creation and delivery tracking through GHN.*

> The project demonstrates the configured delivery workflow and practical shipment operations. It does not claim a fully automated, production-grade API integration between Haravan and GHN.

### 8.2. Exception Handling

The project also practiced common post-order scenarios:

| Scenario | Operational response |
|---|---|
| Order cancellation | Cancel the order and release reserved inventory |
| Failed delivery | Review shipment status and coordinate further handling |
| Product return | Record the return, inspect the item, and update inventory |
| Product exchange | Process the replacement order and update stock |
| Refund | Record the applicable return and refund transaction |

![Return and exchange operations](docs/images/07-return-exchange.png)

*Figure 8. Return and exchange operations practiced in Haravan.*

---

## 9. Operational Reporting

Haravan reports were used to review order activity, net sales, sales channels, and returned order value.

### 9.1. Operational Snapshot

The recorded reporting period was **November 7–13, 2026**.

| Metric | Recorded result |
|---|---:|
| Orders | 5 |
| Net sales | VND 835,000 |
| Draft channel revenue share | 59.28% |
| Web channel revenue share | 40.72% |
| Recorded return value | VND 330,000 |

![Haravan operational dashboard](docs/images/08-haravan-dashboard.png)

*Figure 9. Haravan dashboard showing order volume, net sales, and return value.*

### 9.2. Interpretation

The dashboard demonstrates that the system recorded transactions from both manually created orders and website orders.

However, the number of orders was limited and the transactions were primarily generated for practical exercises. Therefore, these figures should be interpreted as operational practice results rather than evidence of actual market demand or commercial performance.

---

## 10. Inventory Decision-Support Model

Beyond operational implementation, the project developed an analytical model to support SKU-level inventory planning.

The model combines three main stages:

1. Demand forecasting.
2. ABC-XYZ classification.
3. Safety Stock and Reorder Point calculation.

### 10.1. Dataset Construction

The inventory-demand dataset was developed for 100 SKUs over the period from **November 1, 2023 to October 31, 2026**.

| Dataset characteristic | Value |
|---|---:|
| Number of SKUs | 100 |
| Historical period | 1,096 days |
| Daily SKU observations | 109,600 |
| SKUs based on Haravan products | 25 |
| Simulated extended SKUs | 75 |

Demand was generated using a combination of:

- Baseline demand.
- Seasonal patterns.
- Trend components.
- Random variation.

The dataset was validated for missing values, duplicate records, non-negative integer demand, revenue consistency, and daily-to-monthly aggregation.

> **Data limitation:** The extended demand dataset is simulated. It should not be interpreted as 3 years of actual OldSchool sales transactions.

### 10.2. Demand Forecasting

SARIMA was evaluated as a seasonal time-series forecasting method.

The forecasting experiment used:

- 36 months of monthly demand data.
- A seasonal cycle of 12 months.
- 9 candidate SARIMA configurations.
- A chronological holdout strategy with 30 training months and 6 testing months.
- A 12-month forecast horizon from November 2026 to October 2027.

The SARIMA model was compared against a Seasonal Naive benchmark.

#### Forecasting Performance

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| SARIMA | 11.62 | 16.14 | 22.74% |
| Seasonal Naive | 10.81 | 14.66 | 21.16% |

![SKU demand forecast](docs/images/09-sarima-demand-forecast.png)

*Figure 10. Monthly demand forecasts for four illustrative SKUs.*

**Key finding:** Seasonal Naive outperformed SARIMA across all three evaluation metrics in this experiment. This indicates that the more complex SARIMA configurations did not provide better forecasting accuracy for the tested dataset.

The benchmark comparison is important because it prevents selecting a more complex model without measurable improvement.

### 10.3. ABC-XYZ Classification

ABC-XYZ analysis was applied to classify SKUs based on two dimensions:

- **ABC:** Revenue contribution and economic importance.
- **XYZ:** Demand variability and predictability.

#### ABC Classification

| Category | Number of SKUs | Revenue contribution |
|---|---:|---:|
| A | 58 | 80.7% |
| B | 26 | 14.7% |
| C | 16 | 4.6% |
| **Total** | **100** | **100%** |

#### XYZ Classification

| Category | Number of SKUs |
|---|---:|
| X | 33 |
| Y | 33 |
| Z | 34 |
| **Total** | **100** |

#### ABC-XYZ Matrix

| ABC / XYZ | X | Y | Z | Total |
|---|---:|---:|---:|---:|
| A | 22 | 20 | 16 | 58 |
| B | 11 | 8 | 7 | 26 |
| C | 0 | 5 | 11 | 16 |
| **Total** | **33** | **33** | **34** | **100** |

![ABC XYZ classification](docs/images/10-abc-xyz-matrix.png)

*Figure 11. SKU distribution across the ABC-XYZ classification matrix.*

The classification helps distinguish high-revenue products from lower-contribution products and identify SKUs with different levels of demand variability.

### 10.4. Safety Stock & Reorder Point

The final stage translates demand analysis into inventory control parameters.

**Safety Stock (SS)**

Under the fixed lead-time and independent daily demand assumption:

```text
SS_i = z_i × σ(d_i) × √L_i
```

Where:

- `z_i`: Service-level factor for SKU i.
- `σ(d_i)`: Standard deviation of daily demand.
- `L_i`: Replenishment lead time.

**Reorder Point (ROP)**

```text
ROP_i = Average Daily Forecast Demand_i × L_i + SS_i
```

The inventory position should consider:

```text
Inventory Position =
On-hand Inventory
+ Incoming Purchase Orders
- Outstanding Demand
```

![Safety stock and reorder point](docs/images/11-safety-stock-rop.png)

*Figure 12. Relationship between Safety Stock and Reorder Point across ABC-XYZ groups.*

These parameters provide a decision-support basis for determining when inventory replenishment should be considered.

The calculations are planning estimates under stated assumptions. They do not independently determine an optimal order quantity or prove that a target service level has been achieved.

---

## 11. Key Findings & Project Outcomes

### Operational Outcomes

- Established an online fashion storefront using Haravan.
- Configured 5 products, 17 SKUs, and 205 initial inventory units.
- Practiced inventory management across multiple warehouse locations.
- Executed an internal stock transfer while maintaining total inventory.
- Practiced order receiving, verification, picking, packing, and shipment processing.
- Practiced delivery coordination and tracking with GHN.
- Handled cancellations, returns, and exchanges.

### Analytical Outcomes

- Constructed a 100-SKU daily demand dataset with 109,600 SKU-day observations.
- Evaluated SARIMA forecasting against a Seasonal Naive benchmark.
- Applied ABC-XYZ classification to segment inventory.
- Developed Safety Stock and Reorder Point calculations.
- Identified that the Seasonal Naive benchmark performed better than SARIMA in the tested experiment.

### Business Value

The project connects operational logistics activities with analytical inventory planning.

It demonstrates how SKU-level data, demand patterns, revenue contribution, and replenishment lead time can be combined to support inventory management decisions in an e-commerce fashion business.

---

## 12. Limitations & Future Improvements

### Limitations

- The operational exercise contains only 5 recorded orders.
- The available order records are insufficient to validate delivery SLA performance statistically.
- The extended demand dataset is simulated rather than actual historical sales for all 100 SKUs.
- SARIMA did not outperform the Seasonal Naive benchmark in the forecasting experiment.
- Safety Stock and Reorder Point are decision-support estimates based on stated assumptions.
- The project does not establish production-grade automated integration between all operational systems.

### Future Improvements

- Collect a larger volume of real order and shipment data.
- Integrate actual delivery timestamps to measure on-time delivery and fulfillment lead time.
- Automate inventory synchronization between sales channels and warehouse locations.
- Evaluate additional forecasting methods and rolling-origin validation.
- Optimize replenishment quantities by considering ordering costs, holding costs, and supplier constraints.
- Build interactive dashboards for inventory health, stockout risk, and replenishment priorities.
- Introduce automated alerts when inventory position falls below the reorder point.

---

## 13. Repository Structure

The following is a recommended structure for organizing the GitHub repository. Update it to match the files actually uploaded.

```text
OldSchool-Ecommerce-Logistics/
│
├── README.md
│
├── docs/
│   └── images/
│       ├── 01-order-fulfillment-workflow.png
│       ├── 02-oldschool-storefront.png
│       ├── 03-product-sku-management.png
│       ├── 04-warehouse-configuration.png
│       ├── 05-inventory-transfer.png
│       ├── 06-ghn-shipment-tracking.png
│       ├── 07-return-exchange.png
│       ├── 08-haravan-dashboard.png
│       ├── 09-sarima-demand-forecast.png
│       ├── 10-abc-xyz-matrix.png
│       └── 11-safety-stock-rop.png
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   └── inventory_analysis.ipynb
│
├── reports/
│   └── project_report.pdf
│
└── src/
    └── inventory_analysis/
```

Only include folders and files that actually exist in the repository. Do not create empty folders just to match this example.

---

## 14. How to Explore This Project

For a quick review, explore the project in the following order:

1. **Operational workflow:** Understand how OldSchool receives and fulfills customer orders.
2. **Product and inventory management:** Review product variants, SKUs, and warehouse operations.
3. **Delivery and reverse logistics:** Examine shipment processing, delivery tracking, and return handling.
4. **Operational reporting:** Review order and revenue information recorded in Haravan.
5. **Inventory analytics:** Explore demand forecasting, ABC-XYZ classification, and replenishment calculations.

---

## 15. Project Information

**Project:** OldSchool – E-commerce Logistics & Inventory Decision Support  
**Domain:** E-commerce / Outbound Logistics / Inventory Analytics  
**Business model:** B2C Online Fashion Retail  
**Operational platform:** Haravan  
**Delivery partner:** Giao Hàng Nhanh (GHN)  
**Project type:** Academic Applied Project  

---

<p align="center">
  <strong>OldSchool — Connecting E-commerce Operations with Data-Driven Inventory Decisions.</strong>
</p>
