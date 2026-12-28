# Hi, I'm Alex

I'm interested in **backend, cloud and data**. In my projects I break things on purpose and publish what happened, including what did not work.

## Projects

### [Resilient platform](https://github.com/alexorrii10/resilient-platform)
A booking API on Kubernetes that keeps working when it loses a Pod, a node or its main database. Eight failures measured from the client's side, three times each. Losing the main database: service back in 45 seconds or less, and **no confirmed booking lost**.

`Kubernetes` `PostgreSQL` `FastAPI` `Argo CD` `Terraform` `Prometheus`

### [Secure platform](https://github.com/alexorrii10/secure-platform)
The same platform, attacked and hardened. Ten known techniques, **each one run with its defence and without it**, to prove that the defence does something. It also lists what it does not detect.

`Kyverno` `Falco` `Cosign` `Trivy` `GitHub Actions`

### [Realtime data pipeline](https://github.com/alexorrii10/realtime-data-pipeline)
Changes in a PostgreSQL database reach the tables behind a dashboard in about 5 minutes, 95 % of them in under 10. Eight failures with over a million rows, and a row-by-row check that ended with **0 differences** after each one. The report also covers the bugs I found in my own tests.

`Debezium` `Kafka` `Apache Iceberg` `Trino` `dbt` `Airflow`

### [What makes a film profitable?](https://github.com/alexorrii10/analisis-rentabilidad-cine)
Analysis of 3,201 films: which patterns separate the ones that recover their budget (in Spanish).

`Python` `pandas` `SQL` `Power BI`

## Tools I have used in these projects

**Languages:** Python, SQL, Bash &nbsp;·&nbsp; **Infrastructure:** Kubernetes, Docker, Terraform, GitHub Actions &nbsp;·&nbsp; **Data:** PostgreSQL, Kafka, dbt, Airflow, pandas, Power BI
