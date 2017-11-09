# Installation
ES, Kibana, X-Pack installation:
 - https://www.elastic.co/start

## Java client API
refer: https://www.elastic.co/guide/en/elasticsearch/client/java-rest/current/index.html

## Replication Model
Each index in Elasticsearch is divided into shards and each shard can have multiple copies. These copies are known as a replication group and must be kept in sync when documents are added or removed. If we fail to do so, reading from one copy will result in very different results than reading from another. The process of keeping the shard copies in sync and serving reads from them is what we call the data replication model.

refer: https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-replication.html