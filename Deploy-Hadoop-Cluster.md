# Knowledge

* HDFS daemons are NameNode, SecondaryNameNode, and DataNode. YARN daemons are ResourceManager, NodeManager, and WebAppProxy. If MapReduce is to be used, then the MapReduce Job History Server will also be running. For large installations, these are generally running on separate hosts.

# Machine Template
* JAVA_HOME: /hadoop_env/jdk
* HADOOP_HOME: /hadoop_env/hadoop

# Topology
* NameNode: 1
* DataNode: 3
* ResourceManager: 1
* NodeManager?
* WebAppProxy:?
* MapReduceJobHistory Server ?

# Reference
* http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/ClusterSetup.html