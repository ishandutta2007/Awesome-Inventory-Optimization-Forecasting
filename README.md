![Awesome Inventory Optimization & Forecasting](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=oFollow" /></a>
</p>

# 📦 Awesome-Inventory-Optimization-Forecasting

## 🚀 Top Inventory Optimization & Forecasting Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Demand Forecasting, Safety Stock & EOQ Calculation, Multi-Echelon Inventory Optimization (MEIO), ABC-XYZ Classification & Automated Replenishment*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Inventory Optimization & Forecasting**. These systems analyze historical sales, supplier lead-time variability, seasonality, and promotions—calculating optimal safety stock levels, Economic Order Quantities (EOQ), ABC-XYZ SKU classifications, dead-stock alerts, and automated purchase-order replenishment recommendations across multi-warehouse supply chains.



**Examples** include Sage Inventory Advisor (Netstock), Netstock, StockTrim, EazyStock, Lokad, Inventory Planner (by Sage), Cin7, Katana, Unleashed, and DEAR Systems (Cin7 Core) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for statistical and ML demand forecasting (`StatsForecast`, `Prophet`, `NeuralForecast`, `Darts`, `sktime`, `Chronos`, `TimesFM`), supply-chain inventory simulation and EOQ/MEIO optimization (`Stockpyl`, `supplychainpy`, `Pyomo`, `Google OR-Tools`), and self-hosted ERP/WMS replenishment engines (`Odoo Community + OCA Stock Demand Estimate`, `ERPNext`, `InvenTree`, `OpenBoxes`) — ideal for supply-chain data scientists, inventory planners, operations researchers, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global inventory optimization and demand forecasting software market is estimated at **~$3.5B–$4.5B+** (growing at ~10–12% CAGR) as retailers, manufacturers, and e-commerce brands adopt AI-driven replenishment. The sector is **moderately fragmented** rather than winner-take-all: large ERP ecosystems (Sage, SAP, Oracle, Access Group) coexist alongside specialized mid-market/SMB SaaS platforms and rapidly maturing open-source forecasting stacks.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Sage Inventory Advisor (powered by Netstock)](https://sage.com)** | Cloud inventory optimization solution integrated with Sage ERPs providing ABC SKU classification, dynamic safety stock targets, excess/stock-out alerts, and order recommendations. | ~$150–$300+/user/month (plus implementation fee) | No self-serve free trial; live guided ERP demo only | ~$3.5B (£2.78B) revenue / ~$13.3B (£10.4B) market cap (Sage Group) |
| **[Inventory Planner (by Sage)](https://inventory-planner.com)** | E-commerce and retail demand forecasting tool syncing Shopify, Amazon, and ERP sales history to generate purchasing recommendations and open-to-buy budgets. | ~$119.99/month (Essentials); ~$245–$250/month standard | No self-serve free trial; 30-min personalized demo only | ~$3.5B (£2.78B) revenue / ~$13.3B (£10.4B) market cap (Sage Group) |
| **[Unleashed (Access Group)](https://unleashedsoftware.com)** | Cloud inventory management software offering min/max stock-level alerts, supplier lead-time tracking, landed-cost analytics, and BI demand reporting. | $399/month ($366/mo billed annually) for Core | 14-day free trial (full feature access, no credit card) | ~$1.45B (£1.16B) revenue / ~$11.6B (£9.2B) valuation (Access Group) |
| **[Cin7 (Cin7 Core & Cin7 Omni)](https://cin7.com)** | Connected inventory management and ERP platform offering reorder-point automation, demand forecasting integrations, and multi-warehouse stock balancing. | $349/month (Standard: 5 users, 6,000 orders/yr) | 14-day free trial (Cin7 Core, no permanent free plan) | ~$35M–$40M est. ARR |
| **[DEAR Systems (Cin7 Core)](https://cin7.com)** | Cloud ERP and inventory control platform providing automated reorder calculations, demand-driven purchasing, and multi-location stock optimization. | $349/month (Standard: 5 users, 6,000 orders/yr) | 14-day free trial (no credit card required) | ~$35M–$40M est. ARR (Cin7) |
| **[Netstock](https://netstock.com)** | Predictive supply-chain planning and inventory optimization platform uniting demand forecasting, supplier performance tracking, and multi-echelon replenishment policies. | $900/month (Essentials bundle, billed annually) | No self-serve free trial; scheduled custom ERP demo only | ~$17M–$30M est. ARR |
| **[Katana Cloud Inventory](https://katanamrp.com)** | Real-time manufacturing and inventory platform featuring automated reorder points, raw-material MRP projections, and master production scheduling. | $0/month (Free) / ~$179–$299/month (legacy paid tiers; now custom Advantage) | Free forever up to 30 SKUs; 15-day full-feature trial | ~$1M–$10M+ est. revenue / ~$175M est. valuation |
| **[Lokad](https://lokad.com)** | Quantitative supply-chain optimization platform using probabilistic forecasting and differentiable programming (`Envision`) to optimize inventory, pricing, and production decisions. | ~$2,500–$3,500/month (6-month min. commitment) | No self-serve free trial; read-only demo account upon request | ~$9.5M est. ARR |
| **[EazyStock](https://eazystock.com)** | Cloud inventory optimization suite automating demand forecasting, ABC-XYZ matrix segmentation, multi-location stock redistribution, and dynamic safety stock calculations. | ~$640–$750/month (Professional, billed annually) | No self-serve free trial; tailored demo & ROI walkthrough only | ~$1M–$9.3M est. revenue (Syncron subsidiary) |
| **[StockTrim](https://stocktrim.com)** | AI-driven inventory forecasting and replenishment software calculating lead-time demand, seasonal trends, and automated purchase orders for SMB wholesalers and retailers. | $49–$67/month (direct); $199/month (app stores) | 14-day free trial (unlimited users/SKUs, no credit card) | ~$1.2M est. ARR |



## 🔓 Open-Source GitHub Projects

- **[Odoo (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  LGPL-3.0 open-source ERP and inventory suite with automated replenishment rules, reorder points, multi-warehouse routing, and OCA demand-estimation modules.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  GPL-3.0 full-featured ERP and warehouse management system supporting automated reorder levels, MRP, BOMs, and supplier lead-time tracking.

- **[Google TimesFM (`google-research/timesfm`)](https://github.com/google-research/timesfm)** [![GitHub_Stars](https://img.shields.io/github/stars/google-research/timesfm?style=social&color=white)](https://github.com/google-research/timesfm/stargazers)  
  Apache-2.0 pretrained decoder-only time-series foundation model engineered by Google Research for zero-shot retail, supply-chain, and industrial demand forecasting.

- **[Meta Prophet (`facebook/prophet`)](https://github.com/facebook/prophet)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/prophet?style=social&color=white)](https://github.com/facebook/prophet/stargazers)  
  MIT-licensed additive time-series forecasting procedure handling strong daily/weekly/yearly seasonality, holiday spikes, and missing historical sales data out of the box.

- **[Google OR-Tools (`google/or-tools`)](https://github.com/google/or-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/google/or-tools?style=social&color=white)](https://github.com/google/or-tools/stargazers)  
  Apache-2.0 combinatorial optimization suite solving constrained multi-warehouse inventory allocation, supplier order splitting, and vehicle routing problems.

- **[sktime (`sktime/sktime`)](https://github.com/sktime/sktime)** [![GitHub_Stars](https://img.shields.io/github/stars/sktime/sktime?style=social&color=white)](https://github.com/sktime/sktime/stargazers)  
  BSD-3-Clause scikit-learn-compatible Python framework for hierarchical time-series reconciliation, demand forecasting pipelines, and automated model selection.

- **[Darts (`unit8co/darts`)](https://github.com/unit8co/darts)** [![GitHub_Stars](https://img.shields.io/github/stars/unit8co/darts?style=social&color=white)](https://github.com/unit8co/darts/stargazers)  
  Apache-2.0 unified Python library for time-series forecasting and anomaly detection spanning ARIMA/Exponential Smoothing to LightGBM, TFT, N-BEATS, and probabilistic quantiles.

- **[InvenTree (`inventree/InvenTree`)](https://github.com/inventree/InvenTree)** [![GitHub_Stars](https://img.shields.io/github/stars/inventree/InvenTree?style=social&color=white)](https://github.com/inventree/InvenTree/stargazers)  
  MIT-licensed open-source inventory management system built with Python/Django for parts tracking, low-stock alerts, BOMs, and purchase-order replenishment.

- **[Amazon Chronos (`amazon-science/chronos-forecasting`)](https://github.com/amazon-science/chronos-forecasting)** [![GitHub_Stars](https://img.shields.io/github/stars/amazon-science/chronos-forecasting?style=social&color=white)](https://github.com/amazon-science/chronos-forecasting/stargazers)  
  Apache-2.0 family of pretrained time-series foundation models delivering zero-shot probabilistic demand forecasts across diverse SKU histories without custom feature engineering.

- **[GluonTS (`awslabs/gluonts`)](https://github.com/awslabs/gluonts)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/gluonts?style=social&color=white)](https://github.com/awslabs/gluonts/stargazers)  
  Apache-2.0 probabilistic time-series modeling toolkit built by AWS Labs featuring DeepAR, MQ-CNN, and Transformer-based demand forecasting architectures.

- **[Nixtla StatsForecast (`Nixtla/statsforecast`)](https://github.com/Nixtla/statsforecast)** [![GitHub_Stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=social&color=white)](https://github.com/Nixtla/statsforecast/stargazers)  
  Apache-2.0 blazingly fast statistical forecasting library implementing AutoARIMA, AutoETS, Croston/ADIDA/IMAPA (intermittent demand), and Theta models at million-SKU scale.

- **[Nixtla NeuralForecast (`Nixtla/neuralforecast`)](https://github.com/Nixtla/neuralforecast)** [![GitHub_Stars](https://img.shields.io/github/stars/Nixtla/neuralforecast?style=social&color=white)](https://github.com/Nixtla/neuralforecast/stargazers)  
  Apache-2.0 scalable deep-learning forecasting suite featuring PatchTST, N-HiTS, TFT, and DeepAR models tailored for multi-SKU retail and supply-chain demand prediction.

- **[Pyomo (`Pyomo/pyomo`)](https://github.com/Pyomo/pyomo)** [![GitHub_Stars](https://img.shields.io/github/stars/Pyomo/pyomo?style=social&color=white)](https://github.com/Pyomo/pyomo/stargazers)  
  BSD-3-Clause Python algebraic modeling language for formulating and solving large-scale stochastic inventory optimization and supply-chain network design problems.

- **[OpenBoxes (`openboxes/openboxes`)](https://github.com/openboxes/openboxes)** [![GitHub_Stars](https://img.shields.io/github/stars/openboxes/openboxes?style=social&color=white)](https://github.com/openboxes/openboxes/stargazers)  
  EPL-1.0 open-source supply chain and inventory management system designed for healthcare and humanitarian logistics with lot/expiry tracking and stock-out forecasting.

- **[supplychainpy (`KevinFasusi/supplychainpy`)](https://github.com/KevinFasusi/supplychainpy)** [![GitHub_Stars](https://img.shields.io/github/stars/KevinFasusi/supplychainpy?style=social&color=white)](https://github.com/KevinFasusi/supplychainpy/stargazers)  
  BSD-3-Clause Python library for supply-chain analysis, ABC-XYZ inventory classification, safety stock calculations, EOQ, and Monte Carlo demand simulation.

- **[Stockpyl (`LarrySnyder/stockpyl`)](https://github.com/LarrySnyder/stockpyl)** [![GitHub_Stars](https://img.shields.io/github/stars/LarrySnyder/stockpyl?style=social&color=white)](https://github.com/LarrySnyder/stockpyl/stargazers)  
  GPL-3.0 Python library and discrete-event simulator dedicated to classic and Multi-Echelon Inventory Optimization (MEIO), EOQ, newsvendor, `(r, Q)`, and base-stock policies.

### 🛠️ Additional Strong Open-Source Options



- **[LightGBM (`microsoft/LightGBM`)](https://github.com)** for gradient-boosted tabular demand forecasting incorporating price elasticity, promotions, weather, and calendar features.

- **[SimPy (`simpy/simpy`)](https://gitlab.com)** for process-based discrete-event simulation modeling multi-echelon warehouse queues, lead-time stochasticity, and service-level fill rates.

- **[SciPy Optimize & PuLP (`coin-or/pulp`)](https://github.com)** for lightweight linear/integer programming solvers optimizing safety-stock budgets under warehouse space and capital constraints.

- **[Apache Superset (`apache/superset`)](https://github.com)** and **[Metabase (`metabase/metabase`)](https://github.com)** for building interactive ABC-XYZ inventory matrices, dead-stock aging reports, and forecast-vs-actual dashboards.

- **[Kestra (`kestra-io/kestra`)](https://github.com)** and **[Prefect (`PrefectHQ/prefect`)](https://github.com)** for orchestrating nightly SKU demand forecasting runs and pushing purchase-order proposals back into ERPNext, Odoo, or InvenTree.


## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Inventory-Optimization-Forecasting&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Inventory-Optimization-Forecasting&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Inventory-Optimization-Forecasting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Inventory-Optimization-Forecasting&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Inventory-Optimization-Forecasting**! 🙏 If you found this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your supply-chain, data-science, and engineering peers

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Inventory-Optimization-Forecasting&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Inventory-Optimization-Forecasting_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Inventory-Optimization-Forecasting_growth.svg">
  </picture>
</a>
