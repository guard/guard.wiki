## Distributed Music Streams Processing Using Airflow, Spark $ DynamoDB

### Project Definition:
This project demonstrates a real-time data orchestration pipeline using Apache Airflow, AWS Glue, Amazon S3, and DynamoDB. 

The project aims to orchestrate the validation, transformation and ingestion of streaming platforms data using Airflow for orchestration and AWS Glue for data transformation, ensuring minimal latency from data arrival to metric availability.

#### Architecture Overview

1. **Data Source:**  Spotify music streaming data files arrive at random intervals in Amazon S3. The files are in CSV format.
 
2. **Airflow Dags Definition:** The airflow DAG does the following
* Checks for newly uploaded Streaming data CSV files in the Source S3 Bucket.
* Checks the required columns in the uploaded files
* If above checks are okay, Airflow triggers Glue **PySpark Job** to process and transform stream data.
*  Then triggers Glue **Python Shell Job** to load processed metrics into DynamoDB
* Finally archives the processed files into another S3 folder. 

3. **PySpark Glue Job (glue-pyspark.py)**

* Performs heavy transformation logic using Spark:

* Reads user stream data, songs, and users from S3

* Aggregates KPIs: listens, unique users, listening time, etc.

* Calculates top 3 songs per genre, top genres per day

* Writes the output as CSV to a different S3 path (song_kpis/)


##### Why Amazon DynamoDB?

Amazon DynamoDB is a fully managed, serverless NoSQL database offered by AWS. It is designed to deliver single-digit millisecond latency at any scale, making it ideal for high-performance, real-time applications.

**DynamoDB Key Features**

NoSQL, key-value & document model

Serverless and fully managed

High availability & scalability

Handles >20 million requests/sec

Built-in security, backup & restore