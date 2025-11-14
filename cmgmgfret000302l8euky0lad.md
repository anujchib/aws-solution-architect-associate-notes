---
title: "Master RDS,Aurora and ElastiCache for AWS solution architect exam !"
datePublished: Sat Oct 11 2025 15:53:12 GMT+0000 (Coordinated Universal Time)
cuid: cmgmgfret000302l8euky0lad
slug: master-rdsaurora-and-elasticache-for-aws-solution-architect-exam
cover: https://cdn.hashnode.com/res/hashnode/image/stock/unsplash/2JJ3wBHu4_0/upload/f6b239be7edd4621360d448f7fad3367.jpeg
tags: aws, data-science, databases, developer, devops, aws-certified-solutions-architect-associate, devops-articles

---

## Amazon RDS

Amazon RDS stands for Relational Database Service, it allows you to setup databases in cloud that are managed by AWS , it support :

* Postgres
    
* Mysql
    
* MariaDB
    
* Oracle
    
* Microsoft SQL server
    
* IBM DB2
    
* Aurora
    

Advantages are : disaster recovery (Multi AZ setup), scalability, Read Replicas, Monitoring Dashboards, etc.

### RDS Read Replicas

* Used for improving read perfomance
    
* We can have upto 15 Read Replicas.
    
* Which can be within same AZ or Cross-AZ or Cross Region.
    
* Replication is ASYNCHRONOUS .
    
* Application must update the connection string to leverage read replicas.
    

No network cost for read replicas within same region (for cross-region its charged).

### RDS Multi -AZ

* no down-time while transitioning from single-AZ to multi-AZ .
    

Just click modify and following things happens:

a) A snapshot is taken b) A new DB is restored from snapshot in new AZ c) Synchronisation is established between two DB’s.

### RDS Custom

* Managed Oracle and Microsoft SQL Server DB with OS and DB customization.
    
* setup, operation and scaling is done by AWS
    
* Custom access allows : configure settings, install features , enable native features.
    

### Amazon Aurora

* Proprietary technology from AWS
    
* Postgres and MySql are both supported.
    
* Aurora can have up-to 15 Replicas.
    

### Aurora High Availability and Read Scaling

* Aurora stores 6 Copies of your data across 3 AZ.
    
* 4/6→ for writes.
    
* 3/6→ for reads.
    
* Supports cross region cross-region replication.
    

### Amazon Global Aurora

* 1 primary region .
    
* up-to 10 read-only secondary regions.
    
* up-to 16 read replicas per secondary regions.
    
* Aurora facilitates cross region replication useful for disaster-recovery.
    

### Aurora Machine Learning

* Enables you to add ML-based prediction to your application via SQL
    
* Supports Amazon comprehend and sagemaker.
    
* Use cases: fraud detection ,ads targeting ,product recommendations.
    

### Babelfish for Aurora PostgreSQL

* Allows Aurora PostgreSQL to understand commands targeted for MS SQL server. (T-sql server).
    

### RDS Backup

* Automated daily backups.
    
* set 0 to disable.
    
* 1-35 days retention.
    

### Aurora Backup

* Automated backups
    
* 1-35 days retention.
    
* cannot be disabled.
    

### Aurora Database cloning

* Create a new Aurora DB cluster from an existing one.
    
* faster than snapshot and restore.
    
* use copy-write protocol.
    
* Useful to create a ‘staging’ database from production database without impacting production DB.
    

### RDS and Aurora Security

* DB master and replicas encryption using AWS KMS .
    
* If master is not encrypted you can’t encrypt replicas.
    
* In flight- TLS , use AWSTLS root certificate client-side.
    
* IAM Authentication.
    
* NO SSH available except RDS custom
    
* Audit logs can be enables and to cloudwatch logs for longer retention.
    

### Amazon RDS Proxy

* Fully manages database proxy for RDS.
    
* Improves DB efficiency by reducing load on DB resources.
    
* Enforce IAM Authentication for DB and securely stores credentials in AWS Secret Manager.
    
* it is not publicly accessible.
    

### Amazon Elasti-Cache Overview

* it is to get managed Redis or Memcached.
    
* caches are in-memory DB
    
* Helps your application stateless (does not store any session or user request data on main memory instead store it in cache).
    
