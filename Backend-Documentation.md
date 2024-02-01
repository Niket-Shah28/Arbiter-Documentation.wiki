## Introduction

The present article provides an overview of the backend server of the Arbiter Project. Arbiter Project is an elusive application that provides insights and statistics about various social media applications. These demonstrations are presented as various visualizations. The social media platforms initially considered were Bluesky, Truthsocial and YouTube. Data after migration by the CloudOps team from BigQuery was stored on an AWS S3 Bucket as parquet files. These files were first stored in different folders representing different platforms, which were then further divided into different folders for various tables and having multiple records stored in parquet files. The task of the backend team was to set up a server on an EC2 instance and write queries on these files using DuckDB to provide data for visualization to the Frontend team.

## Project Goals and Objectives

Our main objectives for this project are as follows:
* Create a Flask Server: Set up a Flask server to handle incoming requests.
* Integrate DuckDB: Implement DuckDB for efficient querying of Parquet files.
* Connect to S3: Establish a connection to S3 to access and query Parquet files.
* Host on EC2: Deploy the Flask server on an EC2 instance for scalability.
* Documentation: Create Data Dictionaries and Documentation for the project. 

## Steps and Methodology

* Step 1: Setting Up Flask Server
     
     Start by creating a Flask application that will serve as the backbone for our project. Install the necessary dependencies and configure the 
     basic structure of the server.

* Step 2: Integrating DuckDB & Connecting to S3

     Integrate DuckDB into the Flask application to leverage its capabilities for querying large datasets efficiently. 
     Code snippet for integration - 
     ```# Connect to DuckDB
      conn = duckdb.connect()
      # Install and load HTTPFS extension
      conn.execute("INSTALL httpfs; LOAD httpfs;")
      # Set S3 configuration for HTTPFS
      conn.execute(f"SET s3_region='{aws_region}';")
      conn.execute(f"SET s3_access_key_id='{aws_access_key_id}';")
      conn.execute(f"SET s3_secret_access_key='{aws_secret_access_key}';")
      ## Internal Query and other steps
      ###
      conn.close()
          
* Step 3: Hosting on EC2
      
    Set up an EC2 instance on AWS to host the Flask server. Configure security groups and ensure the server is accessible over the internet. 
    Deploy the Flask application on the EC2 instance.
     
* Step 4: Documentation

    Create Data Dictionaries for all the tables in the data. Note down various steps involved in the process and prepare a proper document.

## Challenges Encountered and Workarounds

During the project, we faced several challenges:
    
* Accessing parquet files:

     While being cautious about latency and delays, the file access method must be as optimal as possible. After connecting DuckDB, the next 
     step was to access the remote parquet files. This was done by bringing the file into the local cache, creating a temporary table in- 
     memory and using duckDB to query it. This was fine initially for a single file, but querying multiple files required iterating through 
     all the files and performing the above steps, which is a huge overhead on the system. While this method was worst performing for cross- 
     platform queries. So, there was a need to find a better approach. After some research, it was found that the DuckDB has in-built 
     capabilities for querying these files using “httpfs” library for accessing remote resources and then using the “read_parquet()” method 
     for directly scanning the files stored in the S3 bucket. This reduced the overhead and facilitated the ease of cross-platform queries.
      
* Understanding Data:

     The next step after setting up connections and preparing for queries, was to decide the queries and visualizations. But to do that, some 
     sort of description for data was required.  For this, the first step that was done was to make data dictionaries by fetching the files 
     and then writing the code to read and prepare the data dictionaries. After this, a  meeting was set up to understand the data from the 
     respective teams that extracted it.

* Slow Queries:

     The most prominent problem with the complex multi-platform queries was the time delay in getting the results. Some queries just ran 
     forever and the output was never seen. The queries were optimized in every way possible yet there was no progress anywhere. Many 
     resources available on the web were searched for help including DuckDB Documentation, StackOverFlow, GitHub issues, etc. RDBMS-centered 
     articles were also referred to.  Finally, it was decided that Hive Partitioning can be a useful technique but for this, the CloudOps team 
     must again migrate entire data in the partitioned format. Here’s a description of Hive Partitioning given in DuckDB Documentation.


![WhatsApp Image 2024-02-01 at 19 31 27_253f982b](https://github.com/Niket-Shah28/Arbiter-Documentation/assets/113494381/4c5bdb80-f55e-42a8-9b62-79f7a87f1b60)

## Results and Achievements
  
At this stage:
* Flask Server Deployed: The Flask server is successfully deployed on an EC2 instance.
* DuckDB Queries: DuckDB efficiently handles queries on Parquet files from S3.

## Conclusion

In conclusion, building a Flask server with DuckDB for querying Parquet files on S3 is a challenging yet rewarding endeavor. We've successfully achieved our initial goals and set the stage for further enhancements. Stay tuned for more updates as we continue to refine and expand this project.






