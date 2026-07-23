# ETL/ELT Pipelines
Definition: ETL stands for Extract, Transform, Load. it's a process used to move data from source systems into a data warehouse.
## Extract:
- Retrieve raw data from source systems, which can be databases, files, APIs, or other data repos
- Ensure data integrity during the extraction phase
- Can be done in real-time or in batches, depending on requirements

## Transform:
- Convert the extracted data into a format suitable for the target data warehouse.
- Can involve various operations such as:
	- Data cleansing: removing duplicates, fixing errors, etc
	- Data enrichment: adding additional data from other sources
	- Format changes: date formatting, string manipulation etc
	- Aggregations or computations: calculating totals ort avg etc
	- Encoding or decoding data
	- handling missing values
## Load
- Move the transformed data into the target data warehouse or another data repo
- Can be done in batches or in a streaming manner.
- Maintain data integrity