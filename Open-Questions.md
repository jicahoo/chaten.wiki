-----
## 1. Why place Hive between Flume and ElasticSearch?
* Jichao: Since data from Flume is raw data. We need Hive to computer and analyze to get more valuable data. 

## 2. Why we need ElasticSearch?
* Jichao: Why we don't query data from Hive directly? 
* Because the random access performance of Hive is slow. ES's goal is to support index/random access.

## 3. How to deploy the Hadoop/Hive Cluster? Does Hadoop need to know the Hardware topology?
* Deploy in OpenStack? 