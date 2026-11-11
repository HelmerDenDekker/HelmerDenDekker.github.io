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

## Power BI

Goal: Analyze the data and create dashboards and reports.

## Real-time Intelligence

Goal: Ingestion and querying of data in motion.


## *Rapid fire thoughts*

[//]: # ( ToDo: Write!)

- Problem statement
- Boundary conditions
- Solution


## *Outline*

## Resources
