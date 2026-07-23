# Data Sources
- JDBC
	- Java Database connectivity 
	- Platform-independent
	- Language-dependent 
- ODBC
	- Open Database connectivity
	- Platform-dependent
	- Language-independent
- Raw logs
- APIs
- Streams

# Data Formats
- ### CSV: 
	- used for small to medium datasets
	- for data interchange between systems with different techs
	- human-readable & editable
	- Systems: Databases(SQL-based), Excel, Pandas, R, many ETL tools
- ### JSON
	- can be semi-structed
	- Used for data interchange between a webserver and client
	- Configurations and setting for a S/W
	- use cases that need a flexible schema or nested data structures
	-  Systems: Web browsers, many programming languages, RESTful APIs, NoSQL databases
- ### Avro
	- Desc: Binary format that stores both data and schema, allows it to be process late in different systems
	- Used with big data and real-time processing systems
	- Or when schema evolutions is needed
	- and efficient data serialization is needed
	- Systems: Apache Kafka, Apache Spark, Apache Flink, Hadoop
- ### Parquet
	- Columnar storage format optimized for analytics. Allows for efficient compression and encoding schemes.
	- Used when analyzing large datasets with analytics engines
	- use cases where reading specific columns instead of entire records is beneficial
	- Storing on distributed systems where I/O operations and storage need optimization.
	- Systems: Hadoop ecosystem, Apache Spark, Apache Hive, Apache Impala, Amazon Redshift Spectrum

