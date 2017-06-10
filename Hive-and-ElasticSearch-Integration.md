## Data flow

* Insert data into ElasticSearch via Hive.
* Query data from ElasticSearch via Hive. [OK]
* Offload the data(index) of ElasticSearch and archive it to Hive.
* https://prasanthkothuri.wordpress.com/2016/03/31/integrating-hadoop-and-elasticsearch-part-1-loading-into-and-querying-elasticsearch-from-apache-hive/
* Move Data of ES to Hive-HDFS: CREATE EXTERNAL TABLE for ES data, CREATE a INTERNAL TABLE with the same schema. Then INSERT INTO INTERNAL_TABLE SELECT * FROM EXTERNAL_TABLE;
* Move Data of Hive to ES: CREATE EXTERNAL TABLE for ES. Then INSERT INTO ES_TABLE SELECT * FROM ORIGIN_TABLE_HIVE.


## Tried
* https://www.elastic.co/guide/en/elasticsearch/hadoop/current/hive.html (type conversion)

* http://brownsofa.org/blog/2015/03/08/querying-elasticsearch-from-hive/ (Create data in es and query from hive)

    * Add jar elasticsearch-hadoop-5.4.1/dist/elasticsearch-hadoop-5.4.1.jar
    ```
    bin/hive
    ADD JAR <JarLocalFsPath>
    ```

    * ElasticSearch requests (successful with some my fix)

  	```shell
	curl -v -XPUT http://localhost:9200/idx_foo
	curl -v -XPUT 'http://localhost:9200/idx_foo/_mapping/analysis' -d '{
	  "analysis" : {
 		"properties" : {
		  "analyserVersion" : {
			"type" : "string",
			"store" : "true",
			"index" : "not_analyzed"
		  },
		  "analysisTime" : {
			"type" : "date",
			"format" : "date_optional_time"
		  },
		  "documentIdentifier" : {
			"type" : "string",
			"store" : true,
			"index" : "not_analyzed"
		  },
		  "topics" : {
			"type" : "string"
		  }
		}
	  }
	}'

	curl -v -XPOST http://localhost:9200/_bulk -d '
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"1" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:00Z", "documentIdentifier": "doc1", "topics": ["business", "collaboration", "lifehacks", "email"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"2" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:01Z", "documentIdentifier": "doc2", "topics": ["sports", "basketball"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"3" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:02Z", "documentIdentifier": "doc3", "topics": ["lifehacks", "wardrobe"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"4" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:03Z", "documentIdentifier": "doc4", "topics": ["sports", "snowboarding", "mountains"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"5" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:04Z", "documentIdentifier": "doc5", "topics": ["outdoors", "hiking", "mountains", "lakes"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"6" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:05Z", "documentIdentifier": "doc6", "topics": ["business", "sales", "cars"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"7" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:06Z", "documentIdentifier": "doc7", "topics": ["jeep", "cars", "outdoors", "off-roading"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"8" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:07Z", "documentIdentifier": "doc8", "topics": ["sports", "fly fishing", "lakes"] }
	{ "create": { "_index": "idx_foo", "_type": "analysis", "_id":"9" } }
	{ "analyserVersion": "0.0.1", "analysisTime": "2015-03-07T16:12:08Z", "documentIdentifier": "doc9", "topics": ["programming", "clojure", "databases"] }
	'
	```

    * Hive SQL (succesful)

	```sql
	CREATE DATABASE es_test;
	USE es_test;

	CREATE EXTERNAL TABLE foo_analysis_doc_ids (
	analyser_version STRING,
	analysis_time TIMESTAMP,
	doc_id STRING,
	topics ARRAY<STRING>
	)
	STORED BY 'org.elasticsearch.hadoop.hive.EsStorageHandler'
	TBLPROPERTIES('es.resource'='idx_foo/analysis',
	'es.mapping.names'='doc_id:documentIdentifier,analysis_time:analysisTime,analyser_version:analyserVersion');

	SELECT * FROM foo_analysis_doc_ids;

	SELECT DISTINCT(topic_list.t) AS topic
	FROM (SELECT explode(f.topics) AS t FROM foo_analysis_doc_ids AS f) AS topic_list
	ORDER BY topic;

	WITH topic_explosion AS (SELECT explode(f.topics) AS t FROM foo_analysis_doc_ids AS f),
	topics AS (SELECT DISTINCT(t) AS topic FROM topic_explosion)
	SELECT topics.topic, f.doc_id
	FROM foo_analysis_doc_ids f, topics
	WHERE array_contains(f.topics, topics.topic)
	ORDER BY topic, doc_id;
	```