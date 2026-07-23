
## WareHouse
A centralized repo optimized for analysis where data from different sources is stored in a structured format

Characteristics: 
-  Designed for complex queries and analysis
- Data is Extracted, transformed, and Loaded (**ETL**)
- typically uses a star or snowflake schema
- Optimized for read-heavy operations
- **Schema-on-write** (predefined Schema before writing data)
- Less Agile
- Typically more expensive due to optimizations

Examples:
- Amazon Redshift
- Google BigQuery
- Microsoft Azure SQL Data Warehouse

## Lake
A storage repo that holds vast amount of **raw** data in it's native format, including all types of data.

Characteristics:
- Can store large volumes of raw data without predefined schema
- Data is loaded as-is, no pre-processing needed
- Supports batch, real-time and stream processing
- Can be queried for data transformation or exploration purposes
- **Schema-on-read** (Schema is defined at the time of reading)
- Data is extracted, loaded and then transformed later when being read(**ELT**)
- More agile, since data is raw

Examples:
- Amazon S3 when used as data lake
- Azure Data Lake Storage
- Hadoop Distributed File System

## Warehouse vs Lake

Use Warehouse when:
- Have Structured Data sources
- Require Fast and complex queries
- Data integration from various sources is essential
- Examples: Business Intelligence and analytics

Use Lakes when:
- Have mix types of data
- Need Scalable solution
- Need cost-effective
- For massive amounts 
- Future needs uncertain, need flexibility in storage and processing
- Examples: Advanced Analytics, ML, Data Discovery


## Data Lakehouse
A hybrid data architecture that combines the best feature of data lakes and warehouses, aiming to provide the performance, reliability and other capabilities of data warehouses while maintaining the flexibility, scale, and low-cost storage of data lakes

Characteristics:
- Supports both structured and unstructured data
- allows both schema-on-read and schema-on-write
- typically build on top of cloud or distributed architectures

Examples:
- AWS Lake Formation(with S3 and redshift spectrum)
- Delta Lake(Open sources, brings ACID transactions)
- Databricks Lakehouse Platform
- Azure Synapse Analytics
## Data Mesh
**Data Mesh** is a modern way of managing data in a large organization where **each business team owns and manages its own data as a product**, instead of relying on a single central data team.