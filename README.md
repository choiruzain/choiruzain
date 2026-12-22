# Choiru Za'in

I build data systems, then teach others to build them step by step.

## Energy Insight Lakehouse

Why did electricity in Victoria, Australia, hit $17,500 per MWh on 12 June 2025? One project answers it twice: as a working system, and as a course.

**Data engineering:** [energy-insight-lakehouse-work](https://github.com/choiruzain/energy-insight-lakehouse-work)
A Databricks lakehouse on a year of real market data. Incremental loading with Structured Streaming, a pipeline with 6 quality rules and no rows lost, safe re-runs, a monitored Job, Unity Catalog governance, and tests that gate every automatic deploy. Start at **Evidence at a glance**, then read the [analysis](https://github.com/choiruzain/energy-insight-lakehouse-work/blob/main/analysis/vic-price-spike.md).

**Teaching:** [energy-insight-lakehouse-course](https://github.com/choiruzain/energy-insight-lakehouse-course)
A free 14-day course built from that system. Days 0–7 are written and tested, with screenshots and a check after each step, Mac and Windows, $0, and starter notebooks for learners who want to write the code themselves. See [how it's designed](https://github.com/choiruzain/energy-insight-lakehouse-course/blob/main/docs/teaching-design.md).

**Working with:** Databricks, Delta Lake, PySpark, SQL, Lakeflow pipelines, Unity Catalog, Asset Bundles, GitHub Actions.
**Next:** Azure OpenAI, Azure AI Search and a document assistant with sources (Days 8–10), then Terraform and Data Factory.
