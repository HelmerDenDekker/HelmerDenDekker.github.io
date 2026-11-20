# Microsoft Fabric Notes

*7-9-2026*
 

## These are notes

Notes kept during the Microsoft Fabric learning journey.

## Concepts

Fabric runs in a Tenant.

It has a capacity, this is a cloud-based resource where the workspaces and data live.

A workspace can have workloads.
A workload can have items, and for example copilot.

## Workloads

- Data factory
- Data engineering 
- Data science
- Data Warehouse
- Power BI
- Real-time Intelligence

## Data factory

Goal: collecting data from batch sources.  

- Used for batch processing of data.
- Helps orchestrate from source to destination.
  - We can string together multiple activities to move data from a source to a destination.

ELT tool

Data pipeline
Dataflow Gen2

## Data engineering

Goal: Prepare or transform the data

Uses Data Factory to orchestrate the data movement and transformation.  
Uses Fabric Spark.
Primarily used for Transformation in the ELT process.

Items:
- Notebook (runs on spark)
- Environment (defines parameters for the notebook)
- Lakehouse (a storage layer that combines the best of data lakes and data warehouses), delta tables and storage.

## Data Science

Goal: Use data to build models and make predictions.

For advanced analytics and machine learning.

Items:
- Notebook (runs on spark)
- AI skills
- ML model (trained model)
- Experiment (log parameters, metrics, and artifacts of a machine learning experiment)
- Environment (defines parameters for the notebook)


## Data Warehouse

Goal: Store the data in a structured way, so it can be queried and analyzed.

- Storage for data used in Power BI
- Query engine based on VLDB engine
- Data stored in OneLake as delta tables or parkee? files
- Supports T-SQL (partly)
- Mirrored databases for replicating data

Features:
- Virtual warehouse
- cross-warehouse querying
- reads/writes delta tables in OneLake
- ACID compliance and T-SQL support

## Data warehouse versus LakeHouse

Data Warehouse is for structured data. It supports SQL.
LakeHouse is for all data, structured to unstructured, and it supports Spark.

## Power BI

Goal: Analyze the data and create dashboards and reports.

## Real-time Intelligence

Goal: Ingestion and querying of data in motion.

About fast moving data
- event driven data processing
- easily acquire, process and analyze data in motion
- triggers and alerts
- all data can be seen in centralized data hub

Items:
- Eventstream (central place to capture, transform and route real-time events with no-code)
- Activator 
- Eventhouse (set of grouped databases)
- RealTime Dashboard

## Deploy

Ways to deploy Microsoft Fabric workloads and items:

- Azure Devops
- Fabric REST API's
- Deployment pipelines

## *Rapid fire thoughts*

[//]: # ( ToDo: Write!)

- Problem statement
- Boundary conditions
- Solution


## *Outline*

## Resources
