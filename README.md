![Awesome Enterprise Data Visualization](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Visualization/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Data Visualization

> **Curated List of Enterprise Business Intelligence (BI) Platforms, SaaS Analytics Tools & Open-Source Data Visualization Libraries**  
> *Interactive BI Dashboards • High-Performance WebGL/Canvas Charting • Geospatial & Graph Visualization • Reactive Python/JS Data Apps • Declarative Grammar of Graphics*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Data Visualization** and **Business Intelligence**. These tools transform multi-dimensional warehouse, lakehouse, and real-time streaming datasets into interactive executive dashboards, WebGL-accelerated maps and scatterplots, Grammar-of-Graphics specifications, reactive Python/JavaScript analytical apps, and white-label embedded analytics.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The standalone **Enterprise Data Visualization** market is estimated at **~$11.6 billion in 2026** (within a broader global **Business Intelligence** market of **~$37B–$41B**), growing at an ~8%–11.5% CAGR driven by cloud lakehouse adoption and AI-assisted analytics. The sector is **moderately concentrated** at the enterprise BI tier—where Microsoft Power BI, Salesforce Tableau, and Google Looker command major share—while remaining **fragmented** across specialized cloud-native, embedded, WebGL geospatial, and open-source developer niches.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power BI (Microsoft Fabric)](https://microsoft.com)** | Ubiquitous enterprise reporting and visualization suite featuring custom visuals marketplace, DAX semantic modeling, paginated reports, and deep Microsoft 365 integration. | $14/user/month (Power BI Pro, billed annually) | Free tier (Fabric Free): Local authoring in Power BI Desktop & personal workspace; cannot share/publish to collaborative workspaces | ~$3.1T+ market cap / ~$245B+ annual revenue (Microsoft) |
| **[Google Looker & Looker Studio](https://google.com)** | Enterprise BI and embedded visualization platform backed by LookML semantic models for consistent KPI charts, drill-downs, and white-label customer portals. | $9/user/project/month (Looker Studio Pro; Looker core is enterprise-quoted) | Free forever (Looker Studio): Unlimited reports & Google connectors; 1 scheduled delivery/day/report; individual asset ownership only | ~$2.1T+ market cap / ~$350B+ annual revenue (Google / Alphabet) |
| **[Palantir Foundry Charts (Contour, Quiver & Slate)](https://palantir.com)** | Enterprise visual analytics suite built atop Palantir's Ontology supporting point-and-click cohort charts, time-series signal visualizations, and custom operational dashboards with row-level security. | Enterprise contracts (pilot/discovery packages via public frameworks like UK G-Cloud) | No public free tier; time-bound sales-led pilots/PoCs (typically 1–3 months) with scoped data connectors & user seats | ~$423B market cap / ~$4.5B FY25 revenue (Palantir) |
| **[Tableau (Salesforce)](https://tableau.com)** | Industry-benchmark visual analytics platform powered by the VizQL engine enabling drag-and-drop visual exploration, interactive storyboards, and enterprise dashboard governance. | $15/user/month (Viewer), $42/user/month (Explorer), $75/user/month (Creator) | 14-day free trial (full Creator access, no credit card); Tableau Public is free forever but all workbooks/data are public | ~$300B+ market cap / ~$38B+ annual revenue (Salesforce) |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud-native visual analytics and spreadsheet platform compiling live formulas and interactive charts directly into SQL queries against Snowflake, Databricks, and BigQuery. | ~$300/month baseline est. (sales-led role licenses + usage credits) | 7-day free trial with core features, sample data connection, or bring-your-own cloud data warehouse | ~$3B valuation / ~$200M ARR |
| **[Mode (by ThoughtSpot)](https://mode.com)** | Collaborative BI platform uniting a cloud SQL editor, integrated Python/R notebooks, and interactive visual charts for modern data science and analytics teams. | $25/user/month (ThoughtSpot Essentials, billed annually) | 14-day free trial (Essentials/Pro, no credit card); Essentials capped at 25M rows & 5–50 users | ~$1.1B–$4.2B valuation / ~$190M–$200M+ ARR (ThoughtSpot) |
| **[Plotly Dash Enterprise](https://plotly.com)** | Commercial enterprise platform for scaling open-source Python Dash analytical web applications with Kubernetes deployment, snapshot engine, and SSO/RBAC security. | $7/month (Plotly Cloud Pro); Dash Enterprise via enterprise quote | 30-day free trial for Dash Enterprise (full multi-developer evaluation); Plotly Cloud Free tier ($0/mo) with trial AI credits | ~$134M–$188M est. valuation / ~$18M–$27M est. ARR |
| **[Observable (Observable Framework & Cloud)](https://observablehq.com)** | Collaborative data visualization and static data-app platform created by the authors of D3.js and Observable Plot for interactive JavaScript visual storytelling. | $22/month (Pro, billed annually) or $40/editor/month (Team) | Free forever personal tier: Unlimited notebooks, 1 GB/mo file attachments, 50 min/mo compute, watermarked embeds | ~$142M valuation (Series B) / ~$7.1M est. ARR |
| **[Metabase Cloud](https://metabase.com)** | Managed cloud deployment of the popular open-source BI tool offering zero-ops hosting, embedded analytics SDKs, interactive drill-throughs, and scheduled Slack/email dashboards. | $100/month (Starter Cloud, includes 5 users; +$6/user/mo) | 14-day free trial (Starter & Pro Cloud); self-hosted Open Source edition is free forever with unlimited users | ~$51M–$53M VC funding / ~$13M–$15.8M est. ARR |
| **[Highcharts](https://highcharts.com)** | Enterprise-grade interactive JavaScript charting suite (Highcharts, Highcharts Stock, Maps, Gantt) renowned for accessibility compliance, export servers, and financial time-series charts. | ~$400–$550/developer seat (Internal license, perpetual w/ 1 yr support) | Free forever for non-commercial use (personal, school, non-profit, open-source); commercial/internal business use requires paid license | ~$6.5M–$10M est. annual revenue (Highsoft AS) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.

- **[D3.js (`d3/d3`)](https://github.com/d3/d3)** [![GitHub_Stars](https://img.shields.io/github/stars/d3/d3?style=social&color=white)](https://github.com/d3/d3/stargazers)  
  Foundational, low-level open-source JavaScript library for binding arbitrary data to the DOM/SVG/Canvas—the gold standard for bespoke, publication-grade interactive visualizations.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source real-time visualization and operational dashboarding platform supporting 150+ time-series, SQL, and streaming data sources with dynamic alerting.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Flagship enterprise-ready open-source Business Intelligence and data visualization platform featuring 40+ interactive chart types, SQL Lab, a lightweight semantic layer, and granular RBAC.

- **[Apache ECharts (`apache/echarts`)](https://github.com/apache/echarts)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers)  
  Powerful, feature-rich open-source JavaScript visualization library offering Canvas and SVG rendering, rich 2D/3D charts, geographic maps, visualMap brushes, and mobile responsiveness.

- **[Chart.js (`chartjs/Chart.js`)](https://github.com/chartjs/Chart.js)** [![GitHub_Stars](https://img.shields.io/github/stars/chartjs/Chart.js?style=social&color=white)](https://github.com/chartjs/Chart.js/stargazers)  
  Simple, clean, lightweight open-source HTML5 Canvas charting library ideal for responsive web dashboards, line/bar/radar charts, and fast bundle sizes.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source BI and self-service visualization suite enabling business users to explore tables visually, build interactive dashboards, and embed charts without SQL.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Popular open-source Python framework turning data scripts, Altair/Plotly charts, and Pandas/DuckDB queries into interactive shareable web applications in minutes.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Open-source SQL query and dashboarding tool enabling teams to query data sources, build visualizations, and share scheduled dashboards.

- **[Recharts (`recharts/recharts`)](https://github.com/recharts/recharts)** [![GitHub_Stars](https://img.shields.io/github/stars/recharts/recharts?style=social&color=white)](https://github.com/recharts/recharts/stargazers)  
  Composable, declarative React charting library built on D3 primitives for responsive SVG charts in React applications.

- **[Dash (`plotly/dash`)](https://github.com/plotly/dash)** [![GitHub_Stars](https://img.shields.io/github/stars/plotly/dash?style=social&color=white)](https://github.com/plotly/dash/stargazers)  
  Reactive Python web framework for building analytical data apps and interactive dashboards without writing JavaScript.

- **[Marimo (`marimo-team/marimo`)](https://github.com/marimo-team/marimo)** [![GitHub_Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Modern, reactive open-source Python notebook storing code as clean `.py` files with interactive UI sliders, reactive charts, and one-command web app deployment.

- **[Visx (`airbnb/visx`)](https://github.com/airbnb/visx)** [![GitHub_Stars](https://img.shields.io/github/stars/airbnb/visx?style=social&color=white)](https://github.com/airbnb/visx/stargazers)  
  Modular collection of expressive, low-level React visualization primitives from Airbnb combining D3 math with React DOM rendering.

- **[Bokeh (`bokeh/bokeh`)](https://github.com/bokeh/bokeh)** [![GitHub_Stars](https://img.shields.io/github/stars/bokeh/bokeh?style=social&color=white)](https://github.com/bokeh/bokeh/stargazers)  
  Interactive Python visualization library targeting modern web browsers for streaming, linked-brushing, and large-dataset dashboards.

- **[Plotly.js (`plotly/plotly.js`)](https://github.com/plotly/plotly.js)** [![GitHub_Stars](https://img.shields.io/github/stars/plotly/plotly.js?style=social&color=white)](https://github.com/plotly/plotly.js/stargazers)  
  High-level, declarative open-source JavaScript graphing library supporting 40+ chart types including 3D, statistical, and WebGL-accelerated plots.

- **[deck.gl (`visgl/deck.gl`)](https://github.com/visgl/deck.gl)** [![GitHub_Stars](https://img.shields.io/github/stars/visgl/deck.gl?style=social&color=white)](https://github.com/visgl/deck.gl/stargazers)  
  GPU-powered, WebGL2/WebGPU open-source visual exploratory framework engineered for rendering millions of geospatial points, arcs, 3D buildings, and heatmaps at 60fps.

- **[Nivo (`plouc/nivo`)](https://github.com/plouc/nivo)** [![GitHub_Stars](https://img.shields.io/github/stars/plouc/nivo?style=social&color=white)](https://github.com/plouc/nivo/stargazers)  
  Rich set of dataviz components for React built on D3, offering SVG, HTML, and Canvas rendering modes with server-side rendering support.

- **[Kepler.gl (`keplergl/kepler.gl`)](https://github.com/keplergl/kepler.gl)** [![GitHub_Stars](https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white)](https://github.com/keplergl/kepler.gl/stargazers)  
  Powerful open-source web application built on `deck.gl` for visual exploration of large-scale geospatial datasets, trip trajectories, and hexbin aggregations in the browser.

- **[Perspective (`finos/perspective`)](https://github.com/finos/perspective)** [![GitHub_Stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers)  
  High-performance open-source streaming data visualization and WebAssembly pivot-table/chart engine built in C++ and Rust for real-time financial grids and analytics.

- **[uPlot (`leeoniya/uPlot`)](https://github.com/leeoniya/uPlot)** [![GitHub_Stars](https://img.shields.io/github/stars/leeoniya/uPlot?style=social&color=white)](https://github.com/leeoniya/uPlot/stargazers)  
  Ultra-fast, tiny (~45KB) open-source Canvas 2D time-series and XY plotter capable of rendering 100,000+ streaming data points in under 25 milliseconds with minimal RAM.

- **[Vega-Altair (`vega/altair`)](https://github.com/vega/altair)** [![GitHub_Stars](https://img.shields.io/github/stars/vega/altair?style=social&color=white)](https://github.com/vega/altair/stargazers)  
  Declarative statistical visualization library for Python built on Vega-Lite enabling concise, composable Grammar-of-Graphics charts in Jupyter and Marimo.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-first open-source Business Intelligence framework turning Markdown and SQL queries into fast, reactive, publication-quality web reports and dashboards in Git.

- **[Apache Zeppelin (`apache/zeppelin`)](https://github.com/apache/zeppelin)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/zeppelin?style=social&color=white)](https://github.com/apache/zeppelin/stargazers)  
  Web-based notebook enabling data-driven, interactive data analytics and collaborative documents with SQL, Scala, Python, and Spark.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—automatically generating interactive charts and self-service dashboards from governed `dbt` metrics.

- **[Panel (`holoviz/panel`)](https://github.com/holoviz/panel)** [![GitHub_Stars](https://img.shields.io/github/stars/holoviz/panel?style=social&color=white)](https://github.com/holoviz/panel/stargazers)  
  Open-source Python library from HoloViz for building custom interactive web apps and dashboards from notebooks using Bokeh, Plotly, Matplotlib, or Vega.

- **[Vega-Lite (`vega/vega-lite`)](https://github.com/vega/vega-lite)** [![GitHub_Stars](https://img.shields.io/github/stars/vega/vega-lite?style=social&color=white)](https://github.com/vega/vega-lite/stargazers)  
  Declarative open-source visualization grammar expressing interactive charts, multi-view selections, and statistical graphics as portable JSON specifications.

- **[Observable Plot (`observablehq/plot`)](https://github.com/observablehq/plot)** [![GitHub_Stars](https://img.shields.io/github/stars/observablehq/plot?style=social&color=white)](https://github.com/observablehq/plot/stargazers)  
  Concise, expressive open-source JavaScript visualization library built on D3 implementing a layered Grammar of Graphics for rapid exploratory data analysis.

- **[Tremor (`tremorlabs/tremor`)](https://github.com/tremorlabs/tremor)** [![GitHub_Stars](https://img.shields.io/github/stars/tremorlabs/tremor?style=social&color=white)](https://github.com/tremorlabs/tremor/stargazers)  
  Open-source React components and Tailwind CSS primitives purpose-built for crafting clean, modern SaaS analytics dashboards.

- **[Graphic Walker (`Kanaries/graphic-walker`)](https://github.com/Kanaries/graphic-walker)** [![GitHub_Stars](https://img.shields.io/github/stars/Kanaries/graphic-walker?style=social&color=white)](https://github.com/Kanaries/graphic-walker/stargazers)  
  Embeddable open-source visual analytics component offering a Tableau-like drag-and-drop shelf interface for exploratory data visualization inside web apps and notebooks.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Visualization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Visualization&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Data Visualization**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own stack reference
- 📢 **Share** it with your data engineering, BI, and analytics teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates

---

## ⚖️ Disclaimer

Pricing, free-tier limits, and company valuations/revenues are based on publicly available information as of December 2026 and are subject to change. Always verify current terms directly with the respective vendor.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Visualization&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Data-Visualization_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Data-Visualization_growth.svg">
  </picture>
</a>
