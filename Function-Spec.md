# Cases

## Query aggregated custom info by user name from ElasticSearch
* Request: 
```
http://<es_ip>/customer/customerinfo/_search?q=name:<customer_name>
```
* Response:
```
ES response contains phone number, location, gender
```
