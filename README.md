# Hi, I'm Bolyun Kim 👋

**Data Engineer | Cloud Data Platforms & Pipeline Architecture**

<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img alt="SQL" src="https://img.shields.io/badge/SQL-4169E1?style=flat-square"> <img alt="PySpark" src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"> <img alt="Microsoft Fabric" src="https://img.shields.io/badge/Microsoft%20Fabric-117865?style=flat-square"> <img alt="Databricks" src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white"> <img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=flat-square"> <img alt="Delta Lake" src="https://img.shields.io/badge/Delta%20Lake-00ADD8?style=flat-square">

> I build data pipelines on Microsoft Fabric and Azure Databricks. I focus on reusable pipeline design, data quality, and PySpark performance optimization.
>
> In my recent projects, I used metadata to process files with different schemas and reduced repeated data scans during profiling.

🎓 **Microsoft Certified: Fabric Data Engineer Associate** · DP-700

<a href="https://www.linkedin.com/in/bolyun-kim/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"></a> <a href="https://velog.io/@uuhlynn/posts"><img alt="Technical Blog" src="https://img.shields.io/badge/Technical%20Blog-20C997?style=flat-square&logo=velog&logoColor=white"></a>

## Featured Projects

<table width="100%">
<tr><td width="100%">
<h3><a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/projects/maps-fabric.md">MAPS — Data Migration Pipeline on Microsoft Fabric</a></h3>
<p>2026 · Microsoft Data School · Team Project · 🏆 <strong>Excellence Award</strong></p>
<p>A metadata-driven pipeline that loads files in multiple formats, infers data types, profiles columns, and checks data quality. The platform also provides AI-assisted mapping recommendations.</p>
<p><strong>My Contribution</strong><br>
I designed the pipeline from ingestion to export. I separated raw data from schema metadata and optimized PySpark profiling by reducing repeated scans.</p>
<p><strong>Performance Highlights</strong><br>
In two local tests with 100,000 rows and 120 columns of synthetic data, I reduced profiling runtime by <strong>52–54%</strong>. Spark jobs dropped from <strong>390 to 50</strong>.</p>
<p>
<img alt="Microsoft Fabric" src="https://img.shields.io/badge/Microsoft%20Fabric-117865?style=flat-square">
<img alt="PySpark" src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square">
<img alt="Delta Lake" src="https://img.shields.io/badge/Delta%20Lake-0064B5?style=flat-square">
<img alt="OneLake" src="https://img.shields.io/badge/OneLake-117865?style=flat-square">
<img alt="Medallion Architecture" src="https://img.shields.io/badge/Medallion%20Architecture-64748B?style=flat-square">
</p>
<p><strong><a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/projects/maps-fabric.md">Overview →</a> · <a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/case-studies/maps-fabric/metadata-driven-architecture.md">Architecture →</a> · <a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/case-studies/maps-fabric/pyspark-profiling-optimization.md">Optimization →</a></strong></p>
</td></tr>
</table>

<table width="100%">
<tr><td width="100%">
<h3><a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/projects/maps-databricks.md">MAPS — Data Migration PoC on Azure Databricks</a></h3>
<p>2026 · Microsoft Data School · Team Project · Case Study</p>
<p>A data migration proof of concept (PoC) that combines customer service data from five channels into a common data model using metadata-driven transformations and automated data quality checks.</p>
<p><strong>My Contribution</strong><br>
I configured Azure Data Factory pipelines, implemented column profiling and rule-based validation, and refactored the metadata-driven mapping logic.</p>
<p><strong>Design Evolution</strong><br>
The PoC relied on predefined source schemas. In the next project, I separated schema metadata from raw data so the pipeline could handle different file layouts.</p>
<p>
<img alt="Azure Databricks" src="https://img.shields.io/badge/Azure%20Databricks-FF3621?style=flat-square">
<img alt="Azure Data Factory" src="https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=flat-square">
<img alt="PySpark" src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square">
<img alt="Delta Lake" src="https://img.shields.io/badge/Delta%20Lake-0064B5?style=flat-square">
<img alt="ADLS Gen2" src="https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=flat-square">
</p>
<p><strong><a href="https://github.com/uuhlynn-oss/uuhlynn-oss/blob/main/projects/maps-databricks.md">View Technical Case Study →</a></strong></p>
</td></tr>
</table>

<table width="100%">
<tr><td width="100%">
<h3><a href="https://github.com/uuhlynn-oss/inference_pipeline_az_5dtteam5">Real-Time Transit Congestion Prediction &amp; Decision Support</a></h3>
<p>2026 · Microsoft Data School · Team Project · MVP</p>
<p>An Azure-based system that processes bus and subway data, predicts congestion, and sends alerts. The team also built a decision support tool using retrieval-augmented generation (RAG).</p>
<p><strong>My Contribution</strong><br>
I built a prediction workflow in Azure Functions and integrated six Azure ML endpoint configurations. I limited concurrent requests and handled failures for each prediction job independently.</p>
<p>I also saved prediction results to PostgreSQL and automated subway congestion alerts through Microsoft Teams.</p>
<p>
<img alt="Azure Functions" src="https://img.shields.io/badge/Azure%20Functions-0078D4?style=flat-square">
<img alt="Azure Event Hubs" src="https://img.shields.io/badge/Azure%20Event%20Hubs-0078D4?style=flat-square">
<img alt="Azure Stream Analytics" src="https://img.shields.io/badge/Azure%20Stream%20Analytics-0078D4?style=flat-square">
<img alt="Azure ML" src="https://img.shields.io/badge/Azure%20ML-0078D4?style=flat-square">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square">
</p>
<p><strong><a href="https://github.com/uuhlynn-oss/inference_pipeline_az_5dtteam5">View Implementation &amp; Source Code →</a></strong></p>
</td></tr>
</table>
