---
layout: global
title: Third-Party Projects
type: "page"
navigation:
  weight: 5
  show: true
---

This page tracks external software projects that supplement Apache Spark and add to its ecosystem.

## Popular libraries with PySpark integrations

- [great-expectations](https://github.com/fivetran/great_expectations) - Always know what to expect from your data
- [Apache Airflow](https://github.com/apache/airflow) - A platform to programmatically author, schedule, and monitor workflows
- [xgboost](https://github.com/dmlc/xgboost) - Scalable, portable and distributed gradient boosting
- [shap](https://github.com/shap/shap) - A game theoretic approach to explain the output of any machine learning model
- [python-deequ](https://github.com/awslabs/python-deequ) - Measures data quality in large datasets
- [datahub](https://github.com/datahub-project/datahub) - Metadata platform for the modern data stack
- [dbt-spark](https://github.com/dbt-labs/dbt-adapters/tree/main/dbt-spark) - Enables dbt to work with Apache Spark
- [Apache Hamilton](https://github.com/apache/hamilton) - Enables one to declaratively describe PySpark transformations that helps keep code testable, modular, and logically visualizable.
- [ScaleDP](https://stabrise.com/scaledp/) - An Open-Source Library for Processing Documents using AI/ML in Apache Spark.

## Connectors

- [spark-redshift](https://github.com/spark-redshift-community/spark-redshift) - Performant Redshift data source for Apache Spark
- [azure-cosmos-spark](https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/cosmos) - Apache Spark Connector for Azure Cosmos DB
- [azure-kusto-spark](https://github.com/Azure/azure-kusto-spark) - Apache Spark connector for Azure Kusto
- [mongo-spark](https://github.com/mongodb/mongo-spark) - The MongoDB Spark connector
- [couchbase-spark-connector](https://github.com/couchbase/couchbase-spark-connector) - The Official Couchbase Spark connector
- [Apache Cassandra Spark Connector](https://github.com/apache/cassandra-spark-connector) - Apache Spark to Apache Cassandra connector
- [elasticsearch-hadoop](https://github.com/elastic/elasticsearch-hadoop) - Elasticsearch real-time search and analytics natively integrated with Spark
- [neo4j-spark-connector](https://github.com/neo4j/neo4j-spark-connector) - Neo4j Connector for Apache Spark
- [starrocks-connector-for-apache-spark](https://github.com/StarRocks/starrocks-connector-for-apache-spark) - StarRocks Apache Spark connector
- [spark-pdf](https://stabrise.com/spark-pdf/) - PDF Datasource for Apache Spark
- [spark-connector-oceanbase](https://github.com/oceanbase/spark-connector-oceanbase) - Apache Spark Connectors for OceanBase
- [lance-spark](https://github.com/lance-format/lance-spark) - Apache Spark connector for Lance datasets
- [spark-clickhouse-connector](https://github.com/ClickHouse/spark-clickhouse-connector) - Apache Spark connector for ClickHouse
- [adbc-driver-spark](https://adbc-drivers.org/drivers/spark/) - ADBC driver for Apache Spark

## Open table formats

- [Delta Lake](https://delta.io) - Storage layer that provides ACID transactions and scalable metadata handling for Apache Spark workloads
- [Apache Hudi](https://github.com/apache/hudi) - Upserts, Deletes And Incremental Processing on Big Data
- [Apache Iceberg](https://github.com/apache/iceberg) - Open table format for analytic datasets
- [Lance](https://github.com/lance-format/lance) - Modern columnar data format for ML and LLMs

## Infrastructure projects

- [Apache Kyuubi](https://github.com/apache/kyuubi) - Apache Kyuubi is a distributed and multi-tenant gateway to provide serverless SQL on data warehouses and lakehouses
- [Alluxio](https://www.alluxio.io/) (née Tachyon) - Memory speed virtual distributed storage system that supports running Spark
- [Kubeflow Spark Operator](https://github.com/kubeflow/spark-operator) - Kubernetes operator for managing the lifecycle of Apache Spark applications on Kubernetes.
- [MLflow](https://mlflow.org) - Open source platform to manage the machine learning lifecycle, including deploying models from diverse machine learning libraries on Apache Spark.

## Notebooks and IDEs

- [Apache Zeppelin](https://zeppelin.apache.org/) - Multi-purpose notebook which supports 20+ language backends, including Apache Spark
- [LibreDB Studio](https://github.com/libredb/libredb-studio) - Open source web SQL IDE that runs Spark SQL against a self-hosted Apache Spark cluster over Spark Connect

## Applications and libraries using Spark

- [ADAM](https://github.com/bigdatagenomics/adam) - A framework and CLI for loading, transforming, and analyzing genomic data using Apache Spark
- [Natural Language Processing for Apache Spark](https://github.com/JohnSnowLabs/spark-nlp) - A library to provide simple, performant, and accurate NLP annotations for machine learning pipelines
- [RumbleDB](https://rumbledb.org/) - A JSONiq engine to query, with a functional language, large, nested, and heterogeneous JSON datasets that do not fit in dataframes.
- [Lightning Catalog](https://github.com/zetaris/lightning-catalog) - A data catalog for running ad-hoc queries, wrangling data by federating enterprise data assets, and building a unified semantic layer with data quality checks.
- [Apache DataFu](https://datafu.apache.org/docs/spark/getting-started.html) - A collection of utils and user-defined-functions for working with large scale data in Apache Spark, as well as making Scala-Python interoperability easier.

## Performance, monitoring, and debugging tools for Spark

- [DataFlint](https://github.com/dataflint/spark) - DataFlint is a Spark UI replacement installed via an open-source library, which updates in real-time and alerts on performance issues

## Additional language bindings

### C# / .NET

- [.NET for Apache Spark](https://github.com/dotnet/spark) - C# and F# language bindings for Apache Spark

### Clojure

- [Geni](https://github.com/zero-one-group/geni) - A Clojure dataframe library that runs on Apache Spark with a focus on optimizing the REPL experience.

### Kotlin

- [Kotlin for Apache Spark](https://github.com/Kotlin/kotlin-spark-api)

### TypeScript

- [ts-spark-connector](https://github.com/BaldrVivaldelli/ts-spark-connector) - TypeScript client for Spark Connect that builds Spark logical plans in TypeScript and runs them against a Spark Connect server

## Adding new projects

To add a project, open a pull request against the [spark-website](https://github.com/apache/spark-website) repository. Add an entry to [this markdown file](https://github.com/apache/spark-website/blob/asf-site/third-party-projects.md) and follow the [README instructions](https://github.com/apache/spark-website#readme) to submit a pull request with your changes.

Projects listed here should be actively maintained, have established community adoption, and integrate meaningfully with Apache Spark. Entries should be factual descriptions rather than advertisements, and all project and product names must follow our [trademark guidelines](/trademarks.html). Committers may decline new listings or remove projects that become unmaintained.