* Using Easti-Cache involves heavy application code changes.
    

| **Redis** | **Memcached** |
| --- | --- |
| Multi AZ | Multi node (sharding) |
| Read replicas | No replication |
| Persistent | Non persistent |
| Backup and restore | Backup and restore is serverless |

### Elasti-Cache Security

* Supports for IAM Authentication for Redis.
    
* Redis AUTH
    
* SASL based auth for Memcached
    

### Patterns for Elasti cache

* Lazy loading - stores all read data in cache, data can become stale .
    
* Write Through - updates the cache for every write.
    
* Session Store : Store temporary session data (TTL).
    

### Elasti cache - Redis use:

* Gaming leaderboards → computationally complex.
    
* Redis Sorted sets guarantee both uniqueness and element sorting
    

### DynamoDB

* Fully managed NoSQL database , It’s highly scalable and can provide single-digit-millisecond latency.
    
* It is serverless with built in security , backup and **in-memory caching.**
    
* There are two indexes in DynamoDB :
    
* Local secondary index - lets you query over a single partition
    
* Global secondary index - lets your query data across all partitions of the entire table.
    
* DynamoDB is a **multi-region database**, you can increase its performance by **using caching or adding ACID properties** to DynamoDB table.
    
* By default you launch a single DynamoDB table in AWS region you choose.
    
* You can **DynamoDB Global Tables** that provide **multi-region** replication to your data store.
    
* **Dynamo Streams** is a feature , it is a data stream that captures all of the data modification done on items stored in table .
    
* **DynamoDB also has feature to expire the items stored using TTL .**
    
* DynamoDB transaction - noSQL databases are non-ACID compliant to ensure and handle complex financial workloads **DynamoDB transactions provide with ACID capabilities.**
    
* **DAX or DynamoDB Accelerator - it is an in-memory cached used for increasing response time of your table , provides increased throughput and cost saving good for increasing all over performance**
    
* ***Auto Scaling is not enabled in a DynamoDB table, which is created using the AWS CLI.***
    
*  **Configure CloudFront with DynamoDB as the origin; cache frequently accessed data on the client device using ElastiCache** is incorrect. Although CloudFront delivers content faster to your users using edge locations, you still **cannot integrate DynamoDB table with CloudFront as these two are incompatible.**
    

### Security

* You can ensure Security in DynamoDB , like if you don’t want your API calls from your privateEC2 instances go to DynamoDB goes over public internet then you can use **VPC endpoint** (gateway Endpoint)
    
* Also use IAM to access table and query it .
    
* Backup options : you can use **point in recovery** ,**on-demand Backup** and **restore process.**
    
* PITR - it enables **continuous backup** and restore your table at any point in time **upto last 35 days.**
    

### DynamoDB Replication

* In DynamoDB the concept of read replica does not exist , instead you use global table to create copies across regions , only replica per region for global table.
    
* When you write in replica it updates in other replicas also , hence DYnamoDB does not have consistent reads , you solve this by *last writer wins reconciliation in global table.*
    
* For creating global table you need to enable dynamoDB streams.
    

### Amazon RedShift

* Redshift is based on PostgreSQL , it is not used for OLTP , its an OLAP (Online analytical processing).
    
* It is a fully managed data warehouse that allows you to analyze all of your data using standard SQL and your existing BI tools.
    
* It has concurrency feature which support concurrent queries and users.
    
* when you launch a Redshift cluster you are automatically provisioned at a random AZ in in AWS region
    
* **No option for multi -AZ cluster in redshift , *but we have it for RA3 clusters only.***
    
* In case of AZ loss in regular cluster it automatically relocate to new healthy cluster , during this process the down-time occurs for your app.(**must enable relocation capability beforehand**).
    
* If you need high availability create secondary cluster.
    
* If you need a high availability for nodes within cluster then it is automatic.
    
* For backup redshift automatically backups and create replicas of at-least three copies and store in S3
    
* Backups kept for 35 days.
    

### RedShift Spectrum

* It is a feature of Redshift which allows you to query structure and semi-structured data stored in Amazon S3 without having to load and transform the data into Redshift tables.
    
* It is serverless and highly scalable.
    

### Amazon EMR

Used if you use custom code to analyze and process large datasets with big data processing frameworks such as apache spark , Hadoop , presto or Hbase.